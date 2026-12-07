    PROCEDURE detect_session_anomalies (
        p_run_id IN NUMBER
    ) IS
        v_err_code              NUMBER;
        v_err_msg               VARCHAR2(900);
        v_log_message           VARCHAR2(900);

        -- Thresholds are read in the body, not here: an exception raised in the
        -- declaration section is not caught by this procedure's handler and
        -- aborts run_automation_check.
        v_aas_warning           NUMBER;
        v_aas_critical          NUMBER;
        v_aas_factor            NUMBER;
        v_aas_min               NUMBER;
        v_sess_warning          NUMBER;
        v_sess_critical         NUMBER;
        v_sess_factor           NUMBER;
        v_sess_min              NUMBER;
        v_baseline_days         NUMBER;
        v_baseline_min_samples  NUMBER;

        v_base_samples          NUMBER;
        v_base_aas              NUMBER;
        v_base_sessions         NUMBER;
        v_pct                   NUMBER;
        r                       dummy_automation_session_history%ROWTYPE;

        FUNCTION fmt ( p_value IN NUMBER ) RETURN VARCHAR2 IS
        BEGIN
            RETURN NVL(RTRIM(TO_CHAR(p_value, 'FM999999999990.99'), '.'), '-');
        END fmt;
    BEGIN
        v_log_message          := 'Reading session anomaly parameters';
        v_aas_warning          := TO_NUMBER(get_parameter('AAS_WARNING_THRESHOLD'));
        v_aas_critical         := TO_NUMBER(get_parameter('AAS_CRITICAL_THRESHOLD'));
        v_aas_factor           := TO_NUMBER(get_parameter('AAS_BASELINE_FACTOR'));
        v_aas_min              := TO_NUMBER(get_parameter('AAS_MIN_SESSIONS'));
        v_sess_warning         := TO_NUMBER(get_parameter('SESSIONS_WARNING_THRESHOLD'));
        v_sess_critical        := TO_NUMBER(get_parameter('SESSIONS_CRITICAL_THRESHOLD'));
        v_sess_factor          := TO_NUMBER(get_parameter('SESSIONS_BASELINE_FACTOR'));
        v_sess_min             := TO_NUMBER(get_parameter('SESSIONS_MIN'));
        v_baseline_days        := TO_NUMBER(get_parameter('BASELINE_DAYS'));
        v_baseline_min_samples := TO_NUMBER(get_parameter('BASELINE_MIN_SAMPLES'));

        r.capture_date := SYSDATE;
        r.run_id       := p_run_id;
        r.inst_id      := TO_NUMBER(SYS_CONTEXT('USERENV', 'INSTANCE'));

        ------------------------------------------------------------------------
        -- 1. Last hour, per minute, this PDB
        ------------------------------------------------------------------------
        v_log_message := 'Reading v$con_sysmetric_history';
        SELECT ROUND(AVG(CASE WHEN metric_name = 'Average Active Sessions' THEN value END), 2),
               ROUND(PERCENTILE_CONT(0.95) WITHIN GROUP
                     (ORDER BY CASE WHEN metric_name = 'Average Active Sessions' THEN value END), 2),
               ROUND(MAX(CASE WHEN metric_name = 'Average Active Sessions' THEN value END), 2),
               ROUND(AVG(CASE WHEN metric_name = 'Session Count' THEN value END), 1),
               MAX(CASE WHEN metric_name = 'Session Count' THEN value END)
        INTO   r.avg_aas, r.p95_aas, r.max_aas,
               r.avg_sessions, r.max_sessions
        FROM   v$con_sysmetric_history
        WHERE  metric_name IN ('Average Active Sessions', 'Session Count');

        IF r.avg_aas IS NULL AND r.avg_sessions IS NULL THEN
            log_event(
                p_section_name => 'DETECT_SESSION_ANOMALIES',
                p_status       => 'WARNING',
                p_log_message  => 'No Average Active Sessions / Session Count rows in v$con_sysmetric_history',
                p_error_code   => NULL,
                p_err_msg      => NULL,
                p_run_id       => p_run_id
            );
            RETURN;
        END IF;

        v_log_message := 'Reading CPU_COUNT / SESSIONS';
        SELECT MAX(CASE WHEN name = 'cpu_count' THEN TO_NUMBER(value) END),
               MAX(CASE WHEN name = 'sessions'  THEN TO_NUMBER(value) END)
        INTO   r.num_cpus, r.sessions_limit
        FROM   v$parameter
        WHERE  name IN ('cpu_count', 'sessions');

        ------------------------------------------------------------------------
        -- 2. Baseline: same hour of day, previous days, same instance.
        --    Median, so past incidents do not inflate the reference.
        ------------------------------------------------------------------------
        v_log_message := 'Reading session baseline';
        SELECT COUNT(*), MEDIAN(avg_aas), MEDIAN(avg_sessions)
        INTO   v_base_samples, v_base_aas, v_base_sessions
        FROM   dummy_automation_session_history
        WHERE  inst_id = r.inst_id
        AND    capture_date >= TRUNC(SYSDATE) - v_baseline_days
        AND    capture_date <  TRUNC(SYSDATE)
        AND    TO_CHAR(capture_date, 'HH24') = TO_CHAR(SYSDATE, 'HH24');

        v_log_message := 'Saving session history';
        INSERT INTO dummy_automation_session_history VALUES r;
        COMMIT;

        ------------------------------------------------------------------------
        -- 3. Active sessions vs CPU_COUNT (AAS above CPU_COUNT = work queueing)
        ------------------------------------------------------------------------
        v_log_message := 'Checking active sessions vs CPU_COUNT';
        IF r.num_cpus > 0 THEN
            IF r.max_aas * 100 / r.num_cpus > v_aas_critical THEN
                v_pct := ROUND(r.max_aas * 100 / r.num_cpus);
                insert_critical(
                    p_capture_date        => r.capture_date,
                    p_section_name        => 'SESSION CRITICAL',
                    p_critical_identifier => 'Active sessions',
                    p_description         => 'Active sessions peak ' || fmt(r.max_aas)
                                             || ' = ' || v_pct || '% of CPU_COUNT ' || r.num_cpus
                                             || ' (avg ' || fmt(r.avg_aas) || ', p95 ' || fmt(r.p95_aas) || ')',
                    p_number_of_critical  => v_pct,
                    p_run_id              => p_run_id
                );
            ELSIF r.p95_aas * 100 / r.num_cpus > v_aas_warning THEN
                v_pct := ROUND(r.p95_aas * 100 / r.num_cpus);
                insert_anomalies(
                    p_capture_date        => r.capture_date,
                    p_section_name        => 'SESSION ANOMALY',
                    p_anomaly_identifier  => 'Active sessions',
                    p_description         => 'Active sessions p95 ' || fmt(r.p95_aas)
                                             || ' = ' || v_pct || '% of CPU_COUNT ' || r.num_cpus
                                             || ' (avg ' || fmt(r.avg_aas) || ', max ' || fmt(r.max_aas) || ')',
                    p_number_of_anomalies => v_pct,
                    p_run_id              => p_run_id
                );
            END IF;
        END IF;

        ------------------------------------------------------------------------
        -- 4. Active sessions vs same-hour baseline
        ------------------------------------------------------------------------
        v_log_message := 'Checking active sessions vs baseline';
        IF  v_base_samples >= v_baseline_min_samples
        AND r.avg_aas >= v_aas_min
        AND r.avg_aas >  NVL(v_base_aas, 0) * v_aas_factor
        THEN
            insert_anomalies(
                p_capture_date        => r.capture_date,
                p_section_name        => 'SESSION ANOMALY',
                p_anomaly_identifier  => 'Active sessions vs baseline',
                p_description         => 'Active sessions avg ' || fmt(r.avg_aas)
                                         || ' vs baseline ' || fmt(v_base_aas)
                                         || ' (median of ' || v_base_samples || ' runs at '
                                         || TO_CHAR(r.capture_date, 'HH24') || 'h, last '
                                         || v_baseline_days || 'd)',
                p_number_of_anomalies => r.avg_aas,
                p_run_id              => p_run_id
            );
        END IF;

        ------------------------------------------------------------------------
        -- 5. Total sessions vs SESSIONS (connection ceiling, hour peak)
        ------------------------------------------------------------------------
        v_log_message := 'Checking sessions vs SESSIONS';
        IF r.sessions_limit > 0 THEN
            v_pct := ROUND(r.max_sessions * 100 / r.sessions_limit);
            IF v_pct > v_sess_critical THEN
                insert_critical(
                    p_capture_date        => r.capture_date,
                    p_section_name        => 'SESSION CRITICAL',
                    p_critical_identifier => 'Sessions limit',
                    p_description         => 'Sessions peak ' || r.max_sessions
                                             || ' = ' || v_pct || '% of SESSIONS ' || r.sessions_limit
                                             || ' (avg ' || fmt(r.avg_sessions) || ')',
                    p_number_of_critical  => v_pct,
                    p_run_id              => p_run_id
                );
            ELSIF v_pct > v_sess_warning THEN
                insert_anomalies(
                    p_capture_date        => r.capture_date,
                    p_section_name        => 'SESSION ANOMALY',
                    p_anomaly_identifier  => 'Sessions limit',
                    p_description         => 'Sessions peak ' || r.max_sessions
                                             || ' = ' || v_pct || '% of SESSIONS ' || r.sessions_limit
                                             || ' (avg ' || fmt(r.avg_sessions) || ')',
                    p_number_of_anomalies => v_pct,
                    p_run_id              => p_run_id
                );
            END IF;
        END IF;

        ------------------------------------------------------------------------
        -- 6. Total sessions vs same-hour baseline
        ------------------------------------------------------------------------
        v_log_message := 'Checking sessions vs baseline';
        IF  v_base_samples >= v_baseline_min_samples
        AND r.avg_sessions >= v_sess_min
        AND r.avg_sessions >  NVL(v_base_sessions, 0) * v_sess_factor
        THEN
            insert_anomalies(
                p_capture_date        => r.capture_date,
                p_section_name        => 'SESSION ANOMALY',
                p_anomaly_identifier  => 'Sessions vs baseline',
                p_description         => 'Sessions avg ' || fmt(r.avg_sessions)
                                         || ' vs baseline ' || fmt(v_base_sessions)
                                         || ' (median of ' || v_base_samples || ' runs at '
                                         || TO_CHAR(r.capture_date, 'HH24') || 'h, last '
                                         || v_baseline_days || 'd)',
                p_number_of_anomalies => r.avg_sessions,
                p_run_id              => p_run_id
            );
        END IF;

    EXCEPTION
        WHEN OTHERS THEN
            v_err_code := sqlcode;
            v_err_msg  := substr(sqlerrm, 1, 900);
            log_event(
                p_section_name => 'DETECT_SESSION_ANOMALIES',
                p_status       => 'FAILED',
                p_log_message  => v_log_message,
                p_error_code   => v_err_code,
                p_err_msg      => v_err_msg,
                p_run_id       => p_run_id
            );
    END detect_session_anomalies;

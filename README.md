PROCEDURE detect_io_anomalies (
        p_run_id IN NUMBER
    ) IS
        c_max_gap               CONSTANT NUMBER := 3/24;   -- previous snapshot older than 3h is not used

        v_err_code              NUMBER;
        v_err_msg               VARCHAR2(900);
        v_log_message           VARCHAR2(900);

        -- thresholds read in the body (see detect_session_anomalies)
        v_latency_factor        NUMBER;
        v_latency_min_ms        NUMBER;
        v_min_waits             NUMBER;
        v_sblk_critical_ms      NUMBER;
        v_logsync_critical_ms   NUMBER;
        v_tput_factor           NUMBER;
        v_min_iops              NUMBER;
        v_min_mbps              NUMBER;
        v_throttle_critical_ms  NUMBER;
        v_baseline_days         NUMBER;
        v_baseline_min_samples  NUMBER;

        v_now                   DATE   := SYSDATE;
        v_inst                  NUMBER := TO_NUMBER(SYS_CONTEXT('USERENV', 'INSTANCE'));
        v_open_time             DATE;
        v_prev_time             DATE;
        v_is_anomaly            NUMBER;
        v_is_critical           NUMBER;
        v_desc                  VARCHAR2(1000);
        r                       dummy_automation_io_history%ROWTYPE;

        FUNCTION fmt ( p_value IN NUMBER ) RETURN VARCHAR2 IS
        BEGIN
            RETURN NVL(RTRIM(TO_CHAR(p_value, 'FM999999999990.999'), '.'), '-');
        END fmt;
    BEGIN
        v_log_message          := 'Reading I/O anomaly parameters';
        v_latency_factor       := TO_NUMBER(get_parameter('IO_LATENCY_FACTOR'));
        v_latency_min_ms       := TO_NUMBER(get_parameter('IO_LATENCY_MIN_MS'));
        v_min_waits            := TO_NUMBER(get_parameter('IO_MIN_WAITS'));
        v_sblk_critical_ms     := TO_NUMBER(get_parameter('IO_SINGLE_BLOCK_CRITICAL_MS'));
        v_logsync_critical_ms  := TO_NUMBER(get_parameter('IO_LOG_SYNC_CRITICAL_MS'));
        v_tput_factor          := TO_NUMBER(get_parameter('IO_THROUGHPUT_FACTOR'));
        v_min_iops             := TO_NUMBER(get_parameter('IO_MIN_IOPS'));
        v_min_mbps             := TO_NUMBER(get_parameter('IO_MIN_MBPS'));
        v_throttle_critical_ms := TO_NUMBER(get_parameter('IO_THROTTLE_CRITICAL_MS'));
        v_baseline_days        := TO_NUMBER(get_parameter('BASELINE_DAYS'));
        v_baseline_min_samples := TO_NUMBER(get_parameter('BASELINE_MIN_SAMPLES'));

        ------------------------------------------------------------------------
        -- A. Throughput: V$RSRCPDBMETRIC_HISTORY (last 60 x 1 min, this PDB)
        ------------------------------------------------------------------------
        v_log_message  := 'Collecting I/O throughput from v$rsrcpdbmetric_history';
        r.capture_date := v_now;
        r.run_id       := p_run_id;
        r.inst_id      := v_inst;

        SELECT ROUND(AVG(iops)),
               ROUND(PERCENTILE_CONT(0.95) WITHIN GROUP (ORDER BY iops)),
               ROUND(MAX(iops)),
               ROUND(AVG(iombps), 1),
               ROUND(PERCENTILE_CONT(0.95) WITHIN GROUP (ORDER BY iombps), 1),
               ROUND(MAX(iombps), 1),
               ROUND(MAX(avg_io_throttle), 2)
        INTO   r.avg_iops, r.p95_iops, r.max_iops,
               r.avg_mbps, r.p95_mbps, r.max_mbps,
               r.max_io_throttle_ms
        FROM   v$rsrcpdbmetric_history
        WHERE  intsize_csec > 0;

        v_log_message := 'Reading I/O throughput baseline';
        SELECT COUNT(*), MEDIAN(p95_iops), MEDIAN(p95_mbps)
        INTO   r.baseline_samples, r.baseline_p95_iops, r.baseline_p95_mbps
        FROM   dummy_automation_io_history
        WHERE  inst_id = v_inst
        AND    capture_date >= TRUNC(v_now) - v_baseline_days
        AND    capture_date <  TRUNC(v_now)
        AND    TO_CHAR(capture_date, 'HH24') = TO_CHAR(v_now, 'HH24');

        v_log_message := 'Saving I/O throughput history';
        INSERT INTO dummy_automation_io_history VALUES r;
        COMMIT;

        -- A1. PDB I/O rate limits (MAX_IOPS / MAX_MBPS) actively delaying I/O
        v_log_message := 'Checking I/O throttling';
        IF r.max_io_throttle_ms > v_throttle_critical_ms THEN
            insert_critical(
                p_capture_date        => v_now,
                p_section_name        => 'IO CRITICAL',
                p_critical_identifier => 'IO Throttling',
                p_description         => 'PDB I/O throttled by MAX_IOPS/MAX_MBPS: up to '
                                         || fmt(r.max_io_throttle_ms) || ' ms added per I/O'
                                         || ' | IOPS p95/max ' || r.p95_iops || '/' || r.max_iops
                                         || ', MB/s p95/max ' || fmt(r.p95_mbps) || '/' || fmt(r.max_mbps),
                p_number_of_critical  => r.max_io_throttle_ms,
                p_run_id              => p_run_id
            );
        END IF;

        -- A2. Throughput vs same-hour baseline
        v_log_message := 'Checking I/O throughput vs baseline';
        IF  r.baseline_samples >= v_baseline_min_samples
        AND (   (r.p95_iops >= v_min_iops AND r.p95_iops > NVL(r.baseline_p95_iops, 0) * v_tput_factor)
             OR (r.p95_mbps >= v_min_mbps AND r.p95_mbps > NVL(r.baseline_p95_mbps, 0) * v_tput_factor))
        THEN
            insert_anomalies(
                p_capture_date        => v_now,
                p_section_name        => 'IO ANOMALY',
                p_anomaly_identifier  => 'IO Throughput',
                p_description         => 'I/O throughput above baseline: p95 IOPS ' || r.p95_iops
                                         || ' (baseline ' || fmt(r.baseline_p95_iops) || ')'
                                         || ', p95 MB/s ' || fmt(r.p95_mbps)
                                         || ' (baseline ' || fmt(r.baseline_p95_mbps) || ')'
                                         || ', max IOPS ' || r.max_iops
                                         || ', max MB/s ' || fmt(r.max_mbps)
                                         || ' | median of ' || r.baseline_samples || ' runs at '
                                         || TO_CHAR(v_now, 'HH24') || 'h, last ' || v_baseline_days || 'd',
                p_number_of_anomalies => r.p95_iops,
                p_run_id              => p_run_id
            );
        END IF;

        ------------------------------------------------------------------------
        -- B. Latency: delta of cumulative FG counters in V$CON_SYSTEM_EVENT
        --    (this PDB) vs previous snapshot of the same instance + PDB open.
        --    Exact averages, no ASH sampling bias.
        ------------------------------------------------------------------------
        v_log_message := 'Snapshotting v$con_system_event';
        SELECT CAST(open_time AS DATE)
        INTO   v_open_time
        FROM   v$pdbs
        WHERE  con_id = TO_NUMBER(SYS_CONTEXT('USERENV', 'CON_ID'));

        SELECT MAX(capture_date)
        INTO   v_prev_time
        FROM   dummy_automation_io_event_history
        WHERE  inst_id      = v_inst
        AND    open_time    = v_open_time
        AND    capture_date > v_now - c_max_gap;

        INSERT INTO dummy_automation_io_event_history (
            capture_date, run_id, inst_id, open_time, event, wait_class,
            total_waits, time_waited_micro, delta_waits, delta_time_micro, avg_ms
        )
        SELECT v_now, p_run_id, v_inst, v_open_time, e.event, e.wait_class,
               e.total_waits_fg,
               e.time_waited_micro_fg,
               CASE WHEN e.total_waits_fg >= p.total_waits
                    THEN e.total_waits_fg - p.total_waits
               END,
               CASE WHEN e.total_waits_fg >= p.total_waits
                    THEN e.time_waited_micro_fg - p.time_waited_micro
               END,
               CASE WHEN e.total_waits_fg >  p.total_waits
                    THEN ROUND( (e.time_waited_micro_fg - p.time_waited_micro)
                              / (e.total_waits_fg - p.total_waits) / 1000, 3)
               END
        FROM   v$con_system_event e
        LEFT JOIN dummy_automation_io_event_history p
               ON  p.event        = e.event
               AND p.inst_id      = v_inst
               AND p.open_time    = v_open_time
               AND p.capture_date = v_prev_time
        WHERE  e.wait_class IN ('User I/O', 'System I/O', 'Commit');
        COMMIT;

        v_log_message := 'Checking I/O latency per event';
        FOR ev IN (
            WITH base AS (
                SELECT event,
                       MEDIAN(avg_ms) AS base_ms,
                       COUNT(*)       AS base_cnt
                FROM   dummy_automation_io_event_history
                WHERE  inst_id = v_inst
                AND    capture_date >= TRUNC(v_now) - v_baseline_days
                AND    capture_date <  TRUNC(v_now)
                AND    TO_CHAR(capture_date, 'HH24') = TO_CHAR(v_now, 'HH24')
                AND    delta_waits >= v_min_waits
                GROUP BY event
            )
            SELECT c.event,
                   c.delta_waits,
                   c.avg_ms,
                   b.base_ms,
                   NVL(b.base_cnt, 0) AS base_cnt
            FROM   dummy_automation_io_event_history c
            LEFT JOIN base b ON b.event = c.event
            WHERE  c.run_id = p_run_id
            AND    c.delta_waits >= v_min_waits
            ORDER BY c.delta_time_micro DESC
        ) LOOP
            v_is_anomaly  := 0;
            v_is_critical := 0;

            IF  (ev.event = 'db file sequential read' OR ev.event LIKE 'cell single block physical read%')
            AND ev.avg_ms > v_sblk_critical_ms
            THEN
                v_is_critical := 1;
            ELSIF ev.event = 'log file sync'
            AND   ev.avg_ms > v_logsync_critical_ms
            THEN
                v_is_critical := 1;
            ELSIF ev.base_cnt >= v_baseline_min_samples
            AND   ev.avg_ms   >= v_latency_min_ms
            AND   ev.avg_ms   >  ev.base_ms * v_latency_factor
            THEN
                v_is_anomaly := 1;
            END IF;

            IF v_is_anomaly = 1 OR v_is_critical = 1 THEN
                v_desc := ev.event || ': avg ' || fmt(ev.avg_ms) || ' ms over '
                       || ev.delta_waits || ' FG waits since ' || TO_CHAR(v_prev_time, 'HH24:MI')
                       || CASE WHEN ev.base_cnt > 0
                               THEN ' | baseline median ' || fmt(ev.base_ms) || ' ms ('
                                    || ev.base_cnt || ' runs at ' || TO_CHAR(v_now, 'HH24')
                                    || 'h, last ' || v_baseline_days || 'd)'
                          END;

                IF v_is_critical = 1 THEN
                    insert_critical(
                        p_capture_date        => v_now,
                        p_section_name        => 'IO CRITICAL',
                        p_critical_identifier => ev.event,
                        p_description         => 'Critical I/O latency - ' || v_desc,
                        p_number_of_critical  => ev.avg_ms,
                        p_run_id              => p_run_id
                    );
                ELSE
                    insert_anomalies(
                        p_capture_date        => v_now,
                        p_section_name        => 'IO ANOMALY',
                        p_anomaly_identifier  => ev.event,
                        p_description         => 'I/O latency x'
                                                 || fmt(ROUND(ev.avg_ms / NULLIF(ev.base_ms, 0), 1))
                                                 || ' vs baseline - ' || v_desc,
                        p_number_of_anomalies => ev.avg_ms,
                        p_run_id              => p_run_id
                    );
                END IF;
            END IF;
        END LOOP;

    EXCEPTION
        WHEN OTHERS THEN
            v_err_code := sqlcode;
            v_err_msg  := substr(sqlerrm, 1, 900);
            log_event(
                p_section_name => 'DETECT_IO_ANOMALIES',
                p_status       => 'FAILED',
                p_log_message  => v_log_message,
                p_error_code   => v_err_code,
                p_err_msg      => v_err_msg,
                p_run_id       => p_run_id
            );
    END detect_io_anomalies;
--#####################################################################################

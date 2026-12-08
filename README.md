--------------------------------------------------------------------------------
-- dbaas_coe_automation_pkg
-- version 1.6 08.12.2026 - detect_temp_anomalies
--------------------------------------------------------------------------------
-- detect_temp_anomalies - one row per run in DBAAS_COE_AUTOMATION_TEMP_HISTORY
--
--   Peak temp of the last hour = greater of:
--     - ASH 1-second peak: SUM(TEMP_SPACE_ALLOCATED) of active sessions per sample
--       (temp spills last minutes; an hourly snapshot alone would miss them)
--     - GV$TEMPSEG_USAGE now: covers idle sessions holding temp
--       (GTT ON COMMIT PRESERVE ROWS, temporary LOBs), which ASH does not sample
--   gv$ on purpose: the temp tablespace is shared by all RAC instances, so a
--   per-instance v$ view would see only one node's share of the peak.
--
--   CRITICAL  peak > TEMP_CRITICAL_THRESHOLD % of temp capacity (ORA-01652 risk)
--   ANOMALY   peak > TEMP_WARNING_THRESHOLD  % of temp capacity
--   ANOMALY   peak > TEMP_BASELINE_FACTOR x same-hour median peak, previous days
--
--   Capacity = all temp files of the PDB, autoextend limit included. If the PDB
--   has no local temp files (shared temp in CDB$ROOT), the capacity check is skipped.
--   ORA-01652 itself is already reported by detect_ora_messages (alert log).
--
--   Independent of existing automations: reads v$/gv$/dba_ views and its own table,
--   not DBAAS_COE_AUTOMATION_ASH_HISTORY. Shared: get_parameter, insert_anomalies,
--   insert_critical, log_event.
--------------------------------------------------------------------------------


--==============================================================================
-- 1. DDL
--==============================================================================
CREATE TABLE dbaas_coe_automation_temp_history (
    capture_date      DATE          NOT NULL,
    run_id            NUMBER        NOT NULL,
    temp_capacity_mb  NUMBER,          -- temp files, autoextend limit included
    temp_now_mb       NUMBER,          -- gv$tempseg_usage at capture (active + idle sessions)
    peak_temp_mb      NUMBER,          -- greater of ASH 1-second peak and temp_now_mb
    peak_time         DATE,            -- second of the ASH peak
    top_sql_id        VARCHAR2(13),    -- largest temp consumer at the peak
    top_sql_temp_mb   NUMBER
);
CREATE INDEX dbaas_coe_auto_temp_hist_i1 ON dbaas_coe_automation_temp_history (capture_date);

-- Definer-rights PL/SQL ignores roles: direct grants (as SYS, in the PDB), unless
-- the owner already has SELECT ANY DICTIONARY:
-- GRANT SELECT ON sys.gv_$active_session_history TO <pkg_owner>;
-- GRANT SELECT ON sys.gv_$tempseg_usage          TO <pkg_owner>;
-- GRANT SELECT ON sys.dba_temp_files             TO <pkg_owner>;


--==============================================================================
-- 2. Package spec - add
--==============================================================================
/*
    PROCEDURE detect_temp_anomalies ( p_run_id IN NUMBER );
*/


--==============================================================================
-- 3. GET_PARAMETER - add to the CASE in the NO_DATA_FOUND handler
--    (BASELINE_DAYS / BASELINE_MIN_SAMPLES already added in 1.5)
--==============================================================================
/*
                WHEN 'TEMP_WARNING_THRESHOLD'       THEN RETURN '75';   -- peak, % of temp capacity
                WHEN 'TEMP_CRITICAL_THRESHOLD'      THEN RETURN '90';   -- peak, % of temp capacity
                WHEN 'TEMP_BASELINE_FACTOR'         THEN RETURN '3';    -- peak vs same-hour baseline
                WHEN 'TEMP_MIN_MB'                  THEN RETURN '1024'; -- ignore baseline jumps below this peak
*/


--==============================================================================
-- 4. run_automation_check - add after the other new calls
--==============================================================================
/*
    detect_temp_anomalies(v_run_id);
*/


--==============================================================================
-- 5. run_maintenance_operations - add to the purge block
--==============================================================================
/*
    DELETE FROM dbaas_coe_automation_temp_history WHERE capture_date < sysdate - v_keep_days;
*/


--==============================================================================
-- 6. Package body - paste before END dbaas_coe_automation_pkg;
--==============================================================================
--#####################################################################################
    PROCEDURE detect_temp_anomalies (
        p_run_id IN NUMBER
    ) IS
        v_err_code              NUMBER;
        v_err_msg               VARCHAR2(900);
        v_log_message           VARCHAR2(900);

        -- Thresholds are read in the body, not here: an exception raised in the
        -- declaration section is not caught by this procedure's handler and
        -- aborts run_automation_check.
        v_temp_warning          NUMBER;
        v_temp_critical         NUMBER;
        v_temp_factor           NUMBER;
        v_temp_min_mb           NUMBER;
        v_baseline_days         NUMBER;
        v_baseline_min_samples  NUMBER;

        v_ash_peak_mb           NUMBER;
        v_base_samples          NUMBER;
        v_base_peak_mb          NUMBER;
        v_pct                   NUMBER;
        v_context               VARCHAR2(1000);
        r                       dbaas_coe_automation_temp_history%ROWTYPE;
    BEGIN
        v_log_message          := 'Reading temp anomaly parameters';
        v_temp_warning         := TO_NUMBER(get_parameter('TEMP_WARNING_THRESHOLD'));
        v_temp_critical        := TO_NUMBER(get_parameter('TEMP_CRITICAL_THRESHOLD'));
        v_temp_factor          := TO_NUMBER(get_parameter('TEMP_BASELINE_FACTOR'));
        v_temp_min_mb          := TO_NUMBER(get_parameter('TEMP_MIN_MB'));
        v_baseline_days        := TO_NUMBER(get_parameter('BASELINE_DAYS'));
        v_baseline_min_samples := TO_NUMBER(get_parameter('BASELINE_MIN_SAMPLES'));

        r.capture_date := SYSDATE;
        r.run_id       := p_run_id;

        ------------------------------------------------------------------------
        -- 1. Capacity: temp files of this PDB, autoextend limit included
        ------------------------------------------------------------------------
        v_log_message := 'Reading temp capacity from dba_temp_files';
        SELECT ROUND(SUM(CASE WHEN autoextensible = 'YES'
                              THEN GREATEST(maxbytes, bytes)
                              ELSE bytes
                         END) / 1048576)
        INTO   r.temp_capacity_mb
        FROM   dba_temp_files;

        ------------------------------------------------------------------------
        -- 2. Usage now: all sessions (active and idle), all instances
        ------------------------------------------------------------------------
        v_log_message := 'Reading current temp usage from gv$tempseg_usage';
        SELECT ROUND(NVL(SUM(u.blocks * t.block_size), 0) / 1048576)
        INTO   r.temp_now_mb
        FROM   gv$tempseg_usage u
        JOIN   dba_tablespaces  t ON t.tablespace_name = u.tablespace;

        ------------------------------------------------------------------------
        -- 3. Peak in the last hour: active sessions, 1-second ASH samples,
        --    summed across instances per second
        ------------------------------------------------------------------------
        v_log_message := 'Reading temp peak from gv$active_session_history';
        WITH per_sample AS (
            SELECT inst_id,
                   sample_id,
                   CAST(MAX(sample_time) AS DATE) AS sample_sec,
                   SUM(temp_space_allocated)      AS temp_bytes
            FROM   gv$active_session_history
            WHERE  sample_time >= CAST(r.capture_date - 1/24 AS TIMESTAMP)
            AND    temp_space_allocated > 0
            GROUP BY inst_id, sample_id
        ),
        per_second AS (
            SELECT sample_sec, SUM(temp_bytes) AS temp_bytes
            FROM   per_sample
            GROUP BY sample_sec
        )
        SELECT ROUND(MAX(temp_bytes) / 1048576),
               MAX(sample_sec) KEEP (DENSE_RANK LAST ORDER BY temp_bytes)
        INTO   v_ash_peak_mb, r.peak_time
        FROM   per_second;

        -- largest consumer at that second (PX slaves carry the QC's sql_id)
        IF r.peak_time IS NOT NULL THEN
            v_log_message := 'Reading top temp consumer at peak';
            SELECT sql_id, ROUND(SUM(temp_space_allocated) / 1048576)
            INTO   r.top_sql_id, r.top_sql_temp_mb
            FROM   gv$active_session_history
            WHERE  sample_time >= CAST(r.capture_date - 1/24 AS TIMESTAMP)
            AND    CAST(sample_time AS DATE) = r.peak_time
            AND    temp_space_allocated > 0
            GROUP BY sql_id
            ORDER BY 2 DESC
            FETCH FIRST 1 ROW ONLY;
        END IF;

        r.peak_temp_mb := GREATEST(NVL(v_ash_peak_mb, 0), r.temp_now_mb);

        ------------------------------------------------------------------------
        -- 4. Baseline: same hour of day, previous days. Median, so past
        --    incidents do not inflate the reference.
        ------------------------------------------------------------------------
        v_log_message := 'Reading temp baseline';
        SELECT COUNT(*), ROUND(MEDIAN(peak_temp_mb))
        INTO   v_base_samples, v_base_peak_mb
        FROM   dbaas_coe_automation_temp_history
        WHERE  capture_date >= TRUNC(SYSDATE) - v_baseline_days
        AND    capture_date <  TRUNC(SYSDATE)
        AND    TO_CHAR(capture_date, 'HH24') = TO_CHAR(SYSDATE, 'HH24');

        v_log_message := 'Saving temp history';
        INSERT INTO dbaas_coe_automation_temp_history VALUES r;
        COMMIT;

        v_context := ' | peak ' || r.peak_temp_mb || ' MB'
                  || CASE WHEN r.peak_time IS NOT NULL
                          THEN ' at ' || TO_CHAR(r.peak_time, 'HH24:MI:SS')
                     END
                  || ', now ' || r.temp_now_mb || ' MB'
                  || ', capacity ' || NVL(TO_CHAR(r.temp_capacity_mb), '-') || ' MB'
                  || CASE WHEN r.top_sql_id IS NOT NULL
                          THEN ', top sql_id ' || r.top_sql_id || ' (' || r.top_sql_temp_mb || ' MB)'
                     END;

        ------------------------------------------------------------------------
        -- 5. Peak vs capacity
        ------------------------------------------------------------------------
        v_log_message := 'Checking temp vs capacity';
        IF r.temp_capacity_mb > 0 THEN
            v_pct := ROUND(r.peak_temp_mb * 100 / r.temp_capacity_mb);
            IF v_pct > v_temp_critical THEN
                insert_critical(
                    p_capture_date        => r.capture_date,
                    p_section_name        => 'TEMP CRITICAL',
                    p_critical_identifier => 'Temp usage',
                    p_description         => 'Temp peak at ' || v_pct
                                             || '% of capacity - ORA-01652 risk' || v_context,
                    p_number_of_critical  => v_pct,
                    p_run_id              => p_run_id
                );
            ELSIF v_pct > v_temp_warning THEN
                insert_anomalies(
                    p_capture_date        => r.capture_date,
                    p_section_name        => 'TEMP ANOMALY',
                    p_anomaly_identifier  => 'Temp usage',
                    p_description         => 'Temp peak at ' || v_pct || '% of capacity' || v_context,
                    p_number_of_anomalies => v_pct,
                    p_run_id              => p_run_id
                );
            END IF;
        END IF;

        ------------------------------------------------------------------------
        -- 6. Peak vs same-hour baseline
        ------------------------------------------------------------------------
        v_log_message := 'Checking temp vs baseline';
        IF  v_base_samples >= v_baseline_min_samples
        AND r.peak_temp_mb >= v_temp_min_mb
        AND r.peak_temp_mb >  NVL(v_base_peak_mb, 0) * v_temp_factor
        THEN
            insert_anomalies(
                p_capture_date        => r.capture_date,
                p_section_name        => 'TEMP ANOMALY',
                p_anomaly_identifier  => 'Temp vs baseline',
                p_description         => 'Temp peak ' || r.peak_temp_mb || ' MB vs baseline '
                                         || NVL(TO_CHAR(v_base_peak_mb), '-') || ' MB'
                                         || ' (median of ' || v_base_samples || ' runs at '
                                         || TO_CHAR(r.capture_date, 'HH24') || 'h, last '
                                         || v_baseline_days || 'd)'
                                         || v_context,
                p_number_of_anomalies => r.peak_temp_mb,
                p_run_id              => p_run_id
            );
        END IF;

    EXCEPTION
        WHEN OTHERS THEN
            v_err_code := sqlcode;
            v_err_msg  := substr(sqlerrm, 1, 900);
            log_event(
                p_section_name => 'DETECT_TEMP_ANOMALIES',
                p_status       => 'FAILED',
                p_log_message  => v_log_message,
                p_error_code   => v_err_code,
                p_err_msg      => v_err_msg,
                p_run_id       => p_run_id
            );
    END detect_temp_anomalies;
--#####################################################################################

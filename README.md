--------------------------------------------------------------------------------
-- dbaas_coe_automation_pkg
-- version 1.3 07.12.2026 - detect_session_anomalies, detect_io_anomalies
--------------------------------------------------------------------------------
-- detect_session_anomalies  (ASH, last 60 complete minutes, foreground only)
--   CRITICAL  worst-minute AAS        > AAS_CRITICAL_THRESHOLD % of CPU_COUNT
--   ANOMALY   p95 per-minute AAS      > AAS_WARNING_THRESHOLD  % of CPU_COUNT
--   ANOMALY   avg AAS                 > AAS_BASELINE_FACTOR x median of same hour, previous days
--   CRITICAL / ANOMALY  user sessions > SESSIONS_CRITICAL/WARNING_THRESHOLD % of SESSIONS
--   Description carries: CPU share, blocked share, top wait class/event/sql_id/module/blocker
--
-- detect_io_anomalies
--   A. Throughput  (V$RSRCPDBMETRIC_HISTORY, 60 x 1 min, this PDB)
--      CRITICAL  max AVG_IO_THROTTLE     > IO_THROTTLE_CRITICAL_MS (PDB MAX_IOPS/MAX_MBPS throttling)
--      ANOMALY   p95 IOPS or p95 MB/s    > IO_THROUGHPUT_FACTOR x median of same hour, previous days
--   B. Latency     (V$CON_SYSTEM_EVENT, FG counters, delta vs previous run = exact averages)
--      CRITICAL  single-block read avg   > IO_SINGLE_BLOCK_CRITICAL_MS
--      CRITICAL  log file sync avg       > IO_LOG_SYNC_CRITICAL_MS
--      ANOMALY   event avg               > IO_LATENCY_FACTOR x median of same hour, previous days
--      For flagged I/O events the existing detect_event_sql_id_anomalies is called.
--
-- Warm-up: baseline checks need BASELINE_MIN_SAMPLES days of history (same hour).
--          Latency checks need one previous snapshot (second run onwards).
--------------------------------------------------------------------------------
-- Contents
--   1. DDL (history tables, grants)
--   2. Package spec: declarations
--   3. GET_PARAMETER: defaults
--   4. run_automation_check: calls
--   5. run_maintenance_operations: purge
--   6. detect_session_anomalies
--   7. detect_io_anomalies
--------------------------------------------------------------------------------


--==============================================================================
-- 1. DDL
--==============================================================================

-- One row per run: active-session profile of the last 60 complete minutes
CREATE TABLE dbaas_coe_automation_session_history (
    capture_date        DATE          NOT NULL,
    run_id              NUMBER        NOT NULL,
    inst_id             NUMBER        NOT NULL,
    window_start        DATE,
    window_end          DATE,
    num_cpus            NUMBER,          -- CPU_COUNT of the PDB
    avg_aas             NUMBER,          -- average active sessions over the window
    p95_aas             NUMBER,          -- p95 of per-minute AAS (idle minutes count as 0)
    max_aas             NUMBER,          -- worst minute AAS
    max_aas_time        DATE,            -- start of the worst minute
    peak_active         NUMBER,          -- max active sessions in a single ASH sample
    cpu_pct             NUMBER,          -- % of ASH samples ON CPU
    blocked_pct         NUMBER,          -- % of ASH samples with a valid blocker
    top_wait_class      VARCHAR2(64),
    top_event           VARCHAR2(64),
    top_sql_id          VARCHAR2(13),
    top_module          VARCHAR2(64),
    top_blocker         VARCHAR2(64),    -- inst:sid,serial#
    user_sessions       NUMBER,          -- USER sessions in v$session at capture
    sessions_limit      NUMBER,          -- SESSIONS parameter (PDB value)
    baseline_aas        NUMBER,          -- median avg_aas, same hour, previous days
    baseline_samples    NUMBER
);
CREATE INDEX dbaas_coe_auto_sess_hist_i1 ON dbaas_coe_automation_session_history (capture_date);

-- One row per run: PDB I/O throughput of the last 60 minutes
CREATE TABLE dbaas_coe_automation_io_history (
    capture_date        DATE          NOT NULL,
    run_id              NUMBER        NOT NULL,
    inst_id             NUMBER        NOT NULL,
    avg_iops            NUMBER,
    p95_iops            NUMBER,
    max_iops            NUMBER,
    avg_mbps            NUMBER,
    p95_mbps            NUMBER,
    max_mbps            NUMBER,
    max_io_throttle_ms  NUMBER,          -- max AVG_IO_THROTTLE (ms added per I/O)
    baseline_p95_iops   NUMBER,
    baseline_p95_mbps   NUMBER,
    baseline_samples    NUMBER
);
CREATE INDEX dbaas_coe_auto_io_hist_i1 ON dbaas_coe_automation_io_history (capture_date);

-- One row per I/O-related event per run: cumulative FG counters + delta vs previous run
CREATE TABLE dbaas_coe_automation_io_event_history (
    capture_date        DATE          NOT NULL,
    run_id              NUMBER        NOT NULL,
    inst_id             NUMBER        NOT NULL,
    open_time           DATE,            -- PDB open time on this instance = counter-reset marker
    event               VARCHAR2(64)  NOT NULL,
    wait_class          VARCHAR2(64),
    total_waits         NUMBER,          -- cumulative, foreground
    time_waited_micro   NUMBER,          -- cumulative, foreground
    delta_waits         NUMBER,          -- since previous snapshot; NULL on first run / after reset
    delta_time_micro    NUMBER,
    avg_ms              NUMBER           -- exact average wait over the delta
);
CREATE INDEX dbaas_coe_auto_ioev_hist_i1 ON dbaas_coe_automation_io_event_history (inst_id, open_time, capture_date);
CREATE INDEX dbaas_coe_auto_ioev_hist_i2 ON dbaas_coe_automation_io_event_history (run_id);

-- Definer-rights PL/SQL ignores roles: direct grants (as SYS, in the PDB) for views
-- not used by the package so far:
-- GRANT SELECT ON sys.v_$con_system_event TO <pkg_owner>;
-- GRANT SELECT ON sys.v_$session          TO <pkg_owner>;


--==============================================================================
-- 2. Package spec - add
--==============================================================================
/*
    PROCEDURE detect_session_anomalies ( p_run_id IN NUMBER );
    PROCEDURE detect_io_anomalies      ( p_run_id IN NUMBER );
*/


--==============================================================================
-- 3. GET_PARAMETER - add to the CASE in the NO_DATA_FOUND handler
--    (integer defaults only: TO_NUMBER('0.5') fails under Polish NLS)
--==============================================================================
/*
                WHEN 'AAS_WARNING_THRESHOLD'        THEN RETURN '100';  -- p95 minute AAS, % of CPU_COUNT
                WHEN 'AAS_CRITICAL_THRESHOLD'       THEN RETURN '300';  -- worst minute AAS, % of CPU_COUNT
                WHEN 'AAS_BASELINE_FACTOR'          THEN RETURN '3';    -- avg AAS vs same-hour baseline
                WHEN 'AAS_MIN_SESSIONS'             THEN RETURN '1';    -- ignore baseline jumps below this AAS
                WHEN 'SESSIONS_WARNING_THRESHOLD'   THEN RETURN '80';   -- % of SESSIONS
                WHEN 'SESSIONS_CRITICAL_THRESHOLD'  THEN RETURN '90';   -- % of SESSIONS
                WHEN 'BASELINE_DAYS'                THEN RETURN '14';
                WHEN 'BASELINE_MIN_SAMPLES'         THEN RETURN '3';
                WHEN 'IO_LATENCY_FACTOR'            THEN RETURN '3';    -- event avg vs same-hour baseline
                WHEN 'IO_LATENCY_MIN_MS'            THEN RETURN '1';    -- ignore relative jumps below this
                WHEN 'IO_MIN_WAITS'                 THEN RETURN '1000'; -- min FG waits per interval to judge an event
                WHEN 'IO_SINGLE_BLOCK_CRITICAL_MS'  THEN RETURN '10';
                WHEN 'IO_LOG_SYNC_CRITICAL_MS'      THEN RETURN '10';
                WHEN 'IO_THROUGHPUT_FACTOR'         THEN RETURN '3';
                WHEN 'IO_MIN_IOPS'                  THEN RETURN '500';
                WHEN 'IO_MIN_MBPS'                  THEN RETURN '50';
                WHEN 'IO_THROTTLE_CRITICAL_MS'      THEN RETURN '1';
*/


--==============================================================================
-- 4. run_automation_check - add after detect_resource_anomalies
--==============================================================================
/*
    detect_event_anomalies(v_run_id);
    detect_resource_anomalies(v_run_id);
    detect_session_anomalies(v_run_id);
    detect_io_anomalies(v_run_id);
*/


--==============================================================================
-- 5. run_maintenance_operations - add to the purge block
--    (tables match 'DBAAS_COE_AUTOMATION%', so shrink + stats loop already covers them)
--==============================================================================
/*
    DELETE FROM dbaas_coe_automation_session_history  WHERE capture_date < sysdate - v_keep_days;
    DELETE FROM dbaas_coe_automation_io_history       WHERE capture_date < sysdate - v_keep_days;
    DELETE FROM dbaas_coe_automation_io_event_history WHERE capture_date < sysdate - v_keep_days;
*/


--==============================================================================
-- 6. Package body
--==============================================================================
--#####################################################################################
    PROCEDURE detect_session_anomalies (
        p_run_id IN NUMBER
    ) IS
        c_window_min            CONSTANT PLS_INTEGER := 60;

        v_err_code              NUMBER;
        v_err_msg               VARCHAR2(900);
        v_log_message           VARCHAR2(900);

        -- Thresholds are read in the body, not here: an exception raised in the
        -- declaration section bypasses this procedure's handler and aborts
        -- run_automation_check.
        v_aas_warning           NUMBER;
        v_aas_critical          NUMBER;
        v_aas_baseline_factor   NUMBER;
        v_aas_min               NUMBER;
        v_sess_warning          NUMBER;
        v_sess_critical         NUMBER;
        v_baseline_days         NUMBER;
        v_baseline_min_samples  NUMBER;

        v_from                  DATE;
        v_to                    DATE;
        v_pct                   NUMBER;
        v_context               VARCHAR2(2000);
        r                       dbaas_coe_automation_session_history%ROWTYPE;

        FUNCTION fmt ( p_value IN NUMBER ) RETURN VARCHAR2 IS
        BEGIN
            RETURN NVL(RTRIM(TO_CHAR(p_value, 'FM999999999990.999'), '.'), '-');
        END fmt;
    BEGIN
        v_log_message          := 'Reading session anomaly parameters';
        v_aas_warning          := TO_NUMBER(get_parameter('AAS_WARNING_THRESHOLD'));
        v_aas_critical         := TO_NUMBER(get_parameter('AAS_CRITICAL_THRESHOLD'));
        v_aas_baseline_factor  := TO_NUMBER(get_parameter('AAS_BASELINE_FACTOR'));
        v_aas_min              := TO_NUMBER(get_parameter('AAS_MIN_SESSIONS'));
        v_sess_warning         := TO_NUMBER(get_parameter('SESSIONS_WARNING_THRESHOLD'));
        v_sess_critical        := TO_NUMBER(get_parameter('SESSIONS_CRITICAL_THRESHOLD'));
        v_baseline_days        := TO_NUMBER(get_parameter('BASELINE_DAYS'));
        v_baseline_min_samples := TO_NUMBER(get_parameter('BASELINE_MIN_SAMPLES'));

        v_to   := TRUNC(SYSDATE, 'MI');                              -- complete minutes only
        v_from := v_to - NUMTODSINTERVAL(c_window_min, 'MINUTE');

        r.capture_date := SYSDATE;
        r.run_id       := p_run_id;
        r.inst_id      := TO_NUMBER(SYS_CONTEXT('USERENV', 'INSTANCE'));
        r.window_start := v_from;
        r.window_end   := v_to;

        ------------------------------------------------------------------------
        -- 1. ASH profile: per-minute AAS (zero-filled) + composition
        --    AAS counts CPU + waits, PX slaves included.
        ------------------------------------------------------------------------
        v_log_message := 'Collecting active session profile from ASH';
        WITH ash AS (
            SELECT sample_id,
                   TRUNC(sample_time, 'MI')     AS minute_start,
                   session_state,
                   wait_class,
                   event,
                   sql_id,
                   module,
                   blocking_session_status,
                   blocking_inst_id,
                   blocking_session,
                   blocking_session_serial#
            FROM   v$active_session_history
            WHERE  sample_time >= CAST(v_from AS TIMESTAMP)
            AND    sample_time <  CAST(v_to   AS TIMESTAMP)
            AND    session_type <> 'BACKGROUND'
        ),
        mins AS (           -- one row per minute: idle minutes enter the percentiles as 0
            SELECT v_from + NUMTODSINTERVAL(LEVEL - 1, 'MINUTE') AS minute_start
            FROM   dual
            CONNECT BY LEVEL <= c_window_min
        ),
        per_sample AS (
            SELECT minute_start, sample_id, COUNT(*) AS active_cnt
            FROM   ash
            GROUP BY minute_start, sample_id
        ),
        per_minute AS (     -- ASH samples once per second: AAS(minute) = rows / 60
            SELECT m.minute_start,
                   NVL(SUM(s.active_cnt), 0) / 60 AS aas,
                   NVL(MAX(s.active_cnt), 0)      AS peak_active
            FROM   mins m
            LEFT JOIN per_sample s ON s.minute_start = m.minute_start
            GROUP BY m.minute_start
        ),
        load_stats AS (
            SELECT ROUND(AVG(aas), 2)                                          AS avg_aas,
                   ROUND(PERCENTILE_CONT(0.95) WITHIN GROUP (ORDER BY aas), 2) AS p95_aas,
                   ROUND(MAX(aas), 2)                                          AS max_aas,
                   MAX(minute_start) KEEP (DENSE_RANK LAST ORDER BY aas)       AS max_aas_time,
                   MAX(peak_active)                                            AS peak_active
            FROM   per_minute
        ),
        mix_stats AS (
            SELECT ROUND(100 * SUM(CASE WHEN session_state = 'ON CPU' THEN 1 ELSE 0 END)
                             / NULLIF(COUNT(*), 0), 1)                         AS cpu_pct,
                   ROUND(100 * SUM(CASE WHEN blocking_session_status = 'VALID' THEN 1 ELSE 0 END)
                             / NULLIF(COUNT(*), 0), 1)                         AS blocked_pct,
                   STATS_MODE(NVL(wait_class, 'CPU'))                          AS top_wait_class,
                   STATS_MODE(NVL(event, 'ON CPU'))                            AS top_event,
                   STATS_MODE(sql_id)                                          AS top_sql_id,
                   STATS_MODE(module)                                          AS top_module,
                   STATS_MODE(CASE WHEN blocking_session_status = 'VALID'
                                   THEN blocking_inst_id || ':' || blocking_session
                                        || ',' || blocking_session_serial#
                              END)                                             AS top_blocker
            FROM   ash
        )
        SELECT l.avg_aas, l.p95_aas, l.max_aas, l.max_aas_time, l.peak_active,
               x.cpu_pct, x.blocked_pct, x.top_wait_class, x.top_event,
               x.top_sql_id, x.top_module, x.top_blocker
        INTO   r.avg_aas, r.p95_aas, r.max_aas, r.max_aas_time, r.peak_active,
               r.cpu_pct, r.blocked_pct, r.top_wait_class, r.top_event,
               r.top_sql_id, r.top_module, r.top_blocker
        FROM   load_stats l
        CROSS JOIN mix_stats x;

        ------------------------------------------------------------------------
        -- 2. Capacity references (PDB values)
        ------------------------------------------------------------------------
        v_log_message := 'Reading CPU_COUNT / SESSIONS / current sessions';
        SELECT TO_NUMBER(value)
        INTO   r.num_cpus
        FROM   v$parameter
        WHERE  name = 'cpu_count'
        ORDER BY con_id DESC
        FETCH FIRST 1 ROW ONLY;

        SELECT TO_NUMBER(value)
        INTO   r.sessions_limit
        FROM   v$parameter
        WHERE  name = 'sessions'
        ORDER BY con_id DESC
        FETCH FIRST 1 ROW ONLY;

        SELECT COUNT(*)
        INTO   r.user_sessions
        FROM   v$session
        WHERE  type = 'USER';

        ------------------------------------------------------------------------
        -- 3. Baseline: same hour of day, previous days, same instance.
        --    Median, so past incidents do not inflate the reference.
        ------------------------------------------------------------------------
        v_log_message := 'Reading active session baseline';
        SELECT COUNT(*), MEDIAN(avg_aas)
        INTO   r.baseline_samples, r.baseline_aas
        FROM   dbaas_coe_automation_session_history
        WHERE  inst_id = r.inst_id
        AND    capture_date >= TRUNC(SYSDATE) - v_baseline_days
        AND    capture_date <  TRUNC(SYSDATE)
        AND    TO_CHAR(capture_date, 'HH24') = TO_CHAR(SYSDATE, 'HH24');

        v_log_message := 'Saving session history';
        INSERT INTO dbaas_coe_automation_session_history VALUES r;
        COMMIT;

        v_context := ' | AAS avg/p95/max ' || fmt(r.avg_aas) || '/' || fmt(r.p95_aas) || '/' || fmt(r.max_aas)
                  || ' (worst minute ' || TO_CHAR(r.max_aas_time, 'HH24:MI')
                  || ', peak ' || r.peak_active || ' sessions in one sample)'
                  || ', CPU_COUNT ' || r.num_cpus
                  || ', on CPU ' || fmt(r.cpu_pct) || '%'
                  || ', blocked ' || fmt(r.blocked_pct) || '%'
                  || ', top wait class ' || NVL(r.top_wait_class, '-')
                  || ', top event ' || NVL(r.top_event, '-')
                  || ', top sql_id ' || NVL(r.top_sql_id, '-')
                  || ', top module ' || NVL(r.top_module, '-')
                  || CASE WHEN r.top_blocker IS NOT NULL
                          THEN ', top blocker inst:sid,serial# ' || r.top_blocker
                     END;

        ------------------------------------------------------------------------
        -- 4a. Load vs CPU capacity: AAS above CPU_COUNT = work is queueing
        --     (CPU runqueue or waits - cpu_pct in the description tells which)
        ------------------------------------------------------------------------
        v_log_message := 'Checking active sessions vs CPU_COUNT';
        IF r.num_cpus > 0 THEN
            IF r.max_aas * 100 / r.num_cpus > v_aas_critical THEN
                insert_critical(
                    p_capture_date        => r.capture_date,
                    p_section_name        => 'SESSION CRITICAL',
                    p_critical_identifier => 'Active sessions',
                    p_description         => 'Active session pile-up: worst minute AAS at '
                                             || ROUND(r.max_aas * 100 / r.num_cpus) || '% of CPU_COUNT'
                                             || v_context,
                    p_number_of_critical  => ROUND(r.max_aas * 100 / r.num_cpus),
                    p_run_id              => p_run_id
                );
            ELSIF r.p95_aas * 100 / r.num_cpus > v_aas_warning THEN
                insert_anomalies(
                    p_capture_date        => r.capture_date,
                    p_section_name        => 'SESSION ANOMALY',
                    p_anomaly_identifier  => 'Active sessions',
                    p_description         => 'Sustained active session load: p95 AAS at '
                                             || ROUND(r.p95_aas * 100 / r.num_cpus) || '% of CPU_COUNT'
                                             || v_context,
                    p_number_of_anomalies => ROUND(r.p95_aas * 100 / r.num_cpus),
                    p_run_id              => p_run_id
                );
            END IF;
        END IF;

        ------------------------------------------------------------------------
        -- 4b. Deviation from same-hour baseline
        ------------------------------------------------------------------------
        v_log_message := 'Checking active sessions vs baseline';
        IF  r.baseline_samples >= v_baseline_min_samples
        AND r.avg_aas >= v_aas_min
        AND r.avg_aas >  NVL(r.baseline_aas, 0) * v_aas_baseline_factor
        THEN
            insert_anomalies(
                p_capture_date        => r.capture_date,
                p_section_name        => 'SESSION ANOMALY',
                p_anomaly_identifier  => 'Active sessions vs baseline',
                p_description         => 'Average active sessions ' || fmt(r.avg_aas)
                                         || ' vs baseline ' || fmt(r.baseline_aas)
                                         || ' (x' || fmt(ROUND(r.avg_aas / NULLIF(r.baseline_aas, 0), 1))
                                         || ', median of ' || r.baseline_samples || ' runs at '
                                         || TO_CHAR(r.capture_date, 'HH24') || 'h, last '
                                         || v_baseline_days || 'd)'
                                         || v_context,
                p_number_of_anomalies => r.avg_aas,
                p_run_id              => p_run_id
            );
        END IF;

        ------------------------------------------------------------------------
        -- 4c. Connection ceiling (point-in-time at capture)
        ------------------------------------------------------------------------
        v_log_message := 'Checking sessions vs SESSIONS';
        IF r.sessions_limit > 0 THEN
            v_pct := ROUND(r.user_sessions * 100 / r.sessions_limit);
            IF v_pct > v_sess_critical THEN
                insert_critical(
                    p_capture_date        => r.capture_date,
                    p_section_name        => 'SESSION CRITICAL',
                    p_critical_identifier => 'Sessions limit',
                    p_description         => 'User sessions ' || r.user_sessions
                                             || ' of SESSIONS ' || r.sessions_limit
                                             || ' (' || v_pct || '%) - new connections close to being refused'
                                             || ', top module ' || NVL(r.top_module, '-'),
                    p_number_of_critical  => v_pct,
                    p_run_id              => p_run_id
                );
            ELSIF v_pct > v_sess_warning THEN
                insert_anomalies(
                    p_capture_date        => r.capture_date,
                    p_section_name        => 'SESSION ANOMALY',
                    p_anomaly_identifier  => 'Sessions limit',
                    p_description         => 'User sessions ' || r.user_sessions
                                             || ' of SESSIONS ' || r.sessions_limit
                                             || ' (' || v_pct || '%)',
                    p_number_of_anomalies => v_pct,
                    p_run_id              => p_run_id
                );
            END IF;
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
--#####################################################################################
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
        r                       dbaas_coe_automation_io_history%ROWTYPE;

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
        FROM   dbaas_coe_automation_io_history
        WHERE  inst_id = v_inst
        AND    capture_date >= TRUNC(v_now) - v_baseline_days
        AND    capture_date <  TRUNC(v_now)
        AND    TO_CHAR(capture_date, 'HH24') = TO_CHAR(v_now, 'HH24');

        v_log_message := 'Saving I/O throughput history';
        INSERT INTO dbaas_coe_automation_io_history VALUES r;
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
        FROM   dbaas_coe_automation_io_event_history
        WHERE  inst_id      = v_inst
        AND    open_time    = v_open_time
        AND    capture_date > v_now - c_max_gap;

        INSERT INTO dbaas_coe_automation_io_event_history (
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
        LEFT JOIN dbaas_coe_automation_io_event_history p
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
                FROM   dbaas_coe_automation_io_event_history
                WHERE  inst_id = v_inst
                AND    capture_date >= TRUNC(v_now) - v_baseline_days
                AND    capture_date <  TRUNC(v_now)
                AND    TO_CHAR(capture_date, 'HH24') = TO_CHAR(v_now, 'HH24')
                AND    delta_waits >= v_min_waits
                GROUP BY event
            )
            SELECT c.event,
                   c.wait_class,
                   c.delta_waits,
                   c.avg_ms,
                   b.base_ms,
                   NVL(b.base_cnt, 0) AS base_cnt
            FROM   dbaas_coe_automation_io_event_history c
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

                -- Top SQL behind the event via the existing ASH drill-down.
                -- capture_date = interval start, as detect_event_anomalies does with time slots.
                -- Skipped for Commit: log file sync has no meaningful sql_id.
                IF ev.wait_class <> 'Commit' THEN
                    detect_event_sql_id_anomalies(
                        p_capture_date => v_prev_time,
                        p_event        => ev.event,
                        p_run_id       => p_run_id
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

/*
                -- sessions
                WHEN 'AAS_WARNING_THRESHOLD'        THEN RETURN '100';  -- p95 AAS, % of CPU_COUNT
                WHEN 'AAS_CRITICAL_THRESHOLD'       THEN RETURN '300';  -- max AAS, % of CPU_COUNT
                WHEN 'AAS_BASELINE_FACTOR'          THEN RETURN '3';    -- avg AAS vs same-hour baseline
                WHEN 'AAS_MIN_SESSIONS'             THEN RETURN '1';    -- ignore baseline jumps below this AAS
                WHEN 'SESSIONS_WARNING_THRESHOLD'   THEN RETURN '80';   -- max sessions, % of SESSIONS
                WHEN 'SESSIONS_CRITICAL_THRESHOLD'  THEN RETURN '90';   -- max sessions, % of SESSIONS
                WHEN 'SESSIONS_BASELINE_FACTOR'     THEN RETURN '2';    -- avg sessions vs same-hour baseline
                WHEN 'SESSIONS_MIN'                 THEN RETURN '20';   -- ignore baseline jumps below this count
                -- shared
                WHEN 'BASELINE_DAYS'                THEN RETURN '14';
                WHEN 'BASELINE_MIN_SAMPLES'         THEN RETURN '3';
                -- I/O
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

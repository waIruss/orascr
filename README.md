-- shared baseline
INSERT INTO dummy_parameters VALUES ( 'BASELINE_DAYS','14','Days of history used for the same-hour baseline (median)',1 );
INSERT INTO dummy_parameters VALUES ( 'BASELINE_MIN_SAMPLES','3','Minimum same-hour samples before baseline checks run',1 );

-- active sessions
INSERT INTO dummy_parameters VALUES ( 'AAS_WARNING_THRESHOLD','100','p95 active sessions as % of CPU_COUNT considered warning',1 );
INSERT INTO dummy_parameters VALUES ( 'AAS_CRITICAL_THRESHOLD','300','Max active sessions as % of CPU_COUNT considered critical',1 );
INSERT INTO dummy_parameters VALUES ( 'AAS_BASELINE_FACTOR','3','Avg active sessions above baseline x factor considered anomaly',1 );
INSERT INTO dummy_parameters VALUES ( 'AAS_MIN_SESSIONS','1','Ignore active session baseline anomalies below this average',1 );

-- total sessions
INSERT INTO dummy_parameters VALUES ( 'SESSIONS_WARNING_THRESHOLD','80','Peak sessions as % of SESSIONS considered warning',1 );
INSERT INTO dummy_parameters VALUES ( 'SESSIONS_CRITICAL_THRESHOLD','90','Peak sessions as % of SESSIONS considered critical',1 );
INSERT INTO dummy_parameters VALUES ( 'SESSIONS_BASELINE_FACTOR','2','Avg sessions above baseline x factor considered anomaly',1 );
INSERT INTO dummy_parameters VALUES ( 'SESSIONS_MIN','20','Ignore session count baseline anomalies below this average',1 );

-- I/O
INSERT INTO dummy_parameters VALUES ( 'IO_THROTTLE_CRITICAL_MS','1','PDB I/O throttling (ms added per I/O) considered critical',1 );
INSERT INTO dummy_parameters VALUES ( 'IO_THROUGHPUT_FACTOR','3','p95 IOPS or MB/s above baseline x factor considered anomaly',1 );
INSERT INTO dummy_parameters VALUES ( 'IO_MIN_IOPS','500','Ignore IOPS baseline anomalies below this p95 IOPS',1 );
INSERT INTO dummy_parameters VALUES ( 'IO_MIN_MBPS','50','Ignore MB/s baseline anomalies below this p95 MB/s',1 );
INSERT INTO dummy_parameters VALUES ( 'IO_SINGLE_BLOCK_CRITICAL_MS','10','Avg single-block read latency (ms) considered critical',1 );
INSERT INTO dummy_parameters VALUES ( 'IO_LOG_SYNC_CRITICAL_MS','10','Avg log file sync latency (ms) considered critical',1 );
INSERT INTO dummy_parameters VALUES ( 'IO_LATENCY_FACTOR','3','I/O event avg latency above baseline x factor considered anomaly',1 );
INSERT INTO dummy_parameters VALUES ( 'IO_LATENCY_MIN_MS','1','Ignore latency baseline anomalies below this avg (ms)',1 );
INSERT INTO dummy_parameters VALUES ( 'IO_MIN_WAITS','1000','Minimum waits per interval before an I/O event is judged',1 );

-- temp
INSERT INTO dummy_parameters VALUES ( 'TEMP_WARNING_THRESHOLD','75','Peak temp usage as % of temp capacity considered warning',1 );
INSERT INTO dummy_parameters VALUES ( 'TEMP_CRITICAL_THRESHOLD','90','Peak temp usage as % of temp capacity considered critical',1 );
INSERT INTO dummy_parameters VALUES ( 'TEMP_BASELINE_FACTOR','3','Peak temp above baseline x factor considered anomaly',1 );
INSERT INTO dummy_parameters VALUES ( 'TEMP_MIN_MB','1024','Ignore temp baseline anomalies below this peak (MB)',1 );

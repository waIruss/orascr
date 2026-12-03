TECHNICAL REVIEW REFERENCE - knowledge file for HC Report Reviewer
Scope: Oracle Database 19c and later; single instance, RAC, CDB/PDB, Data Guard, ASM, Exadata.

HOW TO USE THIS FILE
Use it only to judge a finding that the report itself makes. It is NOT a checklist of things the report
should contain. Never raise a topic, metric or check from this file unless the report has a finding on it.
For a finding on topic X: read "Correct interpretation" to judge the author's reasoning and
"Reasoning errors" to spot conclusions that don't follow from the data shown.

======================================================================
0. JUDGING ANY FINDING AGAINST ITS OWN DATA
======================================================================
Does the conclusion follow from the data presented?
  - A trend needs several data points over time; one value or two snapshots don't make a trend.
  - "Exceeds threshold" needs the threshold stated and the value on the right side of it.
  - A cause claimed ("X is caused by Y") needs data showing Y, not only X.
  - A percentage needs its base to be clear (% of allocated vs % of maximum, % of DB time vs % of wall clock).
  - An average can't support a claim about peaks, and a peak can't support a claim about typical load.
  - A comparison ("increased", "worse than last month") needs both values shown or referenced.
Is the severity justified by what the document describes?
  Critical: the document shows a current risk of data loss or outage.
  High: the document shows a likely outage or SLA breach soon without action.
  Medium: degraded resilience or performance, or a deviation with a plausible impact the document explains.
  Low / Info: hygiene or alignment without a described impact.
  Flag severity that the document's own data contradicts (High for a cosmetic deviation; Low for a described backup gap).
Does the recommendation follow?
  - It addresses the cause the finding identifies, not a symptom.
  - It is concrete enough to act on (what, where, which value), or says why it can't be yet.
  - Parameter names, values and commands exist in the stated version.
  - Hidden "_" parameters only with a stated Oracle Support reference.
  - Options needing a separate license are flagged as such (section 16).

Reasoning errors common to all topics:
  - Hit ratios (buffer cache, library cache) used as proof of a problem or of health.
  - Point-in-time value presented as a trend.
  - Daily average used to dismiss or prove a peak-hour problem.
  - Correlation presented as causation (two graphs rising together).
  - Recommendation that treats the symptom ("add CPU" when the finding shows one SQL consuming it).
  - Generic recommendation ("monitor the situation") for a finding marked High or Critical.
  - Unit or base mismatch between the value in the text and in the table/graph.

======================================================================
1. BACKUP AND RECOVERY (RMAN)
======================================================================
Correct interpretation:
  - A completed backup job proves only that the job ran; recoverability needs the archivelog chain to be complete since the base backup.
  - REDUNDANCY n keeps n copies; RECOVERY WINDOW n DAYS keeps what's needed to restore to any point in n days. They are not interchangeable.
  - "Backups validated" means RESTORE VALIDATE / BACKUP VALIDATE or a real restore test, not job status.
Reasoning errors:
  - "Recovery window met" concluded from the existence of last night's backup alone.
  - Failed job treated as "no backup" when the document shows a later successful run covering the same period (or the reverse).

======================================================================
2. FAST RECOVERY AREA AND ARCHIVELOGS
======================================================================
Correct interpretation:
  - FRA pressure = used minus reclaimable space relative to DB_RECOVERY_FILE_DEST_SIZE. Reclaimable files are deleted automatically when space is needed.
  - DB_RECOVERY_FILE_DEST_SIZE is a logical limit; the disk group/file system underneath can be smaller.
Reasoning errors:
  - High "% used" called critical while the document shows most of it reclaimable.
  - Recommending deletion of archivelogs at OS level (must be RMAN DELETE, or the controlfile/catalog become inconsistent).

======================================================================
3. DATA GUARD
======================================================================
Correct interpretation:
  - Transport lag and apply lag are time values (V$DATAGUARD_STATS) and are only meaningful together with TIME_COMPUTED; a stale value can show 0 while apply is stopped.
  - Lag measured in sequence numbers isn't lag in time.
  - Real-time query on a standby open read-only with apply running requires Active Data Guard.
  - V$DATAGUARD_PROCESS replaces the deprecated V$MANAGED_STANDBY (12.2+).
Reasoning errors:
  - "No lag" concluded from an apply lag value without its computation time, or with the apply process shown as not running.
  - RPO/RTO conclusions drawn from transport lag alone (RTO depends on apply lag).

======================================================================
4. SPACE: TABLESPACES, ASM, TEMP, UNDO, GROWTH
======================================================================
Correct interpretation:
  - DBA_TABLESPACE_USAGE_METRICS.USED_PERCENT is relative to the maximum size including autoextend up to MAXSIZE; DBA_DATA_FILES/DBA_FREE_SPACE give % of allocated. Both are valid but mean different things.
  - Autoextend headroom is real only if the underlying storage can hold it.
  - ASM: FREE_MB is raw space; USABLE_FILE_MB accounts for redundancy and REQUIRED_MIRROR_FREE_MB. Negative USABLE_FILE_MB means redundancy can't be restored after a disk failure, even if FREE_MB looks large.
  - TEMP and UNDO usage are workload-driven; current usage says nothing about peak.
  - ORA-01555 relates to undo retention vs query duration, not to undo tablespace size alone.
Reasoning errors:
  - % of allocated presented as risk while the document shows autoextend with ample headroom (or % of max ignored while allocated looks fine).
  - ASM space judged from FREE_MB on a NORMAL/HIGH redundancy disk group.
  - "Shrink/resize the datafile" without considering the high-water mark.
  - Growth forecast or "threshold reached on <date>" from a short window (less than ~4 weeks) or across a purge/partition-drop event visible in the data.
  - Date given with false precision (to the day) from a noisy trend.

======================================================================
5. ALERT LOG AND ERRORS
======================================================================
Correct interpretation:
  ORA-00600 / ORA-07445: internal errors; the first argument and the incident number identify the issue; usually needs an Oracle SR.
  ORA-04031: shared/large pool memory. ORA-04036: PGA_AGGREGATE_LIMIT exceeded.
  ORA-01555: snapshot too old (undo retention vs query length).
  ORA-00060: deadlock; application design, not a database fault.
  ORA-00001: unique constraint violation; application behaviour.
  ORA-01652 / ORA-01653 / ORA-01654 / ORA-01688: unable to extend temp / table / index / table partition.
  ORA-16xxx: Data Guard. ORA-19xxx: RMAN/backup. ORA-27xxx: OS-level. TNS-12xxx: network/listener.
  "Checkpoint not complete": redo logs too small/few for the redo rate, or DBWR slow.
Reasoning errors:
  - Error counts without dates presented as a current problem (could be a single past event).
  - ORA-00060 / ORA-00001 classified as database health issues.
  - Severity assigned by error count instead of by error type and impact.

======================================================================
6. CONFIGURATION AND PARAMETERS
======================================================================
Correct interpretation:
  - On Linux, MEMORY_TARGET (AMM) can't use HugePages; large SGAs normally use SGA_TARGET (ASMM) + HugePages.
  - PGA_AGGREGATE_TARGET is a target; PGA_AGGREGATE_LIMIT is the hard limit.
  - Processes/sessions risk is judged by V$RESOURCE_LIMIT MAX_UTILIZATION vs LIMIT_VALUE, not by current count.
  - Deprecated/obsolete parameters: V$PARAMETER.ISDEPRECATED, V$OBSOLETE_PARAMETER.
  - In a CDB, some parameters are PDB-modifiable and may differ per PDB; CPU_COUNT at PDB level caps that PDB.
Reasoning errors:
  - "Increase SGA" justified by a buffer cache hit ratio.
  - Changing OPTIMIZER_FEATURES_ENABLE, OPTIMIZER_INDEX_COST_ADJ or similar globally to fix one SQL.
  - A parameter recommended with a name or value that doesn't exist in the stated version.
  - A deviation from the standard called a problem without describing its impact.

======================================================================
7. OPTIMIZER STATISTICS
======================================================================
Correct interpretation:
  - Stale = STALE_STATS = 'YES' (based on % rows changed, STALE_PERCENT default 10%), not the age of LAST_ANALYZED.
  - AUTO_SAMPLE_SIZE is the recommended ESTIMATE_PERCENT since 11g (faster and accurate).
  - Locked statistics can be intentional.
Reasoning errors:
  - "Statistics older than N days, therefore stale."
  - Recommending ESTIMATE_PERCENT => 100 or a custom "gather everything nightly" job while the document shows the auto task working.

======================================================================
8. OBJECTS
======================================================================
Correct interpretation:
  - Invalid Oracle-maintained objects (ORACLE_MAINTAINED = 'Y') from unused components usually aren't an application risk.
  - CHAIN_CNT is populated only by ANALYZE, not by DBMS_STATS; 0 or NULL means "not measured".
  - Index rebuilds rarely give a lasting benefit; a claim of benefit needs evidence (e.g. measured I/O or space gain).
Reasoning errors:
  - "Index fragmentation, rebuild indexes" based on BLEVEL or deleted leaf rows alone.
  - "No chained rows" or "many chained rows" concluded from CHAIN_CNT gathered by DBMS_STATS.

======================================================================
9. PERFORMANCE STATEMENTS
======================================================================
Correct interpretation:
  - Load is measured by DB Time / Average Active Sessions, wait classes and top SQL.
  - CPU % on a host includes other processes; DB CPU is the database's share.
  - Graph conclusions depend on sampling interval: hourly averages hide short spikes.
Reasoning errors:
  - Hit ratios as performance evidence.
  - "High load" without a time window or baseline.
  - A wait event named as the root cause when it's a symptom (e.g. log file sync blamed on storage while the data shows a high commit rate or CPU saturation).

======================================================================
10. REDO AND CHECKPOINTS
======================================================================
Correct interpretation:
  - Log switch frequency = redo rate / log size; a common target is a switch every ~15-20 min at peak.
  - "Checkpoint not complete" means a log group was needed before its checkpoint finished.
Reasoning errors:
  - Recommending smaller logs to "reduce checkpoint load" (more switches, more checkpoints).

======================================================================
11. SECURITY AND AUDITING
======================================================================
Correct interpretation:
  - V$OPTION 'Unified Auditing' = TRUE means pure unified mode. FALSE means mixed mode (the 19c default), in which unified audit policies still work.
  - DBA_USERS_WITH_DEFPWD lists accounts with default passwords; locked Oracle-maintained accounts are expected.
Reasoning errors:
  - "Unified auditing not enabled" concluded from mixed mode alone.
  - Locked or expired Oracle-maintained accounts reported as a risk.

======================================================================
12. PATCHING
======================================================================
Correct interpretation:
  - Binary patch level (opatch lspatches) and SQL patch level (DBA_REGISTRY_SQLPATCH, per container) are different; datapatch must succeed in the CDB and every PDB.
  - 19c versions read 19.N where N is the Release Update number.
Reasoning errors:
  - "Fully patched" concluded from binaries only.
  - Version strings misread or compared incorrectly.

======================================================================
13. RAC, CLUSTERWARE AND ASM
======================================================================
Correct interpretation:
  - Cluster (gc) waits are normal in RAC; a problem needs high latency, lost blocks or a large share of DB time.
  - Services running on non-preferred instances after a failover are expected until relocated.
Reasoning errors:
  - Interconnect problems claimed without lost-block or latency data.

======================================================================
14. SCHEDULER AND JOBS
======================================================================
Correct interpretation:
  - In 19c, jobs created with DBMS_JOB run as Scheduler jobs.
  - A single failed run followed by successful runs is history, not a current issue.
Reasoning errors:
  - Failure counts without dates or error codes used to set severity.

======================================================================
15. CAPACITY AND GROWTH FORECASTS
======================================================================
Correct interpretation:
  - A forecast needs: data source, period and sample frequency, used vs allocated size, model (linear/seasonal), and an uncertainty band or caveat.
Reasoning errors:
  - Single-point "growth rate"; extrapolation across visible purge or load events; allocated and used size mixed in one trend.

======================================================================
16. LICENSE-SENSITIVE RECOMMENDATIONS (flag as "Question" if the document doesn't state licensing)
======================================================================
  - Diagnostics Pack: AWR, ASH, ADDM, DBA_HIST views.
  - Tuning Pack: SQL Tuning Advisor, SQL Profiles, SQL Monitor.
  - Active Data Guard: real-time query, DML redirection, Far Sync, automatic block repair.
  - Partitioning, Advanced Compression, In-Memory, Advanced Security (TDE, redaction).

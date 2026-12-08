TECHNICAL REVIEW REFERENCE - knowledge file for HC Report Reviewer
Scope of the reports: one PDB, analysed from inside the PDB (Oracle Database 19c and later). No CDB-level and no OS-level access.
Out of scope: Data Guard, RMAN/backup, FRA, ASM, RAC/Clusterware, redo logs, alert log, OS/host metrics, patching.
 
HOW TO USE THIS FILE
Use it only to judge a finding the report itself makes. It is NOT a checklist of things the report should contain.
Never raise a topic, metric or check from this file unless the report has a finding on it.
For a finding on topic X: use "Correct interpretation" to judge the author's reasoning and "Reasoning errors"
to spot conclusions that don't follow from the data shown.
 
======================================================================
0. JUDGING ANY FINDING AGAINST ITS OWN DATA
======================================================================
Does the conclusion follow from the data presented?
  - A trend needs several data points over time; one value or two snapshots don't make a trend.
  - "Exceeds threshold" needs the threshold stated and the value on the right side of it.
  - A cause claimed ("X is caused by Y") needs data showing Y, not only X.
  - A percentage needs a clear base (% of allocated vs % of max size; % of DB time vs % of elapsed time).
  - An average can't support a claim about peaks; a peak can't support a claim about typical load.
  - A comparison ("increased", "worse than last month") needs both values shown or referenced.
  - A name pattern (e.g. *_BKP, *_OLD) or a single attribute is a hint, not proof.
 
PDB scope rule:
  - Data collected inside a PDB can't prove anything about the CDB, the host, the OS or the storage.
    Flag as Unsupported a conclusion such as "the server is CPU-saturated" or "storage can't hold the growth"
    when the document shows only PDB-level data.
  - A recommendation that needs CDB- or OS-level action (CDB parameters, storage, host resources) isn't wrong,
    but flag it as Question if the document doesn't say who will act on it.
 
Severity: use the report's own impact-level definitions (its Summary of Findings table). In the current template:
  Critical = immediate action required to prevent major service disruption.
  High     = significant impact on performance or user experience.
  Medium   = noticeable improvement or risk mitigation, not urgent.
  Low      = minor enhancement or optimisation with minimal impact.
  Flag severity that the document's own data contradicts (e.g. High for an unused empty tablespace;
  Low for a finding the text describes as causing failures).
 
Does the recommendation follow?
  - It addresses the cause the finding identifies, not a symptom.
  - It is concrete (what, where, which value), or says why it can't be yet.
  - Parameter names, values and commands exist in 19c and are settable at PDB level if presented as a PDB action.
  - Hidden "_" parameters only with a stated Oracle Support reference.
  - Options needing a separate license are flagged as such (section 9).
 
Reasoning errors common to all topics:
  - Hit ratios (buffer cache, library cache) used as proof of a problem or of health.
  - Point-in-time value presented as a trend.
  - Correlation presented as causation (two graphs rising together).
  - Recommendation that treats the symptom.
  - Generic recommendation ("monitor the situation") for a finding marked High or Critical.
  - Unit or base mismatch between text, table and graph.
 
======================================================================
1. STRUCTURE AND CAPACITY
======================================================================
Database size / Tablespace capacity
  Correct interpretation:
  - "Size" can mean allocated datafile size or used segment size; the finding must say which.
  - DBA_TABLESPACE_USAGE_METRICS.USED_PERCENT is relative to the max size including autoextend up to MAXSIZE;
    DBA_DATA_FILES/DBA_FREE_SPACE give % of allocated. Both are valid but mean different things.
  - The PDB's own hard limit is MAX_PDB_STORAGE (DATABASE_PROPERTIES). Whether the CDB storage can hold
    autoextend headroom is outside PDB scope.
  Reasoning errors:
  - % of allocated presented as a risk while autoextend headroom exists (or % of max ignored).
  - "Storage is sufficient/insufficient" concluded from PDB data alone.
 
Empty tablespaces
  Correct interpretation:
  - No rows in DBA_SEGMENTS doesn't mean unused: with deferred segment creation (default) tables can exist
    with SEGMENT_CREATED = 'NO'; the tablespace may also be a user's default tablespace or a partitioned
    table's default for new partitions.
  Reasoning errors:
  - "Drop the tablespace" with no check of object definitions, default tablespaces or partition defaults.
 
Tablespace fragmentation
  Correct interpretation:
  - Locally managed tablespaces (the default) don't suffer the old free-space fragmentation problems;
    free extents are reused. Practical issues are datafile space that can't be released because of the
    high-water mark, and segments with much empty space below their own HWM.
  Reasoning errors:
  - "Tablespace is fragmented, performance is impacted" without showing a mechanism.
 
Temp tablespace management
  Correct interpretation:
  - Temp usage is workload-driven; the peak in the period matters, not the current value.
  - Large temp usage points to sorts/hash joins spilling (SQL or PGA), not to temp being "too small" by itself.
  Reasoning errors:
  - Temp sized or judged from a single snapshot.
 
Undo management
  Correct interpretation:
  - In local undo mode (DATABASE_PROPERTIES LOCAL_UNDO_ENABLED) the PDB has its own undo tablespace.
  - V$UNDOSTAT: TUNED_UNDORETENTION, MAXQUERYLEN, SSOLDERRCNT (ORA-01555 count), NOSPACEERRCNT.
  - ORA-01555 risk depends on undo retention vs longest query, not on undo size alone.
  - With autoextend undo, TUNED_UNDORETENTION follows the longest query; with fixed-size undo, it follows space.
  Reasoning errors:
  - "Increase undo" with SSOLDERRCNT and NOSPACEERRCNT both 0 in the data shown.
  - UNDO_RETENTION treated as a guarantee (it isn't, unless RETENTION GUARANTEE is set).
 
Schemas with similar object structures / Objects created for backup purposes
  Correct interpretation:
  - Similar structure or a name pattern suggests copies; evidence of non-use needs last DML/DDL time,
    dependencies, grants, size.
  - Removal is an application-owner decision; an export before drop is the usual safety step.
  Reasoning errors:
  - "Unused, drop it" based only on name or structure.
  - Severity above Low/Medium without a shown space or operational impact.
 
DBA recyclebin
  Correct interpretation:
  - Dropped objects stay in the recyclebin until purged; the database purges them automatically under space
    pressure, so recyclebin space isn't lost capacity.
  - It can still matter for clutter, monitoring that counts BIN$ segments as used, and quota.
  Reasoning errors:
  - Recyclebin size presented as a capacity risk.
 
======================================================================
2. FORECASTING (CPU, ACTIVE SESSIONS, IOPS, PGA, PDB MAX SIZE)
======================================================================
Correct interpretation (all forecasts):
  - A forecast needs: data source, period and sample frequency, model (linear/seasonal), an uncertainty band
    or caveat, and the limit it is compared against.
  - At least several weeks of data; known events in the window (purges, loads, releases) handled.
CPU / active sessions:
  - The PDB's capacity is its CPU_COUNT (or Resource Manager share), not the host's CPU count; host CPU is out of scope.
  - Average Active Sessions includes waiting sessions; AAS above CPU_COUNT doesn't by itself mean CPU saturation.
IOPS:
  - A trend can be forecast from PDB data, but "will exceed capacity" needs a stated limit (e.g. a PDB I/O limit
    if one is set, or a figure from the storage team).
PGA:
  - PGA_AGGREGATE_TARGET is a target, PGA_AGGREGATE_LIMIT is the hard limit; compare peaks with the limit.
PDB max size:
  - Compare with MAX_PDB_STORAGE. If it is UNLIMITED, the forecast needs an explicit threshold (e.g. a team threshold).
  - Used and allocated size mustn't be mixed in one trend.
Reasoning errors:
  - Forecast from a few days of data; single-point "growth rate"; date to the threshold given with false precision.
  - CPU forecast compared with host CPUs.
  - "Advices" (recommendations) that don't follow from the forecast shown.
 
======================================================================
3. AUDIT ANALYSES
======================================================================
Correct interpretation:
  - V$OPTION 'Unified Auditing' = TRUE means pure unified mode; FALSE means mixed mode (the 19c default),
    in which unified audit policies still work. Enabled policies: AUDIT_UNIFIED_ENABLED_POLICIES.
  - The unified audit trail is stored in AUDSYS.AUD$UNIFIED (interval-partitioned, monthly by default,
    in SYSAUX unless moved with DBMS_AUDIT_MGMT.SET_AUDIT_TRAIL_LOCATION).
  - Partition interval: DBMS_AUDIT_MGMT.ALTER_PARTITION_INTERVAL.
  - Purging: DBMS_AUDIT_MGMT (SET_LAST_ARCHIVE_TIMESTAMP + CLEAN_AUDIT_TRAIL, or a purge job). Direct DML on
    AUD$UNIFIED isn't supported.
  - Trail volume is driven by policy design: auditing high-frequency actions (e.g. every LOGON from a
    connection-churning app, SELECTs on hot tables) creates volume and overhead.
  - Querying UNIFIED_AUDIT_TRAIL on a large trail is itself expensive.
Reasoning errors:
  - "Unified auditing not enabled" concluded from mixed mode alone.
  - Recommending DELETE/TRUNCATE on the audit table instead of DBMS_AUDIT_MGMT.
  - "Audit fragmentation" claimed without segment size vs retained data evidence.
  - Reducing audit scope recommended without noting compliance requirements (flag as Question).
 
======================================================================
4. LIBRARY CACHE USAGE (LITERAL SQLS, CURSOR SHARING, LOGONS)
======================================================================
Literal SQLs
  - Literal variants are identified by a shared FORCE_MATCHING_SIGNATURE with different SQL_IDs.
  - Impact is shown by hard parse rate, parse time share of DB time, shared pool churn, or mutex/latch waits.
    A count of variants alone shows the pattern, not the impact.
  - Fix: bind variables in the application; CURSOR_SHARING=FORCE as a mitigation.
Cursor sharing
  - CURSOR_SHARING: EXACT (default) or FORCE. SIMILAR is deprecated and shouldn't be recommended.
  - FORCE replaces literals with binds: fewer hard parses, but with skewed data one plan may serve different
    values (adaptive cursor sharing mitigates). It can be scoped to a session/service rather than the whole PDB.
  - High version counts have specific reasons (V$SQL_SHARED_CURSOR); CURSOR_SHARING doesn't fix all of them.
Frequent logon operations
  - Evidence: logons per second over a period, and which user/program/machine generates them.
  - Cost per logon includes process/session creation, logon triggers and LOGON auditing.
  - Fix: connection pooling in the application (or DRCP); not a database parameter change.
Reasoning errors:
  - "Increase the shared pool" as the fix for literal SQL.
  - CURSOR_SHARING=FORCE recommended without mentioning plan-stability risk.
  - Logon rate judged without a time window.
 
======================================================================
5. WAIT EVENT ANALYSIS
======================================================================
Correct interpretation:
  - Wait events are symptoms; the finding should connect the event to its cause and quantify it (time or % of DB time).
  - Export/Import (Data Pump): impact matters only if it overlaps the business workload; some Data Pump waits are
    idle/coordination waits. Fix: scheduling, PARALLEL limits, off-peak windows.
  - Frequent datafile resize: autoextend with a small NEXT increment causes many resize operations under growth.
    Fix: larger AUTOEXTEND NEXT or pre-sizing.
Reasoning errors:
  - An idle or background event presented as user impact.
  - A wait named as root cause when the data shows it's a consequence (e.g. I/O waits caused by a full scan).
 
======================================================================
6. SQL PERFORMANCE
======================================================================
Per-SQL findings (one SQL_ID)
  Correct interpretation:
  - Judge with per-execution metrics: elapsed/exec, CPU/exec, buffer gets/exec, rows/exec, executions, and share of DB time.
  - High total elapsed with low per-exec time = call frequency (application design), not a slow plan.
  - High gets per row returned = inefficient access path.
  - A plan change shows as a different PLAN_HASH_VALUE for the same SQL_ID with different per-exec metrics.
  - Fix options: index (needs the predicate/access evidence), SQL Plan Baseline (no extra license on EE),
    SQL Profile/SQL Tuning Advisor (Tuning Pack), statistics, application change.
  Reasoning errors:
  - "Add an index" without showing the predicate or why the current access is inefficient.
  - Tuning advice for a statement whose total impact the document shows to be negligible, marked High.
  - Plan regression claimed without two plans or per-exec comparison.
Ad hoc queries
  - Identify by module/program/user (e.g. desktop tools). Impact needs their share of resources in the period.
Dynamic sampling
  - OPTIMIZER_DYNAMIC_SAMPLING default is 2 (samples tables without statistics); level 11 = automatic dynamic statistics.
  - Plan note "dynamic statistics used" usually means missing statistics (or level 11); the optimizer may also use
    them automatically for some parallel statements.
  - Overhead shows as recursive sampling SQL marked /* DS_SVC */.
  - Fix: gather missing statistics rather than raise the sampling level.
 
======================================================================
7. DATA ARCHITECTURE
======================================================================
Table column limit
  - 19c maximum: 1000 columns per table. Rows with more than 255 columns are stored in several row pieces
    (intra-block chaining), which costs extra CPU/I/O when trailing columns are read.
Excessive partitioning / Partitioning recommendations
  - Very many partitions increase dictionary size, parse/optimisation time and statistics-gathering cost
    (incremental statistics reduce the latter). The finding needs partition counts and size distribution.
  - A partitioning recommendation needs the access pattern (pruning on the key) or lifecycle benefit (dropping old
    partitions), the index strategy (local vs global) and the Partitioning option license.
LOB storage
  - SecureFiles are the default for new LOBs since 12c (DB_SECUREFILE = PREFERRED); BasicFiles are legacy.
  - ENABLE STORAGE IN ROW keeps small LOBs (up to about 4000 bytes) inline; NOCACHE (default) means direct
    reads/writes for out-of-line LOB data.
  - SecureFiles compression and deduplication need Advanced Compression; encryption needs Advanced Security.
Invisible indexes
  - Invisible indexes are still maintained by DML (cost) but aren't used by the optimizer unless
    OPTIMIZER_USE_INVISIBLE_INDEXES = TRUE. They are useful as a reversible step before dropping an index.
Reasoning errors:
  - Partitioning recommended as a general performance fix without access-pattern evidence.
  - LOB compression/deduplication recommended without noting the license.
 
======================================================================
8. OBJECT-LEVEL ANALYSIS AND GENERAL RECOMMENDATIONS
======================================================================
Table defragmentation / Space Advisor (Segment Advisor)
  - "Fragmentation" = much free space below the segment HWM. It costs full-scan time and space; it doesn't slow
    index access to individual rows.
  - Estimates from NUM_ROWS x AVG_ROW_LEN are approximate (PCTFREE, block overhead, compression).
  - Reclaim: ALTER TABLE ... SHRINK SPACE (needs ASSM and ROW MOVEMENT) or ALTER TABLE ... MOVE ONLINE (12.2+, then
    indexes stay usable). Benefit exists only if the space is needed or the table is full-scanned.
Index defragmentation
  - Rebuilds rarely give a lasting benefit; a claimed benefit needs evidence (size before/after, I/O of the SQL using it).
  - COALESCE or SHRINK SPACE COMPACT are lighter alternatives.
Statistics (gather statistics, stale table/index statistics, dictionary and fixed-object statistics)
  - Stale = STALE_STATS = 'YES' (based on % of rows changed, STALE_PERCENT default 10%), not the age of LAST_ANALYZED.
  - AUTO_SAMPLE_SIZE is the recommended ESTIMATE_PERCENT.
  - The automatic statistics task also gathers stale dictionary statistics and missing fixed-object statistics;
    fixed-object statistics should be refreshed manually after a significant workload change.
  - Locked statistics can be intentional.
AWR interval
  - PDB-level snapshots need AWR_PDB_AUTOFLUSH_ENABLED = TRUE; interval/retention via
    DBMS_WORKLOAD_REPOSITORY.MODIFY_SNAPSHOT_SETTINGS in the PDB. Defaults: 60 min, 8 days.
  - A shorter interval gives finer analysis at the cost of more SYSAUX space. AWR needs the Diagnostics Pack.
SQL Quarantine
  - In 19c, SQL Quarantine is available only on Enterprise Edition on Engineered Systems (Exadata) and the Exadata
    cloud services. Recommending it for a non-Exadata PDB is an Error; if the platform isn't stated, Question.
  - It works with Resource Manager thresholds or manual quarantine (DBMS_SQLQ).
Objects with parallel degree
  - Tables/indexes with DEGREE > 1 (often left after a parallel index rebuild or CTAS) make the optimizer consider
    parallel execution for every query on them. Usual fix: reset to NOPARALLEL and use hints/session settings where
    parallelism is intended.
Invalid objects
  - Separate Oracle-maintained (ORACLE_MAINTAINED = 'Y') from application objects; recompile with UTL_RECOMP.
  - Objects that become invalid repeatedly point to DDL/dependency practices, not to a one-off recompile.
Missing index on foreign key
  - An unindexed FK causes a TM lock on the child table and a child-table scan when the parent key is
    deleted/updated (or merged). The impact exists only if the parent table has such DML; the finding should show it.
Tables without index / tables without primary key
  - No index is fine for small, lookup or staging tables; it is a problem for large tables accessed selectively.
  - No primary key is a data-integrity and replication issue (logical replication tools need a key), not a
    performance issue by itself.
Duplicated indexes / too many indexes
  - Duplicate = same columns in the same order. A prefix index (A(c1) when B(c1,c2) exists) is often redundant,
    unless it is unique, supports a constraint, differs in type (bitmap, function-based, reverse key) or partitioning,
    or is much smaller for scans.
  - "Too many indexes" needs DML rate and index usage evidence; each index adds DML cost.
Unused indexes / How to drop an index
  - DBA_INDEX_USAGE (12.2+) tracks usage by sampling by default and is flushed periodically, so it can miss rarely
    used indexes. The observation period must cover the full business cycle (month-end, quarter-end).
  - Indexes that support PK/UK constraints or index FK columns mustn't be dropped based on usage statistics alone.
  - Alternatives: ALTER INDEX ... MONITORING USAGE (V$OBJECT_USAGE / DBA_OBJECT_USAGE), plan usage in AWR
    (DBA_HIST_SQL_PLAN, Diagnostics Pack).
  - Safe procedure: save DDL (DBMS_METADATA.GET_DDL), make invisible, observe a full cycle, then drop.
Reasoning errors:
  - "Rebuild indexes / defragment tables" without a shown benefit.
  - "Unused index, drop it" from a short observation window or for a constraint/FK-supporting index.
  - Row chaining from CHAIN_CNT: it is populated only by ANALYZE, not by DBMS_STATS (0/NULL = not measured).
  - "Statistics older than N days, therefore stale."
 
======================================================================
9. LICENSE-SENSITIVE RECOMMENDATIONS (flag as Question if the document doesn't state licensing)
======================================================================
  - Diagnostics Pack: AWR, ASH, ADDM, DBA_HIST views.
  - Tuning Pack: SQL Tuning Advisor, SQL Profiles, SQL Monitor.
  - Partitioning option: any partitioning recommendation.
  - Advanced Compression: table/index advanced compression, SecureFiles compression and deduplication.
  - Advanced Security: TDE, data redaction, SecureFiles encryption.
  - SQL Quarantine: Exadata / Exadata cloud only in 19c.
 

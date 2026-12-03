Unusable Indexes: Standards and Best Practices
Purpose

This page defines how we prevent, detect and repair unusable indexes and index partitions: what "unusable" means, why it's often silent and sometimes an outage, which operations cause it, and how to rebuild safely.

The standard in one sentence: production has no unusable indexes, index partitions or subpartitions outside a planned maintenance step; every operation that can leave an index unusable is run with UPDATE INDEXES or ONLINE, or is followed by a rebuild in the same change; and monitoring alerts on any unusable index.

Applies to Oracle Database 12c R2 through 19c/23ai. Related pages: Partitioned Tables, Compression of Cold and Archive Partitions, Indexes for PK, Unique and FK Constraints, Parallel Degree Policy.

1. What "unusable" means

An index (or one partition or subpartition of a partitioned index) is marked UNUSABLE when its entries no longer match the table, typically because the table's rows moved and their rowids changed. From then on:

the optimizer can't use it,
Oracle stops maintaining it during DML,
since 11gR2 its segment is dropped, so it takes no space.

It stays like that until it's rebuilt; nothing repairs it automatically.

Where the status is shown:

Object	Status column
Non-partitioned index	DBA_INDEXES.STATUS (VALID / UNUSABLE)
Partitioned index	DBA_IND_PARTITIONS.STATUS. DBA_INDEXES.STATUS shows N/A for partitioned indexes, so checking only DBA_INDEXES misses them.
Subpartitioned index	DBA_IND_SUBPARTITIONS.STATUS
Function-based index whose function is invalid	DBA_INDEXES.FUNCIDX_STATUS = 'DISABLED': a different state with the same effect (not used)

Not to be confused with invalid objects (views, PL/SQL; see Invalid Database Objects): tables and indexes never become invalid; indexes become unusable.

2. Why it matters

What happens depends on whether the index is unique and on the parameter SKIP_UNUSABLE_INDEXES (default TRUE):

Index	Queries	DML (insert, update, delete)
Non-unique, default setting	Index silently ignored: the optimizer picks another plan, often a full scan	Works; the index just isn't maintained
Unique, or enforcing a primary key / unique constraint	Index ignored	Fails with ORA-01502. Oracle can't check uniqueness without the index, so it refuses the change. The table is effectively read-only.
Any index, with SKIP_UNUSABLE_INDEXES = FALSE	ORA-01502	ORA-01502

So an unusable index causes one of two problems:

A silent slowdown (non-unique index). No error appears anywhere; statements that relied on the index switch to other plans, often full scans, and response times degrade until someone notices. When the index is rebuilt, the plans switch back, which also looks like plan instability.
An outage (unique or PK index). Every insert and update on the table fails until the index is rebuilt.

One further effect: an unusable index that supports a foreign key no longer protects it. Deletes on the parent table can again lock the whole child table (see Indexes for PK, Unique and FK Constraints).

Keep SKIP_UNUSABLE_INDEXES = TRUE. With FALSE, every unusable index turns into errors for queries and DML. But because the default makes most cases silent, monitoring is the only reliable way to notice (§5).

3. What makes indexes unusable, and how to avoid it

Most cases come from operations that move rows (new rowids) without updating the indexes:

Operation	Without care	Do instead
ALTER TABLE ... MOVE	All indexes on the table unusable	MOVE ONLINE, or MOVE ... UPDATE INDEXES (12.2+)
DROP / TRUNCATE PARTITION	Global indexes unusable	UPDATE INDEXES (12c+: global index cleanup runs asynchronously)
MOVE / SPLIT / MERGE PARTITION	Local index partitions of the affected partitions and all global indexes unusable	UPDATE INDEXES, or ONLINE where allowed
EXCHANGE PARTITION	Local index partition and global indexes unusable	INCLUDING INDEXES and UPDATE GLOBAL INDEXES
SQL*Loader direct path load	Index left unusable if duplicates were loaded into a unique index, or with SKIP_INDEX_MAINTENANCE	Check index status at the end of every load job; rebuild or clean duplicates before releasing the table
ALTER INDEX ... UNUSABLE (deliberately, to speed up a bulk load)	Rebuild forgotten or failed	Rebuild in the same job, with a status check and an alert if it fails

Two cross-page notes:

Compressing partitions: ONLINE on a partition move to a compressed format requires Advanced Compression. Use UPDATE INDEXES without ONLINE (see Compression of Cold and Archive Partitions).
Every change runbook that contains any operation from this table ends with the status check from §5.
4. Repairing

Step 1: find and prioritize. Unique and primary key indexes first, because their tables can't take DML (§5).

Step 2: rebuild.

sql
-- Parallelism at session level, so no DEGREE is left on the index
-- (REBUILD ... PARALLEL n stores the degree permanently; see Parallel Degree Policy)
ALTER SESSION FORCE PARALLEL DDL PARALLEL 8;

ALTER INDEX app.orders_cust_ix REBUILD ONLINE;                        -- non-partitioned
ALTER INDEX app.sales_date_ix  REBUILD PARTITION p_2025_06 ONLINE;    -- one index partition
ALTER INDEX app.sales_date_ix  REBUILD SUBPARTITION sp_2025_06_a ONLINE;

ALTER SESSION ENABLE PARALLEL DDL;
ONLINE keeps DML on the table running during the rebuild; an offline rebuild blocks it for the whole duration.
Don't use NOLOGGING for rebuilds: the rebuilt index can't be recovered from backup and isn't usable on a Data Guard standby.
A rebuild gathers index statistics itself and makes dependent cursors re-parse, so plans can pick the index up again.

Step 3: if a unique index can't be rebuilt (ORA-01452 "duplicate keys found"), duplicates got into the table while the index was unusable, typically via a direct-path load. Find and clean them first:

sql
SELECT order_no, COUNT(*)
FROM   app.orders
GROUP  BY order_no
HAVING COUNT(*) > 1;

Step 4: verify with the queries in §5 (expected: no rows), and check that the statements that slowed down are back on their normal plans.

5. Detection and monitoring
sql
-- All unusable indexes, partitions and subpartitions in application schemas,
-- with priority (unique = DML on the table fails)
WITH app_users AS (
  SELECT username FROM dba_users WHERE oracle_maintained = 'N'
)
SELECT 'INDEX' AS lvl, i.owner, i.index_name, i.table_name,
       NULL AS partition_name, NULL AS subpartition_name, i.uniqueness, i.status
FROM   dba_indexes i
WHERE  i.status = 'UNUSABLE'
AND    i.owner IN (SELECT username FROM app_users)
UNION ALL
SELECT 'PARTITION', p.index_owner, p.index_name, i.table_name,
       p.partition_name, NULL, i.uniqueness, p.status
FROM   dba_ind_partitions p
JOIN   dba_indexes i ON i.owner = p.index_owner AND i.index_name = p.index_name
WHERE  p.status = 'UNUSABLE'
AND    p.index_owner IN (SELECT username FROM app_users)
UNION ALL
SELECT 'SUBPARTITION', s.index_owner, s.index_name, i.table_name,
       s.partition_name, s.subpartition_name, i.uniqueness, s.status
FROM   dba_ind_subpartitions s
JOIN   dba_indexes i ON i.owner = s.index_owner AND i.index_name = s.index_name
WHERE  s.status = 'UNUSABLE'
AND    s.index_owner IN (SELECT username FROM app_users)
ORDER  BY uniqueness DESC, owner, index_name;   -- UNIQUE first

-- Function-based indexes disabled because their function is invalid
SELECT owner, index_name, table_name, funcidx_status
FROM   dba_indexes
WHERE  funcidx_status = 'DISABLED';

The fix for a disabled function-based index is to recompile the function it uses (see Invalid Database Objects), then rebuild the index.

Rebuild statements for everything the first query finds:

sql
SELECT 'ALTER INDEX "' || owner || '"."' || index_name || '" REBUILD ONLINE;' AS stmt
FROM   dba_indexes
WHERE  status = 'UNUSABLE'
UNION ALL
SELECT 'ALTER INDEX "' || index_owner || '"."' || index_name
       || '" REBUILD PARTITION "' || partition_name || '" ONLINE;'
FROM   dba_ind_partitions
WHERE  status = 'UNUSABLE'
UNION ALL
SELECT 'ALTER INDEX "' || index_owner || '"."' || index_name
       || '" REBUILD SUBPARTITION "' || subpartition_name || '" ONLINE;'
FROM   dba_ind_subpartitions
WHERE  status = 'UNUSABLE';

Monitoring:

Run the detection query daily (or more often) and alert on any row; unique indexes as critical.
In a CDB, run it in every PDB, or use the CDB_ versions of the views grouped by CON_ID.
Include it as the last step of every change runbook that moves, splits, merges, exchanges, drops or truncates table data or partitions, and of every bulk-load job.
6. Review checklist
[ ] No unusable indexes, index partitions or subpartitions in production (§5 query returns no rows).
[ ] No disabled function-based indexes.
[ ] Table moves use ONLINE or UPDATE INDEXES; partition maintenance uses UPDATE INDEXES; exchanges use INCLUDING INDEXES and UPDATE GLOBAL INDEXES.
[ ] Bulk-load jobs check index status at the end and alert on failure.
[ ] Rebuilds use ONLINE, session-level parallelism, and no NOLOGGING.
[ ] SKIP_UNUSABLE_INDEXES = TRUE (default).
[ ] Daily monitoring with alerting; unique indexes treated as critical.

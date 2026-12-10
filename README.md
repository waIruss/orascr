REM ==========================================================================
REM  space_review_02_awr_growth.sql    Oracle 19c - tablespace growth from AWR
REM ==========================================================================
REM  LICENSING
REM    REQUIRES THE ORACLE DIAGNOSTICS PACK.
REM    Reads DBA_HIST_TBSPC_SPACE_USAGE and DBA_HIST_WR_CONTROL, which are part
REM    of the Diagnostics Pack. Run only if the database is licensed for it
REM    (CONTROL_MANAGEMENT_PACK_ACCESS = DIAGNOSTIC or DIAGNOSTIC+TUNING).
REM    If not licensed, skip this script: space_review_01_main.sql has
REM    license-free growth signals (S06).
REM
REM  SAFETY      READ-ONLY.
REM  PRIVILEGES  DBA account or SELECT ANY DICTIONARY.
REM  WHERE       non-CDB: the database. CDB: the PDB under review.
REM  OUTPUT      space_review_awr_<db>_<container>_<timestamp>.txt
REM ==========================================================================

DEFINE top_ts = 10

SET ECHO OFF VERIFY OFF FEEDBACK ON HEADING ON TERMOUT ON TIMING ON
SET LINESIZE 300 PAGESIZE 50000 TRIMSPOOL ON TRIMOUT ON TAB OFF NUMWIDTH 16
SET SQLBLANKLINES ON
WHENEVER SQLERROR CONTINUE

ALTER SESSION SET NLS_DATE_FORMAT = 'YYYY-MM-DD';
ALTER SESSION SET NLS_NUMERIC_CHARACTERS = '.,';

COLUMN spool_name NEW_VALUE spool_name NOPRINT
SELECT 'space_review_awr_' || SYS_CONTEXT('USERENV','DB_UNIQUE_NAME') || '_'
       || REPLACE(SYS_CONTEXT('USERENV','CON_NAME'), '$', '') || '_'
       || TO_CHAR(SYSDATE, 'YYYYMMDD_HH24MI') || '.txt' spool_name
FROM dual;
SPOOL &spool_name

COLUMN tablespace_name FORMAT A26
COLUMN value           FORMAT A30

PROMPT
PROMPT ==========================================================================
PROMPT [A00] Pack access and AWR settings
PROMPT ==========================================================================
SELECT value control_management_pack_access
FROM v$parameter WHERE name = 'control_management_pack_access';

SELECT dbid, snap_interval, retention FROM dba_hist_wr_control;

PROMPT
PROMPT ==========================================================================
PROMPT [A01] Tablespace growth over the AWR window (last sample per day)
PROMPT       days_to_max = (max size - used) / average daily growth
PROMPT ==========================================================================
WITH d AS (
  SELECT h.tablespace_id,
         TRUNC(TO_DATE(h.rtime, 'MM/DD/YYYY HH24:MI:SS')) day,
         MAX(h.tablespace_usedsize) KEEP (DENSE_RANK LAST ORDER BY h.snap_id) used_blk,
         MAX(h.tablespace_size)     KEEP (DENSE_RANK LAST ORDER BY h.snap_id) size_blk,
         MAX(h.tablespace_maxsize)  KEEP (DENSE_RANK LAST ORDER BY h.snap_id) max_blk
  FROM dba_hist_tbspc_space_usage h
  GROUP BY h.tablespace_id, TRUNC(TO_DATE(h.rtime, 'MM/DD/YYYY HH24:MI:SS'))),
s AS (
  SELECT tablespace_id, MIN(day) first_day, MAX(day) last_day,
         MIN(used_blk) KEEP (DENSE_RANK FIRST ORDER BY day) used_first,
         MAX(used_blk) KEEP (DENSE_RANK LAST  ORDER BY day) used_last,
         MAX(size_blk) KEEP (DENSE_RANK LAST  ORDER BY day) size_last,
         MAX(max_blk)  KEEP (DENSE_RANK LAST  ORDER BY day) max_last
  FROM d
  GROUP BY tablespace_id),
r AS (
  SELECT t.name tablespace_name, ts.block_size, s.*,
         (s.used_last - s.used_first) / NULLIF(s.last_day - s.first_day, 0) blk_per_day
  FROM s
  JOIN v$tablespace t     ON t.ts# = s.tablespace_id
                         AND t.con_id = TO_NUMBER(SYS_CONTEXT('USERENV','CON_ID'))
  JOIN dba_tablespaces ts ON ts.tablespace_name = t.name)
SELECT tablespace_name, first_day, last_day,
       ROUND(used_first * block_size/POWER(1024,3),2)               used_first_gb,
       ROUND(used_last  * block_size/POWER(1024,3),2)               used_last_gb,
       ROUND((used_last - used_first) * block_size/POWER(1024,3),2) growth_gb,
       ROUND(blk_per_day * block_size/POWER(1024,3),3)              gb_per_day,
       ROUND(size_last * block_size/POWER(1024,3),2)                alloc_gb,
       ROUND(max_last  * block_size/POWER(1024,3),2)                max_gb,
       CASE WHEN blk_per_day > 0 THEN ROUND((max_last - used_last) / blk_per_day) END days_to_max
FROM r
ORDER BY growth_gb DESC NULLS LAST;

PROMPT
PROMPT ==========================================================================
PROMPT [A02] Daily used space for the &top_ts fastest-growing tablespaces
PROMPT ==========================================================================
WITH d AS (
  SELECT h.tablespace_id,
         TRUNC(TO_DATE(h.rtime, 'MM/DD/YYYY HH24:MI:SS')) day,
         MAX(h.tablespace_usedsize) KEEP (DENSE_RANK LAST ORDER BY h.snap_id) used_blk,
         MAX(h.tablespace_size)     KEEP (DENSE_RANK LAST ORDER BY h.snap_id) size_blk
  FROM dba_hist_tbspc_space_usage h
  GROUP BY h.tablespace_id, TRUNC(TO_DATE(h.rtime, 'MM/DD/YYYY HH24:MI:SS'))),
g AS (
  SELECT tablespace_id,
         MAX(used_blk) KEEP (DENSE_RANK LAST  ORDER BY day)
       - MIN(used_blk) KEEP (DENSE_RANK FIRST ORDER BY day) growth_blk
  FROM d
  GROUP BY tablespace_id
  ORDER BY growth_blk DESC
  FETCH FIRST &top_ts ROWS ONLY)
SELECT t.name tablespace_name, d.day,
       ROUND(d.used_blk * ts.block_size/POWER(1024,3),2) used_gb,
       ROUND((d.used_blk - LAG(d.used_blk) OVER (PARTITION BY d.tablespace_id ORDER BY d.day))
             * ts.block_size/POWER(1024,3),3)             delta_gb,
       ROUND(d.size_blk * ts.block_size/POWER(1024,3),2) alloc_gb
FROM d
JOIN g                  ON g.tablespace_id = d.tablespace_id
JOIN v$tablespace t     ON t.ts# = d.tablespace_id
                       AND t.con_id = TO_NUMBER(SYS_CONTEXT('USERENV','CON_ID'))
JOIN dba_tablespaces ts ON ts.tablespace_name = t.name
ORDER BY t.name, d.day;

PROMPT
PROMPT ==========================================================================
PROMPT  End of space_review_02_awr_growth.sql
PROMPT ==========================================================================
SPOOL OFF
SET TIMING OFF
PROMPT Output written to &spool_name

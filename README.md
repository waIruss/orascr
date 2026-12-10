Real-time SQL Plan Management​

First technical feature which I would like to present is Real-time SQL Plan Management​ but before we dive into it, let's briefly look at how SQL plan protection has evolved.

Oracle 11g introduced SQL Plan Management and SQL plan baselines to prevent unexpected execution plan changes. However, managing these baselines still required DBA involvement.

Oracle 12c brought more automation through the SPM Evolve Advisor, allowing Oracle to verify and automatically accept better execution plans.
Oracle 19c introduced Automatic SQL Tuning Sets, providing historical information about execution plans and their performance, even outside existing baselines.

The major breakthrough came with Oracle 23ai, which introduced Real-Time SQL Plan Management. Oracle can now detect new plans during hard parsing and verify their performance during foreground execution, automatically accepting or rejecting them.

Finally, Oracle 26ai further enhances these capabilities with foreground capture visibility and reverse verification

The key takeaway is the shift from reactive DBA intervention in direction of automated, real-time detection and correction of SQL performance regressions."

=====================================================================
=====================================================================
Real-time SQL Plan Management​

This slide compares three generations of SQL Plan Management and highlights the key differences between them.

Starting with Classic SPM in 19c, protection depends on existing SQL plan baselines. New plans are verified through background test executions, typically during a maintenance window.

Automatic SPM in 19c introduced a slightly different approach. It uses historical performance data from AWR and Automatic SQL Tuning Sets, without requiring an existing baseline. However, verification still happens periodically in the background, meaning a bad plan might execute for hours before being detected.

Real-Time SPM in 23ai and 26ai changes this significantly.

New execution plans are detected during hard parsing, and their performance is verified during actual execution in the user's session, so there's no need to wait for some background tasks to kick in.

With traditional approaches, a regression might remain undetected for hours. With Real-Time SPM, Oracle can identify and respond to the problem after just one or a few executions.

So the key improvement is not just automation, but how quickly Oracle can react to SQL performance regressions."

==============================================================================
================================================================================
Real-time SQL Plan Management​
This slide explains how Real-Time SQL Plan Management works in practice.

The process basically consists of four steps.

First, Oracle maintains a history of SQL statements, execution plans, and their performance in Automatic SQL Tuning Sets.
Second, when a hard parse produces a previously unseen execution plan, Oracle detects it.
Third, the new plan is executed in the foreground and its performance is compared against historical data.
Finally, Oracle accepts a good plan or rejects a worse one, creating the appropriate SQL plan baseline.

How it works makes in useful for specific workloads.
Main use would be frequently executed SQL statements, especially in OLTP environments, where plan regressions may occur after statistics refreshes, upgrades, or index changes.
However, there are some limitations.
Real-Time SPM requires historical information, so it cannot protect completely new SQL statements. It also doesn't address performance problems caused by resource contention or data growth.
And importantly, the first bad execution can still happen.
So the main benefit is minimizing repeated executions of regressed plans rather than preventing every regression entirely."

==============================================================================
================================================================================
Real-time SPM: test results​

"This slide presents three test cases which we have tested.

In the first test, we simulated a significant performance regression. The original index plan took just 0.36 milliseconds, while the new full-scan plan, which was forced by trickiing some instance and optimizer parameters,  was approximately 480 times slower.

Real-Time SPM detected the regression, rejected the slower plan, and preserved the original index plan.

The second test demonstrates that Real-Time SPM doesn't simply prevent plan changes. When a new index produced a faster execution plan, Oracle accepted it rather than forcing the previous plan.

The third test highlights an important limitation. Without ASTS history, Oracle had no reference for comparison, so the regression remained uncorrected.

Finally, we can monitor Real-Time SPM activity through the DBA_SQL_PLAN_BASELINES view, looking for baselines with the FOREGROUND-CAPTURE origin.

The key takeaway is that Real-Time SPM can both prevent regressions and preserve improvements, but its effectiveness depends on having sufficient historical data."

=================================================================================
=================================================================================
Real-time SPM: configuration and observability​

"This slide covers the configuration and monitoring of Real-Time SQL Plan Management.

First, enablement. It's not enabled by default. Automatic SPM evolution needs to be enabled, and the optimizer parameter OPTIMIZER_CAPTURE_SQL_PLAN_BASELINES must remain set to FALSE.

The most important prerequisite is historical data. The Automatic SQL Tuning Set captures SQL statements, execution plans, and performance metrics approximately every 15 minutes. Without this history, Real-Time SPM has nothing to compare a new plan against.

Regarding workload suitability, this feature works best for frequently executed SQL statements with bind variables and stable execution patterns.

For monitoring, we can query DBA_SQL_PLAN_BASELINES and look for baselines with the FOREGROUND-CAPTURE origin. Additional information is available through the NOTES column and V$SQL.

--Finally, a few operational considerations. The first bad execution can still --happen, automatically created baselines require monitoring, and existing --manual baselines and SQL Profiles should be reviewed before enabling the feature.



================================================================================
SQL Analysis Report​

Let's move on to the next new feature which might be a useful and it's called SQL Analysis Report.

The main purpose is to identify potential SQL performance issues directly within execution plan reports.
So there's no need to execute any query, it's being analyzed based on the query text and it structure.

It's available through DBMS_XPLAN, including DISPLAY_CURSOR, DISPLAY, and DISPLAY_AWR, as well as the SQL Monitor interface.

What it detects?
It's not that it will detect all the SQL possible failure but several common SQL issues are in scope of potential findings, including Cartesian joins, unnecessary UNION operations, predicates that prevent efficient index access, and invalid or unresolved hints.

Let's look at the example.

We have a query using the TRUNC function on the ORDER_DATE column.

Oracle identifies that this predicate may prevent an index range scan because the function is applied directly to the indexed column.

The finding appears directly in the execution plan output, making it easier to identify potential tuning opportunities.

One important limitation: this is static analysis. Oracle doesn't automatically rewrite the SQL or recommend alternative execution plans.
but the key benefit is faster identification of common SQL design issues, without requiring separate diagnostic tools."

================================================================================
SQL Analysis Report: tested findings

Here are some other examples showing SQL findings:

The first example is a Cartesian join. We intentionally removed a join condition, and Oracle detected the Cartesian join, warning that it could be expensive. This is particularly useful for complex SQL statements where missing join conditions might be difficult to spot.

The second example compares UNION and UNION ALL. Oracle identified a UNION operation and suggested reviewing whether duplicate elimination was actually necessary. 

The third example shows what was just included in a previus slide and it's a function preventing use of index.

The key takeaway is that SQL Analysis Report provides actionable findings directly in the execution plan output, helping DBAs, developers identify common SQL design issues more quickly.

====================================
Priority transactons

The next interesting feature is called Priority Transactions, which extends Oracle's Automatic Transaction Rollback capabilities.

The main idea is to resolve blocking situations based on transaction priority.

Each transaction can have HIGH, MEDIUM, or LOW priority. When a higher-priority transaction is blocked beyond its configured wait target, Oracle can automatically roll back the lower-priority blocking transaction.

Importantly, the blocking session remains connected. Only its transaction is rolled back.

Regarding configuration, we can assign priorities at the session level and choose between TRACK and ROLLBACK modes. TRACK mode is particularly useful for evaluating the impact before enabling automatic rollback.

Where is this useful?

For example, when someone leaves an uncommitted transaction open in SQL Developer, blocking critical application activity.

However, there are some risks. The entire blocking transaction is rolled back, and applications must be prepared to handle the resulting Oracle errors.
But this would be the case only if we would like to use LOW_PRIORITY it for applicatio, as in this case it would need to be caught and retried, but in case of some SQLDeveloper session it's not a problem as user can handle this exception manually.


=======================================
Priority Transactions: test results

This slide presents the results of four test cases demonstrating how Priority Transactions behave in practice.

In the first test, a LOW-priority transaction blocked a HIGH-priority transaction. After approximately 10 seconds, Oracle automatically rolled back the blocker, while keeping its session connected.

The blocking session received ORA-63302 only when attempting its next database call, indicating that a rollback was required.

The second test confirmed that when both transactions have HIGH priority, automatic rollback doesn't occur, and we get traditional row-lock waiting behavior.

The third test covered TRACK mode. Oracle recorded the blocking situation without performing any rollback, making it useful for assessing the feature before enabling it in production.

Finally, the fourth test demonstrated transaction atomicity. We modified five rows, but only one caused contention. Oracle rolled back the entire blocking transaction, not just the conflicting row.

So Priority Transactions can effectively resolve blocking situations, but the rollback affects the entire transaction, so application compatibility is essential.

============================================================
Priority Transactions: rollout and observability

Here are some step how to approach to introducing Priority Transactions into production.

The first step is workload classification. Business-critical applications should remain HIGH priority, while ad-hoc users and selected batch workloads can be assigned LOW priority.

Importantly, the default priority is HIGH, so upgrading alone doesn't change existing behavior.

The second step is to start in TRACK mode. This allows us to identify situations where automatic rollback would have occurred, without actually rolling back any transactions.

We can monitor these events using V$SYSSTAT counters.

The third step is selective enablement. Once we've confirmed that applications can properly handle ORA-63302 and perform the required rollback, we can switch to ROLLBACK mode with appropriate wait targets.

Regarding observability, V$TRANSACTION provides transaction priorities and wait targets, while V$SYSSTAT helps us track rollback activity over time.

=============================================================
Schema-level privileges

Last feature which I would like to present is pretty simple but might be very useful in terms of prvilege management.
It's called schema-level privileges and it addresses a long-standing gap in Oracle's privilege model.

In Oracle 19c, we had two main options.

We could grant privileges on individual objects, which is secure but requires ongoing maintenance, especially when new objects are created.

Alternatively, we could use ANY privileges, such as SELECT ANY TABLE, but these apply across the database and are often too broad.

Oracle 23/26ai introduced something in the middle: schema-level privileges.

These allow us to grant access to all matching objects within a specific schema, including objects created in the future.

For example, we can grant a developer SELECT access to all tables in the APP1 schema without granting access to tables in other schemas.

We can also grant schema-scoped DDL privileges, such as CREATE, ALTER, and DROP TABLE.

The key benefit is better alignment with the principle of least privilege, while significantly reducing the administrative overhead of managing individual object grants."


=================================
Schema-level privileges: test results

ANd to not recommend you something which does not work or have some bugs we have of course have tested it in practice.

First, we tested direct grants and role-based access.

DEV1 successfully accessed existing APP1 tables, and importantly, tables created after the grant were immediately accessible without additional privileges.

We also confirmed that both DML and DDL operations worked through a schema-scoped role, while object ownership remained unchanged.

Next, we verified the security boundaries. Access to APP2 was denied, unauthorized operations returned the expected Oracle errors, and revoking privileges took effect immediately.

One important finding concerns privilege auditing. Schema-level grants are not visible in traditional views like DBA_SYS_PRIVS or DBA_TAB_PRIVS. We need to include DBA_SCHEMA_PRIVS in our auditing scripts.

And some general remak, READ ANY TABLE is preferable for strictly read-only access, since SELECT also permits SELECT FOR UPDATE so it's not that READ ONLY privileges as some could expect :)

So summing up it simplify access management and support least privilege, but require adjustments to existing security auditing procedures."

======================
Schema-level privileges: grant model and audit

Here's the full picture of grant model and auditing considerations for schema-level privileges.

First, who can grant these privileges?
Schema owners can grant privileges on their own schemas, while other users need appropriate administrative privileges, such as GRANT ANY SCHEMA PRIVILEGE.
These privileges can be assigned to both users and roles.

Regarding scope, we can grant different types of access, including SELECT, READ, DML operations, procedure execution, and DDL privileges such as CREATE, ALTER, and DROP TABLE so natuarlly it's not that all privileges are in scope of this enhancement.
Administrative privileges remain outside schema scope, and there is no mechanism to exclude individual objects from a schema-level grant.

From auditing perspective: We need to extend existing privilege-review scripts to include DBA_SCHEMA_PRIVS, since traditional views don't capture these grants.

And that would be all.

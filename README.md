# OraLab — a workbench for tuning Oracle SQL (free)

![.NET 11](https://img.shields.io/badge/.NET-11.0-512BD4)
![C# 15](https://img.shields.io/badge/C%23-15-239120)
![Blazor Hybrid](https://img.shields.io/badge/Blazor-Hybrid-5C2D91)
![Oracle 12.2+](https://img.shields.io/badge/Oracle-12.2%2B-C74634)
![Windows x64](https://img.shields.io/badge/Windows-x64-0078D6)

**[Download the latest release](https://github.com/Doni-Kim/oralab-release/releases/latest)** ·
[한국어 설명](README.ko.md) · [User guide (English)](OraLab_manual_en.html) · [사용 설명서 (한국어)](OraLab_manual_kr.html) · [Plan Lock walkthrough](OraLab_PlanLock_en.html) · [AWR Summary guide](OraLab_AwrSummary_en.html)

OraLab is a desktop workbench for tuning one SQL statement at a time. Paste the statement, press F8, and get its session
statistics, wait events, V$SQL figures and the actual execution plan in one run. Change the SQL, run it again in the next
tab, and put the two runs side by side. One window, one executable, nothing to install on the server and no Oracle client
on your PC.

## Screenshots

| A tab with the SQL and its bind variables | Summary of a run |
|---|---|
| ![Main window](screenshots/main.png) | ![Summary](screenshots/summary.png) |

| Live Stats — where a running SQL is spending its time | Explain Plan — the estimated plan, without running the SQL |
|---|---|
| ![Live Stats](screenshots/live-stats.png) | ![Explain Plan](screenshots/explain-plan.png) |

| Session statistics (V$MYSTAT delta) | The plan it actually ran |
|---|---|
| ![Statistics](screenshots/statistics.png) | ![Plan](screenshots/plan.png) |

| Bind Variables — every set of bind values of the SQL_ID | SQL Monitor report of a parallel run |
|---|---|
| ![Bind Variables](screenshots/bind-variables.png) | ![SQL Monitor](screenshots/sql-monitor.png) |

| Objects — views, tables, clusters, attribute clustering, zone maps, indexes, index efficiency, predicate columns, sequences | Plan Controls — SQL profiles, baselines and patches of the SQL_ID; a row opened to its SQL and plan |
|---|---|
| ![Objects](screenshots/objects.png) | ![Plan Controls](screenshots/plan-controls.png) |

| Tuning Advisor — editable script and report | Compare — metrics per execution |
|---|---|
| ![Tuning Advisor](screenshots/tuning-advisor.png) | ![Compare metrics](screenshots/compare-metrics.png) |

| Compare — two plans side by side, per table and index | SQLID Compare — two SQL_IDs from the cursor cache or AWR |
|---|---|
| ![Compare plan](screenshots/compare-plan.png) | ![SQLID Compare](screenshots/sqlid-compare.png) |

| SQLID → Tab, with the captured binds | Tasks — finding SQL in every tab |
|---|---|
| ![SQL_ID to tab](screenshots/sqlid-tab.png) | ![Tasks](screenshots/tasks.png) |

| SQLID History — the plans of a SQL_ID in AWR | SQLID History — the trend, line colour = plan |
|---|---|
| ![SQLID History](screenshots/sqlid-history.png) | ![SQLID History trend](screenshots/sqlid-history-trend.png) |

| AWR Summary — the whole instance over one AWR range | AWR Summary — DML by Table |
|---|---|
| ![AWR Summary](screenshots/awr-summary.png) | ![DML by Table](screenshots/awr-dml.png) |

The screenshots show test tables on a local test database.

## Install

- Unzip, keep the folder together, and run `OraLab.exe` (single-file publish).
- No .NET install and no Oracle client needed — both are inside the executable.
- There is no configuration file. Connections are entered in the start window and kept, with everything else, in
  `OraLab.db` next to the executable (passwords are stored encrypted).

## What it does

- **Runs the SQL to the end, and measures it on the server** — your statement is wrapped in a trace script that fetches
  every row and prints the session statistic deltas (V$MYSTAT, PX slaves included), the wait events, the V$SQL figures and
  `DBMS_XPLAN.DISPLAY_CURSOR` with actual row counts, times and buffers. OraLab shows each part as a sortable table.
  The run ends with a ROLLBACK, and a sound can tell you when it is done (1.4.5+). A parallel run shows two times apart (1.2.1+): how long it took, and the DB time of the QC and
  every PX server on every RAC node, and the PX efficiency of the run — DB time ÷ (elapsed × PX servers) (1.2.12+).
  Summary sums the run up a line each: time, I/O, rows, waits, the plan line ASH caught most, the PX efficiency with its
  figures and the operations of the plan (1.2.13+).
- **Bind variables** — declare them in a `<Variables>` block at the top of the tab and the SQL uses them as real binds,
  so bind peeking and cursor sharing behave as in production.
- **Session commands** — a `<Commands>` block (`ALTER SESSION …`, anonymous PL/SQL blocks) before the SQL runs before the test SQL, one after
  the SQL runs after the measuring — in the same session, and they stay with the result.
- **Plan without running** (1.2.3+) — Plan (F5) in the Script sub-tab reads the estimated plan with `EXPLAIN PLAN` (`ALTER SESSION` of
  `<Commands>` applied, variables as typed binds) and shows it in the Explain Plan sub-tab, next to the plan that ran.
  It also reads the plan of an INSERT, UPDATE, DELETE or MERGE (1.4.0+).
- **Live Stats** (1.1.0+) — while a SQL of tens of seconds or minutes runs, each Refresh (Ctrl+R) shows the state of the run session and
  its PX servers (also on other RAC instances), read statistics as total, change and per second, the progress of long operations and,
  with Diagnostics Pack, the plan line each session is on and the time spent so far on every line of the plan (1.2.3+: the whole plan, in plan order). Sessions are grouped per instance,
  and a line at the top shows how long each query took. Next to elapsed, the DB time of the run session and its PX servers (1.2.1+).
  When the plan has `JOIN FILTER CREATE`, the parallel bloom filters (`GV$SQL_JOIN_FILTER`) too — node, filter id, probed, filtered (1.3.8+).
- **Steps as tabs** — every change gets its own tab with a memo and a note; tabs are grouped into tasks. Scripts,
  notes and results are saved automatically. The Tasks window searches every tab by name, memo, SQL_ID or SQL text, so you can
  tell whether you have seen a statement before; paste a whole statement and it is found even when spaces, hints or constants
  differ (1.4.3+).
- **Compare** — two tabs, or two SQL_IDs from the cursor cache or AWR: metrics per execution, both plans side by side
  for each table and index (1.2.6+ — or merged line by line) with what went down and up, waits, and statistics. For two tabs,
  a Summary of what changed (hints, time, I/O, plan per object alias) as facts only, editable and kept for the next time (1.2.9+),
  and the SQL compared word by word, so lines that differ only in line breaks or spaces are not marked (1.2.12+).
  Save the comparison as Excel (with a chart), PDF or HTML.
- **SQLID → Tab** — brings a statement from the cursor cache (or AWR) into a tab together with bind values: those of its
  slowest SQL Monitor run, else the cursor cache capture (another child's when the chosen one has none), else AWR.
  The new tab shows in its Summary, before it is run, what each plan of the SQL_ID did in production — when the QC
  finished, the DB time of the QC and every PX server, and the resources summed over all nodes (1.2.4+), with every run listed
  and, for a statement no longer in the cursor cache, the same figures from AWR (1.2.5+). Optimizer Env shows the non-default
  optimizer environment of the original cursor (1.4.2+).
- **Bind Variables** — every set of bind values of a SQL_ID (SQL Monitor runs, cursor cache, AWR) in a list; open it in a new tab as
  declared variables or as literals.
- **SQLID History** — what AWR kept about one SQL_ID, in a separate window: its plans with per-execution figures (best and
  worst marked) and CPU and buffers per row (1.4.7+), bind values per snapshot, the trend with plan changes, ASH, past SQL Monitor reports, the optimizer
  environment and an AWR SQL report — and Excel, PDF or HTML of it all. Plan Fix loads a plan from AWR as a baseline (text only).
- **AWR Summary** (1.4.0+) — the whole instance over one AWR range: five cards judge CPU, memory, waits, parallel execution
  and key ratios (OK, Warning, Critical), with charts and Top SQL. Click a SQL_ID in Top SQL to open it in a new tab of the
  main window and tune it (one you have opened in a tab before is marked with ✓, 1.4.3+), or save the whole screen as one HTML file with live charts.
  Drag across the DB Time chart (1.4.4+) or any other time chart (1.4.5+) to see the Top SQL of that range only. Times and amounts read in Top SQL
  come with their share of the whole range (1.4.6+). The conclusion at the bottom shows how many times the usual DB time is (the same hours on the
  previous 7 days) and what made it grow, with the time and SQL_IDs of each cause (1.4.10+). DML by Table, below Top SQL, shows which
  tables the DML went to, how much there was, and when and for how long it ran (1.4.11+). The formula and thresholds of every
  figure are in the [AWR Summary guide](OraLab_AwrSummary_en.html).
- **Objects** — the tables of the executed plan, all their indexes (the ones the plan used are marked) and the statistics
  of the predicate columns: NDV, histogram, low and high values, compression, In-Memory, partitions. Views the SQL read
  come first — nested ones indented, whether each was merged, and their definitions (1.2.10+). Tables in an index or hash
  cluster come with their cluster and cluster index, attribute clustering and zone maps are shown, and the sequences the SQL
  uses with their cache size (1.2.11+). For a statement that has not been run, they come from the estimated plan of `EXPLAIN PLAN` (1.4.4+).
  For each index the plan used, how each key column was used and how efficient the scan and the table access were, and the
  indexes not used, with the reason when it is certain (1.4.9+).
- **Expanded SQL** — the SQL with its views expanded by `DBMS_UTILITY.EXPAND_SQL_TEXT`: the joins and filters hidden in views on one page (1.2.10+).
- **Plan Controls** (1.3.9+) — the SQL profiles, SQL plan baselines and SQL patches on the SQL_ID of a tab, and what each
  cursor used and why the cursors were not shared (1.4.1+), with the hints of each under its table. Click a row to see its SQL and plan below it; type another SQL_ID
  in the SQL_ID box to read that one (1.3.10+).
- **Plan Lock** (1.3.0+) — locks the plan of a tuned tab on the original statement the application runs, as a SQL Profile
  (FORCE_MATCH by default) or a SQL Plan Baseline: checks the tuned tab against the original (and rewrites user query block
  names to the system ones), loads, purges the original cursors on every node and shows whether the next run uses the tuned
  plan — then a record of what was applied, as Excel, PDF or HTML. Every change on the server asks for confirmation first.
  The work is saved in OraLab.db as you go (1.3.3+): reopen the window to continue, and find past work by ticket, task or
  SQL_ID in the Ticket list to rename, delete or rebuild its report.
- **Tuning Advisor** — runs the SQL Tuning Advisor on the cursor of a tab and keeps its report with the tab (Tuning Pack).
- **Connection** — switch to another server without restarting; tasks and tabs stay. The dot before the address turns red
  when the server cannot be reached.
- **Exadata** — on Exadata the statistics add Smart Scan, Storage Index, HCC and Flash Cache items with a short assessment of each.
  When a run read HCC tables, Summary shows what the compression saved and what the decompression cost (1.4.7+).
- **Sequence cache refills** (1.0.8+) — line 34 of the statistics shows the time the statement spent refilling sequence
  caches. It appears only when it adds up to 1 ms or more — a sign of a small cache or `NOCACHE`.
- **Also** — ASH by plan line (with the wait events of each line), SQL Monitor report, Query Block Registry, optimizer environment, plan line colours,
  Beautify (spaces and line breaks only — one column per line, or Aligned with clause names in a left column and the columns packed onto a line, 1.2.7+), Excel, PDF and HTML of a single tab (with the sections you choose, 1.2.8+), 12 themes.

The bundled user guide has the details, with screenshots, in English and Korean.

## Diagnostics and Tuning Pack

Features that need a pack licence are **off by default**. Each connection has two boxes, and OraLab reads nothing from a
pack that is not ticked — querying those views alone leaves a trace in `DBA_FEATURE_USAGE_STATISTICS`.

- **Diagnostics Pack licensed**
  - Tab run: ASH by plan line
  - SQLID Compare: AWR and ASH waits
  - SQLID → Tab: AWR bind values
  - Live Stats: the plan line of each session and the time per plan line
  - SQLID History
  - AWR Summary
- **Tuning Pack licensed**
  - Tab run: the SQL Monitor report
  - SQLID → Tab: SQL Monitor bind values
  - Tuning Advisor: the sub-tab
  - SQLID History: the SQL Monitor tab

Even when ticked, nothing is read if the server's `control_management_pack_access` excludes the pack. One exception:
a tab into which you paste the whole trace script is your own text and runs as written — switch the two parts off in
the script there (user guide, chapter 13).

## System requirements and limitations

- **OS**: Windows only (x64). The UI is web-based (Blazor Hybrid), so it does not run on Linux or macOS.
- **Database**: Oracle 12.2 or later. Checked on 12.2, 19c and 26ai.
- **One SELECT SQL per tab**: a tab holds the one SELECT SQL you tune. More than one SELECT SQL, DML, DDL, PL/SQL and SQL*Plus commands are not run (for DML, Plan reads the estimated plan only).

## Required database privileges

With these grants every feature of OraLab works — checked on 12.2, 19c and 26ai with an account holding only these.
*Export Base Script* writes the same grants in the header of the script.

```sql
CREATE USER oralab IDENTIFIED BY "...";
GRANT CREATE SESSION TO oralab;
GRANT SELECT_CATALOG_ROLE TO oralab;
GRANT SELECT ANY DICTIONARY TO oralab;
GRANT SELECT ANY TABLE TO oralab;                          -- tables and views read by the SQL you tune
GRANT ADVISOR TO oralab;                                   -- Tuning Advisor sub-tab (Tuning Pack)
GRANT EXECUTE ON SYS.DBMS_WORKLOAD_REPOSITORY TO oralab;   -- AWR Report in SQLID History (Diagnostics Pack)

-- Plan Lock (1.3.0+):
GRANT ADMINISTER SQL MANAGEMENT OBJECT TO oralab;          -- load, change and drop SQL profiles and baselines
GRANT EXECUTE ON SYS.DBMS_SHARED_POOL TO oralab;           -- purge the cursor
GRANT CREATE JOB TO oralab;                                -- RAC only: purge on the other nodes
GRANT CREATE TABLE TO oralab;                              -- Backup in Profiles & Baselines
ALTER USER oralab QUOTA 100M ON users;                     -- the same Backup (default tablespace of oralab)

-- only if the SQL you tune uses objects of other schemas:
GRANT SELECT ANY SEQUENCE TO oralab;                       -- sequences
GRANT EXECUTE ANY PROCEDURE TO oralab;                     -- functions
```

**Note**: `DBMS_XPLAN`, `DBMS_SQLTUNE` and the other packages are executable by PUBLIC; `DBMS_WORKLOAD_REPOSITORY` is not.
The trace script is a single PL/SQL block: if any view it reads is not granted, the whole block fails to compile and nothing runs.

**Plan Lock** (1.3.0+) changes the server, so for its loads, attribute changes and drops the account also needs
ADMINISTER SQL MANAGEMENT OBJECT, for purging EXECUTE ON SYS.DBMS_SHARED_POOL, and for purging on other RAC nodes
CREATE JOB; Backup in Profiles & Baselines needs CREATE TABLE and a quota on the default tablespace. Its 1 Check step shows which of them the account has, and a grant script with only the missing ones (1.3.7+).

## WebView2 runtime requirement

OraLab draws its window with the Microsoft Edge WebView2 Runtime (111 or later). When the runtime is missing, OraLab says so at startup and exits. When it is older than 111, OraLab asks you to install the latest one and then starts anyway (1.3.7+ — parts of the window may look off).
It is built into Windows 11 and shipped to most Windows 10 machines; Windows Server often needs it installed separately.

Use Microsoft's "Evergreen Standalone Installer" (`MicrosoftEdgeWebView2RuntimeInstallerX64.exe`) from the
[official WebView2 download page](https://developer.microsoft.com/microsoft-edge/webview2/).

The WebView2 cache is kept in a `WebView2` folder next to `OraLab.exe` (from 1.0.10 — before, `%LOCALAPPDATA%\OraLab.WebView2`, which you can delete). If the exe folder is not writable, the default location is used.

## Troubleshooting and issues

Errors are written to `OraLab.log` next to the executable (the file only appears when something went wrong).

- **Bugs and questions** — open an [issue](https://github.com/Doni-Kim/oralab-release/issues).
- **Security note** — please do not attach the log or `OraLab.db` there: the log holds no passwords, but both can contain server addresses and SQL text.

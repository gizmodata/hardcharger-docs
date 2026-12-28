# Changelog

All notable changes to the Hardcharger documentation are recorded here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/). A docs release takes the version of
the Hardcharger release it describes; a documentation-only fix adds `.postN` (`2.1.1.post1`), as
the `hardcharger` Python package does. (2.1.1 below predates that rule: it fixed the 2.1.0 docs.)

## [Unreleased]

## [2.15.2.post3] - 2026-12-28

### Changed

- [JDBC](https://docs.hardcharger.gizmodata.com/clients/jdbc/#errors): what the driver says when a
  connection fails, from hardcharger-jdbc 2.7.2.
- Versions: the drivers table lists chargewire-jdbc 2.5.2 and hardcharger-jdbc 2.7.2.

## [2.15.2.post2] - 2026-12-28

### Changed

- [JDBC](https://docs.hardcharger.gizmodata.com/clients/jdbc/#errors): what the driver says about a
  server certificate it refuses, from hardcharger-jdbc 2.7.1, and the `tlsServerName` property.
- Versions: the drivers table lists chargewire-jdbc 2.5.1 and hardcharger-jdbc 2.7.1.

## [2.15.2.post1] - 2026-12-24

### Added

- [Sessions that disappear](https://docs.hardcharger.gizmodata.com/concepts/chargewire/#sessions-that-disappear):
  what the ADBC and JDBC drivers do when a statement's answer is lost together with its session.

### Changed

- Versions: the drivers table lists the current releases (chargewire-adbc 2.5.3, hardcharger-adbc
  2.7.3, chargewire-jdbc 2.5.0, hardcharger-jdbc 2.7.0, `@gizmodata/chargewire` 2.5.0, hardcharger-mcp
  2.8.0, adbc-replicate-hardcharger 2.7.0).

## [2.15.2] - 2026-12-22

### Added

- Access control: who reads the [older versions of a DuckLake table](https://docs.hardcharger.gizmodata.com/guides/access-control/#older-versions-of-a-ducklake-table-v2152)
  after it is dropped, renamed or replaced, with a tested example, and when a statement
  in an open transaction has to be run again.
- Upgrading: what an existing deployment may notice in 2.15.2.

### Changed

- Regenerate the release notes and version for Hardcharger 2.15.2. The install, Docker,
  Helm and cluster examples use 2.15.2. The protocol reference remains on Chargewire 2.7.1.

## [2.15.1] - 2026-12-15

### Added

- Linux Preview desktop installation, certificate trust and in-app updates
  for DEB and AppImage packages on x86-64-v3 and Arm64, with the baseline
  server and CLI option for older x86-64 processors.
- A Helm quickstart for three nodes sharing a DuckLake on PostgreSQL and MinIO.
- Chris Harrison contributed the [Apache Ranger guide and configuration
  reference](https://github.com/gizmodata/hardcharger-docs/pull/40), covering
  setup, policy checks, outage behavior and audit delivery.
- DuckDB startup configuration in YAML, environment variables, flags, Desktop
  and Helm, with a tested comparison of startup and live settings.
- Examples for setting the worker wait limit and reading cluster capacity.

### Changed

- Explain how to configure administrator-managed certificate trust on Linux.
- Document the one-billion-row ceiling for racing local and distributed
  execution and how each node reserves capacity to recover lost work.
- Explain the Helm quickstart volume check, recovery of retained data,
  per-pod settings and client routing to pod 0. Describe when source IP
  affinity can break a session behind a proxy.
- Document recovery on the final attempt, queue timing in SQL Monitor
  and Ranger URL checks.
- Cover compatibility changes in Hardcharger Engine 2.0.6 and
  [Lorenzo Mangani’s fix for appending rows to remote catalogs](https://github.com/gizmodata/hardcharger-engine/pull/24).
- Regenerate the configuration, SQL reference and release notes for
  Hardcharger 2.15.1. The protocol reference remains on Chargewire 2.7.1.

### Fixed

- The quickstart, upgrade commands and Kubernetes example now use version 2.15.1.
- The Desktop guide explains when an administrator password lasts for one run.
- The Ranger guide clarifies how policies apply to owners and how the server handles
  recurring or unreadable schedules.
- The generated server reference shows `--duckdb setting=value`, a per-setting
  environment variable and a YAML mapping for DuckDB startup options.

## [2.15.0.post1] - 2026-12-11

### Changed

- The homepage highlights security and distributed SQL in the tagline and links its first two feature cards to the distributed query and role-based access control guides.

## [2.15.0] - 2026-12-11

### Added

- Distributed query guide covering local clusters, deployment, planning, exchanges and writes.
- Desktop cluster setup, SQL Monitor timelines and an executable three-node example.

### Changed

- Configuration, SQL, metrics, CLI and release notes generated from Hardcharger 2.15.0. The protocol reference follows Chargewire 2.7.1.

## [2.14.1] - 2026-12-01

### Changed

- Reference regenerated from the 2.14.1 release (release notes, version).
- DuckLake: **prepared statements** are bound and planned again in the transaction that runs
  them, follow `USE` within their catalog, and are refused with "Prepare the statement again"
  when their names would resolve in another catalog.
- Bulk ingest: **the server's own catalogs** (instrumentation and logs) refuse ingests, as they
  refuse SQL writes.
- Upgrading: **Upgrading to 2.14.1**, including the known issue that `INSERT ... PIVOT` without an
  `IN` list reports no affected-row count.

## [2.14.0.post1] - 2026-11-22

### Changed

- **Hardcharger Engine.** Hardcharger 2.14 runs on
  [Hardcharger Engine](https://github.com/gizmodata/hardcharger-engine), GizmoData's performance
  fork of [DuckDB](https://duckdb.org), and the pages that describe the engine say so: the
  tagline (**Fast, secure, remote DuckDB SQL on Hardcharger Engine. Every feature included.**),
  the site and home page descriptions, the home page's banner, engine badge (with a "fork of
  DuckDB 2.0" badge linking duckdb.org), introduction, pipeline diagram and feature table, the
  performance and security models, the iOS app guide, Coming from GizmoSQL and the versions page,
  which link the engine's
  [changes and measurements](https://github.com/gizmodata/hardcharger-engine/blob/v2.0.1/docs/optimizations.md).
  DuckDB SQL, DuckDB's extensions and file format, and links to DuckDB's own documentation are
  unchanged.

## [2.14.0] - 2026-11-22

### Added

- Upgrading: **Upgrading to 2.14**. The access-control store becomes format 2.0 and the
  instrumentation store 1.1 in place; Hardcharger 2.13 and earlier refuse an upgraded
  access-control store, so back it up first and restore it to roll back. Also every behavior
  change an existing deployment meets (the password policy, own-password changes, sign-in limits,
  `catalog_access` tokens without system privileges, `current_user`, reserved names, progress
  estimates, join limits and autocomplete).
- Access control: **System Admin** (`GRANT SYSTEM ADMIN`, `SET ROLE SYSTEM ADMIN`, `RESET ROLE`),
  **account managers** (`CREATE USER`, `ALTER USER` and the other account privileges),
  **passwords** (the policy, temporary passwords with `EXPIRE`, `ALTER USER CURRENT_USER ...
  REPLACE`) and **failed sign-ins** (locks, delays, `hardcharger_login_locks()`,
  `hardcharger_clear_login_lock()`), each with examples.
- SSO: accounts with both sign-in methods. A first SSO match is linked only for a verified e-mail
  or a `sub` that is the user's name; `SET IDENTITY PROVIDER` links or replaces a link and
  `UNSET IDENTITY PROVIDER` clears it.
- Row policies and masking: the policy functions in plain SQL (`current_user`, `current_role()`,
  `is_role_active()`, `session_attribute()`) and `EXEMPT ROW POLICIES` / `EXEMPT MASKING
  POLICIES`.
- Behind a load balancer: the client address, `trusted_proxies` and `trusted_proxy_secret`.
- The audit log's new record fields; read-only web UI sessions from the sign-in page or a link;
  the desktop app's reusable local password, **Connect from this computer** and text size; the
  web UI's temporary-password prompt and System Admin badge.

### Changed

- The reference is generated from Hardcharger 2.14.0 (Chargewire 2.6.2): the configuration (the
  `login_*`, `password_*`, `trusted_proxy_secret`, `max_joined_tables` and
  `enable_sql_auto_complete` options; `session_idle_timeout` counts from the end of the last
  response, as Statement control now says too), SQL functions and settings, metrics, the release
  notes and the protocol page. The SQL reference lists the new statements.
- Example passwords have at least 12 characters, as 2.14's password policy asks.
- The CI pins follow Hardcharger 2.14.0 and Chargewire 2.6.2, and the versions page lists the
  current client releases (`chargewire-adbc` 2.5.2, ODBC 2.5.1 / 1.6.1, `hardcharger-mcp` 2.6.0,
  `adbc-replicate-hardcharger` 2.4.0).

## [2.13.4] - 2026-11-20

### Changed

- Document DuckLake inspection, maintenance and checkpoint grants, bind-time checks, cascading
  drop permissions and the administrator-only extension repository setting in Hardcharger 2.13.4.
- Update the server reference and pins to 2.13.4 and the ADBC examples to 2.7.2.
- Run the replication example with `adbc-replicate-hardcharger` 2.4.0, whose defaults use
  the current driver option names without deprecation warnings.
- Accept the platform's driver-manifest directory in the DuckDB integration examples;
  macOS uses `Library/Application Support/ADBC/Drivers` instead of Linux's `.config/adbc/drivers`.

- **ADBC option names follow the [ADBC driver style guide](https://adbc-drivers.org/building-drivers/style-guide.html)**
  (`hardcharger-adbc` 2.7.0): every page and example uses the new `hardcharger.*` keys
  (`hardcharger.query.result_partitions`, `hardcharger.ingest.parts`, `hardcharger.session.query_tag`,
  ...) instead of `adbc.chargewire.*` and `adbc.hardcharger.*`, and the Python examples name them
  through the `StatementOptions` enum. Upgrading has a new section with every old name and its new
  one; the old names still work, with a warning. The examples run against `hardcharger-adbc` 2.7.2,
  and the versions page lists it and `chargewire-adbc` 2.5.0.

## [2.13.3] - 2026-11-20

### Changed

- Install: the baseline Linux x86-64 build also has `sqlite_scanner` built in from Hardcharger
  2.13.3, so DuckLake with a SQLite catalog works on a CPU without AVX2
  ([#62](https://github.com/gizmodata/hardcharger/issues/62)).
- The reference and pins follow Hardcharger 2.13.3: the release notes, the server image and
  source the reference is generated from, the Python package in the examples, and the versions page.

## [2.13.2] - 2026-11-20

### Added

- Install: **older and virtual x86-64 CPUs**. The baseline Linux x86-64 build (Hardcharger 2.13.2,
  [#62](https://github.com/gizmodata/hardcharger/issues/62)), how the installer and the Python
  package choose it, the CPU model setting of a virtual machine, and its built-in extensions.

### Changed

- The reference and pins follow Hardcharger 2.13.2: the release notes, the server image and
  source the reference is generated from, the Python package in the examples, and the versions page.

## [2.13.1.post8] - 2026-11-19

### Changed

- **C, C++, R, Rust (ADBC):** installing the driver is one command,
  `curl https://install.adbc.gizmodata.com/hardcharger | sh` (Windows:
  `irm https://install.adbc.gizmodata.com/hardcharger.ps1 | iex`), GizmoData's ADBC driver
  installer: it downloads the latest release's library, checks it against the release's
  checksums and writes the manifest where every driver manager looks. The page shows it (tested
  in CI), its options (`ADBC_VERSION`, `--system`, `--dir`, `--uninstall`), and the example loads
  the installed driver with `driver="hardcharger"`, in place of filling in the manifest template
  by hand; the page links gizmodata.com's install page and the installer's README for every
  option. The Python package's manifest stays, for programs in that Python environment. The page
  also says the C driver manager searches the driver directories only with
  `ADBC_LOAD_FLAG_DEFAULT`, and how Go's `drivermgr` loads it by name.
- **All integrations:** the ADBC driver's install block has the installer (and a link to
  gizmodata.com's ADBC driver install page, which lists all six drivers), and the DuckDB
  `adbc_scanner` and `adbc` sections offer it in place of the Python package and its
  registration step.
- **Go:** the Go module needs no shared library or manifest; the installer is for loading the
  driver through `drivermgr`.

### Fixed

- The examples that run the Hardcharger installer against CI's release mirror (Quickstart,
  Upgrading) pass the mirror tarball's SHA-256 as `HARDCHARGER_INSTALL_SHA256`: since
  install.hardcharger.gizmodata.com's 2026-11-19 update, a mirror is checked against the GitHub
  release's `SHA256SUMS`, which a tarball built from the pinned image doesn't match. This failed
  the 2.13.1.post8 release run.

## [2.13.1.post7] - 2026-11-17

### Changed

- **All integrations, SQLMesh:** the example queries the model it built with
  `sqlmesh-hardcharger fetchdf`, as a SQLMesh user would, now that sqlmesh-hardcharger 1.1.2 exits
  cleanly after it (1.1.1 printed a "Cannot close AdbcConnection with open AdbcStatement"
  traceback after the result). The example's environment pins 1.1.2.

## [2.13.1.post6] - 2026-11-17

### Added

- **All integrations** (Clients → All integrations): every Hardcharger integration on one page,
  by category, with its example, what it needs and links to its guide, repository and package:
  the drivers (Python/Go/ADBC, ODBC, JDBC, JavaScript), the CLI, web UI and QGIS plugin, the MCP
  server and PDF Loader, dbt and SQLMesh, SQLAlchemy, SQLFrame and Ibis, adbc-replicate and dlt,
  Power BI, Grafana and Metabase, DBeaver and DuckDB's two ADBC extensions. Every code example on
  it runs in CI against a real server (37 of them); the GUI tools (Power BI, Grafana, Metabase,
  DBeaver, QGIS) get setup steps with the exact field values. The home page has a card for it
  at the top and under "Pick your client".
- Examples can run in their own Python environment (`env=NAME`, from `tests/envs/NAME.txt`), for
  integrations whose packages can't share one; CI caches the environments.

### Changed

- `scripts/verify-in-docker.sh` fetches the public Go modules over HTTPS, and over SSH only when
  the forwarded SSH agent holds a key.

## [2.13.1.post5] - 2026-11-17

### Changed

- GizmoData Cloud is the recommended way to start: the Install page opens with it (and its
  button) and lists it first, the home page shows the button above the cards, and the
  Quickstart points to the Install page for every way to run Hardcharger instead of repeating
  them (Cloud, the install page, the desktop and phone apps), so they live in one place.

### Added

- A **Home** entry at the top of the sidebar, linking to the home page.

### Removed

- Everything left from the private preview: the "during the preview" notes and token steps in
  the Quickstart, the client guides, Raspberry Pi and Versions. Every build is now the public
  site unless `DOCS_GA=false` is set explicitly.

### Fixed

- DuckLake and S3: the example's PostgreSQL and S3 ports move to 25460 and 29460, below the
  range Linux and macOS use for outgoing connections, where an outgoing connection could hold the
  port and the containers failed to start ("address already in use").

## [2.13.1.post4] - 2026-11-17

### Fixed

- The **GizmoData Cloud** links on the Install and home pages go to https://gizmodata.com/cloud.
- The home page's support section presents GizmoData Cloud as self-serve (start free, launch a
  cluster in minutes) instead of asking readers to write to sales.

## [2.13.1.post3] - 2026-11-17

### Added

- An **Install** card first on the home page, next to the Quickstart's.

## [2.13.1.post2] - 2026-11-17

### Added

- An **iOS app** card on the home page, next to the Android app's.

## [2.13.1.post1] - 2026-11-17

### Added

- An **Install** page (first under Get started): the install page, a table to choose
  between the desktop app, the one-line installer, Homebrew, Docker, Python, release downloads
  and the phone apps, the commands for each, and a link to hardcharger-install for every
  installer option.
- An **iOS app** guide (Get started): installing from the App Store, the six screens and iPad
  shortcuts, queries and files, saved servers, Share on Local Network and built-in extensions.
- App Store and Google Play buttons on the Quickstart and the app guides.

### Changed

- The Quickstart opens with the [install page](https://gizmodata.com/hardcharger/install), which
  picks the right download for the reader's computer.
- Quickstart's Installer tab links [hardcharger-install](https://github.com/gizmodata/hardcharger-install)
  for every installer option.
- Android app: it is on Google Play (was "coming soon").

## [2.13.1] - 2026-11-15

### Added

- Users, roles and grants: trigger chains under access control (a body that reads
  `REFERENCING NEW TABLE` and writes a table with its own trigger, a writer's `WITH` clause, an
  administrator's trigger fired from a user's trigger), and a section on `INSERT ... ON CONFLICT`,
  `INSERT OR IGNORE`, `INSERT OR REPLACE` and `MERGE`: the privileges each needs, including
  `SELECT` on the key columns, and their triggers. Tested examples for both.
- Read-only connections: switching with work in an open transaction is refused with
  `invalid_option_value` (a tested HTTP example); the screen that refuses a sequence moved while
  a statement is bound, and what it changes for `EXPLAIN` and unknown table functions (tested);
  and the cases known, not fixed in 2.13.1.
- Python: where the server package downloads the server from, without a token, the ghcr.io
  fallback on Linux, and `HARDCHARGER_INSTALL_SOURCE`, `HARDCHARGER_INSTALL_REGISTRY_IMAGE` and
  `HARDCHARGER_RELEASE_DOWNLOAD_URL`.

### Changed

- Web UI: the Read-only box shows the session the tab has, a refused switch leaves the session
  as it was, Upload is offered only where its session can write, and adding a connected server
  again replaces its connection.
- Row policies and masking: `MERGE` and `INSERT ... ON CONFLICT` are refused on such tables, and
  how the refusal reads.
- Regenerate the reference and release notes for Hardcharger 2.13.1 and the protocol reference
  for Chargewire 2.5.4. The client versions are unchanged from 2.13.0.
- Examples run against the published 2.13.1 server image.

## [2.13.0] - 2026-11-14

### Added

- Read-only connection guide covering CLI, drivers, HTTP and MCP, including separate
  permitted writer connections and older-server compatibility.
- Web UI read-only connection defaults and one-way editor session controls.

### Changed

- Refresh the server and CLI reference for Hardcharger 2.13.0 and the protocol
  reference for Chargewire 2.5.3.
- List the corresponding read-only-capable driver and MCP releases.
- Pin the example runners to the released Chargewire, ADBC, JDBC and JavaScript clients.

## [2.12.1] - 2026-11-14

### Changed

- Regenerate the reference and release notes for Hardcharger 2.12.1, and the Chargewire protocol
  page for specification 2.4.2: a statement without rows answers with the finished statement's
  document, and a cancellation that comes after its work is done changes nothing.
- The client versions that go with 2.12.1: `@gizmodata/chargewire` 2.3.6 and
  `@gizmodata/hardcharger` 2.4.5, `chargewire-adbc` 2.3.1 and `hardcharger-adbc` 2.5.1,
  `chargewire-jdbc` 2.3.0 and `hardcharger-jdbc` 2.5.0; the web UI bundles chargewire-js 2.3.6.
- Examples run against the published 2.12.1 server image.

## [2.12.0.post1] - 2026-11-13

### Changed

- The Python client needs Python 3.10 or newer (was 3.11), from `adbc-driver-hardcharger` 2.5.0.
- The ADBC drivers in the versions table are `chargewire-adbc` 2.3.0 and `hardcharger-adbc` 2.5.0:
  a catalog and a schema given together when connecting name that catalog's schema, and the
  Python package's floors are Python 3.10, pyarrow 16 and adbc-driver-manager 1.8.

## [2.12.0] - 2026-11-12

### Added

- Android app guide for phones and tablets: local SQL, files, resource limits, saved
  connections, TLS sharing and foreground lifecycle behavior.

### Changed

- Document the Android Play distribution's bundled extensions alongside iOS and the
  runtime-extension behavior of ordinary local Android builds.
- Regenerate the reference and release notes for Hardcharger 2.12.0.
- Verify examples and generated reference against the published 2.12.0 server image
  and matching source tag.

## [2.11.0] - 2026-11-12

### Added

- SQL Monitor sorting, start-time default and Reset sorting; query-profile duration bars,
  timing colors, slowest-first order, subtree controls, estimate-error highlights and aligned
  decimal points, with new screenshots from v2.11.0 using synthetic data.
- Access-control object lifetimes: grants and ownership follow renames, schema cascade drops
  remove descendant records, and recreated objects do not inherit old grants. Runnable
  examples cover renames, name reuse, role cleanup and catalog errors without spelling hints.
- Homebrew installation and upgrades for the server, CLI and macOS desktop app.

### Changed

- Regenerate the reference and release notes for Hardcharger 2.11.0.
- Document the web UI's recovery from a cached token revoked by Stop, Chargewire C++ 2.4.1's
  deferred options and transaction behavior, and the Python extra's ADBC 2.4.9 minimum.
- Update the driver compatibility table to Chargewire ADBC 2.2.10 and Hardcharger ADBC 2.4.9.

### Fixed

- Update the CSS selector parser to 6.1.6, resolving its parsing-complexity advisory.

## [2.10.0] - 2026-11-08

### Added

- Chargewire in one page: **A stopped server: lazy connect**: what a client does when discovery
  says `"state": "stopped"` (Chargewire 2.4, §11.2), why keep-alive test queries (`SELECT 1`,
  HikariCP's `connectionTestQuery`, SQLAlchemy's `pool_pre_ping`) start a stopped auto-resume
  cluster, what happens to connections opened before and after someone's Stop (`token_revoked`),
  and which client version does what (CLI, Python, Go, JDBC, JavaScript, ODBC, MCP, web UI), with
  a tested check that a serving server sends no `state`.
- CLI: **A stopped server** (v2.10.0): the banner and `.show` for a stopped server, the sign-in at
  the first statement, exit and Ctrl-C that never sign in, and the `hardcharger-client/<version>`
  User-Agent, with a tested example.
- Python, Go and JavaScript: **A stopped cluster**; JDBC: lazy connect, `isValid()` and pool
  settings in **A stopped cluster that resumes**; web UI: what its 2.10.0 client sends to a
  stopped server.

### Changed

- Reference regenerated from the Hardcharger 2.10.0 release (macOS arm64 tarball), its CHANGELOG
  at `v2.10.0` and the Chargewire specification 2.4.1 (the discovery `state` and lazy connect).
- Versions: the client releases that go with 2.10.0; the JavaScript examples run on
  `@gizmodata/hardcharger` 2.4.4 (`@gizmodata/chargewire` 2.3.5).
- Errors: `token_revoked` also comes from GizmoData Cloud for tokens issued before a Stop.

## [2.9.0] - 2026-11-06

### Added

- SQL formatting, query-details links, progress, tags, monitor filters and benchmark-query picker documentation.
- Per-tab connection selection in the standalone and embedded web clients.
- Operational startup settings in the server configuration reference.
- Direct bound file paths under scoped storage grants, with prepared-execution rechecks.
- TLS certificate, key and client CA renewal without restarting the server.
- JavaScript progress and execution snapshot example, and updated driver versions.

## [2.8.0] - 2026-11-05

### Added

- CLI guide: **A server that is resuming** (v2.8.0+): the wait for a stopped server that starts
  again on demand (`server_resuming`), the terminal countdown and the log lines (both as the
  2.8.0 client prints them against a stand-in auto-resume holder), Ctrl-C, `--quiet`, and
  `--resume-timeout` / `HARDCHARGER_RESUME_TIMEOUT` with a tested example; the reference lists
  the variable.
- Web UI: **A server that is resuming** (v2.8.0+): the dialog's countdown with **Stop waiting**,
  the tree's `resuming… 0:21`, and each saved connection's **Resume timeout** (600 by default, 0
  not to wait), checked against the 2.8.0 UI through a stand-in holder.
- Statement control: a session evicted as idle while it held a transaction open ends with
  `session_ended`, reason `idle_in_transaction` (v2.8.0+, hardcharger#29), with a tested example.
- Error codes: `server_resuming`, and the `idle_in_transaction` reason of `session_ended`.
- CLI guide: **GizmoData Cloud hosts** (v2.8.0+): `gizmodata.com` and the names under it (any
  case, a final dot allowed) default to port 443 with `--host`, `HARDCHARGER_HOST` or a
  `hardcharger://` URI; an explicit port or `HARDCHARGER_PORT` wins. The web UI's dialog (the port
  follows the host until typed, with a **GizmoData Cloud** hint), the desktop app's remote
  servers, and the Python, Go, JDBC and JavaScript pages say the same, with the driver versions
  that do it, and the JavaScript page a tested `parseUrl` example.
- Web UI: **The schema browser** (v2.8.0+): DuckDB's `system` catalog is no longer listed (its
  views still answer by name, with a tested example), and previewing a table of the
  instrumentation or log catalog runs in the tab's own catalog with a note.
- Versions: **Drivers**, the client releases that go with 2.8.0 (`@gizmodata/chargewire` 2.2.1,
  `@gizmodata/hardcharger` 2.3.0, `chargewire-adbc` 2.2.2, `hardcharger-adbc` 2.4.0,
  `chargewire-jdbc` 2.2.3, `hardcharger-jdbc` 2.4.1, `chargewire-odbc` 2.3.1, the Hardcharger ODBC
  Driver 1.4.1, `hardcharger-mcp` 2.4.0, `adbc-replicate-hardcharger` 2.3.1).

### Changed

- Web UI: the dialog is **Add a Hardcharger server** (v2.8.0+), refusing an address that isn't a
  Hardcharger server (GizmoSQL or other Flight SQL servers) and saying so; its screenshot is
  retaken from the 2.8.0 UI. The desktop app's Remote servers section names it too.
- CLI guide, web UI and concepts: after losing a session that may have held a transaction open,
  or had run `USE`, `SET`, `RESET` or `PRAGMA`, the CLI and the web UI don't run the statement
  again and say why (v2.8.0+); the CLI signs in again after a server restart. The concepts page
  no longer says the drivers already refused inside a transaction: the releases alongside 2.8.0
  do, after `USE`, `SET`, `RESET` and `PRAGMA` too.
- CLI guide: the ADBC driver's and the ODBC driver's resume timeouts next to JDBC's and
  JavaScript's; `HARDCHARGER_RESULT_PARTITIONS` that isn't a whole number is an error (v2.8.0+).
- The JavaScript examples run on `@gizmodata/hardcharger` 2.3.0 (`@gizmodata/chargewire` 2.2.1), which
  waits for a resuming server (`resumeTimeout`, `onResuming`), types `idle_in_transaction`, never
  runs a request again on a replacement session when a transaction may have been open or SQL
  changed the session's settings (`USE`, `SET`, `RESET`, `PRAGMA`), and connects a `hardcharger://`
  URL with no port and a GizmoData Cloud host to port 443.
- JDBC: **A stopped cluster that resumes**: `hardcharger-jdbc` 2.3.0 (`chargewire-jdbc` 2.2.0) waits
  for a GizmoData Cloud cluster with auto-resume while it starts (`server_resuming`), with
  `resumeTimeout` in the properties table and the 30 s minimum wait on `networkTimeout`'s row.
- The Chargewire protocol reference is Chargewire 2.2.3's (§11.2 Resuming, `server_resuming`).
- The reference is regenerated from the published Hardcharger 2.8.0 binaries: the version, the
  release notes and the CLI help (`--resume-timeout`, port 443 for a GizmoData Cloud host).

### Fixed

- JDBC properties: `ipcCompression`'s default is `auto` and `resultPartitions`' is `32`, as in the
  driver; the table said `none` and `8`.
- Web UI: `hardcharger ui` opens without a sign-in on **No servers yet** and an **Add a
  Hardcharger server** button, not on the dialog itself as the 2.7.0 page said.

## [2.7.0] - 2026-11-04

### Added

- Access control (v2.7.0+): **Types** (`CREATE TYPE` and `DROP TYPE` on a schema, the names a
  user's type may not take, and why a type in use can't be dropped or replaced; issue #18) and
  **Triggers** (`CREATE TRIGGER` and `DROP TRIGGER`, the owner's rights in a trigger's body, and
  the two cases that refuse a write; issue #17), with tested examples.
- Statement control (v2.7.0+): **Idle sessions** and **Idle in a transaction**
  (`idle_in_transaction_session_timeout`, as a startup option and with `SET
  hardcharger.idle_in_transaction_session_timeout`; what keeps a session alive; issue #26).
- CLI guide: **Geometry and binary values** (GEOMETRY as WKT, BLOB as `\xHH`; issue #22).
- Access control (v2.7.0+), each with a tested example: **Table functions** (`GRANT EXECUTE ON
  TABLE FUNCTION name (PATH ARGUMENT n, ...)`: an extension's table function opened to a role,
  its path arguments checked through the storage privileges; issue #24) and **Nested schemas**
  (what a grant on a nested schema or its parent covers, `CREATE SCHEMA` on a schema for the
  schemas nested in it, how names are read, and how listings and metadata name a nested schema;
  issue #19). The SQL reference lists both statements.
- Web UI (v2.7.0+): **Other servers** (the servers list in the schema browser, the three locks,
  the one-page **Add a server** dialog with a screenshot (saved connections, host and port with
  pasted URIs, a scoped token as user `token`'s password, Use TLS and Trust this server's
  certificate, the query timeout, Remember password in the desktop app only), tabs bound to a
  server, the relay under `/ui/v1/remotes` and the `web_ui_remote_servers` option, with a tested
  YAML example) and **The UI on its own**
  (`hardcharger ui`, with tested examples), plus the storage table's new rows.
- Desktop app: the workspace without the local server, **Settings › Remote servers** (the
  dialog's Host, Port, Use TLS and Trust fields), and Remember password in the keychain.
- CLI guide and reference: `hardcharger ui`, with tested examples of its address line and of
  the plain-HTTP refusal; the reference's help listing is regenerated from the client.

### Changed

- The configuration reference is regenerated from the server: `web_ui_remote_servers`.
- Desktop app: quitting from the Dock, a logout or a shutdown stops the server too, a crash
  or forced quit of the app no longer leaves it running, and a server a previous run left
  behind is named on the Local server page with **Stop it** (v2.7.0+,
  [hardcharger#28](https://github.com/gizmodata/hardcharger/issues/28)). Configuration
  reference: `stop_on_stdin_close`, regenerated.

## [2.6.0] - 2026-11-04

### Added

- Access control: **Checking a credential without the server**, the guide section for
  `hardcharger-server --verify-credentials` (v2.6.0+), with a tested example, and the flag's row
  in the configuration reference.

### Changed

- Reference pages regenerated from Hardcharger 2.6.0.

## [2.5.0] - 2026-11-03

### Added

- Access control (v2.5.0+), each with a tested example: **Macros** (the `CREATE MACRO` and
  `DROP MACRO` privileges on a schema or catalog), **Sequences** (`USAGE`, `CREATE SEQUENCE`,
  `DROP SEQUENCE`), **Maintenance** (`MAINTAIN`: `ANALYZE` and `VACUUM` of a table) and
  **Comments** (what `COMMENT ON` needs for each kind of object).
- Web UI: **Geometry and maps** (v2.5.0+): `GEOMETRY` values as WKT, the results' **Map** view
  (how each coordinate reference system is drawn, the bundled basemap, no off-origin requests),
  the cell inspector's map and GeoJSON, with a screenshot from the 2.5.0 release. Also the
  `?sign_in=browser` link that starts a browser sign-in by itself.

### Changed

- The reference is regenerated from Hardcharger 2.5.0: the version in the header and on the
  Versions page, the 2.5.0 release notes, and the Chargewire protocol page's status line
  (Chargewire 2.0.2; protocol version 1 is unchanged).

## [2.4.1] - 2026-10-30

### Changed

- The reference is regenerated from Hardcharger 2.4.1: the version in the header and on the
  Versions page, the release notes for 2.4.0 and 2.4.1, and the Chargewire protocol page's status
  line (the specification now carries Chargewire's release version, 2.0.1; protocol version 1 is
  unchanged).

### Added

- Access control: **Users and roles from init SQL** (v2.4.0+): creating users and roles and
  granting from the server's init SQL, written to run again at every start, with a tested
  example. The configuration guide points to it.

## [2.3.0] - 2026-10-29

### Changed

- The docs use the protocol's new name, Chargewire, throughout: `/chargewire/v1` paths,
  `Chargewire-*` headers, `urn:chargewire:error:*` error types, `chargewire://` URIs,
  `adbc.chargewire.*` options, the `@gizmodata/chargewire` JavaScript client and the Chargewire
  JDBC classes, all checked against the renamed server and drivers. The pages "Chargewire in one
  page" (`/concepts/chargewire/`) and "Chargewire protocol" (`/reference/chargewire-protocol/`)
  moved, and their old addresses forward to them. The reference (protocol page, release notes,
  configuration) is regenerated from the renamed sources.
- The browser check opens each moved page's old address in Chromium and WebKit and fails unless
  it forwards to a page of the site; the GA build check accepts the forwarding pages' `noindex`.

### Added

- Upgrading: **Upgrading from 2.2**: drivers from before the rename keep working with the new
  server (without column defaults) and the new drivers with 2.2 servers, earlier connection
  strings keep working, the new SSO redirect URI to register before upgrading, ODBC DSNs that
  name the generic driver, and proxies that route by path. The SSO guide points to it.

### Fixed

- CI clones the public source repositories anonymously and needs no deploy keys.

## [2.2.0] - 2026-10-28

Documents Hardcharger 2.2.0.

### Added

- Users, roles and grants: the storage privileges (`READ` / `WRITE OBJECT STORAGE`, `READ` /
  `WRITE HTTP`, and `READ` / `WRITE FILESYSTEM` now for the server's own files only), granting
  them `ON LOCATION`, how paths are compared and what is refused, DuckLake storage being
  DuckLake's, and what upgrading from 2.1 does to existing `READ` / `WRITE FILESYSTEM` grants.
  The security model says the same in brief, and that `duckdb_databases().path` is the
  administrator's.

### Changed

- Users, roles and grants: `ALL [PRIVILEGES]` on a schema or catalog includes its DDL privileges.
- Catalog access rules and Coming from GizmoSQL: an administrator's token with rules no longer
  changes server-wide settings (`SET GLOBAL`); it keeps `CHECKPOINT`.
- Release notes and the server version (the header and Versions page) are regenerated for 2.2.0.

## [2.1.2] - 2026-10-27

Documents Hardcharger 2.1.2.

### Added

- Desktop app guide: in-app updates (the header badge, release notes, download and restart,
  skipping a version, the automatic-check and release-candidate settings, signature checks),
  the one-time install of 2.1.2 from 2.1.0 or 2.1.1, and the move to the final app identifier.
- Desktop app guide: the menu bar and tray icon's running and stopped dot, and menu items that
  apply only to the server's current state.

### Changed

- Describe Hardcharger 2.1.2 in the header and Versions page, and add its release notes.
- Link the desktop build instructions on `main` instead of the retired desktop branch.

## [2.1.1.post1] - 2026-10-27

Documents Hardcharger 2.1.1.

### Changed

- Describe Hardcharger 2.1.1 in the header and Versions page, and add its release notes.

### Added

- DuckLake and S3 guide: tables with many partition files, the open-file limit 2.1.1 raises at
  startup, the setting for earlier versions, and compaction.

## [2.1.1] - 2026-10-27

### Fixed

- Show Hardcharger 2.1.0 in the header and Versions page, using metadata generated from
  the server instead of a separate hard-coded version.
- Refresh the Desktop dashboard and web UI screenshots from v2.1.0, including SQL Monitor
  and Server Configuration, with a normal-size Desktop window and current release labels.

## [2.1.0] - 2026-10-26

### Added

- Document per-message ingest allocation limits and name-based append column binding.
- Regenerate the configuration, SQL functions, settings and release notes from v2.1.0;
  enable instrumentation while describing its administrator-only table functions.

- Describe query step elapsed times, compact same-day end timestamps, live and missing
  timings, plus the macOS Window menu's workspace/inspector list.
- Explain workspace session cleanup on native close, transaction confirmation, and
  the separate lifetimes of the dashboard, workspace and query inspectors.
- SQL Monitor guide explains the bordered, scrollable SQL text and Copy SQL button.
- Desktop guide covers copyable connection examples, TLS detection, client credentials
  and CA certificates, plus the About screen's documentation link.
- v2.1.0+ desktop app guide, package selection in the quickstart, and SQL Editor guides
  for SQL Monitor and Server Configuration, linked from the home page and sidebar.
- Desktop dashboard design-preview screenshots and real SQL Monitor / Server Configuration
  captures from temporary servers with synthetic data, in light and dark themes.

### Changed

- Document v2.1.0+ native runtime extensions, automatic installation/loading matching
  GizmoSQL, custom repositories, offline caches, iOS built-ins and upstream DuckLake
  metadata-format behavior. Record Python/server version alignment and `.postN` fixes.

- Retire the pre-2.0 ban on version-availability notes so readers can distinguish v2.1.0+
  features from their installed 2.0 server. No generated reference pages are changed.

## [2.0.1] - 2026-10-22

### Fixed

- Document the published `@gizmodata/hardcharger` npm package, its installation and Node.js
  requirement, and remove the JavaScript preview labels and source-build instructions.
- Use the Hardcharger JavaScript driver for the first-query example, including session cleanup.
- Run JavaScript examples against the npm package pinned in the lockfile instead of building
  unpublished driver tarballs in CI.

## [2.0.0] - 2026-10-21

- Refresh every Web UI screenshot from the signed 2.0.0 release test artifacts, including sign-in, SQL results, saved queries, API requests and Excel uploads.

### Fixed

- Match the CLI's current TLS hint and explain that password credentials cannot inspect a
  scoped token's expired session because the credentials have different authority.

### Added

- **GA preparation.** One switch, `DOCS_GA` (`src/components/ga.ts`), chooses between the private
  preview and the public site: with it there is no preview banner or `noindex`, the `<Preview>`
  MDX blocks are left out and the `<Ga>` blocks shown (the quickstart's installer, image, binaries
  and `pip install hardcharger` without a token, the Python and Go drivers from PyPI and the Go
  proxy, the JDBC jar from the release, the JavaScript client's note without "internal", the
  Raspberry Pi guide, and the Versions page and the header badge saying 2.0.0 instead of
  2.0.0-rc.1 from main), `scripts/verify_examples.py` runs the tested blocks of the side that is
  built, and lychee checks `github.com/gizmodata/` links. `public/CNAME` names
  `docs.hardcharger.gizmodata.com`, whose DNS points at GitHub Pages. Both workflows read the
  repository variable `DOCS_GA` (`DOCS_INDEXABLE` is gone); **docs** also takes it as the `ga`
  input of a run started by hand, builds the public site on every push and fails if anything of
  the preview is left in it (`scripts/check_ga_build.py`, which fails on a preview build). The
  README's GA checklist has the flip-day steps. Merged: `docs/web-ui-parity`, `docs/ui-upload`,
  `docs/tpch-fair-use` and `docs/home-sidebar`.

### Changed

- Document connection profiles and their driver manifest, Python 3.11 minimum, and the native
  library build. Test examples with the 2.0 driver on main instead of the old internal RC pin.
- Refresh release notes from the tested f43b705 server, including ADBC images and Web UI fixes.
- Regenerated the reference from the Hardcharger 2.0.0 candidate and Chargewire 1.0.1:
  configuration and CLI help, SQL functions, metrics, protocol and release notes.
- Hardcharger 2.0.0-rc.1 (main feaa5d39, chargewire e38b28e): the reference is regenerated from the
  `:main` image (2.0.0-rc.1): the release notes' `[2.0.0-rc.1]` section, the Chargewire 1.0.0
  specification, the CLI's `--licenses`, the sensitive-path and instrumentation options' new
  wording, and the access-control introspection functions (`hardcharger_grants()`,
  `hardcharger_role_members()`, `hardcharger_roles()`, `hardcharger_users()`,
  `hardcharger_policies()`, `hardcharger_effective_privileges()`), each described in the SQL
  reference. The docs that rc.1 made wrong are corrected, each checked against an rc.1 server:
  the browser sign-in, Chargewire 1.0, API page, instrumentation id and sensitive-path guard pages
  (from `docs/oauth-in-protocol`, `spec/v1.0`, `docs/ui-api-page`, `docs/instrumentation-ids` and
  `docs/sensitive-paths-fs-layer`) and the no-version-history check (`docs/no-version-history`)
  are merged; instrumentation no longer goes to DuckLake (a DuckLake `instrumentation_catalog`
  stops the server; the DuckLake guide keeps catalog logs only); `HARDCHARGER_CURRENT_SESSION()`
  is the `s_...` session id; discovery lists `openapi`; a blocked file read is a DuckDB
  `Permission Error` with the statement's position; `.tables` lists
  `hardcharger_information_schema`; a statement that meets a killed session says it wasn't run
  again; the Versions page names 2.0.0-rc.1 and release candidates. Access control: "Seeing
  grants" shows the introspection functions and the SQL standard's privilege views, with a tested
  `hardcharger_effective_privileges()` example. CI builds the Python driver from the release that
  speaks Chargewire 1.0 (`internal-0.1.0rc1`), since hardcharger-adbc main still commits a
  partitioned ingest the draft way.
- Instrumentation: the records are written in the background, in batches, so they appear a moment
  after a statement ends; the guide says so, and its examples (and statement control's query-tag
  example) wait for their row before reading it. Release run 39454484457 read
  `execution_details` before the row was there.
- The Hardcharger™ logo: the header shows the bull-head lockup (light and dark versions, it
  replaces the title text), the favicon is the bull head (SVG, with an ICO and an Apple touch
  icon), and the social card is the brand kit's 1200x630 share image. `scripts/brand_images.mjs`,
  which drew the old favicon and card, is gone. The GizmoData™ logo stays in the footer.
- The hero banners (the home page, Python and Go, JDBC, JavaScript, the CLI, and the README's)
  show the full charging bull in place of GizmoData's hexagon mark, with the same text and
  layout: the brand kit's mascot, cropped, 480 px wide, as WebP
  (`src/assets/brand/hardcharger-mascot.webp`), which `scripts/banner.py` now draws too. The
  Chargewire banners keep GizmoData's mark.
- Browser sign-in is part of Chargewire now (`oauth_browser`, on the server's own port): the SSO
  guide describes the new flow (create a flow, sign in in the browser, collect the token once
  with the poll secret; PKCE, state and nonce with the provider), says plainly that operators
  must re-register the redirect URI as `<oauth_base_url>/chargewire/v1/auth/oauth/callback`, and drops
  the separate port (31339), `oauth_port`, `oauth_disable_tls`, the `/oauth/...` routes and the
  CLI's `--oauth-port`/`--oauth-base-url` (`HARDCHARGER_OAUTH_PORT`, `HARDCHARGER_OAUTH_BASE_URL`).
  New options `oauth_provider_name` and `oauth_max_flows`; `oauth_base_url` is the server's public
  URL. The tested example checks discovery (`auth.oauth_browser`) and a new flow's authorize URL.
  The web UI page shows its "Sign in with ..." button, the JDBC page `authType=oauth_browser`
  (alias `external`), the error reference `flow_not_found`, `invalid_return_to` and a failed
  sign-in's codes, and the migration page the removed 1.x options. The configuration reference's
  browser sign-in group, the CLI help and the protocol page's §3.1, §4.3, §9.7 and §11 are
  regenerated from the new server and spec.
- No version history in the docs: "New in" notes, "from 0.3.0" and "0.2.0 has" asides are gone, the Versions page says which version the docs describe and how versions work, and CI fails on such phrasing (`scripts/check_no_version_history.py`; the release notes are exempt).

### Added

- Web UI guide: **The API page** (the server's Chargewire API in Swagger UI; Try it out runs as
  the signed-in user, sends the token to the page's own origin only, offers Arrow answers as a
  download), with a dark screenshot, and the CSP table's reasons now name Swagger UI. Chargewire
  page: **The API description** (`GET /chargewire/v1/openapi.json`, OpenAPI 3.1, listed in discovery
  as capability `openapi` and `links.openapi`), with a tested example.
- Instrumentation guide: **Statement and execution ids**, how `sql_statements` and
  `sql_executions` key rows by the Chargewire ids clients hold (`q_...` for a statement and its
  execution, `q_....N` for the statements of a one-request script, `p_...` for a prepared
  statement with an execution per request), the same ids in the query log, and what startup
  says about a table with UUID ids; with a tested example (a statement found by the id
  `hardcharger_active_connections()` shows). Coming from GizmoSQL: the UUID columns' row.
- Web UI guide, the editor's full behavior (Hardcharger feat/ui-portal-parity): tabs with their
  own sessions, Run all, transactions, the grid, the schema browser and autocomplete, saved
  queries, Run as, every download format, resizing, the help, phone-sized screens; a section on
  sessions and transactions (the session idle timeout, tested: `--session-idle-timeout 3600`
  shows as the session document's `idle_timeout_s`) and a table of what the page keeps in the
  browser. Fresh screenshots (the editor with tabs and a selection, saved queries with the
  Download menu). The page's 18 examples pass against a server that embeds the UI (main
  7a8c72f8); a changed expected value fails, as it should.
- Web UI: **Upload data** (hardcharger `feat/ui-upload`): what it reads (CSV, TSV, Excel
  .xlsx/.xls/.xlsb, Parquet, JSON lines and arrays, Arrow IPC) and which formats stream or are read
  whole (with their limits), the dialog's fields and its create / append (columns matched by name) /
  replace modes, CSV and Excel detection (delimiter, header row, encodings, the 1904 date system,
  formulas' saved values, error cells, empty rows, merged ranges), **Preview & column types**, the
  one-transaction upload (cancel and failures leave the table unchanged), the privileges it needs
  under access control, and a dark-theme screenshot. The Content-Security-Policy section names the
  upload's worker and Parquet reader. The page no longer says which release brought the UI.
- Hardcharger 0.3.0 (main 5983a6a, chargewire a8d762a): the reference is regenerated from the
  `:main` image (`sha-5983a6a`), and the release notes show the `[0.3.0]` section. New:
  - Error codes: `invalid_token` reasons (`token_expired`, `token_revoked`, `credentials_changed`,
    `principal_dropped`; none for a token the server can't verify as its own), `token_revoked` among
    the `session_ended` reasons, and a scoped token's session ending when the token expires, with
    tested examples (a dropped scoped token, a forged signature, an expired scoped token).
  - The CLI page: what the client prints when the server stops accepting its sign-in (tested with a
    password changed mid-script) and when an administrator ends its session (tested with
    `KILL SESSION`: a new session, the statement that met the kill fails).
  - TLS guide: the CLI's messages for a revoked client certificate and for a server that requires
    one (both tested).
  - Plain HTTP: preparing never runs the statement, and a prepared `INSERT … RETURNING` describes its
    rows (tested: the schema, and no row written).
  - SQL reference: the CLI prints HUGEINT/UHUGEINT exactly with `SET SESSION
    arrow_lossless_conversion = true` (tested).
  - Quickstart: the Windows zips and MSIs (the PowerShell lines hardcharger's Windows CI runs).
  - Versions: the docs describe 0.3.0, and the page lists what 0.3.0 has and 0.2.0 doesn't; "the
    release after 0.2.0" is 0.3.0 everywhere (CLI, TLS, Docker, Raspberry Pi, quickstart, upgrading).
- Hardcharger integration/batch-1 (eb289605): `CREATE VIEW` needs `SELECT` on what
  the view reads (tested refusal), views made by a `catalog_access` token get no owner, a statement
  that has failed when the server answers is an error response (never `200` with a `failed`
  document), lingering close (a resent upload's answer arrives), and CORS with credentials for
  cross-origin certificate sign-in (`cors_origins` plus `--mtls-require-client-cert=false`, tested).
- Hardcharger™ and GizmoData™ (pending trademarks; ™, never ®): the site title and header
  wordmark, the home page hero, banner and social card, the first prose mention on every page
  (`src/middleware.ts`; never in code, CLI output or headings), each page's `<title>` and
  description metadata (Starlight route middleware), the "by GizmoData" links, and a footer line:
  "Hardcharger™ and GizmoData™ are trademarks of GizmoData LLC."
- TLS guide: certificate sign-in, tested end to end in Python, the CLI, Java and curl: the
  `client_certificate` grant, `--mtls-certificate-sign-in`, `--mtls-admin-identities`, the e-mail
  SAN default and how identities match (URI identities exactly, e-mail and CN ignoring ASCII case),
  certificate-bound tokens (`certificate_mismatch`), CRLs (a revoked certificate refused at the
  handshake, reloads, `nextUpdate`), audit records and rate limits.
- Users, roles and grants: certificate users under access control (`CREATE USER "joe@example.com"`,
  no password), and "What users can see": metadata follows privileges table by table, `DESCRIBE`
  of a table without a privilege (or with only some columns) is refused.
- SQL reference: HUGEINT and UHUGEINT values past 38 digits fail with a conversion error; `CAST` to
  `VARCHAR`, or `SET SESSION arrow_lossless_conversion = true` and decode the 16-byte values.
- Error codes: the certificate codes, `unsupported_grant_type`, the partitioned-upload codes, and
  the `session_ended` reasons, with a tested example of when a client sees `invalid_token` and when
  `session_ended`.
- Statement control: a stop during an upload aborts it and rolls it back.
- `rbac_mtls` example profile, and a certificate with an e-mail SAN in the test certificates.
- Users, roles and grants: a DuckDB file as the access-control store, for development or a server
  that will only ever run one replica (PostgreSQL for production and for several replicas), with
  tested examples (the administrator refused reading it, a second server on the file stopped) and
  the `rbac_duckdb` example profile. Security model: the server's own files (the store, the
  database, instrumentation and log files) out of reach of SQL for everyone, and the one limit: an
  extension with file I/O of its own, such as `sqlite_scanner`, is refused only a path written out
  in the statement (a computed one finds no SQLite database). Configuration reference regenerated
  (`rbac_store_uri`).
- Web UI (`guides/web-ui`): the server's built-in browser UI at `/ui` (`--web-ui`,
  `HARDCHARGER_WEB_UI`, `web_ui: true`), how it signs in, and how it behaves with TLS, mutual
  TLS and certificate sign-in, its Content-Security-Policy, and access control. Linked from the
  sidebar and the landing page, with screenshots; its 16 examples run against the `:main` image,
  which embeds the UI.

### Changed

- Chargewire 1.0.0 (chargewire spec/v1.0, a828247, on the browser sign-in spec; outputs captured from
  a Hardcharger server built from its spec/v1.0, b4c813b2): the protocol page is the 1.0.0
  specification in full, §4.3 included (its description no longer says draft), and the rest of
  the reference is regenerated from that server and its CHANGELOG (the release notes' Unreleased
  section, `result_retention_seconds`, the metrics options' descriptions, the introspection
  functions). Plain HTTP: discovery without `result_retention` (retention is core) and with
  `ipc_compression_lz4_frame`; the session document's `duckdb_arrow_lossless_conversion` (was
  `arrow_lossless_conversion`; DuckDB's SQL setting keeps its name) and `transaction`; a bad option
  fails `POST /sessions`; new tested sections for `PATCH` (every option plus `errors`), a statement
  cancelled by its timeout while the submission waits (`409 statement_timeout`), and server-info's
  keys (`server_read_only`, `duckdb_version`, `hardcharger_instance_id`,
  `hardcharger_access_control`). Bulk ingest: the commit takes `{"part_count": n}`, and the ingest
  document (tested). Error codes: `certificate_required`, `statement_not_found` for a forgotten
  statement, `partition_not_found`, `not_found` for endpoints only, `statement_cancelled` and
  `statement_timeout` at `409`, `execution_error` at `422`, `internal_error` at `500`, the
  cancelled-at-submit problem document, codes clients make up (`client_*`), unknown codes by status,
  and which `invalid_token`/`session_ended` reasons a client signs in again after. Chargewire in one
  page: `retained` (a server may decline), both split-result headers, `result_locations`, and the
  error statuses. Statement control: `Chargewire-Query-Tag`'s ASCII and 4,096-byte rule (tested).
- Security model: the sensitive-path guard as Hardcharger 2.0.0-rc.1 has it (hardcharger branch
  `fix/sensitive-paths-in-fs-layer`): checked in DuckDB's file system, so computed paths,
  `query('…')`, macros, views and prepared parameters are covered and literals are no longer
  refused; globs from above leave protected matches out; the sqlite_scanner plan-time check; and
  the two limits (startup and init SQL, `postgres_scanner`'s libpq). The configuration reference's
  new `block_sensitive_paths` / `sensitive_paths` wording comes with the next regeneration.
- The home page shows the sidebar (the table of contents) and "On this page", like every other page,
  and on a phone the menu button: it used Starlight's `splash` template, which has neither, so the
  contents appeared only after opening a section.
- Benchmark results follow the TPC's fair-use policy: the runs are described as derived from
  TPC-H ("the 22 queries derived from TPC-H, SF10", "TPC-H-derived data"), never as TPC-H
  results. The benchmarks page says how the runs deviate from the specification and carries the
  disclaimer (derived from the TPC-H benchmark, not an official TPC-H result and not comparable
  to published TPC-H results; TPC-H™ a trademark of the Transaction Processing Performance
  Council), as do the home page under its results table and the performance model and bulk
  ingest pages (a footnote). The benchmarks page's SF10 section is now "Queries derived from
  TPC-H at SF10, on one machine". The release notes follow when they are regenerated from
  hardcharger's changelog, which has the same change.
- The CLI uses TLS by default (Hardcharger feat/cli-tls-default): every CLI example against a
  plain-HTTP server says `--tls=false`; the CLI page shows the hint a TLS connection to a
  plain-HTTP server prints, and its option table, the GizmoSQL mapping and the Docker guide say
  what changed. The DuckDB-store and `CREATE VIEW` examples, written before it, say `--tls=false`
  too.
- The CLI page's URI row follows the client's new URIs (Hardcharger fix/cli-uri-tls): the ADBC
  driver's `hardcharger://HOST[:PORT][/PREFIX][?tls=false]`, HTTPS unless `?tls=false`, with the
  user and the other settings as flags; `.connect URI [USER [PASSWORD]]`.
- The JavaScript page (and the landing page's client card) use `@gizmodata/hardcharger`
  (gizmodata/hardcharger-js): `import { connect } from '@gizmodata/hardcharger'` with
  `hardcharger://` URLs, a URL table, and `authType: 'client_certificate'` (or `'mtls'`);
  `@gizmodata/chargewire` stays named as the generic client for any Chargewire server. CI builds
  hardcharger-js on the chargewire-js tarball it already builds (new secret
  `DEPLOY_KEY_HARDCHARGER_JS`, a read-only deploy key of gizmodata/hardcharger-js) and runs the
  page's examples with it.
- CI uses no personal token: the server and the CLI come from `ghcr.io/gizmodata/hardcharger:main`
  (pulled with `GITHUB_TOKEN`), and the internal repositories are read with one read-only deploy
  key each (`DEPLOY_KEY_*` secrets). Examples that download a release run against a release
  mirror made from that image, with the real installer and the real Python package.
- The docs follow Hardcharger's main (bced775): the version reads `0.2.0` everywhere,
  `max_queued_statements` reports `-1`, the CLI keeps color to terminals (and honours `NO_COLOR`),
  shows the server's reason for a refused sign-in and takes comments anywhere in a script, the
  Python driver raises DB-API's own exception classes, the CLI reads large results in 8
  partitions by default, and partitioned uploads (Chargewire §8.3) are documented and run over
  plain HTTP. Benchmarks and the landing page carry the new load numbers.
- Output comparisons are exact again (no color codes are stripped outside the interactive
  shell), and `console` commands may span lines with open quotes or loops.
- The docs follow Hardcharger's main (5178d26) and chargewire's (982a58c): the reference lists the
  seven `mtls_*` options and `--auth-type mtls`; the drivers read results in 8 partitions and send
  large loads in 8 parts by default (Python, JDBC); Linux builds after 0.2.0 need glibc 2.28;
  DuckLake, PostgreSQL and S3 are built in (no `INSTALL`); a restricted administrator reads none of
  the server's own catalogs. The versions page lists what `main` has and 0.2.0 doesn't.
- Coming from GizmoSQL: access control is described as new in Hardcharger (no store or options to
  migrate).
- CI: the Maven cache is keyed on the cloned JDBC poms (`actions/cache`; setup-java searched only the
  workspace), and the examples get setup-go's Go, Node and Java on their PATH (they had the runner
  image's older Go, which can't build the driver's module).
- `scripts/verify-in-docker.sh` works from a git worktree.
- release: a run waits for the one before it instead of cancelling it (a deploy is never cut
  off), and docs.yml's concurrency group no longer equals release's when release calls it (a
  called workflow sharing its caller's group deadlocks). The README says the preview appears
  after the first successful release run.
- 184 runnable examples (all passing locally against `ghcr.io/gizmodata/hardcharger:main` at sha-5983a6a).

## [0.1.0] - 2026-10-17

The first private preview of the Hardcharger documentation.

### Added

- 37 pages on Astro Starlight: get started (quickstart, a first query in six languages, coming
  from GizmoSQL), concepts (Chargewire, security model, performance model), 18 guides, 7 client
  pages, the reference and the benchmarks.
- GizmoData branding: the README banners' dark card, the hex logo, the orange-to-blue gradient,
  a "Built by GizmoData" footer, and a private-preview banner with `noindex`.
- 134 runnable examples, each run in CI against a real hardcharger-server from Hardcharger's main
  branch with the real clients (`scripts/verify_examples.py`); missing prerequisites fail the run.
- A reference generated from the server and its repositories (`scripts/gen_reference.py`): server
  options, SQL settings and functions, metrics, CLI help, release notes, the Chargewire spec. CI
  fails when it drifts.
- Link checks (internal at build time, external with lychee), and a Chromium and WebKit check of
  every page in light and dark mode at desktop and phone width.
- CI (`docs.yml`) and a release workflow that deploys the private GitHub Pages preview after
  every check passes on the tagged commit.

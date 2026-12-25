# Changelog

All notable changes to PerkBridge Connect. Versions follow
[Semantic Versioning](https://semver.org/).

## [1.5.0-rc.1] - 2026-12-25

First release candidate of 1.5.0. Collects every change since 1.4.0-rc.2.

### Added

- PerkBridge Time Machine at `/tm/`: datasets (CSV import or copy from an MT5 account), venue profiles, back-tests of library strategies and external programs, trades on the chart, report, compare, cost stress test, strategy log. Needs the `backtest` licence feature and a server tagged `backtest=allowed`.
- Back-test data gaps: listed by cause before a run, with trading hours from an account, holiday marks, copy or import of missing ranges, and Run anyway.
- Validation of the simulation against an MT5 account's history or a Strategy Tester report.
- Optimisation: grid, random and genetic search, walk-forward cycles, Use these settings.
- Criteria per bar for strategies, in Time Machine and as Criteria lanes in Edge Lab.
- Edge Lab in Chart: Python indicators (edges) with editor, live preview, tests, multi-file edges, revision history, replay over a range, sharing, and an optional AI assistant that proposes changes as a diff.
- Deploy as strategy from an edge, a Strategies page and account tab in Chart, and a strategy Activity tab.
- Chart Statistics page: breakdowns, R figures, MFE/MAE, news impact, correlations, exit what-if, ZIP export and PDF report.
- Chart: orders placed and modified by dragging on the chart, hand drawing tools, Measure tool, Calendar page, Protect position panel, configurable bar width, add accounts and symbols from Chart.
- MT5 Expert Advisors in the strategy library: upload, per-server switch, deploy to the account's terminal, dry run and live, logs, metrics, alerts, change version.
- Exact risk for MT5 orders in the Chart ticket, the Connect New order form, Embedded risk accounts and strategies.
- Market holiday list per account and the Holiday closes only market-close choice.
- Exchange holiday calendars: upload under Administration › Calendar › Market holidays, download the calendars PerkBridge publishes, attach to accounts.
- Stale price feed detection for MT5 accounts: `FEED_STALE` alert, Health card, account banner, Chart badge, Cockpit filter, and an Observe only / Refuse switch per account.
- Fleet Cockpit Load page and strategy Trading API alerts.
- Stages and zones for servers: stage rule, automatic placement on create, standby in another zone.
- User-written connectors in Python and Go, with demo check, live approval, connector logs and account switch to a new version, and PerkBridge's own connector list. Needs the `venue_custom` licence feature.
- Licence features `backtest`, `venue_custom` and `chart_indicators_unlimited`; a per-user edge limit from the licence.
- `nile-install cleanup` with a sized plan and schedule, and automatic disk cleanup set from a server's Health card.
- An alert for every trading hold; `SWITCH_STUCK` explains a switch stuck reconciling.

### Changed

- Indicators in Chart are now called edges, in Edge Lab.
- Administration › Economic calendar is now Administration › Calendar.
- `money` and `percent_balance` stops convert with the loss tick value and take profits with the profit tick value; levels can move on cross-currency symbols, including protections of open positions.
- The daily and per-minute order limits count only orders that open a position.
- Slack, Telegram and email alerts are formatted more clearly.
- An order that expires unsent says what held it back.
- Old pre-upgrade and manual backups are pruned; answered read-only polling commands are purged after 7 days.
- The price-history RAM disk default is 512 MiB.
- Run setup again turns on back-tests in an existing server's policy.
- The Python strategy runtime pins `perkbridge-connect` 1.14.0.
- PostgreSQL in Compose mode now runs in `nile/postgres` (PostgreSQL 16.16 on Alpine); the data directory is kept, the upgrade refuses a database or index without the C collation. (#2124)
- PerkBridge Identity runs Keycloak 26.8.4 on Eclipse Temurin 21; new `nile-install identity repair` restores account management on upgraded installations. (#2119)
- Runtime images: MT5 runtime main-a623d87 (bundle default, no BTCUSD qualification report), Python runtime 3.12-main-e57bb16b; both carry High findings (see the release notes). No 24-hour load run.
- Database migrations 0163 to 0246, expand only (checked; 0194, 0208 and 0226 do not exist).
- Release quality gate on 9c54c159: 219 PASS, 0 FAIL, 1 NOT VERIFIED (host units, not comparable on the gate server): INCOMPLETE, accepted by the product owner. SonarQube quality gate passed. No 24-hour load run.

### Fixed

- The economic calendar reads the BEA release schedule for the next year when the current year's page is empty, so the BEA (USD) source no longer stops syncing at the turn of the year. (#2105)
- A calendar value whose event the terminal cannot read no longer fails the whole news read, so news rules can decide again.
- The Chart's last bar follows the live quote when the terminal gives no forming bar.
- Order and position labels on the Chart stay at their price.
- A news band that started mid-bar no longer covers the whole Chart.
- A setup run cut off by a Control Plane restart ends as failed, with Retry.
- A repeated DirectConnect placed record is no longer shown as a second Placed step.

### Security

- Go 1.27.5 toolchain and builder images: standard library CVE-2026-97044, CVE-2026-97047, CVE-2026-97048, CVE-2026-97049, CVE-2026-97050, CVE-2026-97053.
- react-router 8.5.3 in the dashboard and nile-setup web (npm audit high finding).
- Refreshed ca-certificates pin in the MT5 image and the Python runtime base image (3.12.16-slim-trixie).
- The Fleet Agent reads strategy files without following links or waiting on special files.
- Connectors: close-only for a broker login that can withdraw money. (#2062)
- The images in the server bundle carry no Critical or High finding without an assessment (the separate runtime images are not covered, see Known limitations): curl removed from the web image, busybox/ssl_client upgraded, x/net 0.64.0 in the calendar and Caddy, go-jose patched in Caddy, Keycloak 26.8.4 on Temurin, PostgreSQL on Alpine. (#2117, #2119, #2122, #2124, #2138)
- Sonar findings fixed in the web apps (sort compare functions, regular expressions, labels). (#2137, #2139)
- One High finding in the bundle (go-jose v3 in Caddy), assessed: fixed by our patch.

## [1.4.0-rc.2] - 2026-11-27

First published release candidate of 1.4.0 (1.4.0-rc.1 was an internal build and was not published). Collects every change since 1.3.0-rc.1.

### Added

- PerkBridge Chart at `/chart/`: chart with order ticket, Layouts, Watchlist, Orders and Accounts pages.
- PerkBridge Fleet Cockpit at `/cockpit/`: Incidents, Risk control, Strategies, Brokers, Accounts and Audit.
- An app menu with Connect, Chart, Fleet Cockpit, and Identity management when Identity is set up.
- Strategy library (definitions, versions, rollout with preview, promote) and dry run for strategies.
- Account risk limits in money or percent of the balance: Max risk per position and Max risk per account.
- A Recovery tab on each deployment, with a badge counting what needs a person.
- An official economic calendar service, pulled hourly, with its own Administration tab.
- Forming bar on request in bars reads (runtime image NileTrade 1.9.0).
- Edit host limits: change a server's deployment limit from the dashboard.
- An order timeline chart in order details.

### Changed

- After a host or runtime image maintenance, trading resumes on its own once the resume checks pass.
- The account and route lot limits are retired.
- DirectConnect: the proxy-restart fence clears on ledger and broker evidence and is bounded by the proxy's last sign of life; a person can accept the account's own unexplained deals.
- Runtime images: MetaTrader 5 `main-35317cd7` (NileTrade 1.9.0) and Python `3.12-main-35317cd7` (`perkbridge-connect` 1.9.0b1), hardened.
- Database migrations 0132 to 0162, expand only.
- Passed the release quality gate (190 checks passed, none failed). SonarQube not run for this release candidate.
- PerkBridge Identity image: Keycloak 26.8.2 rebuild with the fixed Java 21 runtime.

### Fixed

- The DirectConnect risk policy is bound again after a placement or epoch change.
- A DirectConnect fence restart no longer blocks a host agent update.
- The Trading API contract page loads again (invalid YAML fixed).

### Security

- OpenSSL findings in the web and PostgreSQL images: assessed not reachable and accepted by the product owner.
- Java 21 findings in the Identity image: fixed by the rebuilt Keycloak 26.8.2 image.
- OpenTelemetry GO-2026-6974 and GO-2026-6975: fixed by OpenTelemetry 1.47.0.

## [1.3.0-rc.1] - 2026-11-17

First release candidate of 1.3.0. Collects every change since 1.2.2-beta.

### Changed

- Create again sits on the right, like other card actions.
- Form labels and radio choices in the dashboard are associated with their controls for screen readers.
- Passed the full release quality gate (163 checks passed, none failed; SonarQube quality gate passed). Default runtime unchanged: `main-b66c4e7` (NileTrade 1.7.0).

### Fixed

- A deployment created from a request no longer stays under "Waiting for a download".

### Security

- CVE-2025-6020 (linux-pam, PostgreSQL image): assessed not reachable and accepted by the product owner.
- CVE-2026-95692, CVE-2026-88823, CVE-2026-95691, CVE-2026-107496 (OpenSSL 3.0, PostgreSQL image, no Debian fix yet): assessed not reachable; proposed, pending product owner sign-off.

## [1.2.12-beta] - 2026-11-17

### Changed

- The API tokens notice follows the installation: an Identity link for Identity administrators, "ask an Identity administrator" for other Identity users, and the command without Identity.
- Restart terminal and Acknowledge buttons on the right, like other card actions.
- Published without the full release quality gate, at the product owner's request. Default runtime unchanged: `main-b66c4e7` (NileTrade 1.7.0).

### Fixed

- A setup journey whose deployment started from the credential vault now completes once the broker is authorized.

## [1.2.11-beta] - 2026-11-17

### Added

- `tick_size` in the symbols read (`null` until the broker reports it).
- The standby keeper pulls a missing runtime image once where the host policy allows it, and otherwise says which image to pull.

### Changed

- Accepted orders are dispatched by their own dispatcher, off the trading loop's one-second pass.
- The pip size is edited with a pencil icon; the "Stopping MT5 does not close positions" notice is removed from Overview.
- Published without the full release quality gate, at the product owner's request. Default runtime unchanged: `main-b66c4e7` (NileTrade 1.7.0).

### Fixed

- A bracket protection recorded before its position is linked to it, so the position's protection lookup no longer answers 404.
- The standby keeper no longer retries arming in a loop when the standby lacks the runtime image.

## [1.2.10-beta] - 2026-11-16

### Added

- `GET /v1/trading/strategy-self`: a running strategy reads its own trading mode, state, name, order label and account.
- Tick values on each quote (needs NileTrade 1.7.0).
- With SSO on, a choice between Connect and Identity management after sign-in, and a "PerkBridge apps" launcher in the top bar.
- `NILE_CP_DB_MAX_CONNS` (4 to 200, default 16) for the Control Plane's database pool; PostgreSQL `max_connections` follows it. New trading-loop and pool-wait metrics.

### Changed

- Lower order latency under load: accepted orders are dispatched between the steps of the trading loop's pass, and order queries use two new indexes (migration 0130).
- MetaTrader 5 runtime images move to `main-b66c4e7` (NileTrade 1.7.0), the default runtime of this release.
- Published without the full release quality gate, at the product owner's request; the gate runs on the release candidate.

### Fixed

- A bracket protection whose position closed before it was bound now ends instead of staying active (needs NileTrade 1.7.0).

## [1.2.8-beta] - 2026-11-15

### Added

- Strategy trading mode (`live` or `dry`); a `dry` strategy cannot open exposure. Existing strategies stay `live`.
- Operator clearing (C4) of one leftover authorization whose sender is provably gone (`control-plane admin trading obligation clear`).

### Fixed

- An order whose submission was never reported settles as not found after its deadline instead of blocking reconciliation.
- No warnings for a reused broker install volume or for a start before the schema migration finishes.

### Changed

- Published without the full release quality gate, at the product owner's request. Default runtime unchanged: `main-e66c718` (NileTrade 1.6.0).

## [1.2.7-beta] - 2026-11-15

### Added

- Pip size per instrument (override per account in the Symbols table, or a default rule); "1 pip = X" on the order form. Pip conversion with it needs NileTrade 1.6.0 on risk-mode deployments.

### Changed

- MetaTrader 5 runtime images move to `main-e66c718` (NileTrade 1.6.0), the default runtime of this release.
- Published without the full release quality gate, at the product owner's request (qualification run before a release candidate).

### Fixed

- Risk mode refuses stops inside the spread or the stops level before sending (`stops_invalid`); closes are never blocked.
- Rules assigned to a route now apply to orders placed through that route.
- Failover settings refuse a standby server without risk mode for a risk-mode deployment.
- Creating a DirectConnect account without the licence feature answers 409 `feature_not_licensed` instead of 500.

## [1.2.6-beta] - 2026-11-15

### Fixed

- Fresh installation fix: the Control Plane now starts before migration 0113 exists (#764).

## [1.2.5-beta] - 2026-11-15

### Added

- Closed trades show their close reason (needs the new agent and NileTrade 1.5.0).
- Install doctor (`nile-install doctor`), a Health card with Fix buttons, and an operator runbook.
- Scheduled encrypted off-site backups with alerts, a Backups card that lists
  the kept backups, PostgreSQL point-in-time recovery and telemetry, and
  retention for tables that grow without limit.
- Platform observability, host log rotation and on-demand host logs
  (Administration > Platform logs).
- Host hardening (clock check, host firewall), container hardening, secrets
  rotation, and safe rotation of the DirectConnect certificate authority.
- Organization-wide emergency stop; terminal restart with reconciliation.
- Change your own password; organization data export and deletion.
- Control Plane standby (first release, not yet qualified on real servers).
- Dashboard: one button layout everywhere and one clear choice for where the terminal login is kept.

### Changed

- Stops in money, % of balance, pips or points reach the risk service again.
- The agent skips a repeated terminal read for opens and partial closes in
  risk mode (about 1 s faster per order).
- MetaTrader 5 runtime images move to `main-253a447` (NileTrade 1.5.0).
- Go 1.27.4, Caddy 2.11.9 and updated web dependencies.
- Database migrations only add tables, columns, constraints and triggers;
  rollback to 1.2.2-beta and the earlier betas is a binary switch and does
  not require a database restore.

### Fixed

- Organization deletion also removes the audit record of the organization's last data export.

## [1.2.2-beta] - 2026-11-13

### Changed

- Go 1.27.4 for all components; Caddy 2.11.9 in the web server image.
- Updated dependencies for the dashboard, identity and setup web apps.
- No database migration. Rollback to 1.2.1-beta and the earlier 1.2.x, 1.1.x
  and 1.0.5 betas is a binary switch and does not require a database restore.

## [1.2.1-beta] - 2026-11-12

### Added

- The default licence in the bundle allows up to 2 Python strategies; its
  other limits are unchanged.
- Stages and account responsibility (ADR-055): `stage` and `account` tag
  keys; linked resources must share a stage.
- Routes: symbol chips; strategy accounts can trade through a route.
- Dashboard: server Installation tab, Run setup again under Updates, search
  and paging for accounts and routes, compact strategy parameters table.
- nile-setup can create the server on Scaleway (ADR-056).

### Changed

- Demo-only checks withdrawn: deployments may trade demo or live accounts.
- MetaTrader 5 runtime images move to `main-bb07f81` (NileTrade 1.4.0).
- Go 1.26.11 and updated libraries and images (PostgreSQL, Caddy, Keycloak).
- One database migration that only adds tag definitions and a trigger.
  Rollback to 1.2.0-beta and the earlier 1.1.x and 1.0.5 betas is a binary
  switch and does not require a database restore.

### Fixed

- Returns of a confirmed stop no longer get stuck.

## [1.2.0-beta] - 2026-11-11

### Added

- Python strategies: run a strategy zip or `strategy.yaml` as a container on
  a managed server, with per-account tokens, typed parameters and sealed
  secrets, versions, and Logs, Orders and Metrics tabs. Needs the licence
  feature `strategies` and the per-server switch under *Strategies › Servers*.
- Events for strategies (schedule, trading, webhook, manual), schedule
  offsets, and webhooks without authentication.
- Position protections: trailing stop, break-even, stop and take-profit
  ladders, time exit, executed on the trading server.
- Stop loss and take profit on MT5 market orders.
- Resource tags (up to 5 per resource), tag filters, top-bar scope control,
  *Settings › Tags*.
- *Run setup again* for a server that is already set up.

### Changed

- The web front end answers 404 for hidden-file paths and sends a
  Permissions-Policy header.
- MetaTrader 5 runtime images move to `main-213a8d4`.
- Four database migrations that only add tables, columns and indexes.
  Rollback to 1.1.10-beta and the earlier 1.1.x and 1.0.5 betas is a binary
  switch and does not require a database restore.

## [1.1.10-beta] - 2026-11-09

### Added

- The account's automatic stop after refused orders can be switched off in
  the Risk tab (on by default); the saved count is kept.

### Changed

- Risk tab: *Deployed rules* lists every rule with its status on the server;
  an ended block is no longer shown as blocking. *Limits* is renamed
  *Account limits*; the separate Guards section is removed.
- One database migration that only adds a column with a default. Rollback to
  1.1.9-beta and the earlier 1.1.x and 1.0.5 betas is a binary switch and
  does not require a database restore. Runtime images stay `main-73f6535`.

### Fixed

- DirectConnect: a bars read without an end time reads up to now instead of
  failing; the reason for a failed read is logged on the server.

## [1.1.9-beta] - 2026-11-08

### Fixed

- DirectConnect: the risk service starts at the deployment's active
  placement and epoch, and the Control Plane binds the risk policy to it,
  so DirectConnect accounts can bind (before, every read answered
  `server_unavailable`). Existing DirectConnect deployments must be
  re-created once.
- A DirectConnect risk policy saved while the placement is not active is
  held and sent with its binding once the placement is active, instead of
  being refused for good.

### Changed

- No database migrations and no new runtime images (they stay
  `main-73f6535`). Rollback to 1.1.8-beta and the earlier 1.1.x and 1.0.5
  betas is a binary switch and does not require a database restore.

## [1.1.8-beta] - 2026-11-08

### Fixed

- The Fleet Agent accepts the DirectConnect commands (`trade.direct.config`,
  `trade.direct.submit`, `trade.direct.import`) instead of refusing them as
  unknown, so DirectConnect deployments get their configuration, orders and
  ledger imports.
- DirectConnect state folders keep their owners after an agent restart:
  roots are root:root 0711, `sock/` and `ledger/` root:nile-direct 0710, and
  the agent repairs root-owned entries at start (resumable).

### Changed

- No database migrations and no new runtime images (they stay
  `main-73f6535`). Rollback to 1.1.7-beta and the earlier 1.1.x and 1.0.5
  betas is a binary switch and does not require a database restore.

## [1.1.7-beta] - 2026-11-08

### Fixed

- DirectConnect deployments can be created again: the deployment's socket
  directory is now 0710 without setgid (the hardened agent service may not
  set setgid, which failed with `direct_dir_unavailable`), and the risk
  socket is 0666. Access is still limited by the directory and the peer user
  check. A half-created directory is removed so a retry works.

### Changed

- New MetaTrader 5 runtime images `main-73f6535` (standard and DirectConnect
  File-channel). Update each deployment's runtime image from the dashboard.
- No database migrations. Rollback to 1.1.6-beta and the earlier 1.1.x and
  1.0.5 betas is a binary switch and does not require a database restore.

## [1.1.6-beta] - 2026-11-08

### Fixed

- The Fleet Agent accepts the DirectConnect runtime image
  (`nile-mt5-runtime-direct`) from the signed catalog instead of refusing it.
- Installing or removing DirectConnect components on a server no longer
  fails with `update_artifact_unavailable`.
- The light or dark choice is kept across page reloads in the dashboard,
  Identity and the setup page.

### Changed

- The DirectConnect menu section and the create form's DirectConnect option
  are shown only when the licence includes DirectConnect, and are refreshed
  after a licence upload.
- The create form checks resource limits as they are typed; the Start
  journey's broker login step offers the server credential vault; platform
  cards not yet on the server have their own Download.
- No database migrations and no new runtime images (they stay `main-41c2b76`).
  Rollback to 1.1.5-beta and the earlier 1.1.x and 1.0.5 betas is a binary
  switch and does not require a database restore.

## [1.1.5-beta] - 2026-11-06

### Added

- Stored broker server files: after a terminal logs in, the Control Plane
  keeps and signs the broker server list the terminal wrote, and later
  starts, restarts and failover standbys on the same broker server load it
  instead of repeating the broker search. The terminal verifies the
  signature first and falls back to the search without a valid copy.
  Settings lists the stored files.
- Time Machine (preview, for operators): performance work, run admission and
  checkpoints before eviction.

### Changed

- New MetaTrader 5 runtime images `main-41c2b76` (standard and DirectConnect
  File-channel). Update each deployment's runtime image from the dashboard.
- One database migration that only adds a table. Rollback to 1.1.4-beta and
  the earlier 1.1.x and 1.0.5 betas is a binary switch and does not require a
  database restore.

## [1.1.4-beta] - 2026-11-06

### Changed

- New accounts get a default quote age limit of 10 seconds, and the limit
  applies only to market orders; pending orders are no longer refused for an
  old quote. Existing accounts keep their saved value.
- New MetaTrader 5 runtime images `main-4954508` (standard and DirectConnect
  File-channel), with the risk changes below and an updated certificate
  package. Update each deployment's runtime image from the dashboard.
- Two database migrations that only add a column and change a default.
  Rollback to 1.1.3-beta, 1.1.2-beta, 1.1.1-beta, 1.1.0-beta or 1.0.5-beta is
  a binary switch and does not require a database restore.

### Fixed

- A just-filled order counts toward the open-position and net-volume limits
  until a positions report taken after the fill shows it, so a second order
  in that gap can no longer pass the limit.
- Changing a pending order right after placing it is no longer refused with
  "being settled".

### Added

- Time Machine (preview, for operators): accounting, netting, stop-out, swap,
  commission and risk rules in virtual time, run reports and a container
  image. Nothing in live trading uses it.

## [1.1.3-beta] - 2026-11-05

### Added

- PerkBridge Identity: the installing admin can give trading rights, and a
  built-in Trading operator role.
- Time Machine (preview, for operators): dataset import, spread tables and a
  read-only research API with virtual-time runs. Nothing in trading uses it
  yet.

### Fixed

- Order limits work from a new risk-mode deployment's first minute. The
  Control Plane sends the account's Connect orders from the last 33 days with
  the first risk policy, so day, week and month order limits no longer refuse
  every order with `risk_evaluation_error` until the next period. No history
  is sent while the earlier orders can't be confirmed complete.
- The credential vault uses an existing data folder without opening its
  parent, which fixes `VAULT_NOT_STARTED` where `/var/lib/nile` isn't
  readable.
- A notification whose call was answered counts as delivered even if the
  notifier hangs up right after.

### Changed

- New MetaTrader 5 runtime images `main-a7fca75` (standard and DirectConnect
  File-channel), now the latest in the runtime catalog.
- One new database migration, which only adds a table. Rollback to
  1.1.2-beta, 1.1.1-beta, 1.1.0-beta or 1.0.5-beta is a binary switch
  (`nile-install rollback`) and does not require a database restore.

## [1.1.2-beta] - 2026-11-04

### Fixed

- The credential vault now starts on the server that runs the Control Plane
  when that server is also added as a trading server. The installer creates
  `/var/lib/nile` with mode 0711 (others can pass through it, not list it),
  and the vault setup widens it on servers installed by an older installer.
  Everything else under it stays closed.

### Changed

- No new database migrations and no new runtime images compared with
  1.1.1-beta. Rollback to 1.1.1-beta, 1.1.0-beta or 1.0.5-beta is a binary
  switch (`nile-install rollback`) and does not require a database restore.
  After a rollback, an older release sets `/var/lib/nile` back to 0700, which
  stops the vault again on a server that is both management and trading.

## [1.1.1-beta] - 2026-11-04

### Added

- DirectConnect, opt-in and for demo accounts only: a low-latency order path
  from a client program through a DirectConnect proxy to the trading server.
  Deploy proxies from the dashboard (DirectConnect › Proxies), install the
  host component on trading servers, prepare a deployment for DirectConnect
  when you create it, and switch the account on its Order path tab. It needs
  a licence with the `directconnect` feature. It has not yet been run
  against a real terminal and broker.
- Trading operator role in PerkBridge Identity, and the installing
  administrator can grant trading rights.
- A second runtime image for DirectConnect deployments (File channel).

### Fixed

- Changes to stop loss and take profit on an open MT5 position are now always
  sent to the terminal.
- With `--tls internal`, the dashboard opens at `https://<server IP>/`; the
  handshake no longer fails when no host name is used.

### Changed

- New MetaTrader 5 runtime images `main-fbfc5ae` (standard and DirectConnect).
  Update each deployment's runtime image from the dashboard.
- Adds 12 database migrations that only add to the database. Rollback to
  1.1.0-beta or 1.0.5-beta is a binary switch (`nile-install rollback`) and
  does not require a database restore. For older versions, follow the
  install guide's rollback requirements.

## [1.1.0-beta] - 2026-11-01

### Added

- Orders › Closed trades reads MT5 trade history directly from the running
  terminal, including trades placed outside PerkBridge Connect. Each trade
  includes its broker deals and the result after commission, swap and fees;
  matching platform orders supply the route and strategy. Browse 10 trades
  at a time with Newer and Older.
- Accepted DirectConnect architecture (ADR-045) and an experimental benchmark
  kit in the source repository. The production DirectConnect order path is
  not implemented or available in this release.

### Changed

- MT5 history is read from the terminal on each request, without storing a
  copy of the broker's history. Positions and exposure return a
  terminal-not-running error when the terminal is stopped; the dashboard
  shows a notice instead of presenting the last reported positions as current.
- Update trading servers' host components from the dashboard: live history
  requires the updated Fleet Agent. Update deployment runtime images for
  the calendar-value fix below.
- No new database migrations compared with 1.0.5-beta. Rollback to that
  version does not require a database restore. For older versions, follow
  the install guide's rollback requirements.

### Fixed

- Malformed or overlong broker event names no longer reject an entire
  calendar-value response and leave news rules unable to decide. Names are
  cleaned for display; rules still identify events by ID.
- Server cleanup recognises newer agent state, including placement records,
  catalogue caches, risk directories and the trade ledger. Unforwarded risk
  events and unresolved order outcomes still block cleanup, including
  unknown outcomes already marked finished locally.

### Known limitations

- MT5 history requires a running terminal with its history loaded. A read
  can take up to 30 seconds and reports an error when history is temporarily
  unavailable. Broker position-ID assumptions and netting-reversal handling
  have not yet been verified against a real terminal.

## [1.0.5-beta] - 2026-10-31

### Fixed

- Time rules plan again after a terminal restart, reboot or failover switch
  inside a time block; before, positions and pending orders the rule should
  close or cancel could stay open until the block ended.
- Edit SL/TP on MT5 positions checks the broker's order modes instead of
  refusing with "stops not supported".
- Host cleanup is no longer refused by earlier finished sessions of a
  deployment started more than once.

### Added

- Settings › Licence: download the activation request and upload a licence
  file (the installation's first administrator owns the licence).
- nile-setup updates an installed management server to a newer release; a
  failed update returns to the previous release.
- nile-setup errors link to the troubleshooting page.
- MT5 runtime `nile-mt5-runtime` main-a3ffb64 (Wine 11.20) with the time
  rules fix.

### Changed

- Release sequence 7. `nile-install upgrade` installs it over 1.0.4-beta (6)
  and 1.0.3-beta (5) with a binary rollback, and over 1.0.2-beta (4),
  1.0.1-beta (3), 1.0.0-beta (2) and installations from before release
  sequences with `--rollback-restore`. No database changes.

## [1.0.4-beta] - 2026-10-31

### Fixed

- An economic calendar event with an empty or badly encoded name no longer
  breaks the whole calendar; the news picker and news rules load again and
  list such an event by its id.
- The credential vault starts after a reboot on servers added with earlier
  betas: the updater repairs narrower state and slot folder permissions at
  start and never narrows a wider mode.
- A market close rule covering all symbols reports ready after a restart
  with nothing open, instead of refusing opening orders.

### Added

- MT5 runtime `nile-mt5-runtime` main-51bd371 (Wine 11.20) with the
  calendar and market close fixes.
- Deployed rules tab on the Risk page; failover history shows the latest 5
  steps with older ones on demand.

### Changed

- Release sequence 6. `nile-install upgrade` installs it over 1.0.3-beta (5),
  with a binary rollback, and over 1.0.2-beta (4), 1.0.1-beta (3),
  1.0.0-beta (2) and installations from before release sequences with
  `--rollback-restore`. No database changes.

## [1.0.3-beta] - 2026-10-30

### Added

- Edit SL/TP on an open position (dashboard and API). During a halt, or with
  trading or the route off, only a missing stop can be added. A lost answer
  ends as "answer lost" with the prior levels kept for review.
- Start a stopped or failed deployment as a new session on the same server;
  Create again after removal.
- Revert a runtime image update to the previous image.
- MT5 runtime `nile-mt5-runtime` main-be088e5 (Wine 11.20) with Edit SL/TP.

### Changed

- Remembered credentials are on by default for new servers; the
  installation's administrator can trade on their own accounts without
  single sign-on; risk mode can be chosen when a deployment is created.
- Release sequence 5. `nile-install upgrade` installs it over 1.0.2-beta (4),
  1.0.1-beta (3), 1.0.0-beta (2) and installations from before release
  sequences. It changes the database, so going back means restoring the
  upgrade's backup.

## [1.0.2-beta] - 2026-10-29

### Added

- Settings shows the organization's licence (limits and expiry).

### Fixed

- The administrator created by `nile-install` lacked notification, audit,
  failover and trading administration rights on the organization.
- A finished MetaTrader 5 image download could be reported as failed until
  the server's next report; it is now shown as present at once. New servers
  allow 2 hours for an image download.

### Changed

- Release sequence 4. `nile-install upgrade` installs it over 1.0.1-beta
  (3), 1.0.0-beta (2) and installations from before release sequences.

## [1.0.1-beta] - 2026-10-29

Replaces 1.0.0-beta.

### Fixed

- Adding a server from the dashboard was refused with "the release manifest
  lists no runtime image, so no host policy can be generated": the 1.0.0-beta
  release manifest named no MetaTrader 5 runtime image. 1.0.1-beta names
  `ghcr.io/perkbridge/nile-mt5-runtime` main-6091472 (Wine 11.20) by digest.

### Changed

- Release sequence 3. `nile-install upgrade` installs it over 1.0.0-beta
  (sequence 2) and over installations from before release sequences.

## 1.0.0-beta - 2026-10-29 (withdrawn)

First public beta.

### Added

- **Installation:** the `nile-setup` desktop installer for macOS, Windows and
  Ubuntu, and the `nile-install` server installer with guided and one-command
  modes, preflight checks, optional Docker installation, backup, restore and
  `upgrade` with automatic backup.
- **Release signing:** every bundle, its installation manifest, the agent
  release and the `SHA256SUMS` of every asset are signed with the PerkBridge
  release key `perkbridge-release-1`.
- **Servers:** SSH onboarding with host-key confirmation, the Fleet Agent,
  watchdog and nile-vault installed per server, telemetry, and decommissioning.
- **Deployments:** MetaTrader 5 terminals in Docker under Wine (Wine 11.20),
  created through a guided journey (platform, account, server), with start,
  stop, restart after reboot (on by default), memory limits, and a runtime
  catalogue with signed image metadata.
- **Failover:** hot standby on a second server, armed from the dashboard, with
  promotion rules that prevent duplicate execution.
- **Credentials:** split-key nile-vault on each trading server, remembered
  credentials, and vault-to-vault transfer for failover.
- **Trading:** accounts, orders, risk rules (limits, trading hours, news
  blackout), routes, strategies and an emergency stop. Closing positions and
  cancelling orders are always allowed, even during a halt.
- **Trading API:** a REST API (OpenAPI 3.1) with API tokens.
- **Monitoring:** health, events, alerts, deployment alerts and a Control Plane
  view.
- **Notifications:** Telegram, Slack, email and signed webhooks through
  nile-notifier, with rules and a delivery log.
- **PerkBridge Identity:** optional single sign-on with users, groups and roles;
  can be enabled on an existing installation.
- **Platform updates:** signed agent and host updates from the dashboard
  (release sequence 2).
- **Licensing:** signed licences with server, deployment, terminal and channel
  limits. The bundle carries a default licence (1 server, 2 deployments,
  1 notification channel, valid until 2027-10-29). Without a licence a new
  installation gets the same starter allowance.

### Known limitations

- Trading servers: Ubuntu 24.04 on amd64 only. Windows servers are planned.
- Some MetaTrader 5 builds detect Wine's debugger layer and refuse to start.
- Desktop installers aren't notarized by Apple or code-signed by Microsoft.
- No self-service licence portal yet.

[1.1.0-beta]: https://github.com/perkbridge/connect-releases/releases/tag/v1.1.0-beta
[1.0.5-beta]: https://github.com/perkbridge/connect-releases/releases/tag/v1.0.5-beta
[1.0.4-beta]: https://github.com/perkbridge/connect-releases/releases/tag/v1.0.4-beta
[1.0.3-beta]: https://github.com/perkbridge/connect-releases/releases/tag/v1.0.3-beta
[1.0.2-beta]: https://github.com/perkbridge/connect-releases/releases/tag/v1.0.2-beta
[1.0.1-beta]: https://github.com/perkbridge/connect-releases/releases/tag/v1.0.1-beta

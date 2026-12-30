# Changelog

All notable changes are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses
[Semantic Versioning](https://semver.org/).

## [1.0.5] - 2026-12-30

### Changed

- Replaced scheduled auto-delete with a one-time **Cleanup window** on each
  campaign: delete existing messages sent by the campaign account in its
  groups within a chosen time window. Presets: Last 1/6/12/24 h; Custom takes
  `DD/MM/YY HH:MM - DD/MM/YY HH:MM` in IST.
- Cleanup scans first, matches only outgoing messages whose text equals the
  campaign's current post, shows per-group counts, and requires confirmation.
  Failures and results are logged.

### Fixed

- Control-bot session files are scoped to the bot id (`control-<id>.session`) so
  a new bot token does not reuse an old bot's authorized session.
- `on_callback` no longer aborts the whole tap when Telegram rejects the callback
  answer (`FrozenMethodInvalidError`); it logs and still dispatches the action.

## [1.0.4] - 2026-12-30

### Added

- Campaign **Delete after** setting: auto-delete sent messages after a chosen
  window (presets from 5 min to 24 h, custom minutes, 0 = off). Pending
  auto-deletes survive restarts; scheduled auto-deletion suppresses the 1-hour
  "message deleted" alert for that message.

### Fixed

- Authenticate the control bot **before** starting sender clients/workers. A
  revoked/expired bot token used to crash the container in a restart loop while
  workers could resend a due campaign before the state was saved, spamming the
  group.
- A revoked/expired bot token now logs a clear error and exits cleanly; Compose
  uses `restart: on-failure` so it does not loop. Sender accounts are not
  connected until the control bot token is valid.
- Maintenance loop ticks every 15 s for auto-delete and the one-hour check.

## [1.0.3] - 2026-12-18

### Added

- One-hour message deletion check: each successful send records the message id
  per group/account/campaign, and a background loop checks once after one hour.
- Deleted messages trigger a Telegram notification to the campaign owner with
  the group, campaign, post name and send time. The check entry is removed after
  the result; messages are not monitored again.
- Pending checks persist in `state.json` across restarts; check failures are
  logged without producing a false deletion alert.

## [1.0.2] - 2026-12-08

### Added

- QR account login alongside phone-code login, with a method picker. QR is
  recommended for invited users: no login code is pasted into a chat.
- **Resend code** button with progress feedback; expired codes keep the login
  session instead of forcing a restart.
- Structured login logging (method, error type, elapsed time) in the per-user
  Logs screen. Phone numbers, codes and passwords are never logged.
- `qrcode[pil]` dependency for generating the QR image.

### Changed

- The code prompt explains Telegram's ~5 minute expiry and the shared-code
  invalidation rule; QR is the default recommendation.
- README and troubleshooting now cover QR, resend and code expiry.

## [1.0.1] - 2026-11-22

### Changed

- The container now runs as a non-root `app` user (UID 1000) by default.

## [1.0.0] - 2026-11-22

First public release.

### Added

- Telegram control bot with inline panels for accounts, campaigns, posts,
  groups, timing, windows, status and logs.
- Telethon user-account sending with per-account sequential workers.
- Formatted HTML posts, rich-message conversion, custom emoji and per-group
  `{{vars}}`.
- Campaign scheduling with interval, delay, jitter, weekdays, active dates and
  overnight windows in a per-campaign timezone (IST default).
- Run once with a fixed 10 s gap, pause/enable, run/stop all.
- Post management: save via `/post`, replace, rename, delete.
- Group manager: add to a list or replace it; never joins groups.
- Status persistence across restarts and per-user event logs.
- Multi-user workspaces via `OWNER_ID` and `ALLOWED_USERS`.
- Docker image, Compose file, multi-arch release to GHCR.
- Offline self-check, CI and release workflows.

### Security

- `.env`, sessions, accounts/state and user posts are git-ignored and excluded
  from the image.
- No auto-join, DM, account-pool or limit-evasion features.

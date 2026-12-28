# Changelog

All notable changes to this package are documented in this file.
Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/);
versioning follows [Semantic Versioning](https://semver.org/).

## [Unreleased]

### Security

- Update the development lockfile to clear 6 Composer security advisories in `egulias/email-validator`, `league/commonmark`, `nesbot/carbon`. Package constraints are unchanged.

## [1.1.0] - 2026-12-17

### Changed

- Support `jooservices/dto` v4 alongside v3.2 without changing notification APIs. DTO v4 requires PHP `mbstring`.
- Update Symfony and Guzzle in the lockfile to clear Composer security advisories.

## [1.0.1] - 2026-09-19

### Fixed

- Telegram Bot API path now uses an absolute-path reference (`/bot{token}/…`) so
  tokens containing `:` are not misparsed as a URI scheme

## [1.0.0] - 2026-09-18

First stable release of the send-only notification transport.

### Added

- Send-only notification transport for Laravel 12/13
- Built-in channels: Telegram Bot API, Slack incoming webhook, and mail (pre-rendered strings)
- `Message`, `SendResult`, and `SendReport` DTOs via `jooservices/dto`
- `NotificationManager`, `ChannelRegistry`, and `Notification` facade
- Context-aware exceptions via `jooservices/exceptions`
- HTTP via `jooservices/client` for Telegram and Slack
- Publishable `config/laravel-notifications.php` with env-driven credentials
- Fail-open skip when credentials are missing; per-channel failure isolation

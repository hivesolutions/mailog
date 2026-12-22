# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

*

### Changed

* Replace inline `curl` deployment dispatch steps in Docker workflow with `hivesolutions/deploy-action`
* Add compound `timestamp` and `_id` index to `Activity` matching the admin listing sort
* Replace the dual direction single field indexes of `Activity` with simple ascending ones
* Python 3.15 in the continuous integration pipeline

### Fixed

*

## [0.10.1] - 2026-04-15

### Changed

* Bumped deployment

## [0.10.0] - 2026-04-15

### Added

* Add Features section to README.md describing main capabilities
* Add deployment dispatch triggers in Docker workflow for automatic infra deployment

### Changed

*

### Fixed

* Fix curl flag from `--fail-with-body` to `-f` for broader compatibility in deployment dispatch
* Fix hardened deployment dispatch steps with proper quoting and conditions

## [0.9.1] - 2026-04-13

### Fixed

* Fix HTML rendering of plain-text-only emails in the contents iframe
* Fix contents links showing when contents data is not stored

## [0.9.0] - 2026-04-12

### Added

* Add "Copy JSON" button to activity report for sharing full activity data with LLMs

### Changed

* Reorganize contents endpoints: `/contents` for viewer, `/contents/raw` for raw text, `/contents/html` for HTML body
* Reorder controller methods to group contents endpoints logically

## [0.8.1] - 2026-04-12

### Added

* Add dedicated `/contents/body` endpoint for serving extracted HTML body

### Changed

* Render email HTML body in an iframe instead of inline for better isolation
* Rename `contents-body` CSS class to `contents-frame`
* Remove CSS transition effects from collapsible toggle and attachment items

## [0.8.0] - 2026-04-12

### Added

* Add email attachment extraction and download endpoint
* Add contents viewer template with sandboxed HTML preview and attachment list

### Changed

* Refactor HTML contents endpoint to use template with iframe preview instead of raw HTML response

### Fixed

* Fix encoding mismatch in raw and HTML contents endpoints by using UTF-8 instead of default latin-1

## [0.7.1] - 2026-04-12

### Changed

* Add `meta="longtext"` to `Activity.contents` field for proper long text rendering
* Mark `Activity.contents` field as `private=True` to exclude from default queries
* Use `contents_size` to detect contents availability instead of loading the full field

## [0.7.0] - 2026-04-12

### Added

* Add `contents` field to `Activity` model for storing full raw email contents
* Add `MAILOG_STORE_CONTENTS` config option to control email contents storage
* Add raw and HTML contents viewer endpoints in delivery report
* Add `View Raw` and `View HTML` links in delivery report when contents are available

### Changed

* Update README with `MAILOG_STORE_CONTENTS` configuration entry

## [0.6.0] - 2026-04-12

### Added

* Add collapsible SMTP session transcript with directional arrows and millisecond timestamps

### Changed

* Refactor collapsible CSS classes from headers-specific to shared `report-collapsible` pattern

## [0.5.1] - 2026-04-12

### Changed

* Time resolution improved

## [0.5.0] - 2026-04-12

### Added

* Add SMTP capabilities display as badges in delivery report sessions
* Add session start and end timestamps to delivery report

### Changed

* Replace per-session message size with start/end time fields in session formatting

## [0.4.0] - 2026-04-12

### Added

* Add delivery report page with per-session TLS, timing, and recipient details
* Add `server_agent` field to `Activity` model for relay server identification
* Add `contents_size` field to `Activity` model for message size tracking
* Add `report.css` stylesheet for delivery report styling

### Changed

* Add `View Report` instance link to `Activity` model

## [0.3.0] - 2026-04-12

### Added

* Add `observations` to all `Activity` model fields for better documentation

## [0.2.0] - 2026-04-12

### Added

* Add `sessions` field to `Activity` model for per-domain SMTP session deliverability info

### Changed

* Add `meta="datetime"` to `Activity.timestamp` field for proper datetime rendering

## [0.1.1] - 2026-04-12

### Fixed

* Use `safe=False` in activity webhook endpoint so all fields are accepted from the JSON payload
* Add `_plural` override to `Activity` model to return "Activities" instead of "Activitys"

## [0.1.0] - 2026-04-11

### Added

* Initial project setup with Appier Admin infrastructure
* `Activity` model for storing SMTP relay delivery events
* `POST /api/activity` webhook endpoint with shared secret authentication
* CSV export link for activity records

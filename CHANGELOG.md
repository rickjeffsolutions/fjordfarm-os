# CHANGELOG

All notable changes to FjordFarmOS will be documented here.
Format loosely follows [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

<!-- versioning has been a mess since Lars renamed the branches in March, bear with me -->

---

## [2.4.2] - 2026-06-25

### Fixed

- **Threshold polling (CRITICAL):** Poller was silently swallowing `EAGAIN` errors on moisture sensor reads when interval < 4s. Manifested as stale telemetry showing up in the Norwegian Landbruksdirektoratet portal. This was the bug Sigrid filed as #GH-1184 back in May and I kept pushing off. Sorry Sigrid. Fixed now.
- Fixed off-by-one in `poll_interval_backoff()` that caused exponential backoff to cap at 847ms instead of the correct 8470ms ceiling. 847 was copy-pasted from an old SLA doc (TransUnion calibration reference, completely wrong context, don't ask). Changed to `BACKOFF_CEILING_MS = 8470`.
- Humidity threshold comparison was using `>=` where it should be `>` in `umbral_humedad_check()` — caused Chilean módulo de cumplimiento to fire a false alert on exactly-boundary readings. Camila caught this in QA on the 18th, ticket CR-2291.
- Fixed race condition in `regulatory_submission_queue` where two concurrent flushes could duplicate a submission record. Added a basic mutex, real fix is tracked in #GH-1201 (needs a proper distributed lock but not touching that tonight).
- `formato_informe_sag()` was encoding the UTF-8 header wrong on certain Chilean SAG reports — showed up as garbled text in their portal. Switched to explicit `encoding='utf-8-sig'` because apparently their parser needs the BOM. Absurd but fine.

### Changed

- **Threshold polling improvements:** Rewrote `ThresholdPoller` to use a proper event-driven model instead of the old busy-loop. CPU usage on the gateway device should drop significantly. Old approach was `while True: check(); sleep(interval)` which, yes, I know. It worked. It just worked badly.
- Polling config now reads from `/etc/fjordfarm/polling.conf` with fallback to hardcoded defaults. Defaults are still there because removing them broke the test suite and I don't have time to fix that right now. TODO: fix before 2.5.0 (ask Dmitri about the test harness).
- `NorwegianComplianceReporter` now batches submissions to Mattilsynet endpoint in groups of 25 instead of sending one at a time. Their API was rate-limiting us at scale and nobody noticed until a farm with 400 sensors onboarded. Of course.
- Bumped minimum polling interval from 500ms to 1200ms after the EAGAIN debacle. Faster than 1.2s was never actually validated against the sensor firmware anyway, that was just a number someone picked.
- Chilean SAG submission window check now correctly accounts for `America/Santiago` timezone including summer DST. It was using UTC before. Embarrassing.

### Added

- New `PollerHealthCheck` endpoint at `/api/v2/health/poller` — returns last successful poll time, consecutive error count, and current backoff state. Useful for the monitoring setup Lars has been asking about since forever.
- Added `POLLING_JITTER_MS` config knob (default: 150ms) to spread out concurrent sensor reads on large farms. Stops the gateway from spiking every N seconds.
- Basic retry logic for Norwegian Landbruksdirektoratet API submissions — 3 retries with 2s delay. Should've been there from the start but here we are.
- `submission_log` now includes a `regulatory_module` field so we can tell Norwegian vs Chilean entries apart in the DB. Needed a migration, see `migrations/0041_submission_log_module_field.sql`.

### Regulatory

- **NO** — updated Norwegian compliance module to handle new Mattilsynet XML schema v3.1 (effective 2026-07-01). Old schema still accepted until Sept per their transition doc but let's not wait.
- **CL** — Chilean SAG módulo updated for Resolución 1821/2026 requirements. Mostly adds two new mandatory fields to the `informe_sanitario` block: `tipo_producción` and `código_predio_SAG`. Both required for submissions after 2026-08-15.
- Added validation step that rejects submissions missing required fields *before* sending, instead of parsing the API error after the fact. Obvious in retrospect.

<!-- TODO: the EU NIS2 stuff is still blocked. waiting on legal to tell us if fjordfarm even falls under it. been waiting since march 14. -->

---

## [2.4.1] - 2026-05-03

### Fixed

- Hotfix: `sensor_calibration_drift_check()` throwing unhandled `NoneType` on farms with no calibration history. Null guard added. Somehow this passed tests.
- Corrected unit conversion in Chilean temperature thresholds — was converting Celsius to Kelvin in one spot and Fahrenheit in another. Camila's farms were getting phantom alerts all week because of this.

---

## [2.4.0] - 2026-04-11

### Added

- Initial Chilean SAG compliance module (`fjordfarm.compliance.cl`)
- Dual-region support in `RegionalComplianceRouter` — routes to NO or CL module based on farm country code
- Configurable threshold profiles per crop type (Norwegian grain vs Chilean fruta, etc.)
- `ThresholdPoller` v1 — later replaced in 2.4.2 but good enough for the launch

### Changed

- Moved Norwegian compliance code from `fjordfarm.no_compat` (terrible name, I know, #GH-882) to `fjordfarm.compliance.no`
- Consolidated submission queue — was two separate queues before, one per region. Merged into single `regulatory_submission_queue` with region tag.

### Fixed

- Several i18n issues in the dashboard when switching between Norwegian bokmål and Spanish. Labels were hardcoded in English in like eight places.

---

## [2.3.5] - 2026-02-28

### Fixed

- Memory leak in long-running gateway processes traced to sensor handle not being released after timeout. Farms were seeing OOM kills after ~72h uptime. Found by accident when my own test rig died on a Saturday.
- Norwegian report formatter was not escaping special chars in farm names (Ø, Æ, Å). Søndre Åsbygda farm was causing XML parse failures at Mattilsynet. Fixed.

---

## [2.3.0] - 2026-01-15

### Added

- Support for Norwegian Mattilsynet API v2 (v1 deprecated March 2026)
- Sensor threshold alerting with configurable severity levels
- Gateway health monitoring (basic, the good stuff comes later)

### Changed

- Minimum supported Python version bumped to 3.11

---

<!-- legacy entries below this line are incomplete — pulled from old release notes Sigrid had in a Google Doc -->

## [2.2.x] - 2025

_(skipping detailed notes, see git log for now — TODO #GH-903 to backfill properly)_

---

## [2.0.0] - 2025-03-01

Initial public release of FjordFarmOS. Norwegian compliance only. Works on my machine.
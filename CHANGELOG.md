# CHANGELOG

All notable changes to ApertureShare will be documented here.

---

## [2.4.1] - 2026-05-30

- Hotfix for seeing-score calculations returning NaN under certain Bortle 9+ conditions — was silently breaking the nightly ranking queue and operators were getting slotted out of peak windows (#1337)
- Fixed a race condition in the weather-rescheduling daemon that could double-book a mount if two cancellations came in within the same polling interval
- Minor fixes

---

## [2.4.0] - 2026-04-11

- Overhauled the post-processing pipeline handoff so finished stacks actually land in the right tenant's dashboard instead of just... the last one to run a job. This was embarrassing and I'm sorry (#892)
- Revenue-sharing payout calculations now correctly prorate partial sessions caused by weather aborts — operators were eating losses on cuts they were owed for
- Added Antares-II calibration profile support for the flat/dark coordination system; this was blocking three observatories from onboarding and has been on my list way too long
- Performance improvements

---

## [2.3.2] - 2026-02-03

- Patched the multi-tenant scheduling isolation bug where one user's imaging plan constraints could bleed into an adjacent time slot owned by a different subscriber (#441)
- Bumped the seeing-condition scorer to weight FWHM measurements from the last 45 minutes more heavily than the prior rolling window — anecdotally the queue order feels a lot more sensible now
- Minor fixes

---

## [2.2.0] - 2025-08-19

- Launched the observatory operator dashboard with real-time mount status, per-instrument uptime stats, and a payout history view that doesn't require me to run a manual query anymore
- Reworked the automated rescheduling logic to respect user-defined requeue windows so jobs don't keep getting pushed into twilight on sites with aggressive fog patterns
- Instrument calibration coordination now supports staggered dark sequences across shared mounts, which should reduce the weird thermal artifacts people were seeing on long integrations
- Switched the background job runner off the old polling loop and onto an event-driven model — startup time improved noticeably and the logs are finally readable
# CHANGELOG

All notable changes to FjordFarmOS are documented here.

---

## [2.4.1] - 2026-05-30

- Fixed a crash in the Sernapesca submission pipeline that was triggering on pens with zero-weight outliers in the biomass forecast — turned out to be a null coercion issue that only showed up when you had a pen coming out of fallowing (#1337)
- Sea lice threshold alerts now correctly pull from the Fiskeridirektoratet API v3 endpoint after they quietly deprecated the v2 response schema sometime in April and didn't tell anyone
- Minor fixes

---

## [2.4.0] - 2026-04-11

- Added per-pen treatment log export in both Norwegian Mattilsynet and Chilean Sernapesca formats from the same underlying record — this has been on the list forever and it's finally done (#892)
- Environmental impact monitoring dashboard now shows dissolved oxygen and temperature trends on the same chart with configurable overlay windows, which makes the pre-harvest analysis actually useful
- Improved biomass yield forecasting model to account for feed conversion ratio variance across pen cohorts; numbers are noticeably tighter on the 60-day projections
- Performance improvements

---

## [2.3.2] - 2026-02-03

- Patched the vet coordinator alert logic that was occasionally firing twice for the same lice count event when the API polling interval overlapped with a slow network response (#441)
- Treatment trigger notifications now include the specific pen ID and current *Lepeophtheirus salmonis* count in the alert body instead of just a generic threshold warning — several people asked for this

---

## [2.3.0] - 2025-09-18

- Rewrote the Fiskeridirektoratet reporting module to handle the new locality register format; the old one had been limping along on a compatibility shim since last winter and it was starting to show
- Added support for multi-site operations so you can manage Chilean and Norwegian farms under one account without the context-switching workaround people were using (#701)
- Sea lice count import from handheld sampling devices now handles the Ichtus and AquaCloud export formats in addition to manual CSV entry
- General stability improvements to the background sync queue
# Lice Compliance Reference — FjordFarmOS Alert Trigger Mapping

**⚠️ DISCLAIMER: This document is NOT legal advice. We are software engineers, not lawyers or veterinarians. Consult your actual compliance officer (hi Ingrid) and applicable national regulations before making any decisions based on this. Seriously.**

---

Last updated: 2024-11-07 (Mats revised the Chilean thresholds, double-check with him if anything looks wrong)
Maintainer: @torbjorn-haug (but ask Priya if he's on leave again)

---

## Overview

This document maps the lice threshold rules for Norway and Chile to the internal alert trigger logic in FjordFarmOS. The goal is to make it obvious which sensor readings / lice count submissions map to which alert state in the system. This is a living doc — regulations change more often than I'd like, and so does the trigger logic.

If something in this doc contradicts what the system is actually doing, the system is probably wrong. Open a ticket. See also: `src/alerts/lice_trigger.go` and `config/compliance_thresholds.yaml`.

---

## Norway

### Regulatory basis

Primary reference: **Lakselusforskriften** (FOR-2012-12-05-1140), last amended 2023.
Also relevant: Mattilsynet guidance letters, particularly the one from March 2022 that nobody can find anymore. TODO: track down that PDF, I know Sigrid had it.

Norwegian rules are zone-specific and season-specific. The threshold for adult female lice (*Lepeophtheirus salmonis*) per fish differs based on whether the site is in a "red zone" during the spring migration window.

### Threshold table (Norway)

| Condition | Max adult female *L. salmonis* per fish | FjordFarmOS Alert Level |
|---|---|---|
| Default (outside migration window) | 0.5 | `WARN` (amber) |
| During migration window (defined per Production Zone) | 0.2 | `WARN` (amber) |
| Any reading ≥ 2x the applicable threshold | threshold × 2 | `CRITICAL` (red) |
| Three consecutive `WARN` readings, same site | — | escalates to `CRITICAL` auto |
| Post-treatment, 7-day grace window | threshold + 0.1 buffer | `WATCH` (yellow) |

The "migration window" dates are loaded from `config/zones_no.yaml` per production zone (PO1–PO13). These dates are **not** hardcoded — CR-2291 finally fixed that mess in October. If you're on an old build, check your zone config manually.

### FjordFarmOS trigger logic (Norway)

```
lice_count_adult_female → compare against zone_threshold (loaded at runtime)
  if count >= threshold AND count < threshold*2 → emit WARN
  if count >= threshold*2                        → emit CRITICAL (skip WARN)
  if WARN streak >= 3 (consecutive weekly counts) → escalate to CRITICAL
```

Alert notifications fire to: site manager (push), regional coordinator (email), and the audit log. The audit log write is **synchronous** — do not mess with this, Mattilsynet auditors can and do request log exports. See `#441` for the time we had a race condition there. Never again.

Behandlingsplikt (treatment obligation) kicks in automatically when CRITICAL is emitted for a Norwegian site. The system generates a draft treatment report but does NOT submit it. A human must review and submit. This is intentional and load-bearing for compliance. Do not automate the submission. Jeg mener det.

---

## Chile

### Regulatory basis

Primary reference: **Resolución Exenta N° 3612** (Sernapesca), as updated.
Also: **Ley de Acuicultura** provisions and the Sernapesca operational guidelines from 2022.
Note: Chilean thresholds are measured differently — they use a combined mobile+adult female count for *Caligus rogercresseyi*, not just adult females. This tripped us up badly in v0.4, see JIRA-8827.

### Threshold table (Chile)

| Condition | Threshold | FjordFarmOS Alert Level |
|---|---|---|
| *C. rogercresseyi* (mobile stages + adult female) — normal period | 3.0 per fish | `WARN` |
| During declared "sensitive period" (Sernapesca declaration required) | 1.0 per fish | `WARN` |
| Exceeded threshold on 2 of last 3 monthly counts | — | `CRITICAL` |
| Site in declared brood stock area | 0.5 per fish (always) | `WARN` / `CRITICAL` per above |

Sensitive period declarations come from Sernapesca and are not automated. Someone has to update `config/zones_cl.yaml` manually when a declaration is issued. We talked about scraping the Sernapesca portal but that's still on the wishlist. TODO: ask Dmitri if the scraper he built for the Norwegian zone calendar can be adapted.

### FjordFarmOS trigger logic (Chile)

```
lice_count_caligus_mobile_plus_female → compare against site_threshold (from zone config)
  if count >= threshold                             → emit WARN
  if WARN on 2 of last 3 monthly_counts (per site) → emit CRITICAL
  if site_type == BROOD_STOCK                       → threshold = 0.5 regardless
```

Unlike Norway, there is no automatic treatment obligation generated in Chilean mode. The system emits a CRITICAL and notifies, but the treatment workflow is manual because Sernapesca's reporting portal is... let's say "artisanal." We had a whole integration attempt in Q1. RIP.

The monthly count cadence matters here — FjordFarmOS tracks `monthly_count_history` per site with a 90-day rolling window. If your site has fewer than 3 recorded counts in the window (new site, data import lag, whatever), the CRITICAL escalation rule is disabled and the system logs a `DATA_INSUFFICIENT` warning. This is correct behavior, not a bug, but it confused the crew in Coquimbo last March so now there's a tooltip.

---

## Shared / cross-jurisdiction notes

- Both rulesets assume lice counts are entered by trained personnel using the standard counting methodology. FjordFarmOS does not validate the counting methodology, only the numbers. Garbage in, garbage out.
- Lice counts must be entered within 48h of sampling for the alert logic to treat them as "current." Older entries are accepted but flagged as `HISTORICAL` and do not trigger alerts. This is configurable in `config/system.yaml → lice.count_freshness_hours` (default: 48).
- The alert deduplication window is 6 hours — if a site is already in CRITICAL, duplicate CRITICAL events within 6h are suppressed from notifications but still written to the audit log. Do not increase this without checking with Ingrid first.
- We do not currently support Scottish SEPA thresholds or Faroese rules. There are stubs in the code from when we almost got that Faroe contract. Maybe someday. // kanskje

---

## Known gaps / open issues

- [ ] Automated Sernapesca sensitive period ingestion (no ticket yet, verbal agreement with Mats to tackle in Q1 2025)
- [ ] Norwegian zone calendar edge cases near zone boundaries — there's a farm in PO6/PO7 that reports to both. Currently it gets the stricter threshold. Probably right but not confirmed with Mattilsynet. Blocked since March 14.
- [ ] Treatment history integration — right now the WARN streak counter doesn't reset after a completed treatment cycle unless someone manually resets it. JIRA-9103.
- [ ] v0.6 broke the `DATA_INSUFFICIENT` flag display on the Chilean dashboard. It still logs correctly, it just doesn't show in the UI. Minor but embarrassing. #512.

---

## Version notes

- v0.4: Initial lice compliance module. Got Chilean species wrong (used *L. salmonis* thresholds for *Caligus*). Nasty.
- v0.5: Fixed Chilean species handling. Added migration window support for Norway.
- v0.6: Zone config moved from hardcoded to YAML. Added audit log sync guarantee. Introduced `WATCH` state.
- v0.7 (current): Monthly count history for Chile. Brood stock site flag. Post-treatment grace window for Norway.

---

*Again — not legal advice. We just write the software. When in doubt, call your biologist.*
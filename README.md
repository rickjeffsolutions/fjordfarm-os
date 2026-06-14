# FjordFarmOS
> Salmon aquaculture ops so clean your regulator will actually smile at you

FjordFarmOS is an end-to-end aquaculture management platform that handles everything a 500-tonne open-net salmon operation actually needs — Norwegian Fiskeridirektoratet reporting, Chilean Sernapesca submissions, real-time sea lice treatment logs, environmental impact monitoring, and per-pen biomass yield forecasting, all in one place. It pulls live lice count thresholds directly from official regulatory APIs and fires alerts to your vet coordinator before you cross the treatment trigger, so you are never blindsided during an inspection. I built this because every serious salmon operation is trying to build it internally right now with a contractor and a prayer, and it is going terribly for all of them.

## Features
- Full Norwegian Fiskeridirektoratet and Chilean Sernapesca submission pipelines with field-level validation before you ever hit submit
- Per-pen biomass yield forecasting engine accurate to within 3.7% across a 90-day horizon under normal feeding and mortality conditions
- Live regulatory threshold sync via official lice count APIs with automatic vet coordinator alerting before treatment triggers are breached
- Environmental impact monitoring across dissolved oxygen, temperature gradients, and benthic impact zones — all exportable for third-party audits
- Offline-first mobile logging for field crews on the water where connectivity is a suggestion

## Supported Integrations
Fiskeridirektoratet RegAPI, Sernapesca DataBridge, AquaVault, FeedSense Pro, BioTrack Norway, Stripe, Twilio, HarvestIQ, OceanMetrics, BarentsSoft ERP, AWS S3, FjordComply

## Architecture
FjordFarmOS runs on a microservices architecture with each regulatory jurisdiction isolated into its own stateless service behind an internal API gateway, so adding a new country's reporting format does not touch anything already in production. Core transactional data — pen assignments, treatment events, harvest records — lives in MongoDB because the document model maps cleanly onto the per-pen reporting structure and I am not apologizing for it. Redis handles all long-term historical biomass trend storage since read throughput at scale matters more than anyone in the PostgreSQL camp wants to admit. The mobile field-logging layer syncs against a local SQLite instance and reconciles on reconnect via a last-write-wins conflict resolver I wrote over one very long weekend in Bergen.

## Status
> 🟢 Production. Actively maintained.

## License
Proprietary. All rights reserved.
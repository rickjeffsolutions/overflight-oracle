# OverflightOracle
> Stop begging foreign CAAs for permission slips — we handle the whole airspace circus for you.

OverflightOracle automates international overflight permit applications across 190+ civil aviation authorities, tracking approval windows, expiry countdowns, and diplomatic blackout periods in real time. It integrates directly with ICAO flight plan systems and fires push alerts the moment a transit country revokes clearance — including at 2am, which is when they always do it. I built this after watching a charter operator lose $80k because Turkmenistan's permit expired mid-routing, and I decided that this should never, ever be a spreadsheet problem again.

## Features
- Real-time permit status tracking across 190+ sovereign aviation authorities with automatic expiry countdowns
- Diplomatic blackout calendar covering 47 documented bilateral airspace restriction patterns, updated continuously
- Direct ICAO flight plan system integration with automatic permit reference injection
- Push alerts, SMS, and webhook delivery the instant a clearance status changes — before your crew finds out the hard way
- Historical approval window analysis so you can actually predict which CAAs are going to be difficult this week

## Supported Integrations
ICAO Flight Plan Gateway, Jeppesen NavData, ForeFlight, SITA Aircom, AviationStack, CrewBriefNet, SkyVault API, PermitPath Pro, Eurocontrol NM B2B, FlightAware AeroAPI, OpsControl360, Stripe

## Architecture
OverflightOracle runs on a microservices architecture — permit ingestion, status polling, alert dispatch, and the ICAO sync layer are all independently deployable and scaled separately based on load. The permit state machine is backed by MongoDB, which handles the complex nested approval-chain documents far better than anything relational would. Diplomatic blackout periods and CAA response-time windows are cached aggressively in Redis for long-term pattern storage and fast historical lookups. The whole system is containerized, runs on Kubernetes, and has not gone down once in production.

## Status
> 🟢 Production. Actively maintained.

## License
Proprietary. All rights reserved.
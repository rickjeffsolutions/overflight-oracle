# CHANGELOG

All notable changes to OverflightOracle will be documented here. I try to keep this updated but no promises.

---

## [2.4.1] - 2026-04-29

- Hotfix for ICAO Doc 7030 regional supplementary procedure lookups returning stale cache when a country's AIP amendment cycle falls mid-week — was causing incorrect RVSM corridor data for a handful of Central Asian FIRs (#1337)
- Fixed the Turkmenistan FDPS endpoint timeout that crept in after their CAA quietly changed the auth header format again
- Minor fixes

---

## [2.4.0] - 2026-03-11

- Added diplomatic blackout calendar sync for Gulf state overflight corridors — Oracle now pulls NOTAM-adjacent advisories and flags routing conflicts up to 96 hours in advance instead of the old 48h window (#892)
- Reworked the permit expiry countdown logic so it accounts for receiving-state business day calendars rather than just UTC offset math; this was wrong for a long time and I'm sorry
- Push alert delivery now retries with exponential backoff if the clearance revocation webhook fires between midnight and 04:00 local at the originating authority — which is, statistically, when it always happens
- Performance improvements

---

## [2.3.2] - 2025-12-03

- Patched an edge case where batch permit applications to authorities sharing a regional AOC cluster would occasionally submit in wrong sequence, causing the downstream ICAO flight plan integration to reject the routing block (#441)
- Improved handling of PDF-only permit portals (looking at you, several West African CAAs) — the scraper no longer chokes on scanned documents with sub-100 DPI resolution
- Bumped a few dependencies that were embarrassingly out of date

---

## [2.3.0] - 2025-09-18

- Initial rollout of the 190+ CAA coverage map with live approval window tracking; some authorities are still on manual-check status but the dashboard now makes that obvious instead of silently lying about it
- Added country-specific lead time warnings based on historical approval turnaround data — the system will now yell at you if you're trying to file a Libyan overflight permit with less than 5 business days notice
- Real-time revocation alerts via push and email are live; tested this pretty thoroughly but if you're seeing duplicate notifications please open an issue
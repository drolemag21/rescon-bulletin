---
title: "CISA lists exploited weak-credential flaw in CAREL boss HVAC and refrigeration supervisors"
date: 2026-12-30T00:27:00Z
lastmod: 2026-12-30T00:27:00Z
label: confirmed
label_history:
  - { at: 2026-12-30T00:27:00Z, label: confirmed }
sectors: [food]
countries: [us]
sources:
  - { name: "CISA (KEV, Dec 29)", url: "https://www.cisa.gov/news-events/alerts/2026/12/29/cisa-adds-four-known-exploited-vulnerabilities-catalog", tier: "1" }
submitted_by: rescon
significant: false
correction: null
discord_thread_id: null
---
What
: On December 29 CISA listed CVE-2026-149358 in CAREL boss supervisors as exploited. A built-in admin account has predictable credentials, so anyone reaching the web interface can change set points, schedules and alarms.

Who
: Unknown. No attribution has been made public.

Status
: Federal agencies must apply CAREL's mitigations by January 1, with forensic triage. CISA has issued no dedicated ICS advisory beyond the catalog entry.

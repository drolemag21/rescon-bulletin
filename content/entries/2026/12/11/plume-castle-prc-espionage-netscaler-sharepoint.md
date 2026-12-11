---
title: "Mandiant details PLUME CASTLE, suspected Chinese espionage cluster hiding in NetScaler bootloaders"
date: 2026-12-11T12:26:00Z
lastmod: 2026-12-11T12:26:00Z
label: reported
label_history:
  - { at: 2026-12-11T12:26:00Z, label: reported }
sectors: [telecom, defense]
countries: [us, eu]
sources:
  - { name: "Google Threat Intelligence Group / Mandiant", url: "https://cloud.google.com/blog/topics/threat-intelligence/from-edge-appliances-to-fileless-windows-residency-plume-castle-deploys-flashhill-bootkit-and-coldstart-memory-only-framework", tier: "2" }
submitted_by: rescon
significant: false
correction: null
discord_thread_id: null
---
What
: Google and Mandiant described months-long intrusions between July 2025 and July 2026 at telecom, aerospace and other organizations in North America and Europe. The group planted malware at the bootloader level of Citrix NetScaler appliances. It also used a SharePoint zero-day, CVE-2026-56164, patched in July.

Who
: PLUME CASTLE, which Google assesses as a suspected China-nexus espionage cluster.

Status
: Google says patching or rebooting alone will not remove the implants. Its report lists detection guidance.

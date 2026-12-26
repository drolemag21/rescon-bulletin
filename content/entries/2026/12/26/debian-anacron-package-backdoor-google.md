---
title: "Google finds year-old backdoor in Debian's Anacron package, also shipped in Ubuntu 26.10 and Kali"
date: 2026-12-26T00:26:00Z
lastmod: 2026-12-26T00:26:00Z
label: reported
label_history:
  - { at: 2026-12-26T00:26:00Z, label: reported }
sectors: [it]
countries: [us]
sources:
  - { name: "BleepingComputer", url: "https://www.bleepingcomputer.com/news/security/google-finds-year-old-anacron-backdoor-affecting-debian-ubuntu-kali-linux/", tier: "3" }
submitted_by: rescon
significant: false
correction: null
discord_thread_id: null
---
What
: Google researchers disclosed a backdoor hidden in Debian's Anacron package (CVE-2026-159651). Debian test builds since December 2025 carried it, as did Ubuntu 26.10 and Kali Linux. It lets someone with local access run commands as root.

Who
: Unknown. The code arrived in a commit from a contributor using the name "Henri P".

Status
: Debian removed it in version 2.3-53.1 on December 24. Debian 13 stable is unaffected. Whether it was used in attacks is unclear.

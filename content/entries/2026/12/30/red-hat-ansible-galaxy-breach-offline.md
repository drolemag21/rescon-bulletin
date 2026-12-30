---
title: "Red Hat takes Ansible Galaxy registry offline after breach"
date: 2026-12-30T00:27:00Z
lastmod: 2026-12-30T00:27:00Z
label: reported
label_history:
  - { at: 2026-12-30T00:27:00Z, label: reported }
sectors: [it]
countries: [us]
sources:
  - { name: "BleepingComputer", url: "https://www.bleepingcomputer.com/news/security/red-hat-takes-ansible-galaxy-offline-following-security-breach/", tier: "3" }
submitted_by: rescon
significant: false
correction: null
discord_thread_id: null
---
What
: Red Hat took the Ansible Galaxy automation registry offline. Security firm Lava reported that attackers exploited a zero-day in its import worker on December 7. They stole admin credentials, tokens and an AWS key, and uploaded six collections.

Who
: Unknown. Lava suspects AI tools were used.

Status
: Red Hat is still investigating and the site stays offline. Lava advises auditing collections downloaded since December 7 and revoking Galaxy's GitHub app access.

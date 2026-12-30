---
title: "Citrix says attackers breached its Endpoint Management cloud service and copied customer secrets"
date: 2026-12-29T12:26:00Z
lastmod: 2026-12-30T00:27:00Z
label: reported
label_history:
  - { at: 2026-12-29T12:26:00Z, label: reported }
sectors: [it]
countries: [us]
sources:
  - { name: "BleepingComputer", url: "https://www.bleepingcomputer.com/news/security/citrix-urges-customers-to-rotate-api-keys-access-tokens-after-cloud-breach/", tier: "3" }
  - { name: "SecurityWeek", url: "https://www.securityweek.com/citrix-cloud-service-hacked-via-known-apache-vulnerability/", tier: "3" }
  - { name: "The Record", url: "https://therecord.media/citrix-cyberattack-breach-cloud", tier: "3" }
  - { name: "CyberScoop", url: "https://cyberscoop.com/citrix-endpoint-management-cloud-breach-cve-2026-90436-apache-axis/", tier: "3" }
submitted_by: rescon
significant: false
correction: null
discord_thread_id: null
---
What
: Citrix said an attacker got into its Endpoint Management (CEM) cloud production environment on December 24 through a known Apache Axis flaw, CVE-2026-90436. Customer data was copied, including device details, location history, credentials, tokens, certificates and keys.

Who
: Unknown. Citrix has not attributed the attack.

Status
: Citrix rebuilt the service and tells all CEM cloud customers to rotate keys and credentials. The number affected is undisclosed. The same flaw was exploited on unpatched XenMobile servers.

---
layout: post
title: "Network Device Security Digest - 2026-12-09"
date: 2026-12-09 20:26:12 +0000
edition: daily
critical_count: 1
item_count: 11
kev: "CVE-2026-111497, CVE-2026-142748"
analysis_mode: "claude-code-action"
categories: digest
---

# Network Device Security Digest — 2026-12-09

*daily edition · window 24h · 23 feeds · 11 items · 1 critical · generated 2026-12-09 20:26 UTC*

> Scope: firewalls, VPN gateways, routers, switches, wireless controllers, load balancers, management platforms and SD-WAN edge. Everything else is filtered out.

---

## 📌 Top story — Ivanti patches a maximum-severity ITSM remote code execution flaw; exploit attempts seen within a day

Ivanti has released patches for a maximum-severity (CVSS 10.0) remote code execution flaw in its IT Service Management (ITSM) platform. The flaw needs no authentication, and reporting places it in the same patch cycle as two further CVSS 10.0 issues in SAP Commerce Cloud and new firewall fixes from WatchGuard. One day after disclosure, a honeypot captured an exploit attempt against Ivanti ITSM, although which bug the attempt targeted is not confirmed.

ITSM is a management platform, not a single gateway, and that is what makes this the lead item of the cycle. These servers hold privileged service-account credentials, inventory of the estate, and in many organisations the workflow that approves and executes network changes. Code execution on that tier is a route to the firewalls, VPN concentrators and switches it administers, and Ivanti's own history with internet-facing appliances means these hosts are routinely reachable from outside.

Treat exposure as the first question and patch level as the second. The relevant fixed builds are listed in Ivanti's advisory - confirm your running version against that table rather than against any version number quoted in press coverage. If the server has been internet-reachable, assume credential exposure as well as code execution and rotate on that basis.

In the same window, CISA added CVE-2026-142748 ("NemesIIS", Microsoft IIS/ASP.NET) to the KEV catalog with a 2026-12-12 due date; reporting says a single unauthenticated HTTP request is enough, and that applications fronted by IIS - including Citrix remote access portals and RD Web Access - are in scope. Anyone who publishes a remote-access portal through IIS should treat that as a second same-week action.

**Do this first**

- Inventory every Ivanti ITSM instance, note which are reachable from the internet, and remove public exposure of those first - management access behind VPN or a management VLAN only.
- Confirm the running build against the fixed-release table in Ivanti's advisory and schedule the upgrade; do not rely on version numbers quoted in news coverage.
- After patching, rotate ITSM local admin credentials, API keys, service accounts and any stored device credentials - a pre-patch compromise survives the upgrade.
- Review ITSM for unexpected admin users, scheduled tasks, modified web resources and outbound connections, and pull web logs for unauthenticated POSTs to application endpoints around and before the disclosure date.
- Separately, identify remote-access portals published through Microsoft IIS/ASP.NET (including Citrix portals and RD Web Access) and apply the Microsoft fix for CVE-2026-142748 ahead of the CISA KEV due date of 2026-12-12.
- Apply this week's WatchGuard firewall advisories in the same change window; check the vendor advisory for the fixed release.

---

> **On the CISA KEV catalog in this edition:** CVE-2026-111497, CVE-2026-142748 — treat these as confirmed-exploited and patch on an emergency change.

## Executive summary

- Ivanti patched a CVSS 10.0 unauthenticated remote code execution flaw in its ITSM management platform; an exploit attempt against ITSM was captured by a honeypot a day after disclosure, though the targeted bug is unconfirmed.
- CISA added CVE-2026-142748 ("NemesIIS", Microsoft IIS/ASP.NET) to KEV on 2026-12-09 with a 2026-12-12 due date; a single unauthenticated HTTP request is reported to be enough, and Citrix remote access portals and RD Web Access are named as affected application tiers.
- Cisco rated an Anti-Spam engine code injection flaw in AsyncOS for Secure Email Gateway as Critical: a crafted SMTP header yields command execution as root, unauthenticated and remote.
- Cisco's October Node.js advisory carries KEV-listed CVE-2026-111497 (Brotli decoder) plus three TLS/DNS validation flaws into Cisco products that bundle Node.js.
- Patch Tuesday also brought firewall fixes from WatchGuard and advisories from Arista, Ivanti, Fortra, Adobe and Nvidia - check each vendor advisory for the fixed releases.
- Sophos opened Appliance Integrity Monitoring, its on-device compromise detection for Sophos Firewall, to other Linux appliance makers as an OEM component.

---

## Items by vendor

## Cisco

*3 item(s) — 1 critical, 1 high, 1 watch*

### SD-WAN / SASE

#### ⚪ WATCH — Secure Connectivity: Cisco Secure Access and Amazon VPC SSE connect

*[Cisco Security Blog](https://blogs.cisco.com/security/cisco-secure-access-and-amazon-vpc-sse-connect/) · 2026-12-09* 

> Cisco Secure Access now interconnects with Amazon VPC SSE connect, pairing AWS global connectivity with Cisco's security service edge for branches and cloud workloads.

**Affected:** Cisco Secure Access deployments using AWS connectivity.  

**What happened.** Cisco described an integration in which Amazon VPC SSE connect and Cisco Secure Access combine AWS global connectivity with Cisco security enforcement for distributed users, branches, applications and clouds.

**Why it matters.** Architecture news, not a vulnerability. It matters only as a design option: moving branch egress onto a cloud SSE path changes where policy is enforced and where logs live, and the trust in the underlay and the tunnel authentication becomes the control that carries the traffic.

**Recommended actions**

- If evaluating this path, confirm which traffic classes bypass the SSE tunnel and ensure fail-open behaviour at the branch edge is an explicit decision, not a default.
- Restrict Secure Access administrative portal access to named admins with MFA, and send its logs to the SIEM alongside firewall logs so branch egress remains auditable.
- Audit the branch templates that would be pushed as part of the integration for insecure overrides before rollout.

**Legacy / unpatchable gear.** Branch routers too old to support current tunnel ciphers or the agent should not be retrofitted onto a cloud SSE design; keep them behind a supported edge device and schedule replacement.

**Detection.** Alert on branch traffic egressing outside the expected SSE tunnel and on tunnel flaps that coincide with policy bypass.

📄 **[Read the full report at Cisco Security Blog →](https://blogs.cisco.com/security/cisco-secure-access-and-amazon-vpc-sse-connect/)**

### Other

#### 🔴 CRITICAL — Cisco Secure Email Gateway Code Injection Vulnerability

*[Cisco PSIRT](https://sec.cloudapps.cisco.com/security/center/content/CiscoSecurityAdvisory/cisco-sa-esa-code-inj-8zUTerfW) · 2026-12-09* `vendor-advisory`

> A crafted SMTP header can give an unauthenticated attacker root command execution on Cisco Secure Email Gateway via the AsyncOS Anti-Spam engine.

**Affected:** Cisco AsyncOS Software for Cisco Secure Email Gateway, Anti-Spam engine. The collected text does not name affected or fixed versions - check the Cisco advisory for the fixed release.  

**What happened.** A code injection vulnerability in the Anti-Spam engine of Cisco AsyncOS for Secure Email Gateway allows an unauthenticated remote attacker to inject arbitrary code and execute commands with root privileges on the underlying operating system. The cause is insufficient protection in email header parsing; an attacker exploits it by sending a crafted email message with code hidden in certain SMTP headers through an affected device. Cisco assigned the advisory a Security Impact Rating of Critical rather than Medium because the impact results from a chain of individually lower-rated weaknesses.

**Why it matters.** The attack surface is inbound email, which the appliance exists to accept from anyone, so there is no network control that removes exposure short of patching. Root on the email gateway means mail interception and modification, access to the credentials and certificates on the appliance, and a foothold in whatever zone the appliance sits in - often one with reach into internal mail and directory infrastructure.

**Recommended actions**

- Treat this as an emergency change: confirm the running AsyncOS version against the fixed release in Cisco's advisory and upgrade every Secure Email Gateway, including any virtual appliances and hot standby units.
- If the upgrade cannot happen immediately, apply any workaround Cisco documents in the advisory; disabling inbound mail is the only alternative control, since the attack arrives as ordinary SMTP.
- After patching, rotate appliance admin credentials, API keys, LDAP/AD bind accounts and certificates stored on the gateway, and terminate active management sessions.
- Confirm the gateway cannot reach beyond what it needs: egress ACLs to the internet, no management access from untrusted interfaces, administration from a management VLAN only.
- Export the configuration and review it for unexpected admin users, new message filters or content filters, altered quarantine routing and modified system scripts.

**Legacy / unpatchable gear.** Email security appliances past end of support will not receive an AsyncOS fix. Stop publishing them as an inbound MX, move inbound mail to a supported gateway or hosted service, and keep the old appliance offline rather than attempting compensating controls - the exposure is the mail flow itself.

**Detection.** Alert on any process execution or outbound network connection from the appliance that is not part of normal mail flow, and on new local accounts. Review mail logs for messages with unusually long or malformed SMTP headers, and preserve them for analysis rather than purging.

📄 **[Read the full report at Cisco PSIRT →](https://sec.cloudapps.cisco.com/security/center/content/CiscoSecurityAdvisory/cisco-sa-esa-code-inj-8zUTerfW)**

#### 🟠 HIGH — Vulnerabilities in Node.js and Brotli Affecting Cisco Products: October 2026

*[Cisco PSIRT](https://sec.cloudapps.cisco.com/security/center/content/CiscoSecurityAdvisory/cisco-sa-oct2026-node-js-Jj3SQ19u) · 2026-12-09* `KEV` `vendor-advisory`

> Cisco's October Node.js advisory pulls four high-severity flaws into Cisco products, including KEV-listed Brotli decoder bug CVE-2026-111497 with potential remote code execution.

**Affected:** Cisco products that bundle Node.js release lines 22.x, 24.x or 26.x. The advisory does not name the product list or fixed releases in the collected text - check the Cisco advisory for the affected-product table and the fixed release.  
**CVEs:** [CVE-2026-105482](https://nvd.nist.gov/vuln/detail/CVE-2026-105482), [CVE-2026-105483](https://nvd.nist.gov/vuln/detail/CVE-2026-105483), [CVE-2026-106069](https://nvd.nist.gov/vuln/detail/CVE-2026-106069), [CVE-2026-111497](https://nvd.nist.gov/vuln/detail/CVE-2026-111497) **[KEV]**  

**What happened.** On October 21, 2026 Node.js published fixes for multiple vulnerabilities; Cisco's advisory carries four of them at Security Impact Rating High into its own products: CVE-2026-111497 (Brotli decoder out-of-bounds write, potential remote code execution), CVE-2026-105482 (DNS resolution truncation via embedded NUL characters), CVE-2026-105483 (TLS hostname validation bypass using fullwidth IP digits) and CVE-2026-106069 (TLS hostname validation bypass with noncanonical IP addresses).

**Why it matters.** CVE-2026-111497 is in the CISA KEV catalog (added 2026-10-27, due 2026-11-10), so the Brotli bug is being exploited somewhere, and a decoder reachable from a compressed stream is reachable from the network. The two TLS hostname validation bypasses matter on a different axis: a device that accepts a mismatched certificate can have its outbound management, telemetry or update traffic intercepted.

**Recommended actions**

- Pull the affected-product table from the Cisco advisory and match it against your Cisco inventory; the vulnerability is in a bundled component, so the affected list will not follow product family boundaries.
- Upgrade matched products to the fixed release named in the advisory - do not assume a release number from the Node.js advisory maps to a Cisco build.
- Where no fixed release is published for a product you run, restrict management-plane reachability to a dedicated management VLAN and deny untrusted sources until one is.
- Treat CVE-2026-111497 as KEV work with a past-due date: record patched / mitigated / accepted risk per device group in the change record.

**Legacy / unpatchable gear.** Products past end of software maintenance will not receive a Node.js refresh. Isolate them behind a supported inspecting firewall, deny inbound access from untrusted zones, and manage them only from a dedicated jump host with full session logging until replaced.

**Detection.** Alert on certificate validation failures and on new outbound TLS sessions from device management interfaces to unexpected destinations. For the Brotli path, watch for crashes or restarts of HTTP-facing services on affected devices and ship those logs to the SIEM.

📄 **[Read the full report at Cisco PSIRT →](https://sec.cloudapps.cisco.com/security/center/content/CiscoSecurityAdvisory/cisco-sa-oct2026-node-js-Jj3SQ19u)**

---

## Ivanti

*2 item(s) — 2 high*

### Management platforms

#### 🟠 HIGH — Ivanti warns of max-severity ITSM remote code execution flaw

*[BleepingComputer](https://www.bleepingcomputer.com/news/security/ivanti-warns-of-max-severity-itsm-remote-code-execution-flaw/) · 2026-12-09* 

> Ivanti patched a maximum-severity remote code execution flaw in its IT Service Management platform that works against unpatched systems.

**Affected:** Ivanti IT Service Management (ITSM) platforms. No fixed version is stated in the collected text - check the Ivanti advisory for the fixed release.  

**What happened.** Ivanti patched a maximum-severity vulnerability in its ITSM platforms that can be exploited to gain remote code execution on unpatched systems.

**Why it matters.** ITSM is the tier that holds privileged credentials for and the change workflow over the network estate, so code execution there is a credible route to firewalls, VPN gateways and switches. Reporting in the same cycle describes an exploit attempt against Ivanti ITSM captured by a honeypot a day after disclosure.

**Recommended actions**

- Identify all ITSM instances and which are internet-reachable; remove public exposure of the management interface and require VPN or management-network access.
- Confirm the running build against Ivanti's fixed-release table and upgrade; prioritise externally reachable servers.
- Rotate ITSM administrator credentials, API keys, integration tokens and any device or domain service accounts stored in the platform after the upgrade.
- Reduce the platform's standing privilege: scope integration accounts to read-only where the workflow allows, and require approval for any automated configuration write to network devices.
- Hunt for compromise - unexpected local or application admin accounts, new scheduled tasks, modified web resources, and outbound connections from the ITSM host.

**Legacy / unpatchable gear.** An ITSM deployment on an unsupported release or unsupported underlying OS will not get this fix. Take it off any internet-facing path, restrict access to a dedicated jump host with session logging, and set a migration date; its stored credentials should be rotated and scoped down regardless.

**Detection.** Alert on authentication to ITSM from outside expected networks, on unauthenticated requests reaching application endpoints, and on the ITSM service account authenticating to network devices outside change windows.

📄 **[Read the full report at BleepingComputer →](https://www.bleepingcomputer.com/news/security/ivanti-warns-of-max-severity-itsm-remote-code-execution-flaw/)**

#### 🟠 HIGH — Hackers Target Ivanti ITSM a Day After Max-Severity Flaw Comes to Light

*[SecurityWeek](https://www.securityweek.com/hackers-target-ivanti-itsm-a-day-after-max-severity-flaw-comes-to-light/) · 2026-12-09* 

> A honeypot captured an exploit attempt against Ivanti ITSM one day after a CVSS 10 flaw was disclosed, though which bug was targeted remains unclear.

**Affected:** Internet-facing Ivanti IT Service Management (ITSM) instances.  

**What happened.** A honeypot recorded an exploitation attempt against Ivanti ITSM a day after the disclosure of a CVSS 10 vulnerability. The report states the targeted bug remains unclear.

**Why it matters.** Attacker interest in the platform is confirmed even if the specific flaw is not, which collapses the planning assumption that a max-severity disclosure leaves weeks before scanning starts. Internet-facing ITSM instances should be treated as actively probed now.

**Recommended actions**

- Treat internet-facing ITSM as under attack: patch to Ivanti's fixed release immediately or remove the external publication until you can.
- Pull web and application logs back to the disclosure date and look for unauthenticated requests to application endpoints, unexpected 200 responses and new files under web directories.
- Rotate ITSM credentials, API keys and stored service accounts even if you patched promptly, since probing predates most organisations' change windows.
- Add the ITSM hostnames to your external monitoring and alert on any successful unauthenticated request path.

**Legacy / unpatchable gear.** Unsupported ITSM deployments that cannot be patched must come off the internet entirely; serve them only through a VPN or jump host and set a migration date.

**Detection.** Alert on unauthenticated POST requests to ITSM application paths, on new local or application administrator accounts, and on outbound connections initiated by the ITSM host.

📄 **[Read the full report at SecurityWeek →](https://www.securityweek.com/hackers-target-ivanti-itsm-a-day-after-max-severity-flaw-comes-to-light/)**

---

## Multiple

*2 item(s) — 1 high, 1 medium*

### Switches

#### 🟡 MEDIUM — Enterprise Patch Tuesday: Adobe, Fortra, Ivanti, Nvidia Fix Vulnerabilities

*[SecurityWeek](https://www.securityweek.com/enterprise-patch-tuesday-adobe-fortra-ivanti-nvidia-fix-vulnerabilities/) · 2026-12-09* 

> December Patch Tuesday brought network-relevant advisories from Arista, WatchGuard and Ivanti alongside Adobe, Fortra and Nvidia fixes.

**Affected:** Arista, WatchGuard and Ivanti products among others. The collected summary names no CVEs, products or fixed versions - check each vendor advisory for the affected products and fixed releases.  

**What happened.** Adobe, Arista, Fortra, Ivanti, Nvidia and WatchGuard published their Patch Tuesday security advisories.

**Why it matters.** Arista switch and CloudVision advisories and WatchGuard Fireware advisories are the network-estate portion of this cycle, and they arrive in the same week as a CVSS 10.0 Ivanti ITSM flaw, so change-window contention is the practical risk rather than any single bug named here.

**Recommended actions**

- Pull the Arista, WatchGuard and Ivanti advisory pages directly and match the listed products and versions against your asset inventory.
- Rank the resulting work by exposure: internet-facing firewalls and management platforms before core switches, then schedule the switch NOS upgrades with a validated hitless path for core and distribution first.
- Restrict the management plane on anything you cannot patch this cycle - management ACLs, control-plane policing, out-of-band only.
- Record patched / mitigated / accepted risk per device group so next month's cycle starts from a known state.

**Legacy / unpatchable gear.** Switches and firewalls outside the supported release train will not appear in these advisories' fixed-version tables at all. Treat absence from the table as 'no fix': segment the device, restrict management to a jump host, and schedule replacement.

**Detection.** Ship device logs to the SIEM and alert on admin logins, configuration changes and firmware changes on every platform in the list.

📄 **[Read the full report at SecurityWeek →](https://www.securityweek.com/enterprise-patch-tuesday-adobe-fortra-ivanti-nvidia-fix-vulnerabilities/)**

### Management platforms

#### 🟠 HIGH — Ivanti, SAP, and WatchGuard Patch Critical Flaws, Including Three CVSS 10.0 Bugs Requiring No Login

*[The Hacker News](https://thehackernews.com/2026/12/ivanti-sap-and-watchguard-patch.html) · 2026-12-09* 

> Three CVSS 10.0 unauthenticated flaws shipped in one cycle - the worst giving remote code execution on Ivanti ITSM servers - alongside WatchGuard firewall fixes.

**Affected:** Ivanti IT Service Management (ITSM) servers, SAP Commerce Cloud, and WatchGuard firewalls. Fixed versions are not stated in the collected text - check each vendor advisory for the fixed release.  

**What happened.** Ivanti, SAP and WatchGuard released patches for critical flaws in enterprise software and firewalls, including three rated 10.0 on CVSS and exploitable without authentication. The most severe allows a remote attacker to run code on Ivanti ITSM servers; the other two allow outsiders to read and change protected data in SAP Commerce Cloud.

**Why it matters.** The Ivanti ITSM flaw is the one that touches the network estate: ITSM holds privileged credentials and the change workflow for the devices it administers, so code execution there is a path onto firewalls and VPN gateways. The WatchGuard fixes land in the same window and compete for the same change slot.

**Recommended actions**

- Patch Ivanti ITSM first, prioritising internet-reachable instances; confirm the running build against Ivanti's fixed-release table.
- Apply the WatchGuard Fireware advisories to your firewall fleet, HA pair secondary first, and verify config sync after the upgrade.
- Remove management access (HTTPS/SSH/API) for both platforms from any internet-facing interface; restrict to a management VLAN or out-of-band network.
- Rotate local admin credentials, API keys and VPN pre-shared keys on the patched devices, and enforce MFA on all administrative and VPN accounts.

**Legacy / unpatchable gear.** WatchGuard hardware past end of support will not receive Fireware fixes: isolate it behind a supported inspecting firewall, deny inbound from untrusted zones, and set a replacement date with a budget owner. Document the accepted risk until then.

**Detection.** Alert on administrative logins to ITSM and to firewall management from outside the management network, and on configuration or firmware changes outside change windows. Review firewall admin audit logs for accounts you do not recognise.

📄 **[Read the full report at The Hacker News →](https://thehackernews.com/2026/12/ivanti-sap-and-watchguard-patch.html)**

---

## Microsoft

*1 item(s) — 1 high*

### VPN gateways

#### 🟠 HIGH — NemesIIS flaw exposes Microsoft IIS servers to zero-click attacks

*[BleepingComputer](https://www.bleepingcomputer.com/news/security/nemesiis-flaw-exposes-microsoft-iis-servers-to-zero-click-attacks/) · 2026-12-09* `KEV`

> NemesIIS (CVE-2026-142748) lets a single unauthenticated HTTP request breach applications built on Microsoft IIS and ASP.NET, including Citrix remote access portals and RD Web Access.

**Affected:** Microsoft Internet Information Services and ASP.NET, and the corporate applications published through them - reporting names Exchange, RD Web Access and Citrix remote access portals. Fixed builds are not stated in the collected text - check the Microsoft advisory for the fixed release.  
**CVEs:** [CVE-2026-142748](https://nvd.nist.gov/vuln/detail/CVE-2026-142748) **[KEV]**  

**What happened.** A critical code injection flaw in the ASP.NET dynamic compilation pipeline, dubbed NemesIIS, can be triggered by one specially crafted HTTP request path with no authentication, giving arbitrary code execution on the server. CISA added CVE-2026-142748 to the KEV catalog on 2026-12-09 with a due date of 2026-12-12.

**Why it matters.** This is not a network-device bug, but for most organisations the remote-access front door is published through IIS somewhere: a Citrix portal, RD Web Access, or a reverse-proxied management application. Zero-click code execution on that tier sits in front of the authentication it was supposed to enforce, and the three-day KEV deadline reflects how little time the fix window allows.

**Recommended actions**

- Enumerate internet-facing IIS/ASP.NET sites, specifically any remote access portal, RD Web Access instance or device-management application published through them, and apply the Microsoft fix before the 2026-12-12 KEV due date.
- Where the fix cannot be applied in time, put the portal behind a reverse proxy or WAF policy that rejects anomalous request paths, or take the external publication down until patched.
- After patching, terminate active sessions and revoke session tokens on affected remote-access portals, and rotate service-account credentials and certificates held on those servers.
- Confirm the authentication tier behind the portal (Citrix Gateway, NetScaler, VPN concentrator) has its own MFA enforced, so a compromised web front end does not equal a session.

**Legacy / unpatchable gear.** Unsupported Windows Server or .NET Framework versions behind a remote-access portal will not get this fix. Remove the external publication, place the host in an isolated segment with no inbound access from untrusted zones, and front remote access with a supported gateway instead.

**Detection.** Search IIS logs for unauthenticated requests with unusual or long paths to .aspx handlers around and before the disclosure date, and for 200 responses to paths your application does not define. Alert on w3wp.exe spawning child processes and on new outbound connections from web servers.

📄 **[Read the full report at BleepingComputer →](https://www.bleepingcomputer.com/news/security/nemesiis-flaw-exposes-microsoft-iis-servers-to-zero-click-attacks/)**

---

## Sophos

*1 item(s) — 1 medium*

### Firewalls

#### 🟡 MEDIUM — Sophos offers kernel-level security monitoring to Linux appliance manufacturers

*[Help Net Security](https://www.helpnetsecurity.com/2026/12/09/sophos-appliance-integrity-monitoring/) · 2026-12-09* 

> Sophos is making Appliance Integrity Monitoring, the kernel-level compromise detection built for Sophos Firewall, available to other Linux appliance manufacturers as an OEM component.

**Affected:** Sophos Firewall, where the capability was developed, and Linux-based appliances from manufacturers who license it.  

**What happened.** Sophos announced that Sophos Appliance Integrity Monitoring (AIM) is now available as an OEM solution. The on-device compromise detection capability was developed to defend Sophos Firewall and is intended to help product security teams detect and investigate signs of compromise inside the appliances they ship, including malicious activity designed to blend into legitimate system operations.

**Why it matters.** Edge appliances are where defenders have the least visibility: the operator usually cannot install an agent, read the kernel state or run forensics on a vendor-sealed box, which is exactly why implant-style persistence on firewalls and VPN gateways has been so durable. On-device integrity monitoring shipped by the manufacturer is one of the few ways that gap closes, so it is worth asking for by name during procurement.

**Recommended actions**

- On Sophos Firewall, confirm whether AIM is enabled on your firmware level and that its alerts are reaching your SIEM rather than only the local console.
- Add a procurement question for every network appliance vendor: what on-device integrity or compromise detection does the platform provide, and can its output be exported off the box?
- Where no such capability exists, compensate externally - NetFlow baselining per appliance, alerting on new outbound flows from management interfaces, and periodic config export and diff.
- Record, per appliance model, whether you have any means of detecting on-device compromise; treat models where the answer is no as high-risk assets.

**Legacy / unpatchable gear.** Legacy appliances will never gain this kind of telemetry. Monitor them from the network side instead: NetFlow baseline, alert on any new outbound destination or protocol from the appliance, and keep them behind a supported inspecting firewall.

**Detection.** Forward appliance integrity and system-event logs to the SIEM and alert on integrity violations, unexpected process execution and firmware or boot-chain changes.

📄 **[Read the full report at Help Net Security →](https://www.helpnetsecurity.com/2026/12/09/sophos-appliance-integrity-monitoring/)**

---

## Check Point

*1 item(s) — 1 watch*

### Other

#### ⚪ WATCH — The Biggest Takeaway from the AI Cryptography News: Build for the Next Change

*[Check Point Blog](https://blog.checkpoint.com/security/the-biggest-takeaway-from-the-ai-cryptography-news-build-for-the-next-change/) · 2026-12-09* `AI` `AI-defense`

> AI-assisted cryptography research against the lattice math behind ML-KEM and ML-DSA prompted an NSA call to accelerate post-quantum migration immediately.

**Affected:** Post-quantum algorithms ML-KEM and ML-DSA as adopted in products, and by extension the IPsec and TLS stacks on network devices that will carry them.  

**What happened.** On November 30 Anthropic published research describing a theoretical quantum attack on the lattice mathematics underpinning ML-KEM and ML-DSA, the NIST post-quantum standards organisations are being asked to adopt. Two days later the NSA told owners, operators and vendors of national security systems to immediately accelerate their move to post-quantum cryptography, citing discoveries that frontier AI companies had privately disclosed to the U.S. government.

**Why it matters.** No device is vulnerable today and no practical attack is described, but the migration timeline for the crypto terminating on VPN gateways, load balancers and firmware trust chains just moved. The constraint for network teams is crypto-agility: platforms whose cipher suites are pinned by hardware offload or an unsupported OS cannot absorb a standards change at all, and those are the devices that need a replacement plan rather than a patch.

**Recommended actions**

- Inventory IKE proposals, TLS versions, cipher suites and certificate signature algorithms per device group on VPN gateways, load balancers and management planes.
- Separate the estate into platforms that can be re-ciphered by configuration and platforms pinned by hardware or firmware; the second list is the post-quantum migration backlog.
- Ask each vendor in writing for its post-quantum roadmap for IPsec and TLS on the models you run, and which current hardware will support it; keep the answers with the asset records.
- Shorten certificate and pre-shared key lifetimes now so that a future algorithm change is a routine rotation rather than a project.

**Legacy / unpatchable gear.** Devices that cannot negotiate current cipher suites will never support post-quantum ones. Terminate external crypto on a supported gateway in front of them, keep them off internet-reachable paths, and set a replacement date with a budget owner.

**Detection.** Report on negotiated cipher suites and key sizes from VPN and load balancer logs, and alert on downgrade to legacy suites or on certificate validation failures.

**AI angle.** AI-assisted research is now producing cryptanalytic results that move national guidance, and the NSA cited private disclosures from frontier AI companies as the trigger.

📄 **[Read the full report at Check Point Blog →](https://blog.checkpoint.com/security/the-biggest-takeaway-from-the-ai-cryptography-news-build-for-the-next-change/)**

---

## Zscaler

*1 item(s) — 1 watch*

### SD-WAN / SASE

#### ⚪ WATCH — Zscaler gives security teams a way to retrace AI agent actions after an incident

*[Help Net Security](https://www.helpnetsecurity.com/2026/12/09/zscaler-ai-security-innovations/) · 2026-12-09* `AI` `AI-defense`

> Zscaler announced AI security capabilities to discover AI agents, track their activity, control their actions and retrace them after an incident.

**Affected:** Zscaler customers adopting AI agents across their environment.  

**What happened.** Zscaler launched new AI security capabilities intended to let organisations discover AI agents, understand their activity, control their actions and protect sensitive information wherever the agents operate, giving security teams a way to retrace AI agent actions after an incident.

**Why it matters.** Relevant to network teams only where their security edge is the enforcement point: if AI agents reach internal applications and network management through an SSE path, that path is where undeclared agents can be discovered and where the audit trail has to exist. The collected summary names no individual product, version or availability date.

**Recommended actions**

- Inventory which AI agents and assistants can reach network management interfaces, and route that access through an enforcement point that logs per-action rather than per-session.
- Scope agent credentials to read-only for device state and require human approval for any configuration write.
- Confirm your SSE or proxy logs retain enough detail to reconstruct an agent's actions after an incident, and that retention matches your investigation window.
- Test AI-facing management surfaces for prompt injection from attacker-controlled data such as device logs, hostnames and ticket text before letting an agent act on them.

**Legacy / unpatchable gear.** Legacy devices with no API and no granular audit logging cannot be safely exposed to agent-driven automation at all; keep them under manual change control behind a logged jump host.

**Detection.** Alert on API or CLI access to network devices from agent service accounts outside change windows, and on agent credentials used from unexpected source networks.

**AI angle.** Discovery, control and post-incident reconstruction of AI agent activity, positioned as a security-edge capability.

📄 **[Read the full report at Help Net Security →](https://www.helpnetsecurity.com/2026/12/09/zscaler-ai-security-innovations/)**

---

## 🛡️ Vendor AI defences introduced

AI capabilities the vendors shipped this cycle - the answer side of the AI story.

### Zscaler

**AI security innovations for AI agents (agent discovery, activity visibility, action control, data protection)** — Announced capabilities to discover AI agents, understand their activity, control their actions and protect sensitive information wherever the agents operate. The source presents it as giving security teams a way to retrace AI agent actions after an incident.

- *Defends against:* Undeclared or unmanaged AI agents operating against enterprise applications and data, and the absence of an audit trail when an agent-driven incident has to be reconstructed.
- *Availability:* announced - the source names no individual product, version or date
- *Worth evaluating if:* You already terminate user and branch traffic on Zscaler's security edge and are rolling out AI agents that will reach internal applications or network management; the enforcement and logging point is the same path.
- 📄 [Read the announcement at Help Net Security →](https://www.helpnetsecurity.com/2026/12/09/zscaler-ai-security-innovations/)

---

## 🧠 AI & network devices — AI-assisted cryptanalysis research pushes post-quantum migration onto the network team's plate

Check Point's write-up of the week's cryptography news states the sequence plainly: on November 30 Anthropic published research describing a theoretical quantum attack on the lattice mathematics underpinning ML-KEM and ML-DSA, the NIST post-quantum standards organisations are being asked to adopt; two days later the NSA told owners, operators and vendors of national security systems to immediately accelerate their move to post-quantum cryptography, citing discoveries that frontier AI companies had privately disclosed to the U.S. government.

Nothing here is a vulnerability in a network device, and no attack is known to be practical. What changed is the planning horizon for the crypto that terminates on your gear: IKEv2/IPsec tunnels, TLS on VPN portals and load balancers, and the signature algorithms in device firmware trust chains. The actionable reading is crypto-agility rather than a specific algorithm swap - an estate where the cipher suite is pinned by hardware or an unsupported OS cannot respond to a change like this at all.

Separately, a hacker-news predictions piece this cycle argues the gap between vulnerability discovery and exploitation is narrowing to three days or less. Treat that as a reason to shorten the patch window on internet-facing network devices, not as a measurement.

**Vendors with an AI angle in this edition:** Check Point, Zscaler

**Preventing it on current systems**

- Inventory the cryptography actually in use on VPN gateways, load balancers and management planes: IKE proposals, TLS versions and cipher suites, certificate signature algorithms and key sizes, per device group.
- Record which platforms can be re-keyed or re-ciphered by configuration alone and which are pinned by hardware crypto offload or firmware - the second list is your real post-quantum migration backlog.
- Ask each network vendor, in writing, for its post-quantum roadmap for IPsec and TLS on the models you run, and for which current hardware will support it; keep the answers with the asset records.
- Shorten the patch SLA for internet-facing network devices to days, and drive it from KEV and vendor advisories rather than a quarterly cycle.
- Treat any AI/LLM or AIOps integration on network gear as a privileged admin path: scoped read-only credentials, no unattended configuration writes, full audit trail.

**Preventing it on legacy / end-of-life systems**

- Gear that cannot negotiate modern cipher suites will not get post-quantum support either: put it behind a supported terminating gateway and set a replacement date with a budget owner.
- Where legacy tunnels must stay, shorten key lifetimes and rotate pre-shared keys on a schedule, and keep the devices off any internet-reachable path.
- Monitor legacy crypto endpoints as high-risk assets - NetFlow baseline, alert on new outbound flows and on management-plane logins.

---

<!--index
{
 "url": "/2026/12/09/network-security-digest/",
 "date": "2026-12-09",
 "entries": [
  {
   "title": "Cisco Secure Email Gateway Code Injection Vulnerability",
   "link": "https://sec.cloudapps.cisco.com/security/center/content/CiscoSecurityAdvisory/cisco-sa-esa-code-inj-8zUTerfW",
   "source": "Cisco PSIRT",
   "relevance": "critical",
   "device_types": [
    "other"
   ],
   "vendors": [
    "Cisco"
   ],
   "cves": [],
   "kev": false,
   "ai": false,
   "ai_angle": "",
   "summary": "A crafted SMTP header can give an unauthenticated attacker root command execution on Cisco Secure Email Gateway via the AsyncOS Anti-Spam engine.",
   "ai_defense": false,
   "defense": null
  },
  {
   "title": "Vulnerabilities in Node.js and Brotli Affecting Cisco Products: October 2026",
   "link": "https://sec.cloudapps.cisco.com/security/center/content/CiscoSecurityAdvisory/cisco-sa-oct2026-node-js-Jj3SQ19u",
   "source": "Cisco PSIRT",
   "relevance": "high",
   "device_types": [
    "other"
   ],
   "vendors": [
    "Cisco"
   ],
   "cves": [
    "CVE-2026-105482",
    "CVE-2026-105483",
    "CVE-2026-106069",
    "CVE-2026-111497"
   ],
   "kev": true,
   "ai": false,
   "ai_angle": "",
   "summary": "Cisco's October Node.js advisory pulls four high-severity flaws into Cisco products, including KEV-listed Brotli decoder bug CVE-2026-111497 with potential remote code execution.",
   "ai_defense": false,
   "defense": null
  },
  {
   "title": "Ivanti, SAP, and WatchGuard Patch Critical Flaws, Including Three CVSS 10.0 Bugs Requiring No Login",
   "link": "https://thehackernews.com/2026/12/ivanti-sap-and-watchguard-patch.html",
   "source": "The Hacker News",
   "relevance": "high",
   "device_types": [
    "management-platform",
    "firewall"
   ],
   "vendors": [
    "Multiple"
   ],
   "cves": [],
   "kev": false,
   "ai": false,
   "ai_angle": "",
   "summary": "Three CVSS 10.0 unauthenticated flaws shipped in one cycle - the worst giving remote code execution on Ivanti ITSM servers - alongside WatchGuard firewall fixes.",
   "ai_defense": false,
   "defense": null
  },
  {
   "title": "NemesIIS flaw exposes Microsoft IIS servers to zero-click attacks",
   "link": "https://www.bleepingcomputer.com/news/security/nemesiis-flaw-exposes-microsoft-iis-servers-to-zero-click-attacks/",
   "source": "BleepingComputer",
   "relevance": "high",
   "device_types": [
    "vpn-gateway",
    "other"
   ],
   "vendors": [
    "Microsoft"
   ],
   "cves": [
    "CVE-2026-142748"
   ],
   "kev": true,
   "ai": false,
   "ai_angle": "",
   "summary": "NemesIIS (CVE-2026-142748) lets a single unauthenticated HTTP request breach applications built on Microsoft IIS and ASP.NET, including Citrix remote access portals and RD Web Access.",
   "ai_defense": false,
   "defense": null
  },
  {
   "title": "Ivanti warns of max-severity ITSM remote code execution flaw",
   "link": "https://www.bleepingcomputer.com/news/security/ivanti-warns-of-max-severity-itsm-remote-code-execution-flaw/",
   "source": "BleepingComputer",
   "relevance": "high",
   "device_types": [
    "management-platform"
   ],
   "vendors": [
    "Ivanti"
   ],
   "cves": [],
   "kev": false,
   "ai": false,
   "ai_angle": "",
   "summary": "Ivanti patched a maximum-severity remote code execution flaw in its IT Service Management platform that works against unpatched systems.",
   "ai_defense": false,
   "defense": null
  },
  {
   "title": "Hackers Target Ivanti ITSM a Day After Max-Severity Flaw Comes to Light",
   "link": "https://www.securityweek.com/hackers-target-ivanti-itsm-a-day-after-max-severity-flaw-comes-to-light/",
   "source": "SecurityWeek",
   "relevance": "high",
   "device_types": [
    "management-platform"
   ],
   "vendors": [
    "Ivanti"
   ],
   "cves": [],
   "kev": false,
   "ai": false,
   "ai_angle": "",
   "summary": "A honeypot captured an exploit attempt against Ivanti ITSM one day after a CVSS 10 flaw was disclosed, though which bug was targeted remains unclear.",
   "ai_defense": false,
   "defense": null
  },
  {
   "title": "Enterprise Patch Tuesday: Adobe, Fortra, Ivanti, Nvidia Fix Vulnerabilities",
   "link": "https://www.securityweek.com/enterprise-patch-tuesday-adobe-fortra-ivanti-nvidia-fix-vulnerabilities/",
   "source": "SecurityWeek",
   "relevance": "medium",
   "device_types": [
    "switch",
    "firewall",
    "management-platform"
   ],
   "vendors": [
    "Multiple"
   ],
   "cves": [],
   "kev": false,
   "ai": false,
   "ai_angle": "",
   "summary": "December Patch Tuesday brought network-relevant advisories from Arista, WatchGuard and Ivanti alongside Adobe, Fortra and Nvidia fixes.",
   "ai_defense": false,
   "defense": null
  },
  {
   "title": "Sophos offers kernel-level security monitoring to Linux appliance manufacturers",
   "link": "https://www.helpnetsecurity.com/2026/12/09/sophos-appliance-integrity-monitoring/",
   "source": "Help Net Security",
   "relevance": "medium",
   "device_types": [
    "firewall",
    "other"
   ],
   "vendors": [
    "Sophos"
   ],
   "cves": [],
   "kev": false,
   "ai": false,
   "ai_angle": "",
   "summary": "Sophos is making Appliance Integrity Monitoring, the kernel-level compromise detection built for Sophos Firewall, available to other Linux appliance manufacturers as an OEM component.",
   "ai_defense": false,
   "defense": null
  },
  {
   "title": "Secure Connectivity: Cisco Secure Access and Amazon VPC SSE connect",
   "link": "https://blogs.cisco.com/security/cisco-secure-access-and-amazon-vpc-sse-connect/",
   "source": "Cisco Security Blog",
   "relevance": "watch",
   "device_types": [
    "sdwan"
   ],
   "vendors": [
    "Cisco"
   ],
   "cves": [],
   "kev": false,
   "ai": false,
   "ai_angle": "",
   "summary": "Cisco Secure Access now interconnects with Amazon VPC SSE connect, pairing AWS global connectivity with Cisco's security service edge for branches and cloud workloads.",
   "ai_defense": false,
   "defense": null
  },
  {
   "title": "The Biggest Takeaway from the AI Cryptography News: Build for the Next Change",
   "link": "https://blog.checkpoint.com/security/the-biggest-takeaway-from-the-ai-cryptography-news-build-for-the-next-change/",
   "source": "Check Point Blog",
   "relevance": "watch",
   "device_types": [
    "other"
   ],
   "vendors": [
    "Check Point"
   ],
   "cves": [],
   "kev": false,
   "ai": true,
   "ai_angle": "AI-assisted research is now producing cryptanalytic results that move national guidance, and the NSA cited private disclosures from frontier AI companies as the trigger.",
   "summary": "AI-assisted cryptography research against the lattice math behind ML-KEM and ML-DSA prompted an NSA call to accelerate post-quantum migration immediately.",
   "ai_defense": true,
   "defense": null
  },
  {
   "title": "Zscaler gives security teams a way to retrace AI agent actions after an incident",
   "link": "https://www.helpnetsecurity.com/2026/12/09/zscaler-ai-security-innovations/",
   "source": "Help Net Security",
   "relevance": "watch",
   "device_types": [
    "sdwan"
   ],
   "vendors": [
    "Zscaler"
   ],
   "cves": [],
   "kev": false,
   "ai": true,
   "ai_angle": "Discovery, control and post-incident reconstruction of AI agent activity, positioned as a security-edge capability.",
   "summary": "Zscaler announced AI security capabilities to discover AI agents, track their activity, control their actions and retrace them after an incident.",
   "ai_defense": true,
   "defense": {
    "solution": "AI security innovations for AI agents (agent discovery, activity visibility, action control, data protection)",
    "what_it_does": "Announced capabilities to discover AI agents, understand their activity, control their actions and protect sensitive information wherever the agents operate. The source presents it as giving security teams a way to retrace AI agent actions after an incident.",
    "defends_against": "Undeclared or unmanaged AI agents operating against enterprise applications and data, and the absence of an audit trail when an agent-driven incident has to be reconstructed.",
    "availability": "announced - the source names no individual product, version or date"
   }
  }
 ]
}
-->

## How this was produced

- Feeds polled: 23 ok, 0 failed
- Raw items: 739 → in window: 73 → network-device relevant: 19 → published: 11
- Enrichment: CISA KEV, FIRST EPSS
- Analysis: `claude-code-action`

_Automated digest. Verify every version number against the vendor advisory before you schedule a change._

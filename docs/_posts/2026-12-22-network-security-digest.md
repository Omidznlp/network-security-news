---
layout: post
title: "Network Device Security Digest - 2026-12-22"
date: 2026-12-22 13:49:17 +0000
edition: daily
critical_count: 1
item_count: 9
kev: "none"
analysis_mode: "claude-code-action"
categories: digest
---

# Network Device Security Digest — 2026-12-22

*daily edition · window 24h · 23 feeds · 9 items · 1 critical · generated 2026-12-22 13:49 UTC*

> Scope: firewalls, VPN gateways, routers, switches, wireless controllers, load balancers, management platforms and SD-WAN edge. Everything else is filtered out.

---

## 📌 Top story — Ivanti takes ITSM cloud offline after credential database accessed; stolen credentials already used against customers

Ivanti suspended all IT Service Management (ITSM) cloud environments on Monday in response to an attack that first affected its Washington (WAZ) data center region. In a customer advisory the company said attackers accessed a database of credentials that customers had shared with the platform, and that harvested credentials have since been used against a limited number of customer environments. Partner Nomios UK observed them in use, and at least one customer environment was successfully accessed, including access to Microsoft 365.

Microsoft disclosed on the same day that it links the activity to an AI-assisted campaign it tracks as Storm-3429, which has targeted Ivanti service principals and application integrations created under Entra ID tenants since December 19, 2026. The reported vector is unauthorized access and use of application credentials, not a vulnerability in an Ivanti network appliance.

This matters to network teams because of what tends to live in an ITSM platform: device administrator accounts, RADIUS/TACACS+ service accounts, API tokens and integration secrets for firewalls, VPN gateways and controllers. A credential store is a cross-vendor blast radius - every device whose credential was entered into a ticket, a discovery integration or a connector should be treated as exposed, regardless of which vendor built it.

First move is credential inventory and rotation, not patching: there is no device firmware fix for this. Revoke Ivanti-linked service principal secrets and certificates in Entra ID, rotate anything a network device shares with the platform, and review sign-in and admin-login telemetry from December 19, 2026 onward.

**Do this first**

- Treat every credential ever shared with Ivanti cloud ITSM as compromised: rotate device local admin accounts, RADIUS/TACACS+ service accounts, SNMPv3 credentials, API tokens and VPN pre-shared keys that the platform held.
- In Entra ID, revoke client secrets and certificates on service principals and application integrations associated with Ivanti apps, then re-issue with least privilege and short lifetimes.
- Review Entra ID sign-in and service-principal audit logs from December 19, 2026 onward for authentication from unexpected ASNs or new consent grants on Ivanti-linked applications.
- Check firewall, VPN and controller logs for admin logins using accounts stored in ITSM, and for configuration changes made outside your change window.
- Remove management access (HTTPS/SSH/API) from untrusted interfaces and enforce phishing-resistant MFA on all administrative and VPN accounts, so a stolen static credential alone is not sufficient.
- Confirm with Ivanti which of your tenants and data center regions are in scope before restoring any integration.

---

## Executive summary

- Ivanti suspended all cloud ITSM environments after attackers accessed a database of customer-shared credentials; those credentials have already been used against customer environments, including Microsoft 365 access, so rotate anything your network devices shared with the platform.
- Microsoft tracks the Ivanti activity as Storm-3429 and describes it as AI-assisted, targeting Ivanti service principals and Entra ID application integrations since December 19, 2026.
- Cisco issued an advisory for five critical nginx remote code execution CVEs affecting Cisco products; nginx has fixed them in 1.31.9 mainline and 1.30.7 stable, but Cisco has not yet enumerated affected products or fixed Cisco releases.
- OpenWrt 25.12.7 fixes a 13-year-old pre-authentication root command execution flaw in uhttpd, the default web server behind LuCI; the default firewall blocks internet access to it, so LAN-side and WAN-exposed management are the exposure to check.
- No confirmed exploitation of a network appliance vulnerability in this window - the pressure is on the management and identity planes.

---

## Items by vendor

## Ivanti

*4 item(s) — 1 critical, 2 high, 1 medium*

### Management platforms

#### 🔴 CRITICAL — Ivanti shuts down ITSM cloud services after AI-driven cyberattack

*[BleepingComputer](https://www.bleepingcomputer.com/news/security/ivanti-suspends-itsm-cloud-environments-after-ai-powered-cyberattack/) · 2026-12-22* `AI`

> Ivanti suspended all cloud ITSM environments after an attack on its Washington data center region, and stolen credentials have already been used against customer environments.

**Affected:** Ivanti cloud-hosted IT Service Management (ITSM) environments, starting with the Washington (WAZ) data center region; customers whose credentials were stored in or shared with the platform. The sources do not report an on-premises Ivanti appliance vulnerability.  

**What happened.** Ivanti suspended all ITSM cloud environments on Monday to respond to an attack that first affected the WAZ region. The company told customers that attackers accessed a database of credentials customers had shared with the platform; harvested credentials were subsequently used against a limited number of customer environments, and partner Nomios UK observed them in use, with at least one environment successfully accessed and Microsoft 365 reached.

**Why it matters.** ITSM platforms hold operational credentials for the devices they manage and discover - firewall and VPN local admin accounts, RADIUS/TACACS+ service accounts, API tokens and integration secrets. One credential store gives cross-vendor reach into the management plane, and there is no device-side patch that closes it.

**Recommended actions**

- Enumerate every credential your organisation entered into or shared with Ivanti cloud ITSM, including those in tickets, discovery integrations and connectors, and rotate all of them.
- Rotate device local admin credentials, API keys, certificates and VPN pre-shared keys on any appliance whose credential the platform held.
- Revoke secrets and certificates on Entra ID service principals and application integrations tied to Ivanti apps; re-issue least-privilege, short-lived credentials only after Ivanti confirms your tenant is clear.
- Enforce phishing-resistant MFA on administrative and VPN accounts and remove shared local admin accounts, so a static credential alone cannot be replayed.
- Keep ITSM integrations disabled until Ivanti states the affected regions and tenants, rather than restoring connectivity to resume ticket flow.

**Legacy / unpatchable gear.** Unpatchable or end-of-life gear cannot take MFA or centralized authentication, so a credential leaked from ITSM is a direct path in. Restrict those devices to a dedicated jump host on an out-of-band management network, deny inbound management from all untrusted zones, change their static credentials now, and log every session in full.

**Detection.** Alert on administrative logins to network devices using accounts that were stored in ITSM, especially from source addresses outside the management network. In Entra ID, query sign-in and service-principal audit logs from December 19, 2026 for Ivanti-linked application IDs, new consent grants and credential additions. On appliances, compare current configuration against the last known-good export and look for new admin users and unexpected changes.

**AI angle.** Press and vendor accounts describe the intrusion as AI-driven; Microsoft separately links the credential abuse to an AI-assisted campaign it tracks as Storm-3429.

📄 **[Read the full report at BleepingComputer →](https://www.bleepingcomputer.com/news/security/ivanti-suspends-itsm-cloud-environments-after-ai-powered-cyberattack/)**

#### 🟠 HIGH — Microsoft Links Ivanti Credential Abuse to Suspected AI-Assisted Storm-3429 Campaign

*[The Hacker News](https://thehackernews.com/2026/12/microsoft-links-ivanti-credential-abuse.html) · 2026-12-22* `AI`

> Microsoft attributes abuse of Ivanti application credentials to Storm-3429, an AI-assisted campaign targeting Ivanti service principals in Entra ID tenants since December 19, 2026.

**Affected:** Ivanti service principals and application integrations created under customer Entra ID tenants; activity reported from December 19, 2026.  

**What happened.** Microsoft disclosed details of an AI-assisted campaign, tracked as Storm-3429, involving unauthorized access and use of application credentials used to access Ivanti service principals and application integrations in Entra ID tenants.

**Why it matters.** This is the identity-plane view of the Ivanti incident. Service principals are non-human identities that usually hold broad, long-lived permissions and sit outside MFA, so their secrets are the highest-value credential in an integration chain between a network-management platform and a cloud tenant.

**Recommended actions**

- List all service principals and enterprise applications in your Entra ID tenant associated with Ivanti, and record their granted permissions.
- Revoke and reissue client secrets and certificates on those service principals; cut any permission beyond what the integration demonstrably needs.
- Hunt Entra ID audit logs from December 19, 2026 for credential additions, new consent grants and role assignments on those applications.
- Apply conditional access workload-identity policies restricting service-principal sign-in to expected source networks.
- Treat any network-management or monitoring integration with the same review, not just Ivanti's - the pattern is credential reuse by a non-human identity.

**Legacy / unpatchable gear.** Older network gear with no API-based integration is not reachable via this path, but it also cannot be checked automatically; verify its admin accounts manually against your inventory and rotate any shared static credentials used by scripts or ticketing.

**Detection.** Query Entra ID sign-in logs filtered to service-principal authentications for the affected application IDs, alerting on unexpected ASN, impossible-travel-equivalent patterns and first-seen IPs. Alert on any addition of credentials to a service principal.

**AI angle.** Microsoft characterises the campaign as AI-assisted; the sources do not specify which stages were automated with AI.

📄 **[Read the full report at The Hacker News →](https://thehackernews.com/2026/12/microsoft-links-ivanti-credential-abuse.html)**

#### 🟠 HIGH — Ivanti Takes Cloud ITSM Offline After Attackers Use Stolen Credentials to Access Microsoft 365

*[The Hacker News](https://thehackernews.com/2026/12/ivanti-takes-cloud-itsm-offline-after.html) · 2026-12-21* 

> Ivanti's customer advisory confirms attackers reached a database of credentials customers shared with cloud ITSM and used them to access Microsoft 365 in a limited number of environments.

**Affected:** Customers of Ivanti cloud-hosted ITSM whose credentials were stored in or shared with the platform; a limited number of customer environments were reached using those credentials.  

**What happened.** Ivanti suspended the cloud-hosted ITSM service after attackers accessed a credential database. The company said harvested credentials have been used against a limited number of customer environments; Nomios UK, a security firm and Ivanti partner, saw them used, including against Microsoft 365.

**Why it matters.** It confirms the leak was realised, not theoretical, and that the first observed use was against cloud identity rather than the appliances themselves - so a network team that rotates only device passwords and ignores federated identity will miss the live path.

**Recommended actions**

- Force password reset and revoke refresh tokens for any Microsoft 365 account whose credential was shared with ITSM.
- Rotate network-device credentials held by the platform, then verify each device's configuration against a known-good export.
- Review mailbox rules, OAuth app grants and mail-forwarding changes in affected tenants - credential abuse against M365 is commonly followed by persistence there.
- Record the exposure and remediation per device group in the change record, including anything accepted as residual risk.

**Legacy / unpatchable gear.** Where a device's only credential is a shared static password that lives in tickets and runbooks, rotate it and then move it out of ITSM entirely into a managed secret store; for gear that cannot support per-admin accounts, compensate with ACLs, a jump host and full session logging.

**Detection.** In Microsoft 365, alert on sign-ins from new ASNs for accounts referenced in ITSM records, new inbox rules and new OAuth grants. On network devices, alert on admin logins and configuration changes outside change windows.

**AI angle.** Companion reporting attributes the campaign to an AI-assisted operation; this advisory-based account states the credential outcome without an AI claim.

📄 **[Read the full report at The Hacker News →](https://thehackernews.com/2026/12/ivanti-takes-cloud-itsm-offline-after.html)**

#### 🟡 MEDIUM — Ivanti Halts ITSM Cloud in Response to AI-Assisted Cyberattack

*[SecurityWeek](https://www.securityweek.com/ivanti-halts-itsm-cloud-in-response-to-ai-assisted-cyberattack/) · 2026-12-22* 

> Additional reporting on the Ivanti ITSM cloud shutdown confirms harvested credentials were turned against customer environments and succeeded in at least one case.

**Affected:** Ivanti cloud ITSM customers; same incident as the advisory coverage.  

**What happened.** Reporting on Ivanti halting its ITSM cloud states the attacker used credentials harvested during the attack to target customer environments and succeeded in at least one instance.

**Why it matters.** It raises the incident from exposure to confirmed downstream compromise, which is the difference between scheduling a credential rotation and running one now.

**Recommended actions**

- Treat credential rotation for anything shared with Ivanti cloud ITSM as an incident task with an owner and a deadline, not a hygiene backlog item.
- Prioritise rotation by exposure: internet-facing VPN gateways and firewalls first, then management platforms, then internal switching.
- Verify after rotation that no automation or integration is still authenticating with an old credential, which is the usual reason a rotation is quietly rolled back.

**Legacy / unpatchable gear.** For devices that cannot have credentials rotated without an outage, schedule the change into the next window but isolate them behind management ACLs in the meantime, permitting admin access only from the jump host.

**Detection.** Alert on authentication attempts using retired credentials after rotation - continued use indicates either an unmigrated integration or an attacker replaying what they hold.

**AI angle.** This account describes the campaign as AI-assisted without further detail.

📄 **[Read the full report at SecurityWeek →](https://www.securityweek.com/ivanti-halts-itsm-cloud-in-response-to-ai-assisted-cyberattack/)**

---

## Cisco

*4 item(s) — 1 high, 1 medium, 2 watch*

### SD-WAN / SASE

#### 🟡 MEDIUM — AI Agents Don’t Clock Out: Rethinking Credentials for Every Action

*[Cisco Security Blog](https://blogs.cisco.com/security/rethinking-credentials-for-every-action/) · 2026-12-21* `AI` `AI-defense`

> Cisco argues that standing reusable credentials issued to AI agents are unsafe and describes action-level authorization in Cisco SASE as the alternative.

**Affected:** Not a vulnerability. Applies to environments where AI agents hold credentials to reach network and SASE-protected resources.  

**What happened.** A Cisco Security Blog post makes the case that giving AI agents reusable credentials is risky, sets out why standing credentials fall short, what action-level authorization fixes, and how Cisco SASE addresses this.

**Why it matters.** The Ivanti incident in the same window is exactly what a leaked standing credential for a non-human identity produces. Whether or not you buy Cisco's product, the control it describes - authorization per action rather than a long-lived credential per agent - is the right question to ask of every agent and integration touching your network.

**Recommended actions**

- Inventory AI agents and automation identities that hold credentials for network devices or SASE-protected applications, and record the lifetime and scope of each credential.
- Replace long-lived agent credentials with short-lived, scoped ones; where the platform supports per-action authorization, require it for configuration-changing operations.
- Deny unattended config writes from agents: read-only by default, explicit human approval for changes to firewall, VPN or routing policy.
- Log every agent action against the resource it touched, so an abused agent identity is reconstructable after the fact.

**Legacy / unpatchable gear.** Legacy devices have no concept of scoped or per-action credentials. Do not connect an AI agent to them directly - front them with a jump host or automation proxy that holds the credential, enforces an allow-list of commands, and logs the full session.

**Detection.** Alert on agent or service-account authentications outside expected hours and source ranges, and on any configuration change attributable to an automation identity rather than a named admin.

**AI angle.** The whole item is about credentialing AI agents on the network access path; it is a vendor position on the defensive side rather than a threat report.

📄 **[Read the full report at Cisco Security Blog →](https://blogs.cisco.com/security/rethinking-credentials-for-every-action/)**

#### ⚪ WATCH — As Human Clicks Expand to Agent Swarms, How Must SASE Transform?

*[Cisco Security Blog](https://blogs.cisco.com/security/as-human-clicks-expand-to-agent-swarms-how-must-sase-transform/) · 2026-12-21* `AI` `AI-defense`

> Cisco describes how AI agent swarms change SASE assumptions, since a single instruction to an agent can become dozens of parallel requests.

**Affected:** Not a vulnerability. Relevant to SASE and secure web gateway sizing and policy design where AI agents act on users' behalf.  

**What happened.** A Cisco Security Blog post discusses how the shift from human clicks to agent swarms affects Secure Access Service Edge, noting that one instruction to an AI agent can become dozens of parallel requests.

**Why it matters.** It is a capacity and policy problem before it is a security problem: per-user session and rate assumptions in SASE policy, inspection and licensing break when each user fans out into many concurrent machine requests, and legitimate agent traffic starts resembling the abuse patterns your controls were tuned to block.

**Recommended actions**

- Measure current egress session counts and request rates per user on SASE or proxy infrastructure, and re-baseline once agent use is known.
- Review rate limiting and anomaly thresholds that assume human click rates, so agent fan-out is not either blocked wholesale or waved through as normal.
- Give agent traffic its own identity and policy group rather than letting it inherit the user's, so it can be scoped and revoked independently.

**Legacy / unpatchable gear.** Older proxy and gateway appliances sized for human session counts will exhaust connection tables under agent fan-out. Cap agent egress at the firewall, monitor connection-table utilisation, and treat this as a replacement driver rather than a tuning exercise.

**Detection.** Alert on sharp increases in concurrent sessions or requests per second per identity, and on connection-table utilisation on edge gateways.

**AI angle.** Vendor discussion of how AI agent concurrency reshapes network edge security controls.

📄 **[Read the full report at Cisco Security Blog →](https://blogs.cisco.com/security/as-human-clicks-expand-to-agent-swarms-how-must-sase-transform/)**

#### ⚪ WATCH — Two Pressures on SASE Edge Trust — AI-Speed Exploits and the Post-Quantum Shift

*[Cisco Security Blog](https://blogs.cisco.com/security/ai-speed-exploits-and-the-post-quantum-shift/) · 2026-12-21* `AI` `AI-defense`

> Cisco sets out two pressures on SASE edge trust: faster vulnerability discovery and exploitation using frontier AI models, and the post-quantum cryptography migration.

**Affected:** Not a vulnerability. Applies to SASE and edge trust architecture planning.  

**What happened.** A Cisco Security Blog post describes two pressures on SASE trust: faster vulnerability detection and exploitation via frontier AI models, and the shift to post-quantum cryptography.

**Why it matters.** Both pressures land on the same assets network teams already struggle to patch quickly - internet-facing gateways. Compressed exploitation timelines shorten the acceptable patch window, and post-quantum migration will force a certificate and tunnel-crypto inventory on the same devices.

**Recommended actions**

- Set a patch SLA for internet-facing network devices measured in days and track exceptions explicitly, rather than inheriting the internal-asset SLA.
- Inventory the crypto in use on VPN tunnels, device certificates and management TLS, so the post-quantum migration starts from a list rather than a discovery project.
- Identify which gateways cannot be upgraded to support post-quantum or hybrid key exchange, and put them on the replacement roadmap now.

**Legacy / unpatchable gear.** End-of-life edge gear will get neither faster security fixes nor post-quantum algorithm support. Isolate it behind a supported inspecting firewall, document the accepted risk with a named owner, and set a replacement date tied to your crypto migration plan.

**Detection.** Track time-to-patch per internet-facing device as a monitored metric, and alert on devices exceeding the SLA. Inventory negotiated cipher suites on VPN and management endpoints to find what will need to change.

**AI angle.** Vendor framing of frontier AI models compressing the time from vulnerability discovery to exploitation at the network edge.

📄 **[Read the full report at Cisco Security Blog →](https://blogs.cisco.com/security/ai-speed-exploits-and-the-post-quantum-shift/)**

### Other

#### 🟠 HIGH — Vulnerabilities in nginx Affecting Cisco Products: November 2026

*[Cisco PSIRT](https://sec.cloudapps.cisco.com/security/center/content/CiscoSecurityAdvisory/cisco-sa-nginx-nov-2026-e8jska2s) · 2026-12-21* `vendor-advisory`

> Cisco is assessing five critical nginx remote code execution flaws that affect Cisco products; nginx fixed them in 1.31.9 mainline and 1.30.7 stable.

**Affected:** Products that embed nginx releases 1.9.5 through 1.31.8. The advisory identifies CVE-2026-113425 (ngx_mail_proxy_module), CVE-2026-121810 (ngx_http_v3_module), CVE-2026-123007 and CVE-2026-123633 (ngx_http_v2_module) and CVE-2026-123634 (resolver). Cisco has not yet published the list of affected Cisco products or their fixed releases.  
**CVEs:** [CVE-2026-113425](https://nvd.nist.gov/vuln/detail/CVE-2026-113425), [CVE-2026-121810](https://nvd.nist.gov/vuln/detail/CVE-2026-121810), [CVE-2026-123007](https://nvd.nist.gov/vuln/detail/CVE-2026-123007), [CVE-2026-123633](https://nvd.nist.gov/vuln/detail/CVE-2026-123633), [CVE-2026-123634](https://nvd.nist.gov/vuln/detail/CVE-2026-123634)  

**What happened.** nginx announced fixes on November 18, 2026 for multiple critical vulnerabilities that could lead to remote code execution. Cisco published an advisory stating these affect Cisco products, and said the advisory will be updated as additional information becomes available.

**Why it matters.** nginx is embedded in the web and management front ends of a great many appliances, so a pre-auth-capable RCE in it tends to surface on management planes rather than in the data path. Until Cisco enumerates products, you cannot scope the exposure from the advisory alone - but the affected range, 1.9.5 through 1.31.8, is wide enough that the eventual list will not be short.

**Recommended actions**

- Subscribe to the Cisco advisory (cisco-sa-nginx-nov-2026) and re-check it: the affected-product table and fixed Cisco releases are not yet published, so check the vendor advisory for the fixed release before planning any upgrade.
- Meanwhile inventory which Cisco appliances in your estate expose an HTTP/HTTPS management or portal interface, and confirm none of them is reachable from an untrusted or internet-facing interface.
- Where HTTP/2 or HTTP/3 is enabled on an exposed virtual service or portal and is not required, disable it to shrink the surface the ngx_http_v2/v3 CVEs reach.
- Restrict management access to a dedicated management VLAN or out-of-band network, with management ACLs on the device itself.
- Separately patch any standalone nginx or NGINX Plus instance fronting network services to the stated fixed releases, 1.31.9 mainline or 1.30.7 stable.

**Legacy / unpatchable gear.** Cisco gear past end of software maintenance will not receive a rebuilt nginx. Place it behind a supported inspecting firewall, deny inbound access to its web interfaces from every untrusted zone, reach it only through a jump host, and set a replacement date with a named budget owner.

**Detection.** Alert on crashes or restarts of the appliance web process, and on HTTP/2 or HTTP/3 requests to management interfaces from outside the management network. Baseline outbound connections from appliance management interfaces - an appliance initiating egress is the signal worth paging on.

**AI angle.** None stated.

📄 **[Read the full report at Cisco PSIRT →](https://sec.cloudapps.cisco.com/security/center/content/CiscoSecurityAdvisory/cisco-sa-nginx-nov-2026-e8jska2s)**

---

## OpenWrt

*1 item(s) — 1 high*

### Routers

#### 🟠 HIGH — OpenWrt Patches 13-Year-Old Router Web Interface Flaw That Can Give Attackers Root Access

*[The Hacker News](https://thehackernews.com/2026/12/openwrt-patches-13-year-old-router-web.html) · 2026-12-22* 

> OpenWrt 25.12.7 fixes a 13-year-old uhttpd flaw that lets anyone who can reach a router's web interface run commands as root without authenticating.

**Affected:** OpenWrt routers running uhttpd, the web server enabled by default alongside the LuCI management interface, on releases before 25.12.7.  

**What happened.** OpenWrt released version 25.12.7 to fix a critical flaw in uhttpd that allows unauthenticated command execution as root for anyone able to reach the router's web interface. The project notes the default firewall blocks access to the web server from the internet, so a stock configuration is not exposed from the WAN side.

**Why it matters.** Pre-auth root on the device that is the gateway for everything behind it. The default firewall rule is the only thing standing between a LAN-side or VPN-side attacker and full control, and in practice plenty of OpenWrt devices have had management deliberately opened - WAN admin, a port forward, or an unfiltered management VLAN. A 13-year-old flaw also means the vulnerable population includes a long tail of devices nobody has updated in years.

**Recommended actions**

- Upgrade affected routers to OpenWrt 25.12.7; verify the image checksum against the project's published hash before flashing.
- Before upgrading, confirm the default firewall still blocks WAN access to uhttpd - check for port forwards, WAN admin rules and any custom rule exposing port 80/443 on the router itself.
- Restrict LuCI to a management VLAN or loopback-plus-SSH-tunnel only; an unauthenticated root flaw turns every host on a flat LAN into an attack source.
- After upgrade, replace router admin credentials and SSH keys, and review config for unexpected static routes, DNS changes, port forwards and tunnels.
- Where uhttpd/LuCI is not needed, disable it and manage over SSH.

**Legacy / unpatchable gear.** Hardware too old for a 25.12.7 build cannot be fixed. Disable uhttpd entirely and manage over SSH from a single admin host, deny all inbound access from untrusted zones behind a supported firewall, and set a replacement date - a consumer-class router past support is a persistence host, not just an exposure.

**Detection.** Alert on HTTP requests to the router's web interface from outside the management network, on uhttpd process restarts, and on new or changed port forwards, DNS servers and static routes. Baseline router outbound flows and alert on new destinations.

**AI angle.** None stated.

📄 **[Read the full report at The Hacker News →](https://thehackernews.com/2026/12/openwrt-patches-13-year-old-router-web.html)**

---

## 🛡️ Vendor AI defences introduced

AI capabilities the vendors shipped this cycle - the answer side of the AI story.

### Cisco

**Cisco SASE - action-level authorization** — The post argues that reusable standing credentials for AI agents are risky and describes action-level authorization as the fix, stating how Cisco SASE addresses it. No release or availability date is given.

- *Defends against:* Abuse of long-lived credentials held by AI agents, where one leaked or stolen agent credential grants continuing access to everything the agent can reach.
- *Availability:* described-only
- *Worth evaluating if:* Teams already running or evaluating Cisco SASE that are connecting AI agents to internal or network-management resources, and anyone writing the credential policy for automation identities.
- 📄 [Read the announcement at Cisco Security Blog →](https://blogs.cisco.com/security/rethinking-credentials-for-every-action/)

**Secure Access Service Edge (SASE) - vendor approach to agent swarms** — A vendor discussion of how SASE must transform as human clicks give way to AI agent swarms, where a single instruction to an agent becomes dozens of parallel requests. No product or feature is named.

- *Defends against:* Loss of policy and capacity assumptions at the secure edge when agent fan-out replaces human session patterns.
- *Availability:* described-only
- *Worth evaluating if:* Network architects sizing SASE or proxy infrastructure and writing egress policy for environments where AI agents act on users' behalf.
- 📄 [Read the announcement at Cisco Security Blog →](https://blogs.cisco.com/security/as-human-clicks-expand-to-agent-swarms-how-must-sase-transform/)

**SASE edge trust - vendor approach to AI-speed exploitation and post-quantum migration** — A vendor position on two pressures on SASE trust: faster vulnerability detection and exploitation via frontier AI models, and the shift to post-quantum cryptography. No product or availability date is stated.

- *Defends against:* Compressed time from vulnerability disclosure to exploitation at the network edge, and the eventual obsolescence of current edge cryptography.
- *Availability:* described-only
- *Worth evaluating if:* Teams setting patch SLAs for internet-facing gateways and planning a crypto inventory ahead of post-quantum migration.
- 📄 [Read the announcement at Cisco Security Blog →](https://blogs.cisco.com/security/ai-speed-exploits-and-the-post-quantum-shift/)

---

## 🧠 AI & network devices — An AI-assisted campaign against a network vendor's cloud credential store

Microsoft attributes the Ivanti intrusion to Storm-3429 and describes the campaign as AI-assisted, targeting Ivanti service principals and application integrations under Entra ID tenants since December 19, 2026. Ivanti's own and press accounts describe it the same way - an AI-driven or AI-powered attack - though none of the collected sources detail which parts of the operation the attacker automated with AI. What is concrete is the outcome: application credentials were abused, and harvested credentials were turned against customer environments quickly enough that the vendor took the whole service offline.

Separately, Cisco published several SASE posts this cycle arguing the same pressure from the defender's side: that AI agents acting on behalf of users turn one instruction into many parallel requests, that standing reusable credentials given to agents are a poor fit for that, and that frontier models shorten the gap between disclosure and exploitation at the network edge. Treat both halves as the same problem - machine-speed credential abuse against management and identity planes, not against the data plane.

For network teams the practical reading is that any AI agent or integration holding device credentials is an admin path. Scope it, time-box it, and log it as you would a jump host.

**Vendors with an AI angle in this edition:** Cisco, Ivanti, OpenWrt

**Preventing it on current systems**

- Inventory every AI agent, AIOps assistant, MCP or connector integration that holds network-device or network-identity credentials; give each scoped, short-lived credentials rather than standing reusable ones.
- Deny unattended configuration writes from AI integrations - read-only by default, human approval for any change to firewall, VPN or routing config, full audit trail of every action.
- Shorten the patch window for internet-facing network devices to days: assume exploit development and mass scanning now move faster than your historical SLA.
- Test AI-facing management surfaces for prompt injection from attacker-controlled data such as device logs, hostnames and ticket text before letting an agent act on them.
- Require callback verification for any out-of-band request to change firewall or VPN configuration, to blunt AI-enabled social engineering of the network team.

**Preventing it on legacy / end-of-life systems**

- Devices too old to support MFA, RADIUS/TACACS+ or per-admin accounts should be reachable only from a dedicated jump host on an out-of-band management network, with full session logging.
- Where an integration or script holds a static credential for legacy gear, rotate it on a fixed schedule and alert on its use from any source address other than the management host.
- Baseline NetFlow and syslog for unpatchable devices and alert on new outbound flows or new admin sessions, since signature-based detection will not cover machine-speed credential reuse.

---

<!--index
{
 "url": "/2026/12/22/network-security-digest/",
 "date": "2026-12-22",
 "entries": [
  {
   "title": "Ivanti shuts down ITSM cloud services after AI-driven cyberattack",
   "link": "https://www.bleepingcomputer.com/news/security/ivanti-suspends-itsm-cloud-environments-after-ai-powered-cyberattack/",
   "source": "BleepingComputer",
   "relevance": "critical",
   "device_types": [
    "management-platform"
   ],
   "vendors": [
    "Ivanti"
   ],
   "cves": [],
   "kev": false,
   "ai": true,
   "ai_angle": "Press and vendor accounts describe the intrusion as AI-driven; Microsoft separately links the credential abuse to an AI-assisted campaign it tracks as Storm-3429.",
   "summary": "Ivanti suspended all cloud ITSM environments after an attack on its Washington data center region, and stolen credentials have already been used against customer environments.",
   "ai_defense": false,
   "defense": null
  },
  {
   "title": "Microsoft Links Ivanti Credential Abuse to Suspected AI-Assisted Storm-3429 Campaign",
   "link": "https://thehackernews.com/2026/12/microsoft-links-ivanti-credential-abuse.html",
   "source": "The Hacker News",
   "relevance": "high",
   "device_types": [
    "management-platform"
   ],
   "vendors": [
    "Ivanti"
   ],
   "cves": [],
   "kev": false,
   "ai": true,
   "ai_angle": "Microsoft characterises the campaign as AI-assisted; the sources do not specify which stages were automated with AI.",
   "summary": "Microsoft attributes abuse of Ivanti application credentials to Storm-3429, an AI-assisted campaign targeting Ivanti service principals in Entra ID tenants since December 19, 2026.",
   "ai_defense": false,
   "defense": null
  },
  {
   "title": "Ivanti Takes Cloud ITSM Offline After Attackers Use Stolen Credentials to Access Microsoft 365",
   "link": "https://thehackernews.com/2026/12/ivanti-takes-cloud-itsm-offline-after.html",
   "source": "The Hacker News",
   "relevance": "high",
   "device_types": [
    "management-platform"
   ],
   "vendors": [
    "Ivanti"
   ],
   "cves": [],
   "kev": false,
   "ai": true,
   "ai_angle": "Companion reporting attributes the campaign to an AI-assisted operation; this advisory-based account states the credential outcome without an AI claim.",
   "summary": "Ivanti's customer advisory confirms attackers reached a database of credentials customers shared with cloud ITSM and used them to access Microsoft 365 in a limited number of environments.",
   "ai_defense": false,
   "defense": null
  },
  {
   "title": "Vulnerabilities in nginx Affecting Cisco Products: November 2026",
   "link": "https://sec.cloudapps.cisco.com/security/center/content/CiscoSecurityAdvisory/cisco-sa-nginx-nov-2026-e8jska2s",
   "source": "Cisco PSIRT",
   "relevance": "high",
   "device_types": [
    "other"
   ],
   "vendors": [
    "Cisco"
   ],
   "cves": [
    "CVE-2026-113425",
    "CVE-2026-121810",
    "CVE-2026-123007",
    "CVE-2026-123633",
    "CVE-2026-123634"
   ],
   "kev": false,
   "ai": true,
   "ai_angle": "None stated.",
   "summary": "Cisco is assessing five critical nginx remote code execution flaws that affect Cisco products; nginx fixed them in 1.31.9 mainline and 1.30.7 stable.",
   "ai_defense": false,
   "defense": null
  },
  {
   "title": "OpenWrt Patches 13-Year-Old Router Web Interface Flaw That Can Give Attackers Root Access",
   "link": "https://thehackernews.com/2026/12/openwrt-patches-13-year-old-router-web.html",
   "source": "The Hacker News",
   "relevance": "high",
   "device_types": [
    "router"
   ],
   "vendors": [
    "OpenWrt"
   ],
   "cves": [],
   "kev": false,
   "ai": true,
   "ai_angle": "None stated.",
   "summary": "OpenWrt 25.12.7 fixes a 13-year-old uhttpd flaw that lets anyone who can reach a router's web interface run commands as root without authenticating.",
   "ai_defense": false,
   "defense": null
  },
  {
   "title": "Ivanti Halts ITSM Cloud in Response to AI-Assisted Cyberattack",
   "link": "https://www.securityweek.com/ivanti-halts-itsm-cloud-in-response-to-ai-assisted-cyberattack/",
   "source": "SecurityWeek",
   "relevance": "medium",
   "device_types": [
    "management-platform"
   ],
   "vendors": [
    "Ivanti"
   ],
   "cves": [],
   "kev": false,
   "ai": true,
   "ai_angle": "This account describes the campaign as AI-assisted without further detail.",
   "summary": "Additional reporting on the Ivanti ITSM cloud shutdown confirms harvested credentials were turned against customer environments and succeeded in at least one case.",
   "ai_defense": false,
   "defense": null
  },
  {
   "title": "AI Agents Don\u2019t Clock Out: Rethinking Credentials for Every Action",
   "link": "https://blogs.cisco.com/security/rethinking-credentials-for-every-action/",
   "source": "Cisco Security Blog",
   "relevance": "medium",
   "device_types": [
    "sdwan"
   ],
   "vendors": [
    "Cisco"
   ],
   "cves": [],
   "kev": false,
   "ai": true,
   "ai_angle": "The whole item is about credentialing AI agents on the network access path; it is a vendor position on the defensive side rather than a threat report.",
   "summary": "Cisco argues that standing reusable credentials issued to AI agents are unsafe and describes action-level authorization in Cisco SASE as the alternative.",
   "ai_defense": true,
   "defense": {
    "solution": "Cisco SASE - action-level authorization",
    "what_it_does": "The post argues that reusable standing credentials for AI agents are risky and describes action-level authorization as the fix, stating how Cisco SASE addresses it. No release or availability date is given.",
    "defends_against": "Abuse of long-lived credentials held by AI agents, where one leaked or stolen agent credential grants continuing access to everything the agent can reach.",
    "availability": "described-only"
   }
  },
  {
   "title": "As Human Clicks Expand to Agent Swarms, How Must SASE Transform?",
   "link": "https://blogs.cisco.com/security/as-human-clicks-expand-to-agent-swarms-how-must-sase-transform/",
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
   "ai": true,
   "ai_angle": "Vendor discussion of how AI agent concurrency reshapes network edge security controls.",
   "summary": "Cisco describes how AI agent swarms change SASE assumptions, since a single instruction to an agent can become dozens of parallel requests.",
   "ai_defense": true,
   "defense": {
    "solution": "Secure Access Service Edge (SASE) - vendor approach to agent swarms",
    "what_it_does": "A vendor discussion of how SASE must transform as human clicks give way to AI agent swarms, where a single instruction to an agent becomes dozens of parallel requests. No product or feature is named.",
    "defends_against": "Loss of policy and capacity assumptions at the secure edge when agent fan-out replaces human session patterns.",
    "availability": "described-only"
   }
  },
  {
   "title": "Two Pressures on SASE Edge Trust \u2014 AI-Speed Exploits and the Post-Quantum Shift",
   "link": "https://blogs.cisco.com/security/ai-speed-exploits-and-the-post-quantum-shift/",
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
   "ai": true,
   "ai_angle": "Vendor framing of frontier AI models compressing the time from vulnerability discovery to exploitation at the network edge.",
   "summary": "Cisco sets out two pressures on SASE edge trust: faster vulnerability discovery and exploitation using frontier AI models, and the post-quantum cryptography migration.",
   "ai_defense": true,
   "defense": {
    "solution": "SASE edge trust - vendor approach to AI-speed exploitation and post-quantum migration",
    "what_it_does": "A vendor position on two pressures on SASE trust: faster vulnerability detection and exploitation via frontier AI models, and the shift to post-quantum cryptography. No product or availability date is stated.",
    "defends_against": "Compressed time from vulnerability disclosure to exploitation at the network edge, and the eventual obsolescence of current edge cryptography.",
    "availability": "described-only"
   }
  }
 ]
}
-->

## How this was produced

- Feeds polled: 23 ok, 0 failed
- Raw items: 739 → in window: 63 → network-device relevant: 14 → published: 9
- Enrichment: CISA KEV, FIRST EPSS
- Analysis: `claude-code-action`

_Automated digest. Verify every version number against the vendor advisory before you schedule a change._

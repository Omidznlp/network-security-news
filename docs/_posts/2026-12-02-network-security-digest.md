---
layout: post
title: "Network Device Security Digest - 2026-12-02"
date: 2026-12-02 01:53:41 +0000
edition: daily
critical_count: 0
item_count: 6
kev: "CVE-2026-61500"
analysis_mode: "claude-code-action"
categories: digest
---

# Network Device Security Digest — 2026-12-02

*daily edition · window 24h · 23 feeds · 6 items · 0 critical · generated 2026-12-02 01:53 UTC*

> Scope: firewalls, VPN gateways, routers, switches, wireless controllers, load balancers, management platforms and SD-WAN edge. Everything else is filtered out.

---

## 📌 Top story — Cisco opens portfolio advisory for five critical nginx RCE flaws - affected products not yet listed

Cisco PSIRT published "Vulnerabilities in nginx Affecting Cisco Products: November 2026" on 2026-12-01. It tracks five nginx vulnerabilities that nginx fixed on 2026-11-18 and that can lead to remote code execution: CVE-2026-113425 (ngx_mail_proxy_module), CVE-2026-121810 (ngx_http_v3_module), CVE-2026-123007 and CVE-2026-123633 (ngx_http_v2_module), and CVE-2026-123634 (resolver). Upstream, the flaws affect nginx releases 1.9.5 through 1.31.8 and are fixed in 1.31.9 (mainline) and 1.30.7 (stable).

The part that matters operationally is what the advisory does not say yet: it names no affected Cisco products and no fixed Cisco releases, and states it will be updated as additional information becomes available. nginx is embedded widely as the web front end and reverse proxy inside appliance images, so the exposed surface is typically a device's own HTTPS management or portal service rather than something an operator installed. Four of the five CVEs sit in code paths that such front ends commonly enable - HTTP/2, HTTP/3 and the DNS resolver.

This leads the cycle because it is a critical, remotely reachable code-execution class against an embedded component with a portfolio-wide blast radius, and because no fixed release exists to schedule against yet. The only KEV-listed item in this window (CVE-2026-61500 in Rejetto HTTP File Server, item 0) is confirmed exploited but sits in third-party file-server software, not in network gear.

Until Cisco publishes the affected-products table, the useful work is exposure reduction rather than patching: get device web management off untrusted networks and inventory which appliances terminate HTTP/2, HTTP/3 or mail proxy traffic from outside.

**Do this first**

- Subscribe to or re-check the Cisco advisory (cisco-sa-nginx-nov-2026-e8jska2s) daily until it carries an affected-products table; it is explicitly marked as pending update, and there is no Cisco fixed release to plan against yet.
- Inventory which appliances expose an nginx-based HTTPS management UI, captive portal, or reverse-proxy listener to an untrusted network, and remove that exposure now - management plane on a dedicated management VLAN or out-of-band network only.
- Identify services that terminate HTTP/2 or HTTP/3 from outside your perimeter; four of the five CVEs are in the HTTP/2, HTTP/3 and resolver code. Where the protocol is not required, disable it at the front end for the interim.
- For nginx or nginx-derived software you run yourself, upgrade to 1.31.9 (mainline) or 1.30.7 (stable) as stated in the source. For Cisco appliances, check the vendor advisory for the fixed release - do not assume the upstream version maps to a device image.
- Pin device DNS to trusted internal resolvers and restrict appliance outbound DNS, to narrow the resolver vulnerability path (CVE-2026-123634).
- Turn on and ship appliance web-server and management logs to the SIEM before the fix lands, so you have pre-patch baseline data if exploitation reporting appears.

---

> **On the CISA KEV catalog in this edition:** CVE-2026-61500 — treat these as confirmed-exploited and patch on an emergency change.

## Executive summary

- Cisco opened a portfolio advisory for five critical nginx remote-code-execution flaws (CVE-2026-113425, CVE-2026-121810, CVE-2026-123007, CVE-2026-123633, CVE-2026-123634) affecting nginx 1.9.5 through 1.31.8. No affected Cisco products and no Cisco fixed release are listed yet - reduce management-plane exposure while you wait.
- A second Cisco portfolio advisory covers the critical PHP flaw CVE-2026-126714, referenced as phpAfterShell, also with no Cisco product list yet. Track both advisories together; they will likely resolve to overlapping appliance web stacks.
- Palo Alto Networks published a portfolio status page for Java flaw CVE-2026-114938 rated CRITICAL. The collected entry carries only the title, so read the advisory itself for the affected-product and fixed-version tables.
- The only KEV entry in this window is CVE-2026-61500 in Rejetto HTTP File Server (CVSS v4 9.3, added 2026-11-30, federal due date 2026-12-03) - an unauthenticated session-cookie forgery leading to RCE. It is not network gear, but reporting ties the exploitation to Check Point servers without naming a product; verify that claim against Check Point's own advisories before acting on it.
- No network-device vulnerability in this window has a confirmed fixed release attached. Three of six items are vendor portfolio-status pages for third-party component flaws, which is a patch-planning problem: you cannot schedule a change window against an advisory that has not named a version.

---

## Items by vendor

## Cisco

*2 item(s) — 2 high*

### Management platforms

#### 🟠 HIGH — Vulnerabilities in nginx Affecting Cisco Products: November 2026

*[Cisco PSIRT](https://sec.cloudapps.cisco.com/security/center/content/CiscoSecurityAdvisory/cisco-sa-nginx-nov-2026-e8jska2s) · 2026-12-01* `vendor-advisory`

> Cisco is assessing which of its products carry five critical nginx RCE flaws fixed upstream in nginx 1.31.9 and 1.30.7; no Cisco product list or fixed release yet.

**Affected:** nginx releases 1.9.5 through 1.31.8, fixed upstream in 1.31.9 (mainline) and 1.30.7 (stable). CVE-2026-113425 (ngx_mail_proxy_module), CVE-2026-121810 (ngx_http_v3_module), CVE-2026-123007 and CVE-2026-123633 (ngx_http_v2_module), CVE-2026-123634 (resolver). Cisco's advisory enumerates no affected Cisco products and no fixed Cisco releases; it states it will be updated as information becomes available.  
**CVEs:** [CVE-2026-113425](https://nvd.nist.gov/vuln/detail/CVE-2026-113425), [CVE-2026-121810](https://nvd.nist.gov/vuln/detail/CVE-2026-121810), [CVE-2026-123007](https://nvd.nist.gov/vuln/detail/CVE-2026-123007), [CVE-2026-123633](https://nvd.nist.gov/vuln/detail/CVE-2026-123633), [CVE-2026-123634](https://nvd.nist.gov/vuln/detail/CVE-2026-123634)  

**What happened.** nginx announced fixes on 2026-11-18 for multiple critical vulnerabilities that could lead to remote code execution. Cisco PSIRT published a portfolio advisory on 2026-12-01 tracking its own exposure to the five CVEs. The advisory currently carries the upstream affected and fixed version ranges only; the Cisco-side product and release tables are pending.

**Why it matters.** nginx is embedded as the web front end and reverse proxy in a large number of appliance images, so the exposure is usually a device's own HTTPS management interface, captive portal or proxy listener rather than anything an operator chose to install. Four of the five CVEs are in HTTP/2, HTTP/3 and resolver code - paths such front ends commonly enable by default. The practical difficulty is that there is nothing to patch to yet, so this is an exposure-reduction window rather than a change window.

**Recommended actions**

- Re-check the Cisco advisory daily until it publishes the affected-products table; it is explicitly marked as pending, so a single read today will not tell you whether you are affected.
- Build the list now of appliances whose HTTPS management UI, portal or reverse-proxy listener is reachable from an untrusted network, so that when the product table lands you can act in hours rather than starting discovery.
- Remove management access (HTTPS/SSH/API) from untrusted and internet-facing interfaces and restrict it to a dedicated management VLAN or out-of-band network - the single control that blunts this class regardless of which products turn out to be affected.
- Where HTTP/2 or HTTP/3 is not required on an externally reachable listener, disable it for the interim; this covers CVE-2026-121810, CVE-2026-123007 and CVE-2026-123633.
- Pin appliance DNS to trusted internal resolvers and restrict appliance outbound DNS to narrow the resolver path (CVE-2026-123634).
- For nginx or nginx-derived software you operate directly, upgrade to 1.31.9 (mainline) or 1.30.7 (stable) as stated in the source; for Cisco appliances, check the vendor advisory for the fixed release rather than assuming the upstream version maps to a device image.
- Record the decision (patched / mitigated / waiting on vendor table) against each device group in the change record, so the pending items are visible when the advisory updates.

**Legacy / unpatchable gear.** End-of-support Cisco appliances will not appear in the fixed-release table at all, and an embedded nginx on an unsupported image will stay vulnerable permanently. Isolate those devices behind a supported inspecting firewall, deny inbound access from untrusted zones, allow management only from a dedicated jump host with full session logging, and keep a NetFlow baseline so new outbound flows stand out. Set a replacement date and a budget owner, and document the accepted risk until then.

**Detection.** Alert on appliance web-server process restarts or crashes, which often precede successful exploitation of parser bugs in HTTP/2 and HTTP/3 code. Watch for HTTP/2 and HTTP/3 connections to management interfaces from sources outside your administrative ranges, for unusual DNS responses to appliance resolvers, and for any new outbound connection or new local account on an appliance. Ship appliance logs to the SIEM now to establish the baseline before a fix exists.

**AI angle.** None.

📄 **[Read the full report at Cisco PSIRT →](https://sec.cloudapps.cisco.com/security/center/content/CiscoSecurityAdvisory/cisco-sa-nginx-nov-2026-e8jska2s)**

#### 🟠 HIGH — Vulnerability in PHP Affecting Cisco Products: November 2026

*[Cisco PSIRT](https://sec.cloudapps.cisco.com/security/center/content/CiscoSecurityAdvisory/cisco-sa-phpaftershell-nov-2026-kT9pL4Xe) · 2026-12-01* `vendor-advisory`

> Cisco opened a portfolio advisory for the critical PHP RCE flaw CVE-2026-126714, referenced as phpAfterShell, with affected Cisco products not yet enumerated.

**Affected:** CVE-2026-126714 in PHP, referenced as phpAfterShell, tracked in GHSA-fm2m-fjf5-v3cp. Cisco's advisory carries a Critical Security Impact Rating but names no affected Cisco products and no fixed Cisco releases in the collected text. Splunk products are covered by a separate PHP advisory referenced from this one.  
**CVEs:** [CVE-2026-126714](https://nvd.nist.gov/vuln/detail/CVE-2026-126714)  

**What happened.** The PHP Foundation announced security fixes on 2026-11-19 for a critical vulnerability that could lead to remote code execution. Cisco PSIRT published a portfolio advisory on 2026-12-01 to track which Cisco products are affected, rated Critical, with product details pending.

**Why it matters.** This is the second embedded-component portfolio advisory Cisco opened on the same day, alongside the nginx set. Where PHP appears in network products it is usually in the administrative web application, which means the vulnerable code sits behind the same management interface that the nginx flaws touch - so the same appliances are plausibly in scope twice. Critical plus remote code execution against a management application is a direct path to device configuration and stored credentials.

**Recommended actions**

- Track this advisory alongside the nginx one and expect overlapping appliances; plan one management-plane exposure review that covers both rather than two separate efforts.
- Identify Cisco products in your estate with a PHP-based administrative web application reachable from any non-management network, and close that reachability now.
- Enforce MFA on all administrative accounts on Cisco management interfaces and remove shared local admin accounts, so a code-execution attempt against the web application does not meet a reusable static credential.
- Check the vendor advisory for the fixed release before scheduling any upgrade - the collected advisory states no Cisco fixed version.
- If you run Splunk products, follow the separate PHP advisory Cisco references for them rather than inferring scope from this one.
- Place a WAF or reverse proxy with request filtering in front of any administrative web application that genuinely must remain reachable, as an interim control until a fixed release exists.

**Legacy / unpatchable gear.** Unsupported Cisco appliances running an embedded PHP administrative application will not receive a fix. Take the management interface entirely off routable networks, reach it only through an out-of-band path or dedicated jump host with session recording, deny all inbound from untrusted zones at a supported inspecting firewall, and schedule replacement with a named budget owner.

**Detection.** Alert on web-server or PHP-FPM worker processes spawning shells or other child processes on appliances, on new or modified files under the appliance web root, and on administrative configuration changes with no matching authenticated admin session in the audit log. Review management-interface access logs for requests to administrative endpoints from outside your admin source ranges.

**AI angle.** None.

📄 **[Read the full report at Cisco PSIRT →](https://sec.cloudapps.cisco.com/security/center/content/CiscoSecurityAdvisory/cisco-sa-phpaftershell-nov-2026-kT9pL4Xe)**

---

## Palo Alto Networks

*1 item(s) — 1 high*

### Firewalls

#### 🟠 HIGH — CVE-2026-114938 Portfolio Status: Impact of Java Vulnerability (CVE-2026-114938) on Palo Alto Networks Products (Severity: CRITICAL)

*[Palo Alto Networks PSIRT](https://security.paloaltonetworks.com/CVE-2026-114938) · 2026-12-01* `vendor-advisory`

> Palo Alto Networks published a portfolio status page for Java flaw CVE-2026-114938 rated CRITICAL; the collected entry carries no product list or fixed versions.

**Affected:** CVE-2026-114938 in Java, with Palo Alto Networks product impact tracked at security.paloaltonetworks.com/CVE-2026-114938. The collected entry has an empty body, so no affected product, version or fixed release is available from it - read the advisory itself, and check the vendor advisory for the fixed release.  
**CVEs:** [CVE-2026-114938](https://nvd.nist.gov/vuln/detail/CVE-2026-114938)  

**What happened.** Palo Alto Networks PSIRT posted a portfolio status page on 2026-12-01 for a Java vulnerability, with the severity in the title given as CRITICAL. The collected record contains the title and link only; Palo Alto Networks maintains these pages to state which products are and are not affected, so the authoritative detail is on the page rather than in this digest.

**Why it matters.** A critical third-party component flaw assessed across the Palo Alto Networks portfolio is worth an immediate read because the portfolio spans the perimeter and its management plane, where a single affected component can touch both the enforcement path and the platform that configures it. Treat the severity as a reason to open the page today rather than as a conclusion about your own devices - portfolio pages commonly rule more products out than in.

**Recommended actions**

- Open the Palo Alto Networks status page for CVE-2026-114938 and record, per product and per version you run, whether it is listed affected, not affected, or under investigation.
- For anything listed affected, apply the fixed release named on that page - do not take a version number from anywhere else, and do not infer one from the upstream Java advisory.
- For anything under investigation, set a recheck date and meanwhile restrict management access (HTTPS/SSH/API) to a dedicated management VLAN or out-of-band network.
- Enforce MFA on all administrative and VPN accounts, and remove shared local admin accounts, while the product scope is still being determined.
- Upgrade HA pairs secondary first inside the change window once a fixed release is confirmed, and verify configuration sync afterwards.
- After patching an affected device, rotate local admin credentials, API keys, certificates and VPN pre-shared keys - a pre-patch compromise survives the upgrade.

**Legacy / unpatchable gear.** Palo Alto Networks products past end of support will not be listed with a fixed release. Isolate them behind a supported inspecting firewall, remove all direct management reachability in favour of a dedicated jump host with full session logging, apply strict ACLs on the management plane, monitor them as high-risk assets with a NetFlow baseline and alerts on new outbound flows, and set a replacement date and budget owner.

**Detection.** Export and review the configuration for unexpected admin users, modified login pages, unusual scripts or new static routes. Alert on administrative logins outside business hours or from unfamiliar source addresses, on configuration commits with no change record, and on new outbound connections initiated by the firewall or its management platform.

**AI angle.** None.

📄 **[Read the full report at Palo Alto Networks PSIRT →](https://security.paloaltonetworks.com/CVE-2026-114938)**

---

## Check Point

*2 item(s) — 1 medium, 1 watch*

### SD-WAN / SASE

#### ⚪ WATCH — SASE Has to Protect More Than the Login

*[Check Point Blog](https://blog.checkpoint.com/security/sase-has-to-protect-more-than-the-login/) · 2026-12-01* `AI` `AI-defense`

> Check Point argues SASE must police the whole working session - browsing, SaaS data movement, third-party app connections and AI tool use - not just authentication at connect time.

**Affected:** No vulnerability and no affected product. Check Point blog post on SASE scope; the post describes a platform position rather than naming a product version.  

**What happened.** Check Point published a blog post arguing that connecting an approved device to an authorised application can be secure but is only one part of a working session that needs protection. It lists what happens around that moment - browsing the internet, moving data into a SaaS platform, connecting a third-party application, using an AI tool to complete a task - and argues that each can introduce risk authentication alone cannot address. The stated conclusion is that SASE, which began as a way to connect and protect distributed users and locations, now has to cover the full working session.

**Why it matters.** Vendor positioning rather than news, but it names the gap most SASE deployments actually have: the policy is strong at connect time and thin afterwards. For a network team that is a configuration question with a concrete answer - whether post-connection inspection, data controls and egress policy are actually enabled on the SASE tenant, or whether only the authentication leg was ever tuned. The AI tool usage it mentions is the newest version of that gap.

**Recommended actions**

- Audit your SASE or ZTNA tenant for what is enforced after authentication: inspection, data controls, third-party application connections and egress policy, rather than assuming the connect-time policy covers the session.
- Enforce phishing-resistant MFA and geo/ASN conditional access on remote access portals as the baseline, then treat it as the floor rather than the control.
- Restrict SASE and SD-WAN orchestrator access to management networks and enforce MFA on the orchestrator.
- Audit SASE and SD-WAN templates for insecure overrides pushed to edge devices, including any blanket allow rules added for AI or SaaS tooling.
- Define an explicit egress policy for AI tool usage through the SASE edge so it is logged and attributable rather than passing under a general internet-access rule.
- Verify tunnel authentication and disable unused underlay transports on the edge.

**Legacy / unpatchable gear.** Legacy VPN concentrators authenticate and then get out of the way, which is exactly the gap described here and one no configuration closes. Keep them behind a supported inspecting firewall, deny inbound from untrusted zones, restrict them to the narrowest set of destinations, log full sessions through a dedicated jump host for management, and set a replacement date with a named budget owner for migration to an inspecting edge.

**Detection.** Alert on post-authentication behaviour rather than logins alone: large or unusual data movement into SaaS destinations, first-seen third-party application OAuth grants, and egress to AI or inference endpoints from sources outside the sanctioned path. Baseline per-user and per-site egress volume at the SASE edge and alert on deviation.

**AI angle.** The post treats AI tool use inside a working session as an ordinary source of post-authentication risk at the SASE edge - a vendor framing AI usage as a network egress and inspection problem rather than an endpoint one.

📄 **[Read the full report at Check Point Blog →](https://blog.checkpoint.com/security/sase-has-to-protect-more-than-the-login/)**

### Other

#### 🟡 MEDIUM — Hackers Exploit Rejetto HFS to Target Check Point Servers as CISA Flags Two Flaws

*[The Hacker News](https://thehackernews.com/2026/12/hackers-exploit-rejetto-hfs-to-target.html) · 2026-12-01* `KEV`

> CISA added actively exploited Rejetto HFS flaw CVE-2026-61500 to KEV with a 2026-12-03 due date; reporting ties the exploitation to Check Point servers.

**Affected:** Rejetto HTTP File Server (HFS), CVE-2026-61500, CVSS v4 9.3. TYPO3 was added to KEV in the same batch. The report also refers to Check Point servers as targets but names no Check Point product, version or advisory, and no fixed HFS release is stated - check the vendor advisory for the fixed release.  
**CVEs:** [CVE-2026-61500](https://nvd.nist.gov/vuln/detail/CVE-2026-61500) **[KEV]**  

**What happened.** CISA added two actively exploited flaws to the Known Exploited Vulnerabilities catalogue on Monday, covering Rejetto HTTP File Server and TYPO3. CVE-2026-61500 is a use of a cryptographically weak pseudo-random number generator: an unauthenticated remote attacker can recover the session-cookie signing key from predictable values in login responses, forge an administrator session cookie, and then execute arbitrary code through the server_code configuration feature. KEV records it as added 2026-11-30 with a 2026-12-03 remediation due date and ransomware use listed as Unknown. The headline states the exploitation targeted Check Point servers; the collected text does not substantiate which Check Point product or component that refers to.

**Why it matters.** Rejetto HFS is not network infrastructure, but it is the kind of lightweight file-transfer host that gets stood up next to management stations for config backups, firmware images and support bundles. Pre-authentication code execution on such a host lands an attacker inside the management segment with access to device images and credentials, which is a far worse position than the software's profile suggests. Exploitation is confirmed, and the federal remediation deadline is inside this week.

**Recommended actions**

- Search the estate for Rejetto HFS instances, including temporary ones on jump hosts, management servers and firmware staging boxes; it is frequently installed ad hoc and absent from asset inventory.
- Remove any HFS instance from internet exposure immediately and restrict it to the management VLAN or an authenticated jump path; CISA's instruction is to apply vendor mitigations or discontinue use if none are available.
- Treat any internet-reachable HFS instance as compromised: rotate every credential, API key, certificate and device password that was stored on or transferred through it, since forged admin sessions leave the application looking normal.
- Check the vendor advisory for the fixed release before planning an upgrade - neither the report nor the KEV entry states a fixed HFS version.
- Verify the Check Point angle against Check Point's own advisories before changing anything on Check Point gear; the collected report names no product, and acting on the headline alone risks the wrong change window.
- Restrict egress from the management segment to a short allow-list, so code execution on an auxiliary host cannot reach out for second-stage tooling.

**Legacy / unpatchable gear.** Any unsupported file-transfer or auxiliary host that cannot be upgraded should be removed from service rather than firewalled, because its whole purpose is to receive uploads. If it must stay, isolate it behind a supported inspecting firewall, deny all inbound access from untrusted zones, allow only a dedicated jump host, log the full session, and set a replacement date with a named owner.

**Detection.** Review HFS access logs for repeated login requests from a single source followed by administrative actions with no corresponding successful credential authentication - that is the shape of key recovery then cookie forgery. Alert on any change to the server_code configuration feature, on new outbound connections from the HFS host, and on child processes spawned by the HFS service. On the network side, alert on first-seen outbound flows from management-segment hosts.

**AI angle.** None.

📄 **[Read the full report at The Hacker News →](https://thehackernews.com/2026/12/hackers-exploit-rejetto-hfs-to-target.html)**

---

## Traefik Labs

*1 item(s) — 1 watch*

### Load balancers

#### ⚪ WATCH — Traefik Labs adds policy-aware failover and audit trails to AI inference grids

*[Help Net Security](https://www.helpnetsecurity.com/2026/12/01/traefik-distributed-intelligent-inference/) · 2026-12-01* `AI`

> Traefik Labs introduced Distributed Intelligent Inference, a reference architecture putting one endpoint, one policy, failover and audit trails in front of distributed AI inference sites.

**Affected:** No vulnerability and no affected product. Traefik Labs' Distributed Intelligent Inference (DII) reference architecture, developed with Spectro Cloud and using NVIDIA NeMo Switchyard for per-prompt model recommendation.  

**What happened.** Traefik Labs introduced Distributed Intelligent Inference, described as a reference architecture that governs what the announcement calls the AI grid: the growing set of inference sites organisations build wherever they can secure power. DII is described as giving every person and AI agent one endpoint, applying one policy to every request at every site, and adding policy-aware failover and audit trails. The announcement notes that power availability decides where AI capacity is placed.

**Why it matters.** No action is due, but the design point is relevant to anyone who will be asked to carry inference traffic: if AI capacity is sited by power availability, requests cross your WAN and egress policy rather than staying in one data centre, and the control point becomes the ingress proxy. An architecture that insists on one endpoint and one policy per request is the same posture network teams already apply to management traffic, and it is worth knowing the vendor framing before the capacity request arrives.

**Recommended actions**

- Note it as a design reference only; there is nothing to patch and no product version in scope.
- If inference sites are being planned across locations, establish now which proxy or gateway terminates that traffic and whether it logs per-request identity for both users and agents.
- Treat distributed inference endpoints as a new east-west and north-south traffic class in capacity and segmentation planning, not as ordinary application traffic.
- Require audit trails and per-request attribution from whatever fronts inference traffic, and confirm those logs reach the SIEM.

**Legacy / unpatchable gear.** Legacy edge gear cannot apply per-identity policy to agent or inference traffic. Do not try to retrofit it: force this traffic through a supported proxy or gateway that can, and deny direct egress to inference endpoints at the legacy device. Where that gear must remain, baseline its outbound flows externally and alert on new destinations.

**Detection.** Baseline egress to inference and model-serving endpoints so unapproved paths are visible, and alert on inference-bound traffic that bypasses the designated proxy. Where an inference gateway exists, monitor its audit trail for requests with no attributable identity.

**AI angle.** This is an AI-infrastructure governance architecture: policy, failover and audit trails applied to inference requests from both people and AI agents at the network ingress. It is relevant to network teams because it moves AI control points onto the proxy and egress path they already own.

📄 **[Read the full report at Help Net Security →](https://www.helpnetsecurity.com/2026/12/01/traefik-distributed-intelligent-inference/)**

---

## 🛡️ Vendor AI defences introduced

AI capabilities the vendors shipped this cycle - the answer side of the AI story.

### Check Point

**SASE** — Check Point describes SASE as having to extend beyond connect-time authentication to cover the full working session - browsing, data moving into SaaS platforms, third-party application connections and AI tool use - on the stated basis that authentication alone cannot address risk that appears before, during and after the connection.

- *Defends against:* Risk introduced by AI tool use inside an authenticated session, where the connection is authorised but what the user or tool then does with data is not inspected.
- *Availability:* described-only
- *Worth evaluating if:* Teams already running Check Point SASE or ZTNA who tuned the authentication leg and never enabled post-connection inspection and data controls; the post is useful mainly as a checklist against your own tenant configuration.
- 📄 [Read the announcement at Check Point Blog →](https://blog.checkpoint.com/security/sase-has-to-protect-more-than-the-login/)

### Traefik Labs

**Distributed Intelligent Inference (DII)** — A reference architecture for governing distributed AI inference sites: it gives every person and AI agent one endpoint, applies one policy to every request at every site, and adds policy-aware failover and audit trails. Developed with Spectro Cloud, and it uses NVIDIA NeMo Switchyard to recommend the model for each prompt.

- *Defends against:* Ungoverned and unattributable access to inference endpoints across multiple sites - per-request policy and audit trails for agent as well as human traffic.
- *Availability:* announced
- *Worth evaluating if:* Network and platform teams being asked to carry inference traffic across sites, who need a single policy and audit point at the ingress proxy rather than per-site rules; relevant before capacity is deployed, not after.
- 📄 [Read the announcement at Help Net Security →](https://www.helpnetsecurity.com/2026/12/01/traefik-distributed-intelligent-inference/)

---

## 🧠 AI & network devices — AI traffic is arriving as a network-edge policy problem, not an endpoint one

Two of this window's six items are about AI, and neither is an attack - both are about where AI traffic gets governed. Traefik Labs introduced Distributed Intelligent Inference (DII), a reference architecture for the fleet of inference sites organisations build wherever they can secure power. DII's stated design is one endpoint for every person and AI agent, one policy applied to every request at every site, plus failover and audit trails; it was developed with Spectro Cloud and uses NVIDIA NeMo Switchyard to recommend a model per prompt. Check Point's SASE post makes the adjacent argument from the perimeter side: authenticating a user from an approved device covers one moment, while the rest of the session - browsing, moving data into SaaS, connecting third-party applications, using an AI tool to complete a task - carries risk that authentication alone does not address.

For a network team the practical reading is that AI usage is becoming north-south traffic through gear you already own, and the control points are the proxy, the SASE edge and the egress policy rather than the laptop. Nothing in this window reports an AI-assisted attack, AI-discovered vulnerability, or prompt injection against network management, so there is no new offensive AI development to act on - only the question of whether your edge can see and police agent and inference traffic at all.

**Vendors with an AI angle in this edition:** Check Point, Cisco, Palo Alto Networks, Traefik Labs

**Preventing it on current systems**

- Decide where AI and agent traffic egresses before the usage grows: a named proxy or SASE egress path with per-identity policy and request logging, not an allow-all rule to inference endpoints.
- Treat any AI/LLM integration on network devices (assistants, AIOps, MCP or agent connectors) as a privileged admin path: scoped read-only credentials, no unattended config write, full audit trail.
- Test AI-facing management surfaces for prompt injection from attacker-controlled data (device logs, hostnames, ticket text) before letting an agent act on them.
- Require audit trails on inference gateways and AI front ends, as DII describes - per-request attribution for both humans and agents, retained where your SIEM can query it.
- Use AI-assisted detection on your own side too: baseline NetFlow/syslog and alert on deviation rather than relying on signature updates alone.
- Harden against AI-enabled social engineering of the network team - callback verification for any out-of-band request to change firewall or VPN configuration.

**Preventing it on legacy / end-of-life systems**

- Legacy perimeter gear cannot inspect or attribute agent traffic: force AI and inference egress through a supported proxy or SASE edge and deny it directly at the legacy device.
- Do not bolt an AI assistant, AIOps connector or API automation onto an unsupported appliance - it adds a privileged, unauditable path to gear that will never be patched.
- Where legacy gear only exports syslog, baseline its outbound flows externally (NetFlow collector or firewall logs) so new destinations stand out without relying on the device.
- Set a replacement date for any edge device that cannot enforce identity-aware egress policy, and document the accepted risk until then.

---

<!--index
{
 "url": "/2026/12/02/network-security-digest/",
 "date": "2026-12-02",
 "entries": [
  {
   "title": "Vulnerabilities in nginx Affecting Cisco Products: November 2026",
   "link": "https://sec.cloudapps.cisco.com/security/center/content/CiscoSecurityAdvisory/cisco-sa-nginx-nov-2026-e8jska2s",
   "source": "Cisco PSIRT",
   "relevance": "high",
   "device_types": [
    "management-platform",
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
   "ai_angle": "None.",
   "summary": "Cisco is assessing which of its products carry five critical nginx RCE flaws fixed upstream in nginx 1.31.9 and 1.30.7; no Cisco product list or fixed release yet.",
   "ai_defense": false,
   "defense": null
  },
  {
   "title": "Vulnerability in PHP Affecting Cisco Products: November 2026",
   "link": "https://sec.cloudapps.cisco.com/security/center/content/CiscoSecurityAdvisory/cisco-sa-phpaftershell-nov-2026-kT9pL4Xe",
   "source": "Cisco PSIRT",
   "relevance": "high",
   "device_types": [
    "management-platform",
    "other"
   ],
   "vendors": [
    "Cisco"
   ],
   "cves": [
    "CVE-2026-126714"
   ],
   "kev": false,
   "ai": true,
   "ai_angle": "None.",
   "summary": "Cisco opened a portfolio advisory for the critical PHP RCE flaw CVE-2026-126714, referenced as phpAfterShell, with affected Cisco products not yet enumerated.",
   "ai_defense": false,
   "defense": null
  },
  {
   "title": "CVE-2026-114938 Portfolio Status: Impact of Java Vulnerability (CVE-2026-114938) on Palo Alto Networks Products (Severity: CRITICAL)",
   "link": "https://security.paloaltonetworks.com/CVE-2026-114938",
   "source": "Palo Alto Networks PSIRT",
   "relevance": "high",
   "device_types": [
    "firewall",
    "management-platform"
   ],
   "vendors": [
    "Palo Alto Networks"
   ],
   "cves": [
    "CVE-2026-114938"
   ],
   "kev": false,
   "ai": true,
   "ai_angle": "None.",
   "summary": "Palo Alto Networks published a portfolio status page for Java flaw CVE-2026-114938 rated CRITICAL; the collected entry carries no product list or fixed versions.",
   "ai_defense": false,
   "defense": null
  },
  {
   "title": "Hackers Exploit Rejetto HFS to Target Check Point Servers as CISA Flags Two Flaws",
   "link": "https://thehackernews.com/2026/12/hackers-exploit-rejetto-hfs-to-target.html",
   "source": "The Hacker News",
   "relevance": "medium",
   "device_types": [
    "other"
   ],
   "vendors": [
    "Check Point"
   ],
   "cves": [
    "CVE-2026-61500"
   ],
   "kev": true,
   "ai": true,
   "ai_angle": "None.",
   "summary": "CISA added actively exploited Rejetto HFS flaw CVE-2026-61500 to KEV with a 2026-12-03 due date; reporting ties the exploitation to Check Point servers.",
   "ai_defense": false,
   "defense": null
  },
  {
   "title": "Traefik Labs adds policy-aware failover and audit trails to AI inference grids",
   "link": "https://www.helpnetsecurity.com/2026/12/01/traefik-distributed-intelligent-inference/",
   "source": "Help Net Security",
   "relevance": "watch",
   "device_types": [
    "load-balancer"
   ],
   "vendors": [
    "Traefik Labs"
   ],
   "cves": [],
   "kev": false,
   "ai": true,
   "ai_angle": "This is an AI-infrastructure governance architecture: policy, failover and audit trails applied to inference requests from both people and AI agents at the network ingress. It is relevant to network teams because it moves AI control points onto the proxy and egress path they already own.",
   "summary": "Traefik Labs introduced Distributed Intelligent Inference, a reference architecture putting one endpoint, one policy, failover and audit trails in front of distributed AI inference sites.",
   "ai_defense": false,
   "defense": {
    "solution": "Distributed Intelligent Inference (DII)",
    "what_it_does": "A reference architecture for governing distributed AI inference sites: it gives every person and AI agent one endpoint, applies one policy to every request at every site, and adds policy-aware failover and audit trails. Developed with Spectro Cloud, and it uses NVIDIA NeMo Switchyard to recommend the model for each prompt.",
    "defends_against": "Ungoverned and unattributable access to inference endpoints across multiple sites - per-request policy and audit trails for agent as well as human traffic.",
    "availability": "announced"
   }
  },
  {
   "title": "SASE Has to Protect More Than the Login",
   "link": "https://blog.checkpoint.com/security/sase-has-to-protect-more-than-the-login/",
   "source": "Check Point Blog",
   "relevance": "watch",
   "device_types": [
    "sdwan"
   ],
   "vendors": [
    "Check Point"
   ],
   "cves": [],
   "kev": false,
   "ai": true,
   "ai_angle": "The post treats AI tool use inside a working session as an ordinary source of post-authentication risk at the SASE edge - a vendor framing AI usage as a network egress and inspection problem rather than an endpoint one.",
   "summary": "Check Point argues SASE must police the whole working session - browsing, SaaS data movement, third-party app connections and AI tool use - not just authentication at connect time.",
   "ai_defense": true,
   "defense": {
    "solution": "SASE",
    "what_it_does": "Check Point describes SASE as having to extend beyond connect-time authentication to cover the full working session - browsing, data moving into SaaS platforms, third-party application connections and AI tool use - on the stated basis that authentication alone cannot address risk that appears before, during and after the connection.",
    "defends_against": "Risk introduced by AI tool use inside an authenticated session, where the connection is authorised but what the user or tool then does with data is not inspected.",
    "availability": "described-only"
   }
  }
 ]
}
-->

## How this was produced

- Feeds polled: 23 ok, 0 failed
- Raw items: 739 → in window: 72 → network-device relevant: 6 → published: 6
- Enrichment: CISA KEV, FIRST EPSS
- Analysis: `claude-code-action`

_Automated digest. Verify every version number against the vendor advisory before you schedule a change._

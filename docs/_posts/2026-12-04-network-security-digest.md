---
layout: post
title: "Network Device Security Digest - 2026-12-04"
date: 2026-12-04 14:39:20 +0000
edition: daily
critical_count: 1
item_count: 4
kev: "CVE-2026-111497"
analysis_mode: "claude-code-action"
categories: digest
---

# Network Device Security Digest — 2026-12-04

*daily edition · window 24h · 23 feeds · 4 items · 1 critical · generated 2026-12-04 14:39 UTC*

> Scope: firewalls, VPN gateways, routers, switches, wireless controllers, load balancers, management platforms and SD-WAN edge. Everything else is filtered out.

---

## 📌 Top story — CISA KEV-listed Brotli flaw reaches Cisco products through Node.js

Node.js published fixes on 2026-10-21 across release lines 22.x, 24.x and 26.x, and Cisco now tracks four of those issues as High Security Impact Rating in its own advisory: CVE-2026-111497, an out-of-bounds write in the Brotli decoder with potential remote code execution; CVE-2026-105482, DNS resolution truncation involving embedded NUL characters; and CVE-2026-105483 and CVE-2026-106069, two TLS hostname-validation bypasses using fullwidth IP digits and noncanonical IP addresses respectively.

This leads the cycle because CVE-2026-111497 is on the CISA KEV catalog, added 2026-10-27 with a remediation date of 2026-11-10 under BOD 26-04 and ransomware use listed as Unknown. CISA describes it as reachable by a remote, unauthenticated attacker through a crafted Brotli-compressed stream, able to corrupt adjacent decoder state, disclose memory, cause denial of service or potentially execute code. Any affected Cisco product that decompresses attacker-supplied Brotli input on a web, API or management path inherits that exposure, and for federal agencies the due date has already passed.

The practical problem is scoping, not patching. The collected advisory text does not list which Cisco products are affected and names no fixed Cisco releases - only the upstream Node.js lines. The first task is therefore the affected-products table in the advisory, matched against inventory by product and running train; check the vendor advisory for the fixed release per product rather than assuming a train is clean. The two hostname-validation bypasses deserve separate attention: they weaken validation of connections the device itself initiates - telemetry, licensing, cloud management, update channels - so an attacker with a network position could impersonate those endpoints without touching the device's inbound surface.

While the upgrade is being scheduled, the exposure-reduction work does not need an advisory: management planes off untrusted interfaces, MFA on all admin access, and credential and certificate rotation after the upgrade, because a pre-patch compromise survives it.

**Do this first**

- Open the Cisco advisory cisco-sa-oct2026-node-js and pull its affected-products table; match it against your inventory by product and running train before scheduling any change.
- Check the vendor advisory for the fixed release for each product you own - the collected text names fixed Node.js lines (22.x, 24.x, 26.x fixes), not fixed Cisco versions.
- Treat CVE-2026-111497 as overdue rather than new (KEV added 2026-10-27, due 2026-11-10): internet-reachable devices and management platforms first, HA secondary before primary.
- Remove HTTPS/SSH/API management from internet-facing and untrusted interfaces; restrict it to a dedicated management VLAN or out-of-band network.
- After upgrading, rotate local admin credentials, API keys and device certificates, and enforce MFA on all administrative and VPN accounts.
- Inventory the TLS destinations your devices dial out to (telemetry, licensing, cloud management) and alert on new or unexpected endpoints while the hostname-validation bypasses are unpatched.

---

> **On the CISA KEV catalog in this edition:** CVE-2026-111497 — treat these as confirmed-exploited and patch on an emergency change.

## Executive summary

- CVE-2026-111497, the Brotli decoder out-of-bounds write covered by Cisco's October Node.js advisory, is on the CISA KEV catalog (added 2026-10-27, remediation due 2026-11-10) - for affected Cisco products this is overdue, not news.
- A second Cisco advisory tracks five critical nginx remote code execution flaws; nginx fixed them upstream in 1.31.9 (mainline) and 1.30.7 (stable), but no fixed Cisco release is stated in the source.
- Neither Cisco advisory names affected products in the collected text, so inventory matching against the advisory's product table is the first job on both - not patch deployment.
- Two vendors pushed post-quantum migration guidance this cycle (Cisco, Check Point); Check Point states no break in encryption in use today exists, so treat PQC as a scheduled programme, not an incident.
- F5's $700 million Zenity acquisition - its third AI-security purchase in 15 months - is tracked under vendor AI defences rather than as a device advisory; no product capability or availability is described.
- Nothing in this window is a confirmed exploitation of a firewall, VPN gateway, router, switch or load balancer management plane.

---

## Items by vendor

## Cisco

*3 item(s) — 1 critical, 1 high, 1 watch*

### VPN gateways

#### ⚪ WATCH — AI Just Stress-Tested Post-Quantum Cryptography. Don’t Pause. Accelerate.

*[Cisco Security Blog](https://blogs.cisco.com/security/ai-just-stress-tested-post-quantum-cryptography-dont-pause-accelerate/) · 2026-12-03* `AI` `AI-defense`

> Cisco argues that recent AI-assisted stress-testing of post-quantum cryptography is a reason to accelerate migration, prioritising crypto inventory and crypto-agility.

**Affected:** No product or version named. Relevant to the cryptography terminated on network devices generally.  

**What happened.** A Cisco Security Blog post says recent quantum and AI-assisted research has stress-tested post-quantum cryptography, and argues the conclusion is to accelerate rather than pause post-quantum migration, with cryptographic inventory and crypto-agility as the priorities. No algorithm break, exploitation, affected product or fixed version is claimed in the collected text.

**Why it matters.** It sets the tempo argument for a programme the network team owns in practice: the crypto that matters most is terminated on VPN gateways, routers and management platforms, and swapping it is a multi-year exercise bounded by what each platform can negotiate. The practical takeaway is that inventory and agility are the deliverables that survive whatever the research produces next - not a specific algorithm choice today.

**Recommended actions**

- Produce a cryptographic inventory for network gear if you do not have one: IKE/IPsec proposals, TLS versions, SSH key types and certificate algorithms by device family.
- Establish which of your Cisco platforms and trains are on the documented crypto-agility path; the source names no versions, so check Cisco's product documentation and roadmap for specifics.
- Sequence migration by exposure and data lifetime, internet-facing tunnels and long-lived site-to-site encryption first.
- Do not pause work already under way on the strength of this research - the source claims no break in deployed encryption.
- Make crypto-agility a written requirement in the next network hardware refresh specification.

**Legacy / unpatchable gear.** Devices that cannot be upgraded to new key exchange will need their external crypto terminated upstream on a supported platform; isolate them, restrict management to a jump host, and carry them on the refresh plan as high-risk assets.

**Detection.** No detection content - this is planning. Report crypto inventory coverage and flag device groups still negotiating legacy key exchange or weak certificate algorithms.

**AI angle.** The AI element is on the research side: AI-assisted analysis is being used to stress-test post-quantum cryptography, which compresses the time between a cryptographic result and its practical consequences. The source claims no attack, no exploit and no affected product.

📄 **[Read the full report at Cisco Security Blog →](https://blogs.cisco.com/security/ai-just-stress-tested-post-quantum-cryptography-dont-pause-accelerate/)**

### Other

#### 🔴 CRITICAL — Vulnerabilities in Node.js and Brotli Affecting Cisco Products: October 2026

*[Cisco PSIRT](https://sec.cloudapps.cisco.com/security/center/content/CiscoSecurityAdvisory/cisco-sa-oct2026-node-js-Jj3SQ19u) · 2026-12-03* `KEV` `vendor-advisory`

> Cisco's October Node.js advisory covers four High-severity flaws including CISA KEV-listed CVE-2026-111497, a Brotli decoder bug that can lead to remote code execution.

**Affected:** Cisco products that bundle the affected Node.js release lines 22.x, 24.x and 26.x. The collected advisory text does not list the affected product set - pull the product table from the advisory. No fixed Cisco releases are stated; check the vendor advisory for the fixed release.  
**CVEs:** [CVE-2026-105482](https://nvd.nist.gov/vuln/detail/CVE-2026-105482), [CVE-2026-105483](https://nvd.nist.gov/vuln/detail/CVE-2026-105483), [CVE-2026-106069](https://nvd.nist.gov/vuln/detail/CVE-2026-106069), [CVE-2026-111497](https://nvd.nist.gov/vuln/detail/CVE-2026-111497) **[KEV]**  

**What happened.** Node.js announced fixes on 2026-10-21 for release lines 22.x, 24.x and 26.x. Cisco's advisory addresses four of them at High Security Impact Rating: CVE-2026-111497 (Brotli decoder out-of-bounds write, potential remote code execution), CVE-2026-105482 (DNS resolution truncation involving embedded NUL characters), CVE-2026-105483 (TLS hostname validation bypass using fullwidth IP digits) and CVE-2026-106069 (TLS hostname validation bypass with noncanonical IP addresses). CISA added CVE-2026-111497 to the Known Exploited Vulnerabilities catalog on 2026-10-27 with a 2026-11-10 remediation date under BOD 26-04; ransomware use is listed as Unknown.

**Why it matters.** Per CISA's description the Brotli flaw is reachable by a remote, unauthenticated attacker via a crafted Brotli-compressed stream, with outcomes from memory disclosure and denial of service up to possible code execution - so any affected product that decompresses attacker-supplied input on a web, API or management path is exposed. The two TLS hostname-validation bypasses are a different problem: they weaken validation of connections the device originates, which puts telemetry, licensing, update and cloud-management channels in reach of an attacker holding a network position. The KEV due date has already passed, so for federal and KEV-aligned estates this is a late item.

**Recommended actions**

- Match the advisory's affected-products table against your Cisco inventory by product and running train; the collected text names no products, so scoping comes first.
- Check the vendor advisory for the fixed release for each affected product - do not infer a Cisco version from the Node.js fix lines.
- Prioritise by exposure under the expired KEV deadline: internet-reachable devices and management platforms first, then internal; upgrade the HA secondary before the primary.
- Remove management access (HTTPS/SSH/API) from any untrusted or internet-facing interface and restrict it to a dedicated management VLAN or out-of-band network.
- Enforce MFA on all administrative and VPN accounts and remove shared local admin accounts.
- After patching, rotate local admin credentials, API keys, certificates and VPN pre-shared keys - a pre-patch compromise survives the upgrade.
- Export and review device configuration for unexpected admin users, scripts, static routes or modified login pages.

**Legacy / unpatchable gear.** Products past end of software support will not get the rebuilt Node.js components: isolate them behind a supported inspecting firewall, deny inbound access from untrusted zones, allow management only from a dedicated jump host with full session logging, and set a replacement date with a named budget owner.

**Detection.** Alert on unexplained restarts or crashes of device web/management processes (the Brotli bug can corrupt decoder state before any code execution), on admin logins from new source addresses, and on configuration or firmware changes. Separately, baseline the TLS endpoints each device dials out to and alert on new destinations or certificate issuers, which is the observable side of the hostname-validation bypasses.

📄 **[Read the full report at Cisco PSIRT →](https://sec.cloudapps.cisco.com/security/center/content/CiscoSecurityAdvisory/cisco-sa-oct2026-node-js-Jj3SQ19u)**

#### 🟠 HIGH — Vulnerabilities in nginx Affecting Cisco Products: November 2026

*[Cisco PSIRT](https://sec.cloudapps.cisco.com/security/center/content/CiscoSecurityAdvisory/cisco-sa-nginx-nov-2026-e8jska2s) · 2026-12-03* `vendor-advisory`

> Cisco's November advisory tracks five critical nginx remote code execution flaws, fixed upstream in nginx 1.31.9 and 1.30.7, affecting Cisco products that embed nginx.

**Affected:** Cisco products embedding nginx releases 1.9.5 through 1.31.8. Upstream fixes are nginx 1.31.9 (mainline) and 1.30.7 (stable). The collected text lists no affected Cisco products and no fixed Cisco releases - check the vendor advisory for the fixed release.  
**CVEs:** [CVE-2026-113425](https://nvd.nist.gov/vuln/detail/CVE-2026-113425), [CVE-2026-121810](https://nvd.nist.gov/vuln/detail/CVE-2026-121810), [CVE-2026-123007](https://nvd.nist.gov/vuln/detail/CVE-2026-123007), [CVE-2026-123633](https://nvd.nist.gov/vuln/detail/CVE-2026-123633), [CVE-2026-123634](https://nvd.nist.gov/vuln/detail/CVE-2026-123634)  

**What happened.** nginx announced fixes on 2026-11-18 for multiple critical vulnerabilities that could lead to remote code execution, affecting releases 1.9.5 through 1.31.8 and fixed in 1.31.9 (mainline) and 1.30.7 (stable): CVE-2026-113425 in ngx_mail_proxy_module, CVE-2026-121810 in ngx_http_v3_module, CVE-2026-123007 and CVE-2026-123633 in ngx_http_v2_module, and CVE-2026-123634 in the resolver. Cisco's advisory states it will be updated as additional information becomes available.

**Why it matters.** nginx is a common front end for device web UIs, portals and API endpoints on network appliances, and the affected version range (1.9.5 to 1.31.8) is wide enough that long-lived embedded builds are likely inside it. The HTTP/2 and HTTP/3 module flaws sit in request-parsing code that is reachable by anyone who can open a connection to the listener, and the resolver flaw is reachable by whoever can answer or spoof DNS for the device. Because Cisco has not yet published a product list in this text, the exposure is unquantified rather than absent, and the advisory is explicitly still being updated.

**Recommended actions**

- Re-read the advisory for updates before planning, since Cisco states it will be revised; then match its product table to inventory.
- Check the vendor advisory for the fixed release per Cisco product; the 1.31.9 / 1.30.7 numbers are upstream nginx builds, not Cisco software versions.
- In the meantime restrict reachability of device web and API listeners to management networks with management-plane ACLs, and take them off the internet entirely where a portal is not a business requirement.
- Pin device DNS to trusted internal resolvers over a controlled path, to shrink the resolver flaw's attack surface.
- Disable HTTP/2 and HTTP/3 on device-hosted listeners where the platform allows it and the service does not need them.
- Ship device web/management logs to the SIEM and alert on admin logins, configuration changes and firmware changes.

**Legacy / unpatchable gear.** Embedded nginx builds in end-of-support appliances will not be rebuilt: front them with a supported reverse proxy or firewall that terminates and inspects the HTTP session, deny inbound access from untrusted zones, and schedule replacement with an accepted-risk record until then.

**Detection.** Watch for repeated worker-process restarts, segmentation faults or abnormal 5xx bursts in device web logs, malformed HTTP/2 or HTTP/3 frame errors, and unexpected DNS responses or resolver errors on the device. New admin sessions or config changes following any of those warrant investigation.

📄 **[Read the full report at Cisco PSIRT →](https://sec.cloudapps.cisco.com/security/center/content/CiscoSecurityAdvisory/cisco-sa-nginx-nov-2026-e8jska2s)**

---

## Check Point

*1 item(s) — 1 watch*

### Firewalls

#### ⚪ WATCH — Post-quantum cryptography: what happened and what to do this week

*[Check Point Blog](https://blog.checkpoint.com/security/post-quantum-cryptography-what-happened-and-what-to-do-this-week/) · 2026-12-03* 

> Check Point says the NSA has told national security systems and their suppliers to start post-quantum migration now, while noting no break in encryption in use today.

**Affected:** No specific product or version. Applies to the cryptography terminated on security gateways and VPN concentrators generally; the source names no affected release.  

**What happened.** Check Point's blog reports that the NSA told organisations running national security systems, and the vendors supplying them, to move to post-quantum cryptography now. The post states explicitly that nothing published shows a break in the encryption in use today, and that what changed is the pace: the migration now has a deadline and has to be run as a scheduled project. The post says it covers where Check Point stands and a set of steps, which are not included in the collected text.

**Why it matters.** Crypto migration lands on the network team first, because the long-lived encryption in most estates is terminated on firewalls, VPN gateways and routers rather than on applications. Whether a given platform can adopt new key exchange by software upgrade or only by hardware refresh determines a procurement cycle, so the useful work starts well before any algorithm deadline. This is a planning item: the source asserts no current compromise.

**Recommended actions**

- Inventory the cryptography actually running on gateways and VPN concentrators: IKE/IPsec proposals, TLS versions and ciphers, certificate and SSH key algorithms, per device family and software train.
- Ask Check Point and every other network vendor you run for the PQC roadmap and the minimum software line that will support hybrid key exchange; do not assume in-service hardware qualifies.
- Add the migration to the normal lifecycle plan with owners and dates rather than handling it as an incident - the source states no deployed encryption is broken.
- Sequence by data lifetime: devices terminating tunnels whose traffic would still be sensitive in a decade go first.
- Record which device groups cannot be made crypto-agile; those become refresh candidates with a budget line.

**Legacy / unpatchable gear.** Gear whose crypto is fixed in hardware or whose software line is end of support will never receive post-quantum algorithms: terminate external encryption on a supported device in front of it, keep the legacy hop internal, and schedule replacement with a documented accepted risk.

**Detection.** Nothing to detect. Track coverage instead: percentage of device groups with a completed crypto inventory, and a standing report of tunnels and TLS listeners still negotiating legacy key exchange.

📄 **[Read the full report at Check Point Blog →](https://blog.checkpoint.com/security/post-quantum-cryptography-what-happened-and-what-to-do-this-week/)**

---

## 🛡️ Vendor AI defences introduced

AI capabilities the vendors shipped this cycle - the answer side of the AI story.

### Cisco

**Crypto-agility and cryptographic inventory (Cisco Security Blog guidance)** — Cisco's response to AI-assisted stress-testing of post-quantum cryptography is to tell customers to prioritise cryptographic inventory and crypto-agility and to accelerate post-quantum migration. It is a documented vendor position, not a named product.

- *Defends against:* AI-accelerated cryptanalytic research, and harvest-now-decrypt-later collection against traffic encrypted by network devices today.
- *Availability:* described-only
- *Worth evaluating if:* You are planning a post-quantum migration across VPN, routing and management crypto and need a vendor-aligned sequencing argument for the change programme.
- 📄 [Read the announcement at Cisco Security Blog →](https://blogs.cisco.com/security/ai-just-stress-tested-post-quantum-cryptography-dont-pause-accelerate/)

### F5

**Zenity (AI agent security)** — SecurityWeek reports F5 is acquiring Zenity for $700 million for AI agent security; the item does not describe the capability itself. It would be F5's third AI-security acquisition in 15 months, after CalypsoAI ($180 million) and SurePath AI ($50 million).

- *Defends against:* Risks arising from autonomous AI agents, per the source's framing - no specific threat or control detail is given.
- *Availability:* announced (acquisition); no product availability stated
- *Worth evaluating if:* You already run F5 and are being asked to govern AI agents: worth asking your account team what actually lands in the product line and when, because the source describes no shipping capability.
- 📄 [Read the announcement at SecurityWeek →](https://www.securityweek.com/f5-bets-700-million-on-ai-agent-security-with-zenity-deal/)

---

## 🧠 AI & network devices — AI-assisted cryptanalysis is a schedule problem, not a break

Cisco's security blog says recent AI-assisted research has stress-tested post-quantum cryptography, and argues the result is a reason to accelerate migration rather than pause it, with crypto inventory and crypto-agility as the practical priorities. Check Point, writing in the same window about the NSA telling national security systems and their suppliers to move to post-quantum cryptography now, states plainly that nothing published shows a break in the encryption in use today.

Read together those two items give the honest shape of this story for network teams. No algorithm in your IPsec or TLS stack failed this week. What changed is cadence: analysis against cryptographic candidates now runs at machine speed, while replacing crypto across firewalls, VPN concentrators, routers and management platforms is a multi-year programme that has to be scheduled, not improvised. Neither source names an affected product, version or algorithm, and neither claims exploitation.

**Vendors with an AI angle in this edition:** Cisco

**Preventing it on current systems**

- Build the cryptographic inventory before the roadmap: which IKE/IPsec proposals, TLS versions and ciphers, SSH key types and certificate algorithms each device family actually runs today.
- Favour platforms with documented crypto-agility - algorithm changes by configuration rather than hardware replacement - and get each vendor's PQC roadmap and minimum supporting software line in writing before the next refresh.
- Prioritise devices terminating long-lived encrypted traffic (site-to-site tunnels, backup replication, OT telemetry): harvest-now-decrypt-later only pays off against traffic that still matters years from now.
- Assume exploit development and mass scanning outpace your historical patch SLA - shorten the window for internet-facing network devices to days, not months.
- Treat any AI/LLM integration on network devices (assistants, AIOps, MCP or agent connectors) as a privileged admin path: scoped read-only credentials, no unattended config write, full audit trail.
- Require callback verification for any out-of-band request to change firewall or VPN configuration, to blunt AI-enabled social engineering of the network team.

**Preventing it on legacy / end-of-life systems**

- End-of-life gear will never receive new algorithms: terminate external encryption on a supported device in front of it and treat the legacy hop as internal-only.
- Wrap unpatchable devices in compensating controls - strict management ACLs, a dedicated jump host, no direct admin access, full session logging.
- Set a replacement date and a budget owner for every device whose crypto stack cannot be updated, and document the accepted risk until then.
- Monitor that gear as high-risk: NetFlow baseline per device and alert on any new outbound flow.

---

<!--index
{
 "url": "/2026/12/04/network-security-digest/",
 "date": "2026-12-04",
 "entries": [
  {
   "title": "Vulnerabilities in Node.js and Brotli Affecting Cisco Products: October 2026",
   "link": "https://sec.cloudapps.cisco.com/security/center/content/CiscoSecurityAdvisory/cisco-sa-oct2026-node-js-Jj3SQ19u",
   "source": "Cisco PSIRT",
   "relevance": "critical",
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
   "summary": "Cisco's October Node.js advisory covers four High-severity flaws including CISA KEV-listed CVE-2026-111497, a Brotli decoder bug that can lead to remote code execution.",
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
   "ai": false,
   "ai_angle": "",
   "summary": "Cisco's November advisory tracks five critical nginx remote code execution flaws, fixed upstream in nginx 1.31.9 and 1.30.7, affecting Cisco products that embed nginx.",
   "ai_defense": false,
   "defense": null
  },
  {
   "title": "Post-quantum cryptography: what happened and what to do this week",
   "link": "https://blog.checkpoint.com/security/post-quantum-cryptography-what-happened-and-what-to-do-this-week/",
   "source": "Check Point Blog",
   "relevance": "watch",
   "device_types": [
    "firewall",
    "vpn-gateway"
   ],
   "vendors": [
    "Check Point"
   ],
   "cves": [],
   "kev": false,
   "ai": false,
   "ai_angle": "",
   "summary": "Check Point says the NSA has told national security systems and their suppliers to start post-quantum migration now, while noting no break in encryption in use today.",
   "ai_defense": false,
   "defense": null
  },
  {
   "title": "AI Just Stress-Tested Post-Quantum Cryptography. Don\u2019t Pause. Accelerate.",
   "link": "https://blogs.cisco.com/security/ai-just-stress-tested-post-quantum-cryptography-dont-pause-accelerate/",
   "source": "Cisco Security Blog",
   "relevance": "watch",
   "device_types": [
    "vpn-gateway"
   ],
   "vendors": [
    "Cisco"
   ],
   "cves": [],
   "kev": false,
   "ai": true,
   "ai_angle": "The AI element is on the research side: AI-assisted analysis is being used to stress-test post-quantum cryptography, which compresses the time between a cryptographic result and its practical consequences. The source claims no attack, no exploit and no affected product.",
   "summary": "Cisco argues that recent AI-assisted stress-testing of post-quantum cryptography is a reason to accelerate migration, prioritising crypto inventory and crypto-agility.",
   "ai_defense": true,
   "defense": {
    "solution": "Crypto-agility and cryptographic inventory (Cisco Security Blog guidance)",
    "what_it_does": "Cisco's response to AI-assisted stress-testing of post-quantum cryptography is to tell customers to prioritise cryptographic inventory and crypto-agility and to accelerate post-quantum migration. It is a documented vendor position, not a named product.",
    "defends_against": "AI-accelerated cryptanalytic research, and harvest-now-decrypt-later collection against traffic encrypted by network devices today.",
    "availability": "described-only"
   }
  }
 ]
}
-->

## How this was produced

- Feeds polled: 23 ok, 0 failed
- Raw items: 739 → in window: 63 → network-device relevant: 9 → published: 4
- Enrichment: CISA KEV, FIRST EPSS
- Analysis: `claude-code-action`

_Automated digest. Verify every version number against the vendor advisory before you schedule a change._

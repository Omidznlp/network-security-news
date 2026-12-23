---
layout: post
title: "Network Device Security Digest - 2026-12-23"
date: 2026-12-23 13:30:31 +0000
edition: daily
critical_count: 0
item_count: 7
kev: "CVE-2026-109618, CVE-2026-109619, CVE-2026-111497"
analysis_mode: "claude-code-action"
categories: digest
---

# Network Device Security Digest — 2026-12-23

*daily edition · window 24h · 23 feeds · 7 items · 0 critical · generated 2026-12-23 13:30 UTC*

> Scope: firewalls, VPN gateways, routers, switches, wireless controllers, load balancers, management platforms and SD-WAN edge. Everything else is filtered out.

---

## 📌 Top story — Palo Alto Networks opens portfolio-impact advisories for three KEV-listed component flaws

Palo Alto Networks PSIRT published two portfolio-status advisories on 23 December, both titled CRITICAL: one for the Brotli flaw CVE-2026-111497 and one for the PHP pair CVE-2026-109618 and CVE-2026-109619. All three CVEs are already in CISA's Known Exploited Vulnerabilities catalog - the PHP pair added 2026-10-26 with a 2026-10-29 due date, Brotli added 2026-10-27 with a 2026-11-10 due date - so the component bugs themselves are being exploited in the wild, and the open question is which Palo Alto Networks products ship the affected code.

Per CISA, both PHP issues allow unauthenticated remote code execution, and the Brotli issue lets a remote unauthenticated attacker corrupt decoder state memory via a crafted Brotli-compressed stream, with memory disclosure, denial of service or possible code execution as the outcome. Brotli in particular is reachable anywhere a device decompresses attacker-supplied HTTP content, which on a security appliance means the data plane, not just the management plane.

The collected advisory entries carry no product list, no affected version ranges and no fixed releases. Do not assume PAN-OS, Panorama, Prisma Access or GlobalProtect are either affected or clear until you have read the per-product status table on the advisory page itself - check the vendor advisory for the fixed release. Treat this as a scoping exercise today and a change window as soon as the status table names your platform.

Because the underlying CVEs are KEV-listed with due dates that have already passed, federal and federal-adjacent operators should expect their own deadline to be measured from the Palo Alto Networks product fix, not from the original catalog entry. Build the device inventory now so the upgrade is a scheduling decision rather than a discovery project.

**Do this first**

- Open security.paloaltonetworks.com/CVE-2026-111497 and /CVE-2026-109618 and record the per-product status for every Palo Alto Networks platform you run, including Panorama and Prisma Access tenants.
- Inventory running PAN-OS, Panorama and GlobalProtect versions from your asset source of truth so affected serial numbers can be filtered the moment the status table names a product.
- Where a product is listed as affected, schedule the vendor fixed release inside the change window, HA pair secondary first; if no fixed release is published yet, apply the documented workaround and check the vendor advisory for the fixed release.
- Remove management access (HTTPS/SSH/API) from untrusted and internet-facing interfaces and restrict it to a dedicated management VLAN or out-of-band network.
- Ship firewall and Panorama logs to the SIEM and alert on admin logins, configuration commits and software installs for the duration of the exposure.

---

> **On the CISA KEV catalog in this edition:** CVE-2026-109618, CVE-2026-109619, CVE-2026-111497 — treat these as confirmed-exploited and patch on an emergency change.

## Executive summary

- Palo Alto Networks opened CRITICAL portfolio-status advisories for three KEV-listed component flaws - Brotli CVE-2026-111497 and PHP CVE-2026-109618/CVE-2026-109619 - with no product list or fixed release in the collected entries; read the per-product status tables and inventory PAN-OS and Panorama versions now.
- Ivanti took its commercial cloud ITSM environments offline after an AI-driven attack reached a database of customer integration credentials; hundreds of customers report exploitation attempts. The compromised service is Ivanti's cloud ITSM, not Connect Secure or Policy Secure appliances.
- Microsoft says the same actors created their own client secrets for other applications inside victim Microsoft tenants, so rotating the stolen credentials alone leaves a way back in - audit app registrations and service principal credentials, not just passwords.
- Cisco published two vendor posts of operational interest: post-quantum readiness in Cisco Secure Access, and SnortML detecting NemesIIS without retraining as its proactive-defence position.
- No new network-device CVE with a confirmed fixed release landed in this 24-hour window; the work today is scoping and credential hygiene, not emergency patching.

---

## Items by vendor

## Palo Alto Networks

*2 item(s) — 2 high*

### Firewalls

#### 🟠 HIGH — CVE-2026-109618 Impact of Critical Vulnerabilities in PHP (CVE-2026-109618, CVE-2026-109619) on Palo Alto Networks Products (Severity: CRITICAL)

*[Palo Alto Networks PSIRT](https://security.paloaltonetworks.com/CVE-2026-109618) · 2026-12-23* `KEV` `vendor-advisory`

> Palo Alto Networks opened a CRITICAL portfolio-status advisory for two KEV-listed PHP flaws that allow unauthenticated remote code execution.

**Affected:** Palo Alto Networks products as listed on the advisory page for CVE-2026-109618 and CVE-2026-109619. The collected entry names no products, no version ranges and no fixed releases.  
**CVEs:** [CVE-2026-109618](https://nvd.nist.gov/vuln/detail/CVE-2026-109618) **[KEV]**, [CVE-2026-109619](https://nvd.nist.gov/vuln/detail/CVE-2026-109619) **[KEV]**  

**What happened.** PSIRT published a portfolio-impact advisory, rated CRITICAL in its title, covering PHP CVE-2026-109618 (out-of-memory corruption) and CVE-2026-109619 (stale internal request-state). CISA added both to the KEV catalog on 2026-10-26 with a 2026-10-29 remediation due date and states each allows unauthenticated remote code execution.

**Why it matters.** The component flaws are confirmed exploited. If any Palo Alto Networks platform embeds the affected PHP, the exposure is unauthenticated code execution on a device that terminates your perimeter and, in Panorama's case, administers the rest of the fleet.

**Recommended actions**

- Read the per-product status table at security.paloaltonetworks.com/CVE-2026-109618 and record affected/not-affected for each platform you operate.
- Confirm the running version of every PAN-OS firewall, Panorama instance and Prisma Access tenant against the vendor's fixed-release table; check the vendor advisory for the fixed release where none is stated.
- Schedule the upgrade inside the change window, HA pair secondary first, once a fixed build is named.
- Remove management access (HTTPS/SSH/API) from any untrusted or internet-facing interface; restrict to a dedicated management VLAN or out-of-band network.
- Enforce MFA on all administrative and GlobalProtect accounts and remove shared local admin accounts.
- After patching, rotate local admin credentials, API keys, certificates and VPN pre-shared keys - a pre-patch compromise survives the upgrade.

**Legacy / unpatchable gear.** Hardware or software releases past end-of-support will not receive a fix for an embedded component flaw. Place them behind a supported inspecting firewall, deny inbound access from untrusted zones, remove direct management access in favour of a dedicated jump host with full session logging, and set a replacement date with a named budget owner.

**Detection.** Alert on PAN-OS admin authentication from outside the management network, on configuration commits outside change windows, and on new or modified admin accounts in the running config. Diff exported configurations against the last known-good baseline for unexpected admin users, scripts, static routes or modified login pages.

**AI angle.** None stated in the source.

📄 **[Read the full report at Palo Alto Networks PSIRT →](https://security.paloaltonetworks.com/CVE-2026-109618)**

#### 🟠 HIGH — CVE-2026-111497 Portfolio Status: Impact of Brotli Vulnerability (CVE-2026-111497) on Palo Alto Networks Products (Severity: CRITICAL)

*[Palo Alto Networks PSIRT](https://security.paloaltonetworks.com/CVE-2026-111497) · 2026-12-23* `KEV` `vendor-advisory`

> Palo Alto Networks opened a CRITICAL portfolio-status advisory for KEV-listed Brotli flaw CVE-2026-111497, exploitable by a crafted compressed stream.

**Affected:** Palo Alto Networks products as listed on the advisory page for CVE-2026-111497. The collected entry names no products, no version ranges and no fixed releases.  
**CVEs:** [CVE-2026-111497](https://nvd.nist.gov/vuln/detail/CVE-2026-111497) **[KEV]**  

**What happened.** PSIRT published a portfolio-impact advisory, rated CRITICAL in its title, for the Google Brotli unchecked-return-value flaw. Per CISA's KEV entry, added 2026-10-27 with a 2026-11-10 due date, a remote unauthenticated attacker can corrupt adjacent decoder state memory with a crafted Brotli-compressed stream, leading to memory disclosure, denial of service or potentially arbitrary code execution.

**Why it matters.** Brotli decompression on a security appliance is usually reachable from the data plane - any HTTP content the device inspects or proxies - not only from the management interface, so management ACLs alone do not mitigate it.

**Recommended actions**

- Read the per-product status table at security.paloaltonetworks.com/CVE-2026-111497 before assuming any platform is affected or clear.
- Inventory PAN-OS firewalls, Panorama and Prisma Access by running version so affected devices can be filtered immediately when products are named.
- Apply the vendor fixed release when published; until then apply the documented workaround and check the vendor advisory for the fixed release.
- Review which virtual systems and security policies perform decryption and HTTP content inspection, since those are the paths that would process attacker-supplied compressed streams.
- Ship device logs to the SIEM and alert on dataplane process restarts and unexpected device reboots.

**Legacy / unpatchable gear.** Appliances past end-of-support receive no component fix. Terminate untrusted inbound HTTP inspection on a supported device in front of them, restrict inbound access from untrusted zones, and monitor them as high-risk assets with a NetFlow baseline and alerting on new outbound flows until replaced.

**Detection.** Watch for repeated dataplane or management process crashes and restarts on the affected platform, and alert on unexpected reboots. Correlate with inbound sessions carrying Brotli content-encoding where your logging retains that detail.

**AI angle.** None stated in the source.

📄 **[Read the full report at Palo Alto Networks PSIRT →](https://security.paloaltonetworks.com/CVE-2026-111497)**

---

## Ivanti

*2 item(s) — 2 medium*

### Other

#### 🟡 MEDIUM — AI-driven attack forces Ivanti to shut down its cloud ITSM platform

*[Help Net Security](https://www.helpnetsecurity.com/2026/12/23/ivanti-cloud-itsm-ai-attack-stolen-credentials/) · 2026-12-23* `AI`

> Ivanti shut down all commercial cloud ITSM environments after an AI-driven attack reached a database holding customer integration credentials.

**Affected:** Ivanti's commercial cloud IT service management (ITSM) environments. The source does not implicate Connect Secure, Policy Secure or any Ivanti network appliance.  

**What happened.** Ivanti took its commercial cloud ITSM environments offline after what it describes as an AI-driven attack gave intruders access to a database of customer credentials. The platform runs help desks and ticketing and is connected to customer email, login systems and business applications; the database stored the credentials for those connections. Ivanti's advisory says hundreds of customers have reported attempts to exploit them.

**Why it matters.** This is a vendor-hosted service, not a network device, but the stolen material is integration credentials into customer identity and mail systems - and many of those tenants also administer the firewalls and VPN gateways these credentials can reach. Any network team whose ticketing platform held service-account credentials for network management should treat them as exposed.

**Recommended actions**

- Enumerate every integration your organisation configured into Ivanti cloud ITSM and list the credentials, API keys and OAuth clients it stored.
- Rotate those credentials and revoke the associated tokens, prioritising anything with write access to identity, mail or network management systems.
- Where an ITSM integration had a path to network device configuration or automation, rotate the device-side credentials and API keys as well.
- Read Ivanti's security advisory directly for the current status of the cloud environments and the indicators it publishes.
- Review conditional access and restrict service-account sign-in to expected source networks.

**Legacy / unpatchable gear.** Network devices too old to support TACACS+/RADIUS, per-admin accounts or API key rotation cannot be cleanly re-credentialed after an integration credential leak. Isolate them behind a supported firewall, remove any automation or ITSM integration path to them, require access only through a logged jump host, and document the accepted risk with a replacement date.

**Detection.** Hunt sign-ins by ITSM-related service accounts from unexpected ASNs or geographies, token use after the stated shutdown, and any configuration change on network devices authenticated by an automation account in the exposure window.

**AI angle.** Ivanti characterises the intrusion as an AI-driven attack; the source gives no detail on which stage of the attack was AI-assisted.

📄 **[Read the full report at Help Net Security →](https://www.helpnetsecurity.com/2026/12/23/ivanti-cloud-itsm-ai-attack-stolen-credentials/)**

#### 🟡 MEDIUM — Hackers Behind Ivanti Breach Signed In to Microsoft Tenants Using App Secrets They Created

*[The Hacker News](https://thehackernews.com/2026/12/hackers-behind-ivanti-breach-signed-in.html) · 2026-12-23* 

> Microsoft says the Ivanti ITSM intruders minted their own client secrets inside victim tenants, so rotating the stolen credentials alone does not evict them.

**Affected:** Microsoft environments of customers whose credentials were held in Ivanti's cloud service desk.  

**What happened.** Microsoft reports that attackers using credentials stolen from Ivanti's cloud service desk created their own client secrets for other applications inside victim Microsoft tenants and signed in with them. Microsoft matched key IDs recorded in later successful sign-ins to secrets the attackers had created.

**Why it matters.** Replacing the leaked credentials leaves the attacker-created secrets in place and therefore leaves the access intact. For network teams, the same lesson applies to appliance API tokens and automation accounts: eviction means enumerating what was created during the intrusion, not only resetting what was stolen.

**Recommended actions**

- Enumerate client secrets and certificates on every application registration and service principal in the tenant and remove any whose creation date falls in the exposure window and has no change record.
- Compare key IDs in successful sign-in logs against your inventory of legitimate secrets.
- Apply the same review to network management platforms: list API keys, tokens and admin accounts created during the window on firewalls, VPN gateways and controllers, and delete any without an owner.
- Enforce phishing-resistant MFA on administrative access and restrict service-principal sign-in by source network.
- Re-run the enumeration after remediation to confirm no new credentials appear.

**Legacy / unpatchable gear.** Devices that cannot enumerate or expire API tokens, and that have no per-admin accounting, cannot be audited this way. Treat any such device reachable from a compromised tenant as suspect: rebuild from a known-good configuration rather than trusting a credential reset, and keep it behind a supported firewall with a jump-host-only management path.

**Detection.** Alert on creation of application credentials (AddServicePrincipalCredentials / application secret added) in audit logs, and on first sign-in by a key ID that your inventory does not recognise. Mirror this with alerts on new API key generation on network appliances.

**AI angle.** None stated in the source; this item reports the follow-on identity activity from the Ivanti intrusion.

📄 **[Read the full report at The Hacker News →](https://thehackernews.com/2026/12/hackers-behind-ivanti-breach-signed-in.html)**

---

## Cisco

*3 item(s) — 3 watch*

### Firewalls

#### ⚪ WATCH — From NemesIIS to the Next Threat: Cisco’s Approach to proactive defense

*[Cisco Security Blog](https://blogs.cisco.com/security/ciscos-approach-to-proactive-defense/) · 2026-12-22* 

> Cisco describes SnortML detecting NemesIIS activity without new training, offered as its proactive-defence position for Snort-based inspection.

**Affected:** Cisco Snort-based inspection, as described in the vendor blog post. The source names no product versions.  

**What happened.** A Cisco Security Blog post describes the company's approach to proactive defence, stating that its rapid response puts protection in place earlier and that SnortML detected NemesIIS activity without new training.

**Why it matters.** Machine-learning detection that generalises to unseen activity is a genuine hedge against the lag between a new technique and a signature update - but it is a vendor claim about one case, not a measured detection rate. Treat it as a reason to verify whether SnortML inspection is actually enabled on your sensors, not as a reason to relax patch tempo.

**Recommended actions**

- Confirm whether SnortML-based inspection is enabled in the policies applied to your Snort-based sensors, and in which direction.
- Review intrusion policy mode (detection vs prevention) on internet-facing interfaces and measure the performance cost before enabling additional inspection.
- Keep signature and ruleset updates on their existing automated schedule; do not substitute ML inspection for them.
- Validate with a controlled test that alerts from the ML component reach the SIEM and are triaged, not silently dropped.

**Legacy / unpatchable gear.** Sensors and firewall platforms past end-of-support will not receive new inspection engines at all. Front them with a supported inspecting device for untrusted traffic, keep their rulesets current for as long as updates are published, and record the detection gap as accepted risk with a replacement date.

**Detection.** Report on alert volume and triage outcome per inspection engine so you can tell whether ML-sourced detections are being actioned, and alert if the ruleset or engine update age exceeds your threshold.

**AI angle.** SnortML is machine-learning-based detection running on network inspection gear - AI on the defensive side rather than in the attack.

📄 **[Read the full report at Cisco Security Blog →](https://blogs.cisco.com/security/ciscos-approach-to-proactive-defense/)**

### SD-WAN / SASE

#### ⚪ WATCH — Cisco Secure Access Post-Quantum Cryptography (PQC) Readiness

*[Cisco Security Blog](https://blogs.cisco.com/security/cisco-secure-access-post-quantum-cryptography-readiness/) · 2026-12-22* 

> Cisco published an overview of post-quantum cryptography risk and the Cisco Secure Access capabilities it says address it.

**Affected:** Cisco Secure Access, as described in the vendor blog post. No version or availability detail is given in the collected entry.  

**What happened.** A Cisco Security Blog post covers current post-quantum cryptography challenges and attack types and explains the Cisco Secure Access capabilities intended to protect against PQC risks.

**Why it matters.** Harvest-now-decrypt-later applies directly to VPN and SASE tunnels, where today's key exchange protects traffic that stays sensitive for years. Knowing which of your remote-access paths can negotiate quantum-resistant key exchange is inventory work worth doing before it becomes a deadline.

**Recommended actions**

- Inventory remote-access and site-to-site tunnels by key-exchange algorithm and record which terminate on platforms with a PQC-capable roadmap.
- Read the Cisco post for the specific Secure Access capabilities named, and confirm availability with your account team rather than assuming a release.
- Prioritise migration planning for tunnels carrying data with a long confidentiality lifetime.
- Keep crypto configuration centrally templated so an algorithm change is a template push, not a per-device edit.

**Legacy / unpatchable gear.** End-of-life VPN concentrators will never negotiate post-quantum key exchange. Record them as a crypto-agility dead end, terminate long-lived sensitive traffic on supported platforms instead, and fold the replacement into the existing hardware refresh plan.

**Detection.** Report on negotiated cipher suites and key-exchange groups from VPN session logs to find tunnels still using classical-only key exchange.

**AI angle.** None - this item concerns post-quantum cryptography, not AI.

📄 **[Read the full report at Cisco Security Blog →](https://blogs.cisco.com/security/cisco-secure-access-post-quantum-cryptography-readiness/)**

### Other

#### ⚪ WATCH — The Exploitation Gap Is Widening — What 2027 Likely Holds

*[Cisco Security Blog](https://blogs.cisco.com/security/the-exploitation-gap-is-widening/) · 2026-12-22* `AI` `AI-defense`

> Cisco argues the gap between vulnerability disclosure and exploitation keeps widening as AI accelerates attacks, with rising CVE volume behind it.

**Affected:** No specific product or device. Vendor commentary on the 2027 threat landscape.  

**What happened.** A Cisco Security Blog post on the 2027 threat landscape argues that CVE volume is rising and that AI is accelerating attacks, and recommends strengthening defences against faster-moving threats.

**Why it matters.** This is forecast, not an advisory, and it names no capability or product. Its only operational use is as an argument for shortening the patch SLA on internet-facing network devices - which is a decision to make from your own exposure data, not from a vendor forecast.

**Recommended actions**

- Measure your current time-to-patch for internet-facing firewalls, VPN gateways and management platforms, and set an explicit target separate from the internal-device SLA.
- Maintain an accurate internet-facing device inventory so emergency scoping takes hours rather than days.
- Pre-approve an emergency change path for perimeter devices so a KEV-listed appliance flaw does not wait on the normal change cycle.

**Legacy / unpatchable gear.** If a shorter patch SLA is not achievable for unsupported gear, the compensating control is exposure reduction: remove it from internet reachability entirely, place it behind a supported inspecting firewall, and track it as a high-risk asset until replaced.

**Detection.** Track and alert on the age of the newest available firmware versus the running version per device group, so patch lag is a monitored metric rather than an audit finding.

**AI angle.** Claims AI is accelerating exploit development and shrinking the window between disclosure and exploitation; the post offers no data in the collected summary.

📄 **[Read the full report at Cisco Security Blog →](https://blogs.cisco.com/security/the-exploitation-gap-is-widening/)**

---

## 🛡️ Vendor AI defences introduced

AI capabilities the vendors shipped this cycle - the answer side of the AI story.

### Cisco

**SnortML** — Machine-learning detection within Cisco's Snort-based inspection, which the post says detected NemesIIS activity without new training, as part of a rapid-response approach that puts protection in place earlier.

- *Defends against:* Novel exploitation activity that appears before a signature exists - the detection gap AI-accelerated exploit development widens.
- *Availability:* described-only
- *Worth evaluating if:* You run Cisco Snort-based inspection on internet-facing segments and want coverage for unseen variants between ruleset updates; verify the engine is enabled in your applied policies and that its alerts reach the SIEM.
- 📄 [Read the announcement at Cisco Security Blog →](https://blogs.cisco.com/security/ciscos-approach-to-proactive-defense/)

---

## 🧠 AI & network devices — An AI-driven intrusion at a network vendor, and a shrinking window to patch

Two items this cycle put AI on the operational side of the ledger rather than the marketing side. Ivanti shut down all commercial cloud environments of its IT service management platform after what it describes as an AI-driven attack that reached a database of customer integration credentials, and hundreds of customers have since reported attempts to use them. Separately, Cisco's security blog argues the gap between disclosure and exploitation keeps widening in attackers' favour as AI accelerates exploit work, and points at SnortML detecting NemesIIS activity without new training as the answer on the defensive side.

For a network team the practical reading is about tempo and about privilege. Tempo: if exploit development compresses, the patch SLA for internet-facing firewalls, VPN gateways and management platforms has to compress with it. Privilege: anything that holds credentials to your network estate - a service desk, an AIOps assistant, an agent connector - is an administrative path, and it should be scoped, audited and rotatable on short notice.

**Vendors with an AI angle in this edition:** Cisco, Ivanti, Palo Alto Networks

**Preventing it on current systems**

- Assume exploit development and mass scanning are faster than your historical patch SLA - shorten the window for internet-facing network devices to days, not months.
- Treat any AI/LLM integration on network devices (assistants, AIOps, MCP or agent connectors) as a privileged admin path: scoped read-only credentials, no unattended config write, full audit trail.
- Test AI-facing management surfaces for prompt injection from attacker-controlled data (device logs, hostnames, ticket text) before letting an agent act on them.
- Use AI-assisted detection on your side too: baseline NetFlow/syslog and alert on deviation rather than relying on signature updates alone.
- Harden against AI-enabled social engineering of the network team - callback verification for any out-of-band request to change firewall or VPN configuration.
- Enumerate every SaaS or vendor-hosted service that stores credentials into your network management plane, and make rotation of those credentials a rehearsed procedure rather than an incident-time improvisation.

**Preventing it on legacy / end-of-life systems**

- Legacy or end-of-life gear will not receive a fix and will not get faster vendor response either: isolate it behind a supported inspecting firewall and deny inbound access from untrusted zones.
- Put compensating controls in place - strict ACLs, no direct management access, dedicated jump host, full session logging - because signature-based protection is the control most likely to lag an AI-accelerated exploit.
- Keep unsupported devices out of any AI-assisted or automated management integration; they cannot be patched if that path is abused.
- Monitor them as high-risk assets with a NetFlow baseline and alerting on new outbound flows, and set a replacement date with a budget owner.

---

<!--index
{
 "url": "/2026/12/23/network-security-digest/",
 "date": "2026-12-23",
 "entries": [
  {
   "title": "CVE-2026-109618 Impact of Critical Vulnerabilities in PHP (CVE-2026-109618, CVE-2026-109619) on Palo Alto Networks Products (Severity: CRITICAL)",
   "link": "https://security.paloaltonetworks.com/CVE-2026-109618",
   "source": "Palo Alto Networks PSIRT",
   "relevance": "high",
   "device_types": [
    "firewall",
    "vpn-gateway",
    "management-platform"
   ],
   "vendors": [
    "Palo Alto Networks"
   ],
   "cves": [
    "CVE-2026-109618",
    "CVE-2026-109619"
   ],
   "kev": true,
   "ai": true,
   "ai_angle": "None stated in the source.",
   "summary": "Palo Alto Networks opened a CRITICAL portfolio-status advisory for two KEV-listed PHP flaws that allow unauthenticated remote code execution.",
   "ai_defense": false,
   "defense": null
  },
  {
   "title": "CVE-2026-111497 Portfolio Status: Impact of Brotli Vulnerability (CVE-2026-111497) on Palo Alto Networks Products (Severity: CRITICAL)",
   "link": "https://security.paloaltonetworks.com/CVE-2026-111497",
   "source": "Palo Alto Networks PSIRT",
   "relevance": "high",
   "device_types": [
    "firewall",
    "vpn-gateway",
    "management-platform"
   ],
   "vendors": [
    "Palo Alto Networks"
   ],
   "cves": [
    "CVE-2026-111497"
   ],
   "kev": true,
   "ai": true,
   "ai_angle": "None stated in the source.",
   "summary": "Palo Alto Networks opened a CRITICAL portfolio-status advisory for KEV-listed Brotli flaw CVE-2026-111497, exploitable by a crafted compressed stream.",
   "ai_defense": false,
   "defense": null
  },
  {
   "title": "AI-driven attack forces Ivanti to shut down its cloud ITSM platform",
   "link": "https://www.helpnetsecurity.com/2026/12/23/ivanti-cloud-itsm-ai-attack-stolen-credentials/",
   "source": "Help Net Security",
   "relevance": "medium",
   "device_types": [
    "other"
   ],
   "vendors": [
    "Ivanti"
   ],
   "cves": [],
   "kev": false,
   "ai": true,
   "ai_angle": "Ivanti characterises the intrusion as an AI-driven attack; the source gives no detail on which stage of the attack was AI-assisted.",
   "summary": "Ivanti shut down all commercial cloud ITSM environments after an AI-driven attack reached a database holding customer integration credentials.",
   "ai_defense": false,
   "defense": null
  },
  {
   "title": "Hackers Behind Ivanti Breach Signed In to Microsoft Tenants Using App Secrets They Created",
   "link": "https://thehackernews.com/2026/12/hackers-behind-ivanti-breach-signed-in.html",
   "source": "The Hacker News",
   "relevance": "medium",
   "device_types": [
    "other"
   ],
   "vendors": [
    "Ivanti"
   ],
   "cves": [],
   "kev": false,
   "ai": true,
   "ai_angle": "None stated in the source; this item reports the follow-on identity activity from the Ivanti intrusion.",
   "summary": "Microsoft says the Ivanti ITSM intruders minted their own client secrets inside victim tenants, so rotating the stolen credentials alone does not evict them.",
   "ai_defense": false,
   "defense": null
  },
  {
   "title": "From NemesIIS to the Next Threat: Cisco\u2019s Approach to proactive defense",
   "link": "https://blogs.cisco.com/security/ciscos-approach-to-proactive-defense/",
   "source": "Cisco Security Blog",
   "relevance": "watch",
   "device_types": [
    "firewall"
   ],
   "vendors": [
    "Cisco"
   ],
   "cves": [],
   "kev": false,
   "ai": true,
   "ai_angle": "SnortML is machine-learning-based detection running on network inspection gear - AI on the defensive side rather than in the attack.",
   "summary": "Cisco describes SnortML detecting NemesIIS activity without new training, offered as its proactive-defence position for Snort-based inspection.",
   "ai_defense": false,
   "defense": {
    "solution": "SnortML",
    "what_it_does": "Machine-learning detection within Cisco's Snort-based inspection, which the post says detected NemesIIS activity without new training, as part of a rapid-response approach that puts protection in place earlier.",
    "defends_against": "Novel exploitation activity that appears before a signature exists - the detection gap AI-accelerated exploit development widens.",
    "availability": "described-only"
   }
  },
  {
   "title": "Cisco Secure Access Post-Quantum Cryptography (PQC) Readiness",
   "link": "https://blogs.cisco.com/security/cisco-secure-access-post-quantum-cryptography-readiness/",
   "source": "Cisco Security Blog",
   "relevance": "watch",
   "device_types": [
    "sdwan",
    "vpn-gateway"
   ],
   "vendors": [
    "Cisco"
   ],
   "cves": [],
   "kev": false,
   "ai": true,
   "ai_angle": "None - this item concerns post-quantum cryptography, not AI.",
   "summary": "Cisco published an overview of post-quantum cryptography risk and the Cisco Secure Access capabilities it says address it.",
   "ai_defense": false,
   "defense": null
  },
  {
   "title": "The Exploitation Gap Is Widening \u2014 What 2027 Likely Holds",
   "link": "https://blogs.cisco.com/security/the-exploitation-gap-is-widening/",
   "source": "Cisco Security Blog",
   "relevance": "watch",
   "device_types": [
    "other"
   ],
   "vendors": [
    "Cisco"
   ],
   "cves": [],
   "kev": false,
   "ai": true,
   "ai_angle": "Claims AI is accelerating exploit development and shrinking the window between disclosure and exploitation; the post offers no data in the collected summary.",
   "summary": "Cisco argues the gap between vulnerability disclosure and exploitation keeps widening as AI accelerates attacks, with rising CVE volume behind it.",
   "ai_defense": true,
   "defense": null
  }
 ]
}
-->

## How this was produced

- Feeds polled: 23 ok, 0 failed
- Raw items: 739 → in window: 53 → network-device relevant: 8 → published: 7
- Enrichment: CISA KEV, FIRST EPSS
- Analysis: `claude-code-action`

_Automated digest. Verify every version number against the vendor advisory before you schedule a change._

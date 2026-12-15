---
layout: post
title: "Network Device Security Digest - 2026-12-15"
date: 2026-12-15 01:12:43 +0000
edition: daily
critical_count: 1
item_count: 6
kev: "CVE-2026-0342, CVE-2026-123158, CVE-2026-142748"
analysis_mode: "claude-code-action"
categories: digest
---

# Network Device Security Digest — 2026-12-15

*daily edition · window 24h · 23 feeds · 6 items · 1 critical · generated 2026-12-15 01:12 UTC*

> Scope: firewalls, VPN gateways, routers, switches, wireless controllers, load balancers, management platforms and SD-WAN edge. Everything else is filtered out.

---

## 📌 Top story — PAN-OS SAML signature-validation flaw (CVE-2026-0342) is in CISA KEV with a 24 December due date

Palo Alto Networks published CVE-2026-0342, an improper verification of cryptographic signature vulnerability in PAN-OS SAML authentication, rated HIGH in the vendor advisory. CISA added it to the Known Exploited Vulnerabilities catalog on 2026-12-10 with a remediation due date of 2026-12-24; ransomware use is listed as Unknown. Per the KEV entry, an unauthenticated attacker can cause a denial of service or cause the affected firewall to make unauthorized requests to internal services.

The blast radius is the perimeter itself. SAML authentication on PAN-OS is normally reachable from the internet because that is where GlobalProtect and administrative SSO users come from, so the pre-authentication attack surface is exposed by design on most deployments. A firewall that can be made to issue requests to internal services on an attacker's behalf is a pivot into the management and server networks, and a firewall that can be knocked over is an outage of the remote-access path at the same time.

Neither the advisory text nor the KEV entry collected here states a fixed PAN-OS build, so check the vendor advisory at security.paloaltonetworks.com/CVE-2026-0342 for the fixed release before scheduling the change. Palo Alto published a second PAN-OS issue the same day, CVE-2026-0343, an authenticated remote code execution flaw rated MEDIUM - plan one maintenance window that clears both.

Federal civilian agencies are bound by the BOD 26-04 timeline on this one. Everyone else should treat the 2026-12-24 date as the sensible deadline as well: a KEV-listed, unauthenticated flaw on an internet-facing firewall is as short a fuse as this feed produces.

**Do this first**

- Inventory every PAN-OS firewall and Panorama-managed device with its running version, then confirm each against the fixed-release table in the vendor advisory for CVE-2026-0342 - do not assume a version is safe because it is recent.
- Where SAML authentication is not in use, confirm it is actually disabled on the GlobalProtect portal/gateway and on the management interface rather than merely unconfigured in the identity provider.
- Remove management access (HTTPS/SSH/API) from any internet-facing interface; restrict the management plane to a dedicated management VLAN or out-of-band network with explicit permitted-IP lists.
- Schedule the upgrade in the change window, HA pair secondary first, and verify config sync and session failover before promoting.
- After patching, rotate local admin credentials, API keys, certificates and VPN pre-shared keys - a pre-patch compromise survives the upgrade.
- Export and diff the running configuration against a known-good copy, looking for unexpected admin users, scripts, static routes or modified login pages.
- Alert in the SIEM on PAN-OS SAML authentication errors, administrative logins from unexpected source ranges, and any outbound connection from a firewall management interface to an internal service it does not normally talk to.

---

> **On the CISA KEV catalog in this edition:** CVE-2026-0342, CVE-2026-123158, CVE-2026-142748 — treat these as confirmed-exploited and patch on an emergency change.

## Executive summary

- PAN-OS CVE-2026-0342 (improper SAML signature validation, unauthenticated DoS or forced requests to internal services) is in CISA KEV with a 2026-12-24 remediation due date - this is the cycle's lead.
- Palo Alto Networks also published CVE-2026-0343, authenticated RCE in PAN-OS rated MEDIUM; neither advisory's collected text states a fixed build, so the vendor advisory is the only source for the fixed release.
- Fortinet's PSIRT tracks the OpenSSH 'SSHole' password-authentication bypass (CVE-2026-123158, KEV) in FG-IR-26-297 - any password of 256-1024 characters succeeds on musl libc builds without PAM, fixed upstream in OpenSSH 10.6p2; affected Fortinet products are not listed in the advisory text.
- Cisco is assessing which of its products embed the vulnerable nginx releases 1.9.5 through 1.31.8 (five CVEs, remote code execution; fixed in nginx 1.31.9 mainline and 1.30.7 stable); the product list is not yet published.
- Five of the ten collected items were server, SaaS or funding news and were dropped; no AI-assisted attack against network gear was reported, though an agentic offensive framework was observed in the IIS campaign.

---

## Items by vendor

## Palo Alto Networks

*2 item(s) — 1 critical, 1 medium*

### Firewalls

#### 🔴 CRITICAL — CVE-2026-0342 PAN-OS: Improper Signature Validation Vulnerability (Severity: HIGH)

*[Palo Alto Networks PSIRT](https://security.paloaltonetworks.com/CVE-2026-0342) · 2026-12-14* `KEV` `vendor-advisory`

> A SAML signature-validation flaw in PAN-OS lets an unauthenticated attacker DoS the firewall or make it call internal services; CVE-2026-0342 is in CISA KEV, due 2026-12-24.

**Affected:** PAN-OS firewalls with SAML authentication. The collected advisory text does not list affected or fixed versions - check the vendor advisory for the fixed release.  
**CVEs:** [CVE-2026-0342](https://nvd.nist.gov/vuln/detail/CVE-2026-0342) **[KEV]**  

**What happened.** Palo Alto Networks published CVE-2026-0342, 'PAN-OS: Improper Signature Validation Vulnerability', severity HIGH. CISA's KEV entry describes it as an improper verification of cryptographic signature vulnerability in SAML authentication allowing an unauthenticated attacker to cause a denial of service or cause the affected firewall to make unauthorized requests to internal services. Added to KEV 2026-12-10, due 2026-12-24, ransomware use Unknown.

**Why it matters.** SAML authentication on PAN-OS is exposed to the internet on most deployments because that is where GlobalProtect and admin SSO users connect from, so this is pre-authentication attack surface on the perimeter device itself. Forced requests to internal services turn the firewall into a pivot toward management and server networks, and the DoS path takes remote access down with it. KEV listing means CISA has evidence of exploitation.

**Recommended actions**

- Confirm each PAN-OS device's running version against the vendor's fixed-release table for CVE-2026-0342; schedule the upgrade inside the change window, HA pair secondary first.
- If SAML is not in use, verify it is disabled on the portal, gateway and management interface rather than just unconfigured upstream.
- Remove management access (HTTPS/SSH/API) from untrusted and internet-facing interfaces; restrict to a dedicated management VLAN or out-of-band network.
- Enforce MFA on all administrative and VPN accounts; remove shared local admin accounts.
- After patching, rotate local admin credentials, API keys, certificates and VPN pre-shared keys - a pre-patch compromise survives the upgrade.
- Export and review the configuration for unexpected admin users, scripts, static routes or modified login pages.
- Record the decision (patched / mitigated / accepted risk) per device group in the change record against the 2026-12-24 KEV date.

**Legacy / unpatchable gear.** Hardware past end of software support will not receive this fix. Terminate remote access on a supported platform instead and move the unsupported unit behind an inspecting firewall with inbound access from untrusted zones denied; if it must stay in the path, strip SAML authentication from it entirely, restrict management to a jump host with full session logging, and set a replacement date with a named budget owner.

**Detection.** Alert on PAN-OS SAML authentication failures and malformed-assertion errors in the system log; on administrative and GlobalProtect logins from unexpected source ASNs or geographies; and on any outbound session from a firewall management interface to an internal service it does not normally originate traffic to. Baseline device CPU/session-table health so a DoS attempt is visible as a deviation rather than a ticket.

**AI angle.** None stated in the source.

📄 **[Read the full report at Palo Alto Networks PSIRT →](https://security.paloaltonetworks.com/CVE-2026-0342)**

#### 🟡 MEDIUM — CVE-2026-0343 PAN-OS: Authenticated Remote Code Execution (RCE) (Severity: MEDIUM)

*[Palo Alto Networks PSIRT](https://security.paloaltonetworks.com/CVE-2026-0343) · 2026-12-14* `vendor-advisory`

> Palo Alto Networks disclosed CVE-2026-0343, an authenticated remote code execution flaw in PAN-OS rated medium severity.

**Affected:** PAN-OS. The collected advisory text contains no version detail - check the vendor advisory for affected and fixed releases.  
**CVEs:** [CVE-2026-0343](https://nvd.nist.gov/vuln/detail/CVE-2026-0343)  

**What happened.** Palo Alto Networks PSIRT published CVE-2026-0343, 'PAN-OS: Authenticated Remote Code Execution (RCE)', severity MEDIUM, on 2026-12-14 - the same day as the KEV-listed CVE-2026-0342. No exploitation is reported and the advisory summary collected here carries no further detail.

**Why it matters.** Authentication is required, so this is a privilege-escalation problem rather than a perimeter one: it turns any administrative foothold - a stolen admin credential, a lower-privileged operator account, an API key in a script - into code execution on the firewall. It matters mainly because it ships in the same cycle as CVE-2026-0342 and should ride the same maintenance window rather than generating a second one.

**Recommended actions**

- Check the vendor advisory for CVE-2026-0343 for the fixed release and confirm it is covered by the same target build you choose for CVE-2026-0342.
- Upgrade in one window, HA pair secondary first, and verify config sync afterwards.
- Audit PAN-OS administrator accounts and API keys: remove shared local admins, scope read-only roles where write access is not needed, and delete unused keys.
- Enforce MFA on all administrative access and restrict the management plane to a dedicated management VLAN or out-of-band network.
- Rotate administrative credentials and API keys after the upgrade.

**Legacy / unpatchable gear.** Unsupported PAN-OS hardware will not receive this fix; because exploitation requires authentication, the compensating control is the management plane - no direct admin access, a dedicated jump host, strict ACLs, per-admin accounts with MFA and full session logging - alongside a replacement date for the chassis.

**Detection.** Alert on PAN-OS administrative logins outside business hours or from unexpected sources, on configuration commits by accounts that do not normally commit, and on any process execution or outbound connection from the firewall that does not match its baseline. Ship device logs to the SIEM if admin activity is not already collected.

**AI angle.** None stated in the source.

📄 **[Read the full report at Palo Alto Networks PSIRT →](https://security.paloaltonetworks.com/CVE-2026-0343)**

---

## Cisco

*2 item(s) — 1 high, 1 watch*

### Management platforms

#### ⚪ WATCH — Secure Every Connection Without Slowing Education

*[Cisco Security Blog](https://blogs.cisco.com/security/secure-every-connection-without-slowing-education/) · 2026-12-14* 

> Cisco markets Access Manager to lean education IT teams as a way to simplify network access and protect sensitive systems; no vulnerability or release detail.

**Affected:** Nothing - vendor marketing content about Cisco Access Manager.  

**What happened.** Cisco's security blog published a post describing how Cisco Access Manager helps education IT teams simplify network access, protect sensitive systems and keep students and staff connected. No technical detail, version, feature availability or security issue is in the collected text.

**Why it matters.** Only as a pointer: network access control sits on the path between guest/student networks and management and server networks, which is the segmentation boundary the playbooks keep asking teams to enforce. The post itself carries no action.

**Recommended actions**

- Nothing to act on from the post. If guest and student SSIDs are not already isolated into their own VLAN with no route to management or server networks, fix that - it is the control the post is selling.
- Verify 802.1X or MAC authentication on access ports and that unused ports sit in an unrouted VLAN.

**Legacy / unpatchable gear.** Not applicable - no vulnerability. Where access-control enforcement depends on switches too old to do 802.1X, segment them behind a supported distribution layer and treat their ports as untrusted.

**Detection.** Not applicable.

**AI angle.** None - the post does not mention AI.

📄 **[Read the full report at Cisco Security Blog →](https://blogs.cisco.com/security/secure-every-connection-without-slowing-education/)**

### Other

#### 🟠 HIGH — Vulnerabilities in nginx Affecting Cisco Products: November 2026

*[Cisco PSIRT](https://sec.cloudapps.cisco.com/security/center/content/CiscoSecurityAdvisory/cisco-sa-nginx-nov-2026-e8jska2s) · 2026-12-14* `vendor-advisory`

> Five nginx vulnerabilities that can lead to remote code execution affect releases 1.9.5 through 1.31.8, and Cisco is still determining which of its products embed them.

**Affected:** nginx releases 1.9.5 through 1.31.8, fixed in 1.31.9 (mainline) and 1.30.7 (stable). CVE-2026-113425 (ngx_mail_proxy_module), CVE-2026-121810 (ngx_http_v3_module), CVE-2026-123007 and CVE-2026-123633 (ngx_http_v2_module), CVE-2026-123634 (resolver). Cisco's advisory does not yet enumerate affected Cisco products and states it will be updated.  
**CVEs:** [CVE-2026-113425](https://nvd.nist.gov/vuln/detail/CVE-2026-113425), [CVE-2026-121810](https://nvd.nist.gov/vuln/detail/CVE-2026-121810), [CVE-2026-123007](https://nvd.nist.gov/vuln/detail/CVE-2026-123007), [CVE-2026-123633](https://nvd.nist.gov/vuln/detail/CVE-2026-123633), [CVE-2026-123634](https://nvd.nist.gov/vuln/detail/CVE-2026-123634)  

**What happened.** nginx announced fixes on 2026-11-18 for multiple critical vulnerabilities that could lead to remote code execution. Cisco published cisco-sa-nginx-nov-2026 on 2026-12-14 to track which of its products ship the affected nginx releases; the product assessment is still in progress and the advisory will be updated as information becomes available.

**Why it matters.** nginx is embedded in the web management interfaces and proxy data paths of a long list of network and security appliances, so an RCE in HTTP/2, HTTP/3 or the resolver is reachable on exactly the interfaces that face users or administrators. Nothing is actionable per-product until Cisco publishes the table, which makes this a tracking item with a high ceiling rather than a patch-tonight item.

**Recommended actions**

- Subscribe to updates on cisco-sa-nginx-nov-2026 and re-read it before the next change window; the affected-product list is the deliverable and it is not out yet.
- Meanwhile, list which Cisco appliances expose an HTTP/HTTPS management or proxy interface and where those interfaces are reachable from.
- Remove web management interfaces from untrusted and internet-facing networks; restrict to the management VLAN or out-of-band network with ACLs.
- Where HTTP/2 or HTTP/3 is not required on a public-facing virtual service or proxy, disable it to reduce the reachable surface of the ngx_http_v2/v3 issues.
- For any non-Cisco appliance or self-managed nginx in the path, confirm the running build against 1.31.9 (mainline) or 1.30.7 (stable) and upgrade.
- Verify image integrity against the vendor hash before loading any replacement firmware.

**Legacy / unpatchable gear.** Appliances out of support will not get a rebuilt nginx. Front them with a supported reverse proxy or firewall that terminates HTTP/2 and HTTP/3 itself, deny direct inbound access to their listeners from untrusted zones, and keep their management interfaces reachable only from a jump host until they are replaced.

**Detection.** Monitor web-facing appliance processes for crashes and restarts, which is how memory-safety bugs in HTTP/2 and HTTP/3 parsers usually surface first. Alert on malformed HTTP/2 frame or HTTP/3 stream errors in proxy logs and on DNS resolution anomalies from appliances that use the nginx resolver.

**AI angle.** None stated in the source.

📄 **[Read the full report at Cisco PSIRT →](https://sec.cloudapps.cisco.com/security/center/content/CiscoSecurityAdvisory/cisco-sa-nginx-nov-2026-e8jska2s)**

---

## Fortinet

*1 item(s) — 1 high*

### Firewalls

#### 🟠 HIGH — SSHole password authentication bypass (CVE-2026-123158)

*[Fortinet PSIRT](https://fortiguard.fortinet.com/psirt/cvrf/FG-IR-26-297) · 2026-12-14* `KEV` `vendor-advisory`

> Fortinet's PSIRT tracks CVE-2026-123158, an OpenSSH password-authentication bypass where any 256-1024 character password succeeds on musl libc builds without PAM.

**Affected:** sshd in OpenSSH before 10.6p2 on Linux when musl libc is used without PAM, for some account configurations (Alpine Linux is the example given). Fortinet advisory FG-IR-26-297; the collected text does not list which Fortinet products are affected or their fixed builds - check FG-IR-26-297 for the product table and fixed releases.  
**CVEs:** [CVE-2026-123158](https://nvd.nist.gov/vuln/detail/CVE-2026-123158) **[KEV]**  

**What happened.** Fortinet published FG-IR-26-297 covering CVE-2026-123158 ('SSHole'), CVSSv3 8.1, revised 2026-12-14. The flaw comes from sshd misinterpreting whether a string is intended to be a password hash, so for some account configurations any password between 256 and 1024 characters authenticates successfully. Upstream fix is OpenSSH 10.6p2. CISA added the CVE to KEV on 2026-11-09 with a 2026-11-12 due date.

**Why it matters.** SSH is the management plane. An authentication bypass that needs nothing but a long string gives an attacker administrative access to anything exposing an affected sshd, and the KEV due date has already passed. Network appliances frequently embed musl-based builds in management or container components, which is why a vendor PSIRT is republishing an upstream OpenSSH issue - but until the product table is published, the affected-device question is unanswered.

**Recommended actions**

- Read FG-IR-26-297 for the affected-product list and fixed builds, and re-check it - vendor advisories for embedded components are commonly revised as more products are assessed.
- Inventory every device and management appliance exposing SSH, including out-of-band and container-based management components, and record the sshd version where you can obtain it.
- Restrict SSH on all network devices to the management VLAN or out-of-band network with management ACLs; remove it from internet-facing and user interfaces entirely.
- Switch administrative SSH to public-key authentication and disable password authentication where the platform allows it - that closes this specific bypass regardless of patch state.
- Enforce per-admin accounts through TACACS+/RADIUS with MFA rather than shared local credentials, and centralize SSH session logging.
- Rotate local administrative credentials on any device that exposed an affected sshd to an untrusted network.

**Legacy / unpatchable gear.** Appliances no longer receiving firmware updates will keep the vulnerable sshd. Deny SSH to them from every network except a dedicated jump host, disable password authentication if the platform supports keys at all, and treat any that must keep password SSH as compromised-capable: full session logging, no reuse of those credentials elsewhere, and a replacement date on the record.

**Detection.** Alert on successful SSH authentications preceded by no failures from a new source, on unusually long password submissions where your SSH front end logs them, and on administrative logins to network devices from outside the management network. Review authentication logs on affected devices back to the KEV addition date of 2026-11-09, not just to the patch date.

**AI angle.** None stated in the source.

📄 **[Read the full report at Fortinet PSIRT →](https://fortiguard.fortinet.com/psirt/cvrf/FG-IR-26-297)**

---

## Check Point

*1 item(s) — 1 watch*

### Other

#### ⚪ WATCH — Check Point’s Cybersecurity Predictions 2027: Security at Machine Speed and the Ten Shifts CISOs and Boards Must Prepare For

*[Check Point Blog](https://blog.checkpoint.com/security/check-points-cybersecurity-predictions-2027-security-at-machine-speed-and-the-ten-shifts-cisos-and-boards-must-prepare-for/) · 2026-12-14* `AI` `AI-defense`

> Check Point's 2027 predictions argue AI will push security to machine speed, with vulnerabilities exploited faster than teams can patch and AI agents as the least governed workforce.

**Affected:** Nothing - vendor commentary, no product or vulnerability named.  

**What happened.** Check Point published its Cybersecurity Predictions 2027 post, drawn from its executives, security architects and Check Point Research, setting out ten predictions. The central claims collected here are that vulnerabilities will be found and exploited faster than human teams can patch them, that AI agents will become the most powerful and least governed workforce inside the enterprise, and that organizations will have to demonstrate control to boards and regulators.

**Why it matters.** It is forecasting, not news, and no defensive capability is named in the post - so it changes nothing operationally this week. It is worth a note only because today's KEV items put a concrete number on the same argument: a 2026-12-10 KEV addition with a 2026-12-24 due date on an internet-facing firewall.

**Recommended actions**

- Nothing to patch. If the patch-speed argument is useful internally, use it to re-test the SLA for internet-facing network devices against what this cycle actually demanded - roughly two weeks from disclosure to deadline.
- Inventory any AI agent or assistant that holds credentials to network management systems and confirm each has scoped permissions and an audit trail.

**Legacy / unpatchable gear.** Not applicable - no device or vulnerability is involved. The standing legacy guidance is unchanged: unpatchable gear belongs behind a supported inspecting firewall with a replacement date on the record.

**Detection.** Not applicable.

**AI angle.** The whole post is an AI forecast: machine-speed exploitation and ungoverned AI agents inside the enterprise. Treat it as a vendor position rather than evidence; it names no capability Check Point ships to address it.

📄 **[Read the full report at Check Point Blog →](https://blog.checkpoint.com/security/check-points-cybersecurity-predictions-2027-security-at-machine-speed-and-the-ten-shifts-cisos-and-boards-must-prepare-for/)**

---

## 🧠 AI & network devices — Agentic offensive tooling observed in live exploitation, and the patch clock that implies

Microsoft says its analysts directly observed the ARTEX agentic offensive framework in many of the NemesIIS (CVE-2026-142748) intrusions, alongside eight distinct operations reusing the same public exploit, per the Help Net Security report. That campaign targets IIS and ASP.NET, not network devices, so it is dropped from the device digest - but the observation itself is the relevant signal: agentic tooling is now showing up in the window between a public exploit and mass compromise, which is exactly the window network teams spend waiting for a maintenance slot.

Check Point's 2027 predictions post makes the same argument prospectively, saying vulnerabilities will be found and exploited faster than human teams can patch them and that AI agents will become the most powerful and least governed workforce inside the enterprise. Treat that as a vendor position rather than evidence; the evidence is in the first paragraph.

The practical read for this cycle: the PAN-OS KEV entry above has a 2026-12-24 due date, and a two-week patch SLA on an internet-facing firewall is no longer conservative. Nothing in today's items shows AI-assisted attacks against network gear specifically, and no prompt-injection or AIOps issue on network devices was reported.

**Vendors with an AI angle in this edition:** Check Point, Cisco, Fortinet, Palo Alto Networks

**Preventing it on current systems**

- Assume exploit development and mass scanning are faster than your historical patch SLA - shorten the window for internet-facing network devices to days, not months.
- Treat any AI/LLM integration on network devices (assistants, AIOps, MCP or agent connectors) as a privileged admin path: scoped read-only credentials, no unattended config write, full audit trail.
- Test AI-facing management surfaces for prompt injection from attacker-controlled data (device logs, hostnames, ticket text) before letting an agent act on them.
- Use AI-assisted detection on your side too: baseline NetFlow/syslog and alert on deviation rather than relying on signature updates alone.
- Harden against AI-enabled social engineering of the network team - callback verification for any out-of-band request to change firewall or VPN configuration.

**Preventing it on legacy / end-of-life systems**

- Legacy gear that cannot be patched inside a days-long window must not be the thing holding the perimeter: put it behind a supported inspecting firewall and deny inbound access from untrusted zones.
- Compensating controls for unpatchable devices - strict management ACLs, dedicated jump host, no direct admin access, full session logging - do not expire because exploitation got faster, but they do need to be verified rather than assumed.
- Monitor end-of-life devices as high-risk assets with a NetFlow baseline and alerting on new outbound flows; automated exploitation shows up as traffic before it shows up in an advisory.
- Set a replacement date and a budget owner for any internet-facing device still running unsupported firmware, and document the accepted risk until then.

---

<!--index
{
 "url": "/2026/12/15/network-security-digest/",
 "date": "2026-12-15",
 "entries": [
  {
   "title": "CVE-2026-0342 PAN-OS: Improper Signature Validation Vulnerability (Severity: HIGH)",
   "link": "https://security.paloaltonetworks.com/CVE-2026-0342",
   "source": "Palo Alto Networks PSIRT",
   "relevance": "critical",
   "device_types": [
    "firewall",
    "vpn-gateway"
   ],
   "vendors": [
    "Palo Alto Networks"
   ],
   "cves": [
    "CVE-2026-0342"
   ],
   "kev": true,
   "ai": true,
   "ai_angle": "None stated in the source.",
   "summary": "A SAML signature-validation flaw in PAN-OS lets an unauthenticated attacker DoS the firewall or make it call internal services; CVE-2026-0342 is in CISA KEV, due 2026-12-24.",
   "ai_defense": false,
   "defense": null
  },
  {
   "title": "SSHole password authentication bypass (CVE-2026-123158)",
   "link": "https://fortiguard.fortinet.com/psirt/cvrf/FG-IR-26-297",
   "source": "Fortinet PSIRT",
   "relevance": "high",
   "device_types": [
    "firewall",
    "other"
   ],
   "vendors": [
    "Fortinet"
   ],
   "cves": [
    "CVE-2026-123158"
   ],
   "kev": true,
   "ai": true,
   "ai_angle": "None stated in the source.",
   "summary": "Fortinet's PSIRT tracks CVE-2026-123158, an OpenSSH password-authentication bypass where any 256-1024 character password succeeds on musl libc builds without PAM.",
   "ai_defense": false,
   "defense": null
  },
  {
   "title": "Vulnerabilities in nginx Affecting Cisco Products: November 2026",
   "link": "https://sec.cloudapps.cisco.com/security/center/content/CiscoSecurityAdvisory/cisco-sa-nginx-nov-2026-e8jska2s",
   "source": "Cisco PSIRT",
   "relevance": "high",
   "device_types": [
    "other",
    "management-platform"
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
   "ai_angle": "None stated in the source.",
   "summary": "Five nginx vulnerabilities that can lead to remote code execution affect releases 1.9.5 through 1.31.8, and Cisco is still determining which of its products embed them.",
   "ai_defense": false,
   "defense": null
  },
  {
   "title": "CVE-2026-0343 PAN-OS: Authenticated Remote Code Execution (RCE) (Severity: MEDIUM)",
   "link": "https://security.paloaltonetworks.com/CVE-2026-0343",
   "source": "Palo Alto Networks PSIRT",
   "relevance": "medium",
   "device_types": [
    "firewall"
   ],
   "vendors": [
    "Palo Alto Networks"
   ],
   "cves": [
    "CVE-2026-0343"
   ],
   "kev": false,
   "ai": true,
   "ai_angle": "None stated in the source.",
   "summary": "Palo Alto Networks disclosed CVE-2026-0343, an authenticated remote code execution flaw in PAN-OS rated medium severity.",
   "ai_defense": false,
   "defense": null
  },
  {
   "title": "Check Point\u2019s Cybersecurity Predictions 2027: Security at Machine Speed and the Ten Shifts CISOs and Boards Must Prepare For",
   "link": "https://blog.checkpoint.com/security/check-points-cybersecurity-predictions-2027-security-at-machine-speed-and-the-ten-shifts-cisos-and-boards-must-prepare-for/",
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
   "ai_angle": "The whole post is an AI forecast: machine-speed exploitation and ungoverned AI agents inside the enterprise. Treat it as a vendor position rather than evidence; it names no capability Check Point ships to address it.",
   "summary": "Check Point's 2027 predictions argue AI will push security to machine speed, with vulnerabilities exploited faster than teams can patch and AI agents as the least governed workforce.",
   "ai_defense": true,
   "defense": null
  },
  {
   "title": "Secure Every Connection Without Slowing Education",
   "link": "https://blogs.cisco.com/security/secure-every-connection-without-slowing-education/",
   "source": "Cisco Security Blog",
   "relevance": "watch",
   "device_types": [
    "management-platform"
   ],
   "vendors": [
    "Cisco"
   ],
   "cves": [],
   "kev": false,
   "ai": true,
   "ai_angle": "None - the post does not mention AI.",
   "summary": "Cisco markets Access Manager to lean education IT teams as a way to simplify network access and protect sensitive systems; no vulnerability or release detail.",
   "ai_defense": false,
   "defense": null
  }
 ]
}
-->

## How this was produced

- Feeds polled: 23 ok, 0 failed
- Raw items: 739 → in window: 60 → network-device relevant: 10 → published: 6
- Enrichment: CISA KEV, FIRST EPSS
- Analysis: `claude-code-action`

_Automated digest. Verify every version number against the vendor advisory before you schedule a change._

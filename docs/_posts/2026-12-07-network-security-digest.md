---
layout: post
title: "Network Device Security Digest - 2026-12-07"
date: 2026-12-07 18:57:07 +0000
edition: daily
critical_count: 0
item_count: 6
kev: "none"
analysis_mode: "claude-code-action"
categories: digest
---

# Network Device Security Digest — 2026-12-07

*daily edition · window 24h · 23 feeds · 6 items · 0 critical · generated 2026-12-07 18:57 UTC*

> Scope: firewalls, VPN gateways, routers, switches, wireless controllers, load balancers, management platforms and SD-WAN edge. Everything else is filtered out.

---

## 📌 Top story — No new network-device vulnerabilities this window; Cisco documents an agentic SOC wired into firewall and telemetry tooling

This 24-hour window produced no vulnerability disclosures, KEV additions or exploitation reports affecting network infrastructure devices. Nothing collected carried a CVE. Treat the absence as a quiet cycle, not as an all-clear: carry forward outstanding upgrades from previous editions rather than closing the change window.

The most consequential item is Cisco's write-up of the Agentic SOC it ran at Cisco Live APJC 2026, built on Cisco Cloud Control and Splunk Enterprise Security. The companion posts describe the same operation reaching into infrastructure a network team owns: Secure Firewall plus Corelight and Endace PCAP used to trace an internal dual-stack /16 port scan, the Policy Change Impact Analyzer in Security Cloud Control used to simulate firewall access-control changes before applying them, and a tier-1 workflow driven by AI triage and an MCP-connected assistant. Cisco's framing is that agents prepared the work and humans decided.

For anyone evaluating this pattern, the blast radius is the management plane, not the data plane. An assistant connected over MCP to a firewall management platform is a privileged admin path, and the data it reasons over - device logs, hostnames, scan output, ticket text - is attacker-influenced. Scope those connectors read-only, require a human approval step for any configuration write, and keep a full audit trail of what the agent proposed and who accepted it. Change-simulation tooling is worth having regardless of the AI layer: it is the control that catches a policy push that would open an unintended path.

The operational finding buried in the same series is older and more mundane: the event network carried cleartext IMAP logins and cleartext smart-home session tokens, surfaced by pairing the Secure Firewall Encrypted Visibility Engine with Corelight Zeek. If you run guest or event SSIDs, that is your network too.

**Do this first**

- No patching action is driven by this window; confirm the upgrades opened in prior editions are closed out in the change record rather than reopening triage.
- Inventory every AI assistant, AIOps integration or MCP connector that can reach a firewall, controller or network management platform, and record which credentials it holds.
- Scope those integrations to read-only service accounts; require explicit human approval for any configuration write, and ship the agent's action log to the SIEM.
- Where your management platform offers change-impact simulation (Cisco calls its version the Policy Change Impact Analyzer in Security Cloud Control), make a dry-run mandatory before access-control pushes.
- Baseline which internal and guest segments still carry cleartext authentication traffic, and put IoT and smart-home devices on their own VLAN with no route to management networks.

---

## Executive summary

- No CVEs, KEV additions or exploitation reports affecting network infrastructure devices in this 24-hour window.
- Cisco documented the Agentic SOC run at Cisco Live APJC 2026 on Cisco Cloud Control and Splunk Enterprise Security, including AI triage and an MCP-connected assistant feeding a tier-1 workflow.
- The same series describes Secure Firewall with Corelight and Endace PCAP tracing an internal dual-stack /16 scan, and the Policy Change Impact Analyzer in Security Cloud Control simulating firewall access-control changes.
- Cleartext IMAP logins and cleartext smart-home session tokens were found on the event network - a reminder for anyone running guest or event SSIDs.
- Four vendor AI-defence capabilities recorded, all Cisco and all described-only; no availability dates were stated.

---

## Items by vendor

## Cisco

*6 item(s) — 2 medium, 4 watch*

### Firewalls

#### ⚪ WATCH — When Encrypted Traffic Speaks: Cisco + Corelight at Cisco Live

*[Cisco Security Blog](https://blogs.cisco.com/security/clapjc-agentic-soc-eve-corelight/) · 2026-12-07* 

> Pairing Cisco Secure Firewall's Encrypted Visibility Engine with Corelight Zeek at Cisco Live Melbourne exposed IoT telemetry crossing the network in cleartext.

**Affected:** Cisco Secure Firewall deployments using the Encrypted Visibility Engine, paired with Corelight Zeek sensors. No vulnerability, version or fix is involved.  

**What happened.** A Cisco Security Blog post describes how combining the Secure Firewall Encrypted Visibility Engine with Corelight Zeek decoded cleartext IoT telemetry on the Cisco Live Melbourne network.

**Why it matters.** Not a security advisory - a visibility technique. The transferable point is that encrypted-traffic fingerprinting plus a passive sensor finds unencrypted application traffic on segments operators assume are clean, and IoT is the usual offender.

**Recommended actions**

- If you run Cisco Secure Firewall, check whether the Encrypted Visibility Engine is enabled on the relevant policies and where its output is being sent.
- Ship firewall and passive-sensor telemetry to the SIEM and query for cleartext authentication protocols (IMAP, POP3, HTTP, Telnet, FTP) on user and guest segments.
- Isolate IoT and building-system devices into their own VLAN with no route to management or server networks.
- Harden SNMP (v3 with auth+priv only, no public/private community strings) and disable legacy protocols on the segments those devices sit in.

**Legacy / unpatchable gear.** Legacy IoT and building-system devices that cannot be upgraded to encrypted transports should be isolated behind a supported inspecting firewall, denied inbound access from untrusted zones, and monitored on a NetFlow baseline with alerting on new outbound flows.

**Detection.** Alert on cleartext credential protocols observed on segments where policy says they should not exist; correlate Encrypted Visibility Engine process/application labels against the expected inventory for each VLAN.

**AI angle.** The source does not describe this capability as AI-based; it is part of Cisco's Cisco Live agentic SOC series but the engine itself is not characterised that way here.

📄 **[Read the full report at Cisco Security Blog →](https://blogs.cisco.com/security/clapjc-agentic-soc-eve-corelight/)**

#### ⚪ WATCH — High-Volume Reconnaissance: Analyzing a Massive /16 Scan

*[Cisco Security Blog](https://blogs.cisco.com/security/clapjc-agentic-soc-scan/) · 2026-12-07* `AI` `AI-defense`

> The Cisco Live agentic SOC used Secure Firewall, Endace PCAP and Corelight to find and shut down an internal dual-stack /16 port scan.

**Affected:** Cisco Secure Firewall with Corelight and Endace PCAP in the Cisco Live event network. No vulnerability or fixed release is involved.  

**What happened.** A Cisco Security Blog post describes how the Cisco Live Agentic SOC detected and neutralised a high-volume internal dual-stack /16 reconnaissance scan using the firewall, Endace packet capture and Corelight.

**Why it matters.** Internal reconnaissance at /16 scale is a post-access signal, and the dual-stack detail is the useful one: IPv6 scanning passes unnoticed on networks whose detections and ACLs were only ever written for IPv4.

**Recommended actions**

- Verify that your scan and reconnaissance detections cover IPv6 as well as IPv4, including link-local and ULA ranges on user and guest segments.
- Confirm firewall ACLs and management-plane restrictions have IPv6 equivalents wherever an IPv4 rule exists; an IPv4-only management ACL is not a management ACL.
- Segment management, user, guest and OT traffic, and verify VLAN ACL and private-VLAN enforcement blocks lateral scanning between them.
- Retain packet capture or flow records long enough to reconstruct a scan after the fact, and alert on connection-attempt fan-out per source rather than on volume alone.

**Legacy / unpatchable gear.** Legacy devices that cannot enforce per-port IPv6 filtering should sit behind a supported inspecting firewall with IPv6 explicitly denied inbound from untrusted zones, and be monitored on a NetFlow baseline with alerting on new outbound flows.

**Detection.** Alert on a single internal source opening connections to an unusually large number of distinct destinations in a short interval, computed separately for IPv4 and IPv6; corroborate with firewall deny logs and flow records.

**AI angle.** Cisco presents the detection as the work of its agentic SOC, i.e. AI-assisted triage over firewall and sensor telemetry rather than a new detection engine on the device.

📄 **[Read the full report at Cisco Security Blog →](https://blogs.cisco.com/security/clapjc-agentic-soc-scan/)**

### Management platforms

#### 🟡 MEDIUM — Agents Prepared, Humans Decided: Inside the Cisco Live APJC 2026 Agentic SOC

*[Cisco Security Blog](https://blogs.cisco.com/security/clapjc-agentic-soc/) · 2026-12-07* `AI` `AI-defense`

> Cisco ran a live agentic SOC at Cisco Live APJC 2026 on Cisco Cloud Control and Splunk Enterprise Security, with agents preparing work and humans making the decisions.

**Affected:** Cisco Cloud Control and Splunk Enterprise Security as deployed for the Cisco Live APJC event network. No vulnerability or fixed release is involved.  

**What happened.** Cisco published an account of the Agentic SOC it operated at Cisco Live APJC 2026, using Cisco Cloud Control and Splunk Enterprise Security to deliver unified threat detection, investigation and response over live event traffic. The stated model is that agents prepared the work and humans decided.

**Why it matters.** This is the clearest vendor description so far of AI agents operating against production network telemetry with a management platform in reach. For network teams the exposure is the management plane: an agent with policy-write access is a privileged admin path, and the data it reasons over is partly written by attackers.

**Recommended actions**

- Inventory every AI agent, AIOps integration and MCP connector that can reach a firewall, controller or network management platform, and record the credentials each one holds.
- Scope agent credentials to read-only service accounts; keep configuration writes behind an explicit human approval step.
- Restrict management-platform access to a dedicated management VLAN or out-of-band network and enforce MFA on every administrative account.
- Log every agent-initiated query and proposed change to the SIEM with the agent identity, and alert on any write performed without a recorded human approver.
- Rehearse the kill path: know how to revoke an agent's tokens and sessions on the management platform without taking the platform itself offline.

**Legacy / unpatchable gear.** Unsupported devices with no per-admin accounts, command accounting or syslog export should not be reachable by an agent integration at all - there is no audit trail to reconstruct what it did. Keep them behind a supported inspecting firewall, managed only from a dedicated jump host with full session logging.

**Detection.** Alert on configuration changes attributed to a service account rather than a named administrator, on new API tokens on the management platform, and on agent queries touching device groups outside the scope they were provisioned for.

**AI angle.** The item is itself the AI story of the cycle: agentic triage and response operating over live network telemetry, with the human decision point preserved by design rather than by accident.

📄 **[Read the full report at Cisco Security Blog →](https://blogs.cisco.com/security/clapjc-agentic-soc/)**

#### ⚪ WATCH — Automating Access Control Maintenance at Cisco Live AJPC 2026

*[Cisco Security Blog](https://blogs.cisco.com/security/clapjc-agentic-soc-access-control/) · 2026-12-07* 

> Cisco describes using the Policy Change Impact Analyzer in Security Cloud Control to simulate firewall access-control changes before applying them at Cisco Live APJC 2026.

**Affected:** Cisco Security Cloud Control managing Secure Firewall access control policy. No vulnerability or fixed release is involved.  

**What happened.** A Cisco Security Blog post explains how the Cisco Live SOC used the Policy Change Impact Analyzer in Security Cloud Control to safely simulate firewall access-control changes during the event.

**Why it matters.** Change simulation is the control that catches a rule push which would silently open an unintended path, and it matters more as agents and automation start proposing policy edits. The management platform holds policy for every firewall behind it, so its own access controls are the higher-value target.

**Recommended actions**

- Make a change-impact simulation a mandatory step in the firewall change record before any access-control push, not an optional pre-check.
- Remove management access (HTTPS/SSH/API) to the firewall management platform from any untrusted or internet-facing interface; restrict it to a dedicated management VLAN or out-of-band network.
- Enforce MFA on all administrative accounts on the management platform and remove shared local admin accounts.
- Ship management-platform audit logs to the SIEM and alert on policy changes, API-token creation and admin logins outside change windows.
- Export and review the policy periodically for unexpected admin users, overly broad any-any rules and modified objects.

**Legacy / unpatchable gear.** Firewalls too old to be onboarded to the management platform get no simulation safety net: keep their rulebases under manual peer review, back up the configuration before every change, and set a replacement date with a budget owner.

**Detection.** Alert on access-control policy deployments that were not preceded by a simulation run, and on any deployment performed by an account that is not a named human administrator.

**AI angle.** The source does not present the analyzer as an AI feature, though it appears in Cisco's agentic SOC series; no AI claim is made for it here.

📄 **[Read the full report at Cisco Security Blog →](https://blogs.cisco.com/security/clapjc-agentic-soc-access-control/)**

### Other

#### 🟡 MEDIUM — From Alert to Report in Minutes: AI-driven SecOps at Cisco Live APJC

*[Cisco Security Blog](https://blogs.cisco.com/security/clapjc-agentic-soc-tier1/) · 2026-12-07* `AI` `AI-defense`

> Cisco describes a tier-1 analyst moving from alert to report in minutes using Splunk Enterprise Security, AI triage and an MCP-connected assistant at Cisco Live APJC.

**Affected:** Splunk Enterprise Security with AI triage and an MCP-connected assistant, as operated in the Cisco Live APJC SOC. No vulnerability or fixed release is involved.  

**What happened.** A Cisco Security Blog post describes a tier-1 workflow in which AI triage and an assistant connected over the Model Context Protocol compress alert-to-report time inside a live event SOC.

**Why it matters.** MCP connectors are the mechanism by which assistants gain reach into operational tooling, and network teams are being offered the same pattern for device management. The connector inherits whatever the token can do, and the alert text it reads is attacker-influenced content.

**Recommended actions**

- Enumerate MCP servers and connectors reachable by any assistant in your environment, and record the exact scope of each token.
- Give connectors read-only scopes against network and SOC tooling; keep write and remediation actions behind a human approval step.
- Test the assistant against attacker-controlled input - hostnames, log fields, ticket bodies - before letting it act on what it reads.
- Store connector credentials in a vault with short-lived tokens, rotate on operator change, and keep them out of prompts and configuration files.
- Log assistant tool calls with identity and parameters to the SIEM, and alert on calls outside the provisioned scope.

**Legacy / unpatchable gear.** Legacy network gear without API authentication or command accounting should be fronted by the collector rather than the connector: give the assistant NetFlow, SPAN and syslog data, never credentials on the device.

**Detection.** Alert on MCP tool calls that touch systems or device groups outside the connector's provisioned scope, on token use from unexpected source addresses, and on any remediation action executed without a recorded human approver.

**AI angle.** AI triage plus an MCP-connected assistant inside the alert pipeline - a genuine AI integration, and a new privileged path into operational tooling rather than a reported attack.

📄 **[Read the full report at Cisco Security Blog →](https://blogs.cisco.com/security/clapjc-agentic-soc-tier1/)**

#### ⚪ WATCH — Setting Up Your Local AI SOC Agent

*[Cisco Security Blog](https://blogs.cisco.com/security/clapjc-agentic-soc-local-ai-agent/) · 2026-12-07* `AI` `AI-defense`

> A Cisco post sets out five ways to equip a locally run AI SOC assistant with tools while keeping its secrets safe.

**Affected:** Locally hosted AI assistants used in security operations. No device, version or vulnerability.  

**What happened.** A Cisco Security Blog post argues organisational AI is still maturing and describes five ways to give a local AI assistant the tools it needs to work in a SOC, including how to protect its secrets.

**Why it matters.** Relevant as guidance rather than news: network teams standing up local assistants face exactly the secret-handling problem described, and an assistant holding device credentials is an admin account with no MFA.

**Recommended actions**

- Keep assistant credentials in a vault with short-lived tokens; never place device passwords, API keys or community strings in prompts, configuration files or chat history.
- Provision a dedicated read-only service account per assistant so its actions are attributable and revocable independently of human admins.
- Deny the assistant direct management access to network devices; route it through the SIEM, flow collector or a management API with a restricted scope.
- Rotate any device credential that an assistant has handled when an operator leaves or the assistant is rebuilt.
- Record the decision to run the assistant, its scope and its approver in the change record.

**Legacy / unpatchable gear.** Do not hand an assistant credentials for unsupported gear that lacks per-admin accounts and command accounting; manage that equipment from a dedicated jump host with full session recording and give the assistant collector data only.

**Detection.** Alert on assistant service-account authentication against network devices or management platforms outside its provisioned scope, and on credential use from hosts other than the assistant's own.

**AI angle.** A vendor-documented approach to running an AI assistant in security operations, including secret handling - the defensive counterpart to treating AI integrations as privileged admin paths.

📄 **[Read the full report at Cisco Security Blog →](https://blogs.cisco.com/security/clapjc-agentic-soc-local-ai-agent/)**

---

## 🛡️ Vendor AI defences introduced

AI capabilities the vendors shipped this cycle - the answer side of the AI story.

### Cisco

**Agentic SOC, on Cisco Cloud Control and Splunk Enterprise Security** — Delivered unified threat detection, investigation and response over live event traffic at Cisco Live APJC 2026, with agents preparing the work and humans making the decisions.

- *Defends against:* Alert volume and investigation latency at machine speed, where exploitation and mass scanning outpace a human-only triage queue.
- *Availability:* described-only - presented as an event deployment; no availability or release date stated in the source.
- *Worth evaluating if:* SOC and network operations teams already running Splunk Enterprise Security alongside Cisco firewall management, who want the agent-prepares/human-decides split documented before they build their own.
- 📄 [Read the announcement at Cisco Security Blog →](https://blogs.cisco.com/security/clapjc-agentic-soc/)

**Agentic SOC detection with Cisco Secure Firewall, Endace PCAP and Corelight** — Used firewall telemetry, full packet capture and Corelight to uncover and neutralise an internal dual-stack /16 port scan during the event.

- *Defends against:* Internal reconnaissance that evades IPv4-only detections, triaged faster than a manual pivot through packet capture would allow.
- *Availability:* described-only - an operational account, with no product availability stated.
- *Worth evaluating if:* Network teams with Secure Firewall plus a passive sensor who want a worked example of correlating firewall, flow and PCAP evidence for lateral-movement detection, IPv6 included.
- 📄 [Read the announcement at Cisco Security Blog →](https://blogs.cisco.com/security/clapjc-agentic-soc-scan/)

**AI triage with an MCP-connected assistant in Splunk Enterprise Security** — Compressed a tier-1 analyst's path from alert to report to minutes by combining Splunk Enterprise Security with AI triage and an assistant connected over the Model Context Protocol.

- *Defends against:* Tier-1 backlog and slow reporting on AI-era attack tempo; also the implicit case for governing AI access to operational tooling.
- *Availability:* described-only - no availability or release date stated in the source.
- *Worth evaluating if:* Teams considering MCP connectors into network or SOC tooling, who need to see the privilege and prompt-injection surface before provisioning tokens.
- 📄 [Read the announcement at Cisco Security Blog →](https://blogs.cisco.com/security/clapjc-agentic-soc-tier1/)

**Local AI SOC agent (vendor guidance)** — Sets out five ways to give a locally run AI assistant the tools to work in a SOC and how to keep its secrets safe.

- *Defends against:* Credential and secret leakage from AI assistants given operational access - the guardrail side of AI adoption rather than an external threat.
- *Availability:* described-only - guidance in a vendor blog post, not a product.
- *Worth evaluating if:* Network and security teams piloting a self-hosted assistant that will hold credentials for devices or management platforms.
- 📄 [Read the announcement at Cisco Security Blog →](https://blogs.cisco.com/security/clapjc-agentic-soc-local-ai-agent/)

---

## 🧠 AI & network devices — Cisco's Cisco Live APJC agentic SOC: AI triage and an MCP-connected assistant against live network telemetry

Cisco published a series on the Agentic SOC it operated at Cisco Live APJC 2026, running on Cisco Cloud Control and Splunk Enterprise Security. One post describes a tier-1 analyst going from alert to report in minutes using Splunk ES, AI triage and an MCP-connected assistant; another describes the same SOC using Secure Firewall, Endace PCAP and Corelight to find and neutralise an internal dual-stack /16 port scan; a third gives five ways to give a local AI assistant the tools to work in a SOC and keep its secrets safe. Cisco's stated division of labour is that agents prepared the work and humans decided.

That division is the part to copy. The inputs an agent reasons over on a network team's behalf - syslog, hostnames, PCAP metadata, ticket text - are written in part by whoever is on the other end of the wire, so an assistant with write access to firewall policy is an injection target with admin rights. Nothing in this cycle reports such an attack; the exposure is the architecture teams are now choosing.

**Vendors with an AI angle in this edition:** Cisco

**Preventing it on current systems**

- Treat any AI/LLM integration on network devices (assistants, AIOps, MCP or agent connectors) as a privileged admin path: scoped read-only credentials, no unattended config write, full audit trail.
- Test AI-facing management surfaces for prompt injection from attacker-controlled data (device logs, hostnames, ticket text) before letting an agent act on them.
- Keep the assistant's secrets off the appliance and out of the prompt: dedicated vault, short-lived tokens, rotation on operator change.
- Require a change-impact simulation and a named human approver for every agent-proposed firewall or ACL change.
- Use AI-assisted detection on your side too: baseline NetFlow/syslog and alert on deviation rather than relying on signature updates alone.

**Preventing it on legacy / end-of-life systems**

- Do not connect an AI assistant or MCP integration to unsupported gear that has no per-admin accounts, no command accounting and no syslog export - there is no way to audit what it did.
- Keep legacy devices behind a supported inspecting firewall and manage them only from a dedicated jump host with full session recording.
- Where an agent needs visibility into legacy segments, give it the collector's data (NetFlow, SPAN, syslog) rather than credentials on the device itself.

---

<!--index
{
 "url": "/2026/12/07/network-security-digest/",
 "date": "2026-12-07",
 "entries": [
  {
   "title": "Agents Prepared, Humans Decided: Inside the Cisco Live APJC 2026 Agentic SOC",
   "link": "https://blogs.cisco.com/security/clapjc-agentic-soc/",
   "source": "Cisco Security Blog",
   "relevance": "medium",
   "device_types": [
    "management-platform"
   ],
   "vendors": [
    "Cisco"
   ],
   "cves": [],
   "kev": false,
   "ai": true,
   "ai_angle": "The item is itself the AI story of the cycle: agentic triage and response operating over live network telemetry, with the human decision point preserved by design rather than by accident.",
   "summary": "Cisco ran a live agentic SOC at Cisco Live APJC 2026 on Cisco Cloud Control and Splunk Enterprise Security, with agents preparing work and humans making the decisions.",
   "ai_defense": true,
   "defense": {
    "solution": "Agentic SOC, on Cisco Cloud Control and Splunk Enterprise Security",
    "what_it_does": "Delivered unified threat detection, investigation and response over live event traffic at Cisco Live APJC 2026, with agents preparing the work and humans making the decisions.",
    "defends_against": "Alert volume and investigation latency at machine speed, where exploitation and mass scanning outpace a human-only triage queue.",
    "availability": "described-only - presented as an event deployment; no availability or release date stated in the source."
   }
  },
  {
   "title": "From Alert to Report in Minutes: AI-driven SecOps at Cisco Live APJC",
   "link": "https://blogs.cisco.com/security/clapjc-agentic-soc-tier1/",
   "source": "Cisco Security Blog",
   "relevance": "medium",
   "device_types": [
    "other"
   ],
   "vendors": [
    "Cisco"
   ],
   "cves": [],
   "kev": false,
   "ai": true,
   "ai_angle": "AI triage plus an MCP-connected assistant inside the alert pipeline - a genuine AI integration, and a new privileged path into operational tooling rather than a reported attack.",
   "summary": "Cisco describes a tier-1 analyst moving from alert to report in minutes using Splunk Enterprise Security, AI triage and an MCP-connected assistant at Cisco Live APJC.",
   "ai_defense": true,
   "defense": {
    "solution": "AI triage with an MCP-connected assistant in Splunk Enterprise Security",
    "what_it_does": "Compressed a tier-1 analyst's path from alert to report to minutes by combining Splunk Enterprise Security with AI triage and an assistant connected over the Model Context Protocol.",
    "defends_against": "Tier-1 backlog and slow reporting on AI-era attack tempo; also the implicit case for governing AI access to operational tooling.",
    "availability": "described-only - no availability or release date stated in the source."
   }
  },
  {
   "title": "When Encrypted Traffic Speaks: Cisco + Corelight at Cisco Live",
   "link": "https://blogs.cisco.com/security/clapjc-agentic-soc-eve-corelight/",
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
   "ai_angle": "The source does not describe this capability as AI-based; it is part of Cisco's Cisco Live agentic SOC series but the engine itself is not characterised that way here.",
   "summary": "Pairing Cisco Secure Firewall's Encrypted Visibility Engine with Corelight Zeek at Cisco Live Melbourne exposed IoT telemetry crossing the network in cleartext.",
   "ai_defense": false,
   "defense": null
  },
  {
   "title": "Automating Access Control Maintenance at Cisco Live AJPC 2026",
   "link": "https://blogs.cisco.com/security/clapjc-agentic-soc-access-control/",
   "source": "Cisco Security Blog",
   "relevance": "watch",
   "device_types": [
    "management-platform",
    "firewall"
   ],
   "vendors": [
    "Cisco"
   ],
   "cves": [],
   "kev": false,
   "ai": true,
   "ai_angle": "The source does not present the analyzer as an AI feature, though it appears in Cisco's agentic SOC series; no AI claim is made for it here.",
   "summary": "Cisco describes using the Policy Change Impact Analyzer in Security Cloud Control to simulate firewall access-control changes before applying them at Cisco Live APJC 2026.",
   "ai_defense": false,
   "defense": null
  },
  {
   "title": "High-Volume Reconnaissance: Analyzing a Massive /16 Scan",
   "link": "https://blogs.cisco.com/security/clapjc-agentic-soc-scan/",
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
   "ai_angle": "Cisco presents the detection as the work of its agentic SOC, i.e. AI-assisted triage over firewall and sensor telemetry rather than a new detection engine on the device.",
   "summary": "The Cisco Live agentic SOC used Secure Firewall, Endace PCAP and Corelight to find and shut down an internal dual-stack /16 port scan.",
   "ai_defense": true,
   "defense": {
    "solution": "Agentic SOC detection with Cisco Secure Firewall, Endace PCAP and Corelight",
    "what_it_does": "Used firewall telemetry, full packet capture and Corelight to uncover and neutralise an internal dual-stack /16 port scan during the event.",
    "defends_against": "Internal reconnaissance that evades IPv4-only detections, triaged faster than a manual pivot through packet capture would allow.",
    "availability": "described-only - an operational account, with no product availability stated."
   }
  },
  {
   "title": "Setting Up Your Local AI SOC Agent",
   "link": "https://blogs.cisco.com/security/clapjc-agentic-soc-local-ai-agent/",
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
   "ai_angle": "A vendor-documented approach to running an AI assistant in security operations, including secret handling - the defensive counterpart to treating AI integrations as privileged admin paths.",
   "summary": "A Cisco post sets out five ways to equip a locally run AI SOC assistant with tools while keeping its secrets safe.",
   "ai_defense": true,
   "defense": {
    "solution": "Local AI SOC agent (vendor guidance)",
    "what_it_does": "Sets out five ways to give a locally run AI assistant the tools to work in a SOC and how to keep its secrets safe.",
    "defends_against": "Credential and secret leakage from AI assistants given operational access - the guardrail side of AI adoption rather than an external threat.",
    "availability": "described-only - guidance in a vendor blog post, not a product."
   }
  }
 ]
}
-->

## How this was produced

- Feeds polled: 23 ok, 0 failed
- Raw items: 739 → in window: 51 → network-device relevant: 11 → published: 6
- Enrichment: CISA KEV, FIRST EPSS
- Analysis: `claude-code-action`

_Automated digest. Verify every version number against the vendor advisory before you schedule a change._

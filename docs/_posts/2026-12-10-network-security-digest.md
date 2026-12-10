---
layout: post
title: "Network Device Security Digest - 2026-12-10"
date: 2026-12-10 22:20:29 +0000
edition: daily
critical_count: 11
item_count: 20
kev: "CVE-2026-0342, CVE-2026-105519, CVE-2026-131530, CVE-2026-136858, CVE-2026-142748, CVE-2026-144435, CVE-2026-147577"
analysis_mode: "claude-code-action"
categories: digest
---

# Network Device Security Digest — 2026-12-10

*daily edition · window 24h · 23 feeds · 20 items · 11 critical · generated 2026-12-10 22:20 UTC*

> Scope: firewalls, VPN gateways, routers, switches, wireless controllers, load balancers, management platforms and SD-WAN edge. Everything else is filtered out.

---

## 📌 Top story — FortiManager and FortiAnalyzer under active attack: unauthenticated admin command execution (CVE-2026-147577)

Fortinet has confirmed in-the-wild exploitation of CVE-2026-147577 (CVSS 9.6), an improper authentication flaw in FortiManager and FortiAnalyzer that lets an unauthenticated attacker execute administrative commands on the appliance via crafted HTTP or HTTPS requests. CISA added it to the Known Exploited Vulnerabilities catalog on 2026-12-10 with a remediation due date of 2026-12-13.

This is a management-plane compromise, not a single gateway. FortiManager pushes policy and configuration to every FortiGate it manages and FortiAnalyzer holds the log record used to investigate that estate, so administrative command execution on either one converts into fleet-wide policy change on one side and loss of forensic trust on the other. Assume anything the platform can reach is in scope.

The same cycle brought three more confirmed-exploited network-adjacent flaws: CVE-2026-0342 in PAN-OS SAML authentication (also added to KEV on 2026-12-10, due 2026-12-24), CVE-2026-144435 in F5 AI Guardrails and F5 AI Red Team alongside an F5 BIG-IP APM RCE, and CVE-2026-131530 in Cisco Secure Email Gateway, which grants root from a crafted email. Several of these are internet-facing by design.

No source in this cycle states a fixed build for any of them. Pull the fixed-release table from each vendor advisory before you open the change record, and treat the FortiManager and FortiAnalyzer management interfaces as exposed until proven otherwise.

**Do this first**

- Inventory every FortiManager and FortiAnalyzer instance and confirm its running version against Fortinet's fixed-release table in the advisory for CVE-2026-147577 - check the vendor advisory for the fixed release; do not assume a build number.
- Immediately remove the FortiManager/FortiAnalyzer web and API interfaces from any internet-facing or untrusted interface; restrict to a dedicated management VLAN or out-of-band network with an explicit source ACL.
- Treat exploitation as likely if the interface was reachable: export the FortiManager configuration and device database and review for unexpected admin users, modified policy packages, new scripts and unscheduled installs.
- After upgrade, rotate FortiManager/FortiAnalyzer local admin credentials, API keys and the certificates and pre-shared keys the platform distributes - a pre-patch compromise survives the upgrade.
- Patch in parallel: PAN-OS for CVE-2026-0342, F5 BIG-IP APM and F5 AI Guardrails/AI Red Team for CVE-2026-144435, and Cisco Secure Email Gateway AsyncOS for CVE-2026-131530; all four are confirmed exploited.
- Diff the policy currently running on managed FortiGates against your last known-good config backup rather than against what FortiManager now reports.

---

> **On the CISA KEV catalog in this edition:** CVE-2026-0342, CVE-2026-105519, CVE-2026-131530, CVE-2026-136858, CVE-2026-142748, CVE-2026-144435, CVE-2026-147577 — treat these as confirmed-exploited and patch on an emergency change.

## Executive summary

- Four confirmed-exploited network and edge appliance flaws in one day: Fortinet FortiManager/FortiAnalyzer (CVE-2026-147577), Palo Alto PAN-OS (CVE-2026-0342), F5 BIG-IP APM and AI Guardrails (CVE-2026-144435), Cisco Secure Email Gateway (CVE-2026-131530).
- FortiManager/FortiAnalyzer is the priority: unauthenticated administrative command execution on the platform that configures the firewall estate and holds its logs. KEV due date 2026-12-13.
- PAN-OS CVE-2026-0342 is a SAML signature-validation flaw that can deny service on the firewall or make it issue unauthorized requests to internal services; KEV due 2026-12-24.
- Cisco Secure Email Gateway CVE-2026-131530 gives root via a crafted email header through the Anti-Spam engine, with no authentication - KEV due 2026-12-12.
- No source in this cycle publishes a fixed build for any of these; take the fixed release from each vendor advisory before scheduling the change.
- Cisco has pre-announced ASA and FTD advisories for 2026-12-16 - reserve a change window now.
- Also open: unauthenticated out-of-bounds write in FortiMail/FortiVoice/FortiRecorder/FortiNDR (FG-IR-26-281), an authenticated command-injection RCE in Arista NG Firewall (CVE-2026-136817), and exploitation attempts against Ivanti ITSM one day after its patch.

---

## Items by vendor

## Cisco

*6 item(s) — 4 critical, 1 high, 1 watch*

### Firewalls

#### 🟠 HIGH — Cisco Advance Notification for Publication of December 16, 2026, Security Advisories

*[Cisco PSIRT](https://sec.cloudapps.cisco.com/security/center/content/CiscoSecurityAdvisory/cisco-sa-notice-j8koP0jH) · 2026-12-10* `vendor-advisory`

> Cisco pre-announced that it will publish Secure Firewall ASA and FTD security advisories with fixed releases on 2026-12-16.

**Affected:** Cisco Secure Firewall Adaptive Security Appliance (ASA) Software and Secure Firewall Threat Defense (FTD) Software.  

**What happened.** Cisco PSIRT issued an advance notification (Security Impact Rating: Informational) stating that on 2026-12-16 it will disclose vulnerabilities and publish fixed software releases for ASA and FTD. The notice points to Cisco's published position on a predictable, customer-focused response to what it calls AI-accelerated vulnerability discovery. No CVEs, severities or versions are given yet.

**Why it matters.** ASA and FTD are among the most exposed devices in most networks, and advance notifications of this kind have previously preceded serious, quickly exploited flaws. The useful action is scheduling, not patching: the window has to exist before the advisory lands.

**Recommended actions**

- Reserve a change window for the week of 2026-12-16 for ASA and FTD now, before the content is known.
- Build the affected-device list in advance: every ASA and FTD instance with its running version, HA role and whether its management or VPN interfaces are internet-facing.
- Pre-stage the upgrade path and confirm you have current configuration backups and a rollback plan for each HA pair.
- Confirm management access is already restricted to a management VLAN or out-of-band network so that exposure is lower whatever the advisory says.
- Do not pre-emptively upgrade to a guessed build - wait for the published fixed releases on 2026-12-16.

**Legacy / unpatchable gear.** ASA hardware or FTD trains past end of support will not appear in the fixed-release table: identify them now, isolate their management plane, deny inbound access from untrusted zones, and have the replacement conversation before 2026-12-16 rather than after.

**Detection.** Nothing to detect yet. Confirm ASA and FTD syslog is reaching the SIEM with alerts on admin logins, configuration changes and image changes so you have coverage when the advisories publish.

**AI angle.** Cisco explicitly frames the change in its disclosure process as a response to AI-accelerated vulnerability discovery, which is a signal to shorten patch SLAs for internet-facing firewalls.

📄 **[Read the full report at Cisco PSIRT →](https://sec.cloudapps.cisco.com/security/center/content/CiscoSecurityAdvisory/cisco-sa-notice-j8koP0jH)**

### Other

#### 🔴 CRITICAL — Hackers Exploit Cisco Secure Email Gateway Flaw That Can Grant Full Root Access

*[The Hacker News](https://thehackernews.com/2026/12/hackers-exploit-cisco-secure-email.html) · 2026-12-10* `KEV`

> Attackers are exploiting CVE-2026-131530 in Cisco Secure Email Gateway, where a crafted email header reaches the Anti-Spam engine and yields root command execution.

**Affected:** Cisco AsyncOS Software for Cisco Secure Email Gateway, Anti-Spam engine email-header parsing. Fixed releases exist per Cisco but are not named in this coverage.  
**CVEs:** [CVE-2026-131530](https://nvd.nist.gov/vuln/detail/CVE-2026-131530) **[KEV]**  

**What happened.** Cisco released updates for CVE-2026-131530 (CVSS 6.5 as scored in this coverage, described as Critical severity), a code-injection flaw in the Anti-Spam engine's email-header parsing in AsyncOS. An unauthenticated remote attacker who sends a crafted email containing code in certain SMTP headers can get root-level command execution on the underlying OS. KEV added 2026-12-09, due 2026-12-12.

**Why it matters.** The trigger is an inbound email, so the attack needs nothing but your MX record - no credentials, no inbound management access, no user interaction. The appliance sits at the perimeter with root-level reach into mail flow and credentials.

**Recommended actions**

- Identify all Secure Email Gateway appliances and virtual instances, check AsyncOS versions, and apply Cisco's fixed release - check the vendor advisory for the fixed release.
- Treat appliances that were internet-reachable as potentially compromised: rotate admin credentials, API keys, LDAP/AD bind accounts and certificates stored on the appliance after upgrading.
- Review the appliance for persistence - unexpected local accounts, modified filters or content scanning rules, scheduled tasks and new outbound connections from the appliance.
- Restrict appliance administration (web UI, SSH, API) to the management VLAN; the SMTP listener must stay public but the management plane must not.
- Ship appliance logs to the SIEM if they are not already there, and alert on configuration changes and admin logins.

**Legacy / unpatchable gear.** An appliance model or AsyncOS train past end of support will not receive this fix: front it with a cloud or supported mail-security tier that terminates SMTP first, deny direct inbound SMTP to the legacy appliance, and set a replacement date.

**Detection.** Hunt mail logs for messages with abnormally long or syntactically odd SMTP headers around the exploitation window, and alert on any process spawned by the Anti-Spam engine, new outbound connections from the appliance, and root-level shell activity.

📄 **[Read the full report at The Hacker News →](https://thehackernews.com/2026/12/hackers-exploit-cisco-secure-email.html)**

#### 🔴 CRITICAL — Cisco warns of new Secure Email Gateway zero-day exploited in attacks

*[BleepingComputer](https://www.bleepingcomputer.com/news/security/cisco-warns-of-new-secure-email-gateway-zero-day-exploited-in-attacks/) · 2026-12-10* 

> Cisco told customers to patch an actively exploited AsyncOS zero-day that gives attackers root-level command execution on Secure Email Gateway appliances.

**Affected:** Cisco AsyncOS on Secure Email Gateway. No version detail in this coverage; this report names no CVE, though it describes the same root-level AsyncOS flaw as CVE-2026-131530 elsewhere in this cycle.  

**What happened.** Cisco warned of an actively exploited AsyncOS zero-day in Secure Email Gateway that lets attackers gain root-level command execution. Patches are available.

**Why it matters.** A zero-day means defenders were behind from the start - there was no patch while exploitation was running. Root on a mail gateway means access to mail in flight and to the credentials the appliance holds for directory and relay integrations.

**Recommended actions**

- Patch AsyncOS on every Secure Email Gateway appliance now - check the vendor advisory for the fixed release.
- Because this was exploited before a fix existed, hunt before you close the ticket: unexpected local accounts, modified content filters, new cron entries, unexplained outbound connections.
- Rotate every credential and certificate stored on the appliance, including LDAP/AD bind accounts and API keys.
- Keep the SMTP listener public but restrict web UI, SSH and API access to the management VLAN.

**Legacy / unpatchable gear.** If the appliance is end-of-life, terminate inbound SMTP on a supported tier in front of it, deny direct internet delivery to the legacy box, and treat it as a high-risk asset with NetFlow monitoring until replaced.

**Detection.** Alert on child processes of mail-handling daemons, on root shell activity, and on new outbound sessions from the appliance; review mail logs for malformed headers.

📄 **[Read the full report at BleepingComputer →](https://www.bleepingcomputer.com/news/security/cisco-warns-of-new-secure-email-gateway-zero-day-exploited-in-attacks/)**

#### 🔴 CRITICAL — Cisco Warns of Another Exploited Secure Email Gateway Vulnerability

*[SecurityWeek](https://www.securityweek.com/cisco-warns-of-another-exploited-secure-email-gateway-vulnerability/) · 2026-12-10* `KEV`

> Cisco warns that CVE-2026-131530 in Secure Email Gateway lets an unauthenticated remote attacker run arbitrary code with root privileges, and it is being exploited.

**Affected:** Cisco Secure Email Gateway running AsyncOS. No version detail in this coverage.  
**CVEs:** [CVE-2026-131530](https://nvd.nist.gov/vuln/detail/CVE-2026-131530) **[KEV]**  

**What happened.** SecurityWeek reports Cisco's warning on CVE-2026-131530: an unauthenticated remote attacker can execute arbitrary code with root privileges on Secure Email Gateway, and exploitation has been observed. This is the second exploited Secure Email Gateway issue Cisco has flagged.

**Why it matters.** Two exploited flaws in the same appliance family in short order suggests focused attacker attention on mail gateways. Unauthenticated plus root is the worst combination on a device that is internet-reachable by design.

**Recommended actions**

- Patch AsyncOS to the fixed release - check the vendor advisory for the fixed release.
- Confirm whether the earlier Secure Email Gateway issue was also remediated on every appliance, including virtual and standby instances.
- Rotate appliance credentials, API keys and certificates after upgrade, and review for persistence.
- Keep management interfaces off the internet and ship appliance logs to the SIEM with alerts on config changes.

**Legacy / unpatchable gear.** Legacy mail appliances with no available fix must stop terminating inbound SMTP directly: put a supported tier in front, deny direct delivery, and set a replacement date.

**Detection.** Monitor for unexpected processes, root-level activity and new outbound flows from the appliance; retain mail logs for retrospective header analysis.

📄 **[Read the full report at SecurityWeek →](https://www.securityweek.com/cisco-warns-of-another-exploited-secure-email-gateway-vulnerability/)**

#### 🔴 CRITICAL — Attackers exploit Cisco Secure Email Gateway flaw that enables root access (CVE-2026-131530)

*[Help Net Security](https://www.helpnetsecurity.com/2026/12/10/cve-2026-131530-cisco-email-gateway-exploitation/) · 2026-12-10* `KEV`

> Cisco Secure Email Gateway CVE-2026-131530 is being exploited: a specially crafted email run through the appliance executes commands as root.

**Affected:** Cisco Secure Email Gateway, AsyncOS Anti-Spam engine email-header parsing.  
**CVEs:** [CVE-2026-131530](https://nvd.nist.gov/vuln/detail/CVE-2026-131530) **[KEV]**  

**What happened.** Cisco warned that attackers are exploiting CVE-2026-131530, which stems from insufficient protections in the code the AsyncOS Anti-Spam engine uses to parse email headers. Sending a crafted email through the appliance results in command execution as root.

**Why it matters.** Confirms the delivery path precisely: the exploit arrives as ordinary mail flow, so perimeter ACLs and management-plane hardening do not block it. Only the patch does.

**Recommended actions**

- Patch AsyncOS immediately - check the vendor advisory for the fixed release. No configuration change blocks mail-borne exploitation.
- If the patch cannot land at once, apply any vendor-documented Anti-Spam workaround from the advisory and weigh temporarily routing inbound mail through an unaffected tier.
- Hunt for post-exploitation on every appliance that processed external mail during the exposure window.
- Rotate appliance-stored credentials and certificates after patching.

**Legacy / unpatchable gear.** An unsupported appliance cannot be fixed and cannot be protected by ACLs here, because the attack arrives in mail: stop delivering external mail to it directly and put a supported tier in front, then replace it.

**Detection.** Review mail logs for messages with malformed or oversized SMTP headers, and alert on any command execution or new process under the Anti-Spam engine's context.

📄 **[Read the full report at Help Net Security →](https://www.helpnetsecurity.com/2026/12/10/cve-2026-131530-cisco-email-gateway-exploitation/)**

#### ⚪ WATCH — How Cisco doubled down on identity security in 2026

*[Cisco Security Blog](https://blogs.cisco.com/security/cisco-doubles-down-on-identity/) · 2026-12-10* `AI` `AI-defense`

> Cisco published a retrospective on expanding its identity security portfolio during 2026, framed as a response to AI-powered adversaries.

**Affected:** Not a vulnerability. Cisco's identity security portfolio; the post names no specific device or version.  

**What happened.** A Cisco Security blog post states that identity is under attack and that during 2026 Cisco invested in and expanded its identity portfolio to help defend against AI-powered adversaries. The collected entry carries no product names or availability detail beyond that.

**Why it matters.** Background, not action. It matters to network teams only insofar as identity is the control plane for network device administration - the credentials that log into your firewalls and management platforms are the same ones under attack.

**Recommended actions**

- Nothing to patch. If identity is on your roadmap, ask Cisco for the specifics behind this post rather than acting on the blog.
- Independently of the vendor pitch: enforce phishing-resistant MFA on all network device administration and VPN access, and remove shared local admin accounts.
- Centralise network device authentication on TACACS+/RADIUS with per-admin accounts and centralised logging.

**Legacy / unpatchable gear.** Legacy gear that cannot do modern authentication should be administered only through a jump host that can, with full session logging, and kept out of any directly reachable path.

**Detection.** Alert on administrative authentication to network devices that bypasses the central authentication server and falls back to a local account.

**AI angle.** Cisco positions the portfolio expansion as a defence against AI-powered adversaries; the post describes a direction rather than a named capability.

📄 **[Read the full report at Cisco Security Blog →](https://blogs.cisco.com/security/cisco-doubles-down-on-identity/)**

---

## Fortinet

*4 item(s) — 3 critical, 1 high*

### Management platforms

#### 🔴 CRITICAL — Critical Fortinet Flaw Allowing Unauthenticated Code Execution Under Active Exploitation

*[The Hacker News](https://thehackernews.com/2026/12/critical-fortinet-flaw-allowing.html) · 2026-12-10* `KEV`

> Fortinet confirmed in-the-wild exploitation of CVE-2026-147577, an authentication bypass in the FortiManager and FortiAnalyzer administrative interface rated CVSS 9.6.

**Affected:** Fortinet FortiManager and FortiAnalyzer. The advisory does not state the affected or fixed version ranges in this coverage.  
**CVEs:** [CVE-2026-147577](https://nvd.nist.gov/vuln/detail/CVE-2026-147577) **[KEV]**  

**What happened.** An improper authentication weakness (CWE-287) in the administrative interface lets an unauthenticated attacker execute administrative commands via crafted HTTP or HTTPS requests. Fortinet disclosed active exploitation; CVSS 9.6.

**Why it matters.** FortiManager holds the policy and configuration for the FortiGate estate and FortiAnalyzer holds its logs. Unauthenticated administrative command execution means an attacker can rewrite firewall policy fleet-wide and tamper with the record you would use to investigate.

**Recommended actions**

- Confirm the running build against Fortinet's fixed-release table and schedule the upgrade immediately - check the vendor advisory for the fixed release.
- Remove the FortiManager/FortiAnalyzer HTTPS and API interfaces from any untrusted or internet-facing interface; restrict to a management VLAN or out-of-band network with a source ACL.
- Enforce MFA on all FortiManager and FortiAnalyzer administrative accounts and remove shared local admin accounts.
- After patching, rotate local admin credentials, API keys and the certificates and VPN pre-shared keys the platform distributes to managed devices.
- Export and review the configuration and device database for unexpected admin users, scripts, policy-package edits and unscheduled install tasks.
- Compare the configuration currently running on managed FortiGates against your own last known-good backups, not against FortiManager's view of them.

**Legacy / unpatchable gear.** A FortiManager or FortiAnalyzer version past end of support gets no fix: take the management interface entirely off routed networks, reach it only from a dedicated jump host with full session logging, and plan replacement with a budget owner and a date.

**Detection.** Search the appliance web daemon logs for requests to administrative endpoints that carry no valid session, and alert on new admin accounts, new scripts, policy-package changes and install jobs outside change windows. Alert on any inbound connection to the management interface from outside the management VLAN.

📄 **[Read the full report at The Hacker News →](https://thehackernews.com/2026/12/critical-fortinet-flaw-allowing.html)**

#### 🔴 CRITICAL — Fortinet warns of critical FortiManager flaw exploited in attacks

*[BleepingComputer](https://www.bleepingcomputer.com/news/security/fortinet-warns-of-critical-fortimanager-flaw-exploited-in-attacks/) · 2026-12-10* `KEV`

> Fortinet is warning customers that the critical FortiManager and FortiAnalyzer authentication bypass CVE-2026-147577 is being exploited in attacks.

**Affected:** Fortinet FortiManager and FortiAnalyzer; no version detail in this coverage.  
**CVEs:** [CVE-2026-147577](https://nvd.nist.gov/vuln/detail/CVE-2026-147577) **[KEV]**  

**What happened.** Fortinet notified customers of in-the-wild exploitation of CVE-2026-147577, a critical authentication bypass in FortiManager and FortiAnalyzer. This is the same flaw CISA added to KEV on 2026-12-10 with a 2026-12-13 due date.

**Why it matters.** Independent confirmation that the FortiManager bypass is being used now, not theoretically exploitable. Treat the three-day KEV due date as the real deadline for an internet-reachable instance.

**Recommended actions**

- Patch to Fortinet's fixed build as the top priority this cycle - check the vendor advisory for the fixed release.
- Before patching, pull the management interface off any internet-facing or untrusted interface and restrict it with a source ACL.
- Assume compromise for any instance that was reachable: review admins, scripts, policy packages and install logs, then rotate credentials, API keys and distributed certificates and PSKs.
- Verify the running configuration on managed FortiGates against your own backups.

**Legacy / unpatchable gear.** Out-of-support FortiManager/FortiAnalyzer builds will not get the fix: make the management interface reachable only from a dedicated jump host, deny all other access, and set a replacement date and budget owner.

**Detection.** Alert on unauthenticated or anomalous HTTP/HTTPS requests to administrative endpoints, new admin accounts, and install or script jobs outside change windows.

📄 **[Read the full report at BleepingComputer →](https://www.bleepingcomputer.com/news/security/fortinet-warns-of-critical-fortimanager-flaw-exploited-in-attacks/)**

#### 🔴 CRITICAL — Fortinet Warns of Exploited FortiManager Vulnerability

*[SecurityWeek](https://www.securityweek.com/fortinet-warns-of-exploited-fortimanager-vulnerability/) · 2026-12-10* `KEV`

> The exploited FortiManager flaw CVE-2026-147577 is a critical improper-authentication issue reachable through crafted HTTP or HTTPS requests.

**Affected:** Fortinet FortiManager and FortiAnalyzer; no version detail in this coverage.  
**CVEs:** [CVE-2026-147577](https://nvd.nist.gov/vuln/detail/CVE-2026-147577) **[KEV]**  

**What happened.** SecurityWeek confirms Fortinet's warning on CVE-2026-147577, a critical-severity improper authentication flaw exploitable via crafted HTTP or HTTPS requests.

**Why it matters.** The exploitation vector is plain HTTP(S) to the administrative service, which means any instance with that service reachable from an untrusted network is directly attackable with no precondition.

**Recommended actions**

- Treat HTTP/HTTPS reachability as the exposure metric: scan your own address space for FortiManager and FortiAnalyzer administrative services and close what you find.
- Apply Fortinet's fixed release - check the vendor advisory for the fixed release.
- Rotate credentials, API keys and distributed certificates and PSKs after upgrading.
- Review the appliance for unexpected admins, scripts and policy changes.

**Legacy / unpatchable gear.** For builds with no fix, restrict administrative reachability to a single jump host, log all sessions, and document the accepted risk with a replacement date.

**Detection.** Alert on administrative API or UI requests that succeed without a preceding authentication event, and on config changes with no change record.

📄 **[Read the full report at SecurityWeek →](https://www.securityweek.com/fortinet-warns-of-exploited-fortimanager-vulnerability/)**

### Other

#### 🟠 HIGH — Out-of-bound write

*[Fortinet PSIRT](https://fortiguard.fortinet.com/psirt/cvrf/FG-IR-26-281) · 2026-12-10* `vendor-advisory`

> A Fortinet PSIRT advisory describes an unauthenticated out-of-bounds write in FortiMail, FortiVoice, FortiRecorder and FortiNDR allowing code execution over HTTP.

**Affected:** FortiMail, FortiVoice, FortiRecorder and FortiNDR. Advisory FG-IR-26-281, CVSSv3 7.7, revised 2026-12-10. No CVE ID or version table appears in the collected entry.  

**What happened.** Fortinet published an out-of-bounds write vulnerability (CWE-787) affecting FortiMail, FortiVoice, FortiRecorder and FortiNDR that may allow an unauthenticated attacker to execute arbitrary code or commands via crafted HTTP requests.

**Why it matters.** Unauthenticated code execution over HTTP against four appliance families at once, including FortiNDR - a detection platform whose compromise blinds you - and FortiMail, which is typically internet-facing.

**Recommended actions**

- Read FG-IR-26-281 for the affected and fixed version tables for each product family - check the vendor advisory for the fixed release.
- Inventory FortiMail, FortiVoice, FortiRecorder and FortiNDR instances, including virtual appliances, and record running versions.
- Remove the HTTP/HTTPS administrative interfaces of all four from internet exposure and restrict them to the management VLAN; the FortiMail SMTP listener can stay public, its web UI cannot.
- After upgrading, rotate admin credentials, API keys and certificates on each appliance.
- Review configurations for unexpected admin accounts and modified policies.

**Legacy / unpatchable gear.** Versions outside the supported range in FG-IR-26-281 get no fix: take their web interfaces entirely off routed networks, reach them only from a jump host, and plan replacement.

**Detection.** Alert on crafted or malformed HTTP requests to these appliances' web services, on web-service crashes or restarts, and on new outbound connections from the appliances.

📄 **[Read the full report at Fortinet PSIRT →](https://fortiguard.fortinet.com/psirt/cvrf/FG-IR-26-281)**

---

## Palo Alto Networks

*3 item(s) — 2 critical, 1 medium*

### Firewalls

#### 🔴 CRITICAL — Palo Alto Networks Warns of Exploited PAN-OS SAML Flaw That Can Disrupt Firewalls

*[The Hacker News](https://thehackernews.com/2026/12/palo-alto-networks-warns-of-exploited.html) · 2026-12-10* `KEV`

> An improper signature-validation flaw in PAN-OS SAML authentication, CVE-2026-0342 (CVSS 8.3), is being exploited in the wild and can disrupt firewalls.

**Affected:** Palo Alto Networks PAN-OS, SAML authentication feature. Affected and fixed versions are not stated in this coverage.  
**CVEs:** [CVE-2026-0342](https://nvd.nist.gov/vuln/detail/CVE-2026-0342) **[KEV]**  

**What happened.** Palo Alto Networks disclosed active exploitation of CVE-2026-0342, an improper verification of cryptographic signature in the SAML authentication feature. Per CISA's KEV entry, an unauthenticated attacker can cause denial of service or make the firewall issue unauthorized requests to internal services. KEV added 2026-12-10, due 2026-12-24.

**Why it matters.** SAML authentication is normally exposed on the interface that terminates GlobalProtect or administrative logins, so the attack surface is internet-facing. The outcome is either the firewall dropping out of service or the firewall itself being used as a request proxy into internal networks.

**Recommended actions**

- Identify every firewall with SAML authentication configured for GlobalProtect or admin access and check the running PAN-OS version against the fixed-release table - check the vendor advisory for the fixed release.
- Schedule the upgrade in the change window, HA pair secondary first, and verify session sync before failing over.
- Until patched, restrict which sources can reach the SAML-facing portal and the management plane; move administrative access to a management VLAN or out-of-band network.
- Enforce MFA on administrative and VPN accounts and remove shared local admin accounts.
- After patching, rotate local admin credentials, API keys, SAML signing certificates and VPN pre-shared keys.
- Review the configuration for unexpected admin users, modified authentication profiles and new static routes.

**Legacy / unpatchable gear.** PAN-OS releases past end of support will not be fixed: disable SAML authentication on them and fall back to an authentication profile that is not affected, keep the device off any internet-facing role, and set a replacement date.

**Detection.** Alert on repeated SAML authentication failures or malformed SAML assertions in the PAN-OS authentication log, on unexplained dataplane or management-plane restarts, and on outbound HTTP requests originating from the firewall's management interface to internal services it has no business reaching.

📄 **[Read the full report at The Hacker News →](https://thehackernews.com/2026/12/palo-alto-networks-warns-of-exploited.html)**

#### 🔴 CRITICAL — CVE-2026-0342 PAN-OS: Improper Signature Validation Vulnerability (Severity: HIGH)

*[Palo Alto Networks PSIRT](https://security.paloaltonetworks.com/CVE-2026-0342) · 2026-12-10* `KEV` `vendor-advisory`

> The Palo Alto Networks PSIRT advisory for CVE-2026-0342 confirms an improper signature-validation vulnerability in PAN-OS, rated high and now KEV-listed.

**Affected:** Palo Alto Networks PAN-OS SAML authentication. The PSIRT entry as collected carries no version table.  
**CVEs:** [CVE-2026-0342](https://nvd.nist.gov/vuln/detail/CVE-2026-0342) **[KEV]**  

**What happened.** Palo Alto Networks published the vendor advisory for CVE-2026-0342, improper signature validation, severity HIGH. CISA added the CVE to KEV on 2026-12-10 with a due date of 2026-12-24, citing unauthenticated denial of service or the firewall making unauthorized requests to internal services.

**Why it matters.** This is the authoritative source for affected and fixed versions for the exploited PAN-OS flaw in this cycle - use it rather than the news coverage, which states no builds.

**Recommended actions**

- Open the advisory at security.paloaltonetworks.com/CVE-2026-0342 and take the affected/fixed version table from there - check the vendor advisory for the fixed release.
- Apply any vendor-documented workaround or mitigation for SAML authentication if the upgrade cannot land before the KEV due date of 2026-12-24.
- Patch HA pairs secondary first and verify configuration and session sync afterwards.
- Rotate SAML signing certificates and admin credentials after the upgrade.

**Legacy / unpatchable gear.** If the running PAN-OS train has no fixed build available, switch the affected portals off SAML authentication as a stopgap, deny inbound access from untrusted zones, and schedule the platform upgrade.

**Detection.** Monitor for malformed SAML assertions, unexpected authentication-process restarts, and outbound requests from the firewall to internal services.

📄 **[Read the full report at Palo Alto Networks PSIRT →](https://security.paloaltonetworks.com/CVE-2026-0342)**

#### 🟡 MEDIUM — CVE-2026-0343 PAN-OS: Authenticated Remote Code Execution (RCE) (Severity: MEDIUM)

*[Palo Alto Networks PSIRT](https://security.paloaltonetworks.com/CVE-2026-0343) · 2026-12-10* `vendor-advisory`

> Palo Alto Networks published CVE-2026-0343, an authenticated remote code execution issue in PAN-OS rated medium severity.

**Affected:** Palo Alto Networks PAN-OS. The PSIRT entry in this feed carries no version detail or description text.  
**CVEs:** [CVE-2026-0343](https://nvd.nist.gov/vuln/detail/CVE-2026-0343)  

**What happened.** A PSIRT advisory for CVE-2026-0343 describes authenticated remote code execution in PAN-OS, severity MEDIUM. No further detail is present in the collected source.

**Why it matters.** Authentication is required, so this is second in line behind CVE-2026-0342 in the same release. It still matters as a privilege path: an administrator with limited rights, or an attacker holding stolen admin credentials, gets code execution on the firewall.

**Recommended actions**

- Fold this into the same PAN-OS upgrade you are already scheduling for CVE-2026-0342 and confirm the fixed build covers both - check the vendor advisory for the fixed release.
- Read the advisory at security.paloaltonetworks.com/CVE-2026-0343 for the affected version table before committing the change window.
- Reduce who can authenticate at all: management plane on a management VLAN only, MFA on every admin account, no shared local admin accounts.
- Review admin role assignments and remove standing full-access roles that are not needed.

**Legacy / unpatchable gear.** On unsupported PAN-OS versions, compensate by cutting administrative reachability to a single jump host with session recording, and treat the device as a high-risk asset until replaced.

**Detection.** Alert on administrative logins from unexpected sources and on commands or configuration pushes that do not match a change record.

📄 **[Read the full report at Palo Alto Networks PSIRT →](https://security.paloaltonetworks.com/CVE-2026-0343)**

---

## Multiple

*2 item(s) — 2 critical*

### Management platforms

#### 🔴 CRITICAL — CISA Adds Four Known Exploited Vulnerabilities to Catalog

*[CISA Advisories](https://www.cisa.gov/news-events/alerts/2026/12/10/cisa-adds-four-known-exploited-vulnerabilities-catalog) · 2026-12-10* `KEV`

> CISA added four actively exploited flaws to KEV, including Palo Alto PAN-OS CVE-2026-0342 and Fortinet FortiManager/FortiAnalyzer CVE-2026-147577.

**Affected:** Palo Alto Networks PAN-OS (CVE-2026-0342), Fortinet FortiAnalyzer and FortiManager (CVE-2026-147577); the other two entries are Microsoft Windows IIS (CVE-2026-105519) and JetBrains TeamCity (CVE-2026-136858), outside the network-device estate.  
**CVEs:** [CVE-2026-0342](https://nvd.nist.gov/vuln/detail/CVE-2026-0342) **[KEV]**, [CVE-2026-105519](https://nvd.nist.gov/vuln/detail/CVE-2026-105519) **[KEV]**, [CVE-2026-136858](https://nvd.nist.gov/vuln/detail/CVE-2026-136858) **[KEV]**, [CVE-2026-147577](https://nvd.nist.gov/vuln/detail/CVE-2026-147577) **[KEV]**  

**What happened.** CISA added four vulnerabilities to the Known Exploited Vulnerabilities catalog on 2026-12-10 based on evidence of active exploitation. Two affect network infrastructure: the PAN-OS SAML signature-validation flaw (remediation due 2026-12-24) and the FortiManager/FortiAnalyzer improper authentication flaw (due 2026-12-13). BOD 26-04 sets the vulnerability-management requirement for FCEB agencies.

**Why it matters.** KEV listing is confirmation that someone is already using these against real deployments. The two network entries are a firewall platform and a firewall management platform - the second of which configures and logs the first.

**Recommended actions**

- Query your asset inventory for PAN-OS, FortiManager and FortiAnalyzer instances and record the running version for each.
- Apply the vendor fixed release from each advisory - check the vendor advisory for the fixed release; neither CISA nor the news coverage states a build.
- Where a maintenance window is not available yet, cut exposure instead: management and SAML-facing interfaces off the internet, management-plane ACLs, MFA on all admin access.
- Record the decision (patched / mitigated / accepted risk) against each device group in the change record, and track against the 2026-12-13 and 2026-12-24 KEV due dates even if you are not an FCEB agency.

**Legacy / unpatchable gear.** Unsupported PAN-OS or FortiManager versions past end of support will not receive these fixes: isolate the management interface behind a supported inspecting firewall, allow access only from a dedicated jump host, and set a replacement or upgrade date with a budget owner.

**Detection.** Alert on any successful administrative authentication to PAN-OS, FortiManager or FortiAnalyzer from a source outside the management network, and on configuration or firmware changes with no matching change record.

📄 **[Read the full report at CISA Advisories →](https://www.cisa.gov/news-events/alerts/2026/12/10/cisa-adds-four-known-exploited-vulnerabilities-catalog)**

#### 🔴 CRITICAL — Fortinet, F5 and Palo Alto Networks confirm attacks on their products

*[Help Net Security](https://www.helpnetsecurity.com/2026/12/10/fortinet-f5-palo-alto-attacks-confirmed/) · 2026-12-10* `KEV` `AI` `AI-defense`

> Fortinet, F5 and Palo Alto Networks all confirmed in-the-wild attacks on their products in the same week: FortiManager, BIG-IP APM and AI Guardrails, and PAN-OS.

**Affected:** Fortinet FortiManager and FortiAnalyzer (CVE-2026-147577), F5 BIG-IP APM and F5 AI Guardrails, Palo Alto Networks PAN-OS (improper signature validation).  
**CVEs:** [CVE-2026-147577](https://nvd.nist.gov/vuln/detail/CVE-2026-147577) **[KEV]**  

**What happened.** Help Net Security collates three separate vendor confirmations of active exploitation in the same window: Fortinet on CVE-2026-147577 in FortiManager, F5 on BIG-IP APM and AI Guardrails being under attack, and Palo Alto Networks on attempts against an improper signature validation flaw in PAN-OS.

**Why it matters.** Three major network-security vendors confirming exploitation on the same day means the whole perimeter tier is in play at once, and the network team cannot sequence these one per month. Prioritise by exposure and blast radius: management platform first, then remote-access terminators, then everything else.

**Recommended actions**

- Build one combined worklist across all three vendors sorted by internet exposure and blast radius, with FortiManager/FortiAnalyzer first.
- Take fixed releases from each vendor's own advisory - check the vendor advisory for the fixed release in every case; this coverage names no builds.
- Cut exposure in parallel with patching: management interfaces off the internet, management-plane ACLs, MFA on all admin and VPN access.
- Rotate admin credentials, API tokens and certificates on each affected platform after upgrade, and revoke active remote-access sessions on BIG-IP APM.
- Record patched / mitigated / accepted risk per device group against the KEV due dates in this cycle (2026-12-13 for CVE-2026-147577, 2026-12-23 for CVE-2026-144435, 2026-12-24 for CVE-2026-0342).

**Legacy / unpatchable gear.** Any of these platforms running past end of support will not appear in the fixed-release tables: isolate each behind a supported inspecting firewall, remove direct management reachability, monitor as high-risk assets with NetFlow baselining, and set replacement dates with a budget owner.

**Detection.** Alert across all three estates on administrative authentication from outside the management network, configuration and firmware changes without a change record, and new outbound flows originating from the appliances themselves.

**AI angle.** One of the three confirmed-exploited products is F5's own AI security tier, AI Guardrails - AI-inspection appliances are now patched on the same urgency clock as firewalls.

📄 **[Read the full report at Help Net Security →](https://www.helpnetsecurity.com/2026/12/10/fortinet-f5-palo-alto-attacks-confirmed/)**

---

## F5

*2 item(s) — 2 high*

### Load balancers

#### 🟠 HIGH — F5 Patches Exploited BIG-IP APM, AI Security Vulnerabilities

*[SecurityWeek](https://www.securityweek.com/f5-patches-exploited-big-ip-apm-ai-security-vulnerabilities/) · 2026-12-10* `AI`

> F5 shipped patches for exploited flaws in BIG-IP APM and in its AI Guardrails and AI Red Team products, leading to remote code execution or server-side request forgery.

**Affected:** F5 BIG-IP Access Policy Manager, F5 AI Guardrails, F5 AI Red Team. Fixed versions are not stated in this coverage.  

**What happened.** SecurityWeek reports F5 patched security defects in BIG-IP APM and its AI security products that can lead to remote code execution or SSRF, and that they have been exploited. The SSRF is CVE-2026-144435 per the related items in this cycle; the BIG-IP APM RCE is not assigned a CVE in this coverage.

**Why it matters.** BIG-IP APM terminates remote access for many enterprises, so an RCE there is a perimeter compromise with access to session material. The AI Guardrails SSRF shows the AI-inspection tier is now part of the attack surface you have to segment.

**Recommended actions**

- Apply the F5 hotfix to all units in each device group and verify configuration sync afterwards - check the vendor advisory for the fixed release and the exact affected version ranges.
- Remove TMUI and any administrative interface on BIG-IP, AI Guardrails and AI Red Team from public exposure entirely.
- Rotate device certificates, admin credentials and API tokens after patching, and terminate active APM sessions and revoke session tokens.
- Review iRules, access policies and virtual-server configuration for unauthorized changes.
- Constrain egress from the AI Guardrails and AI Red Team hosts so they cannot reach arbitrary internal services even if SSRF is triggered.

**Legacy / unpatchable gear.** BIG-IP versions past end of technical support receive no hotfix: take the management interface off routed networks, front the virtual servers with a supported inspecting device, and schedule migration.

**Detection.** Alert on new or modified iRules and access policies, administrative logins from outside the management network, and outbound HTTP requests from BIG-IP or the AI security hosts toward internal addresses they do not normally contact.

**AI angle.** The exploited SSRF is in F5's own AI security products, AI Guardrails and AI Red Team - the control that inspects AI traffic sits inside the trust boundary and can be made to issue internal requests.

📄 **[Read the full report at SecurityWeek →](https://www.securityweek.com/f5-patches-exploited-big-ip-apm-ai-security-vulnerabilities/)**

#### 🟠 HIGH — F5 Warns of Two Actively Exploited Flaws, Including Critical BIG-IP RCE Vulnerability

*[The Hacker News](https://thehackernews.com/2026/12/f5-warns-of-two-actively-exploited.html) · 2026-12-10* `KEV` `AI` `AI-defense`

> F5 confirmed active exploitation of two flaws, including a critical BIG-IP RCE and CVE-2026-144435, an SSRF in the F5 AI Guardrails and AI Red Team web interface.

**Affected:** F5 BIG-IP Access Policy Manager (APM), F5 AI Guardrails and F5 AI Red Team. CVE-2026-144435 carries CVSS v3 6.5 / CVSS v4 8.5 and affects the Web Interface of AI Guardrails and AI Red Team. KEV added 2026-12-09, due 2026-12-23. No fixed versions are stated in this coverage.  
**CVEs:** [CVE-2026-144435](https://nvd.nist.gov/vuln/detail/CVE-2026-144435) **[KEV]**  

**What happened.** F5 said on Wednesday that two vulnerabilities affecting BIG-IP APM, AI Guardrails and AI Red Team are under active exploitation. CVE-2026-144435 is a server-side request forgery reachable when the non-default CAI_MODERATOR_ALLOW_WORKFLOW_PRIVATE_URL configuration is set; per CISA, an authenticated attacker with high-level administrative access can make the system send HTTP requests to services on the local network. The second flaw is a critical RCE in BIG-IP APM.

**Why it matters.** BIG-IP APM is a remote-access terminator, so the RCE is a perimeter problem with session material behind it. The SSRF is lower severity in isolation - it needs high-privilege authentication and a non-default setting - but it demonstrates that AI guardrail appliances deployed inside the trust boundary can be turned into internal request proxies.

**Recommended actions**

- Patch BIG-IP APM across every unit in the device group and verify config sync - check the vendor advisory for the fixed release.
- Check whether CAI_MODERATOR_ALLOW_WORKFLOW_PRIVATE_URL is enabled on any AI Guardrails or AI Red Team deployment; if it is and is not required, disable it and record why it was on.
- Patch AI Guardrails and AI Red Team to the fixed release and track the 2026-12-23 KEV due date.
- Remove TMUI and the AI Guardrails/AI Red Team web interfaces from internet exposure; restrict to the management network.
- Terminate active APM sessions, revoke session tokens, and rotate device certificates, admin credentials and API tokens after patching.
- Apply an egress policy to the AI Guardrails and AI Red Team hosts so they can only reach the specific internal services they need.
- Audit which accounts hold high-level administrative access on the AI products and cut the list down.

**Legacy / unpatchable gear.** BIG-IP versions past end of technical support get no hotfix for the APM RCE: pull the management interface onto an out-of-band network, front affected virtual servers with a supported inspecting device, deny inbound access from untrusted zones, and set a migration date.

**Detection.** Alert on outbound HTTP requests from AI Guardrails or AI Red Team hosts to internal addresses outside their normal pattern, on administrative logins to those interfaces, and on changes to the CAI_MODERATOR_ALLOW_WORKFLOW_PRIVATE_URL setting. On BIG-IP, alert on new or modified iRules and access policies and on TMUI access from outside the management network.

**AI angle.** This is a vulnerability in an AI security product itself: the guardrail appliance meant to police AI traffic was the exploited component, and its placement inside the network made SSRF useful to an attacker.

📄 **[Read the full report at The Hacker News →](https://thehackernews.com/2026/12/f5-warns-of-two-actively-exploited.html)**

---

## Arista

*1 item(s) — 1 high*

### Firewalls

#### 🟠 HIGH — ZDI-26-1250: Arista NG Firewall upload Command Injection Remote Code Execution Vulnerability

*[Zero Day Initiative](http://www.zerodayinitiative.com/advisories/ZDI-26-1250/) · 2026-12-10* 

> ZDI disclosed CVE-2026-136817, an authenticated command injection in the Arista NG Firewall upload function that allows remote code execution.

**Affected:** Arista NG Firewall. ZDI CVSS 7.2. The advisory as collected does not name affected or fixed versions.  
**CVEs:** [CVE-2026-136817](https://nvd.nist.gov/vuln/detail/CVE-2026-136817)  

**What happened.** ZDI-26-1250 describes a command-injection flaw in the upload functionality of Arista NG Firewall that lets a remote attacker execute arbitrary code on affected installations. Authentication is required.

**Why it matters.** Authenticated command injection on a firewall is a straight path from any admin-level foothold, including stolen or reused credentials, to code execution on the device that enforces your perimeter policy.

**Recommended actions**

- Check the Arista advisory for the fixed release matching CVE-2026-136817 and schedule the upgrade - check the vendor advisory for the fixed release; ZDI publishes no build numbers.
- Restrict the NG Firewall administrative interface to the management VLAN or out-of-band network and remove any internet exposure.
- Enforce MFA on the admin console and remove shared local admin accounts, since exploitation requires credentials.
- Audit admin accounts and roles, and rotate admin credentials and API keys.
- Review the configuration for unexpected admin users, scripts and modified upload or reporting settings.

**Legacy / unpatchable gear.** An NG Firewall build with no fix available should be restricted to administration from a single hardened jump host with session logging, with a documented accepted risk and a replacement date.

**Detection.** Alert on use of the upload functionality in the admin UI, on any process spawned by the web administration service, and on new outbound connections from the firewall.

📄 **[Read the full report at Zero Day Initiative →](http://www.zerodayinitiative.com/advisories/ZDI-26-1250/)**

---

## Check Point

*2 item(s) — 1 medium, 1 watch*

### Firewalls

#### 🟡 MEDIUM — Check Point Research observed mass exploitation attempts of NemesIIS (CVE-2026-142748) impacting 11% of organizations worldwide

*[Check Point Blog](https://blog.checkpoint.com/security/check-point-research-observed-mass-exploitation-attempts-of-nemesiis-cve-2026-142748/) · 2026-12-10* `KEV`

> Check Point reported over 625,000 exploitation attempts in 30 hours against the ASP.NET/IIS NemesIIS flaw CVE-2026-142748 and says its gateway IPS and WAF block them.

**Affected:** The vulnerability itself is in classic ASP.NET on .NET Framework hosted on Microsoft IIS, not in network gear. The network-device relevance is the Check Point Security Gateway IPS and WAF protections that detect the traffic.  
**CVEs:** [CVE-2026-142748](https://nvd.nist.gov/vuln/detail/CVE-2026-142748) **[KEV]**  

**What happened.** On 2026-12-09 Check Point Research observed widespread exploitation attempts against NemesIIS (CVE-2026-142748), more than 625,000 attempts in the first 30 hours, which it says touched 11% of organizations worldwide. Check Point states its WAF preemptively blocked attempts and that IPS protections have been released; gateways with IPS enabled are protected.

**Why it matters.** This one lands on the network team as a detection and virtual-patching job rather than a device upgrade. The IIS hosts behind your perimeter are the target, and your gateway is the fastest place to buy time before the application owners patch. CVE-2026-142748 is on KEV with ransomware use recorded as known.

**Recommended actions**

- Verify IPS is enabled and in prevent mode on the gateways in front of any IIS or ASP.NET estate, and confirm the signature set is current.
- Confirm the protection for CVE-2026-142748 is active rather than detect-only, and check it is not excluded by an exception on those policy layers.
- Inventory which internal IIS hosts are reachable from the internet through the gateway and hand the list to the application owners for patching - gateway blocking is a stopgap, not a fix.
- Pull the last 72 hours of IPS logs for this protection to see whether any attempt reached a host before the signature was live.

**Legacy / unpatchable gear.** Gateways too old to receive current IPS signatures cannot virtually patch this: put the IIS hosts behind a supported inspecting gateway or a reverse proxy that can, and deny inbound access from untrusted zones in the meantime.

**Detection.** Alert on IPS hits for the CVE-2026-142748 protection, and correlate any 'detect' (non-blocked) hit with the destination host's own web logs for a successful request on the same path.

📄 **[Read the full report at Check Point Blog →](https://blog.checkpoint.com/security/check-point-research-observed-mass-exploitation-attempts-of-nemesiis-cve-2026-142748/)**

### Other

#### ⚪ WATCH — Zero Trust Is Not Enough for AI Security: How Agents Fail Together

*[Check Point Blog](https://blog.checkpoint.com/security/zero-trust-is-not-enough-for-ai-security-how-agents-fail-together/) · 2026-12-10* `AI` `AI-defense`

> Check Point Research argues zero trust is insufficient for multi-agent AI systems and publishes a GSF-Risk Framework covering ten failure modes between cooperating agents.

**Affected:** Not a vulnerability. Applies to multi-agent AI deployments, including any that touch network operations.  

**What happened.** Check Point Research published research arguing that securing individual AI agents does not make a system of cooperating agents safe: authorized agents can share inaccurate information, influence one another, and make decisions that compound into larger failures. It identifies ten failure modes that arise from agent interactions without an attacker or compromised identity, and introduces the GSF-Risk Framework for security teams to locate where such failures originate.

**Why it matters.** Relevant if you are putting AIOps or agent tooling anywhere near network configuration. The claim that failures emerge from agent interaction without any attacker is the part that affects change control: an authorized agent chain can push a bad config with every credential check passing.

**Recommended actions**

- No device action. If you run or plan multi-agent tooling against network infrastructure, read the framework before granting it write access.
- Treat any AI or agent integration on network devices as a privileged admin path: scoped read-only credentials, no unattended configuration writes, full audit trail.
- Require human approval between an agent's recommendation and any configuration commit on firewalls, routers or management platforms.
- Test AI-facing management surfaces for prompt injection from attacker-controlled data such as device logs, hostnames and ticket text.

**Legacy / unpatchable gear.** Do not connect agent tooling to end-of-life devices at all - there is no fix path if the integration misbehaves, so keep them under manual administration from a dedicated jump host.

**Detection.** Log every configuration change made by or on behalf of an automation or agent identity, and alert when such an identity commits a change outside an approved window.

**AI angle.** Vendor research on emergent failure modes in multi-agent systems, with a published framework for assessing them - directly applicable to agent-driven network operations.

📄 **[Read the full report at Check Point Blog →](https://blog.checkpoint.com/security/zero-trust-is-not-enough-for-ai-security-how-agents-fail-together/)**

---

## 🛡️ Vendor AI defences introduced

AI capabilities the vendors shipped this cycle - the answer side of the AI story.

### Check Point

**GSF-Risk Framework** — A framework from Check Point Research for understanding where failures in multi-agent AI systems originate, published alongside ten identified failure modes that emerge from interactions between authorized agents without an attacker or compromised identity.

- *Defends against:* Emergent failure in systems of cooperating AI agents - agents sharing inaccurate information, influencing one another, or compounding decisions into larger failures.
- *Availability:* described-only
- *Worth evaluating if:* You are designing or reviewing AIOps or multi-agent automation that touches network configuration, and need a structured way to assess failure modes before granting those agents write access.
- 📄 [Read the announcement at Check Point Blog →](https://blog.checkpoint.com/security/zero-trust-is-not-enough-for-ai-security-how-agents-fail-together/)

### Cisco

**Cisco identity portfolio (2026 expansion)** — Cisco states it invested in and expanded its identity portfolio during 2026 to help defend against AI-powered adversaries. The source names no individual product, capability or date.

- *Defends against:* AI-powered attacks on identity, which Cisco describes as under attack.
- *Availability:* described-only
- *Worth evaluating if:* You are reviewing identity controls for network device administration and remote access, and want the vendor's current direction before a renewal conversation. There is nothing concrete to evaluate from this post alone - ask for product specifics.
- 📄 [Read the announcement at Cisco Security Blog →](https://blogs.cisco.com/security/cisco-doubles-down-on-identity/)

### F5

**F5 AI Guardrails and F5 AI Red Team** — F5's AI security products, which the source describes through their web interface and a CAI_MODERATOR_ALLOW_WORKFLOW_PRIVATE_URL configuration option governing whether workflows may reach private URLs. The source covers them only as the subject of CVE-2026-144435, an actively exploited SSRF.

- *Defends against:* AI-era application risk - guardrailing and adversarially testing AI systems. In this cycle the products are themselves the exploited surface.
- *Availability:* Shipping and deployed; the source states active exploitation but no release or availability date.
- *Worth evaluating if:* You already run F5 AI Guardrails or AI Red Team - patch and audit the non-default setting before anything else. Teams considering an AI guardrail tier should note it needs management-platform-grade segmentation and egress control, because a compromise of the guardrail reaches the internal network.
- 📄 [Read the announcement at The Hacker News →](https://thehackernews.com/2026/12/f5-warns-of-two-actively-exploited.html)

---

## 🧠 AI & network devices — An AI guardrail appliance becomes the attack surface: CVE-2026-144435 in F5 AI Guardrails

F5 disclosed active exploitation of CVE-2026-144435, a server-side request forgery in the web interface of F5 AI Guardrails and F5 AI Red Team. Exploitation needs the non-default CAI_MODERATOR_ALLOW_WORKFLOW_PRIVATE_URL setting enabled and an authenticated attacker with high-level administrative access; the result is HTTP requests issued by the appliance to services on the local network. It was added to KEV on 2026-12-09 with a 2026-12-23 due date, and F5 patched it alongside an actively exploited BIG-IP APM RCE.

The lesson for network teams is placement, not AI. The control that inspects AI traffic sits inside the trust boundary and can be made to speak to internal services on an attacker's behalf, which is the same failure mode as an SSRF in any management appliance. Guardrail and AI-inspection boxes need the segmentation and egress policy you already apply to a management platform.

Separately, Cisco's advance notification for its 2026-12-16 ASA and FTD advisories points at its own published approach to what it calls AI-accelerated vulnerability discovery - the vendor is restructuring disclosure cadence around faster bug discovery. Plan patch windows for internet-facing network devices on that assumption.

**Vendors with an AI angle in this edition:** Check Point, Cisco, F5, Multiple

**Preventing it on current systems**

- Treat AI guardrail, AI red-team and AIOps appliances as management-platform assets: management VLAN only, no internet exposure, MFA on the admin console, and a restrictive egress policy so the appliance cannot reach arbitrary internal services.
- Audit non-default configuration flags on AI-security appliances - CVE-2026-144435 is only reachable with CAI_MODERATOR_ALLOW_WORKFLOW_PRIVATE_URL enabled; confirm whether anyone turned it on and why.
- Scope credentials given to any AI or agent integration on network gear to read-only, forbid unattended configuration writes, and keep a full audit trail of what the integration did.
- Test AI-facing management surfaces for prompt injection from attacker-controlled data (device logs, hostnames, ticket text) before letting an agent act on them.
- Shorten the patch SLA for internet-facing network devices to days: exploit development and mass scanning now move faster than a monthly change window, as this cycle's four confirmed-exploited flaws show.

**Preventing it on legacy / end-of-life systems**

- Gear that cannot be patched must not sit in the path of AI-driven management traffic: keep legacy appliances behind a supported inspecting firewall and deny inbound access from untrusted zones.
- Do not connect AI assistants, AIOps platforms or agent connectors to end-of-life devices - there is no fix path if the integration is abused, so manage them by hand from a dedicated jump host with full session logging.
- Baseline NetFlow for unsupported devices and alert on any new outbound flow; for legacy kit, anomaly detection is the only control left.
- Require callback verification for out-of-band requests to change firewall or VPN configuration, which is the cheapest defence against AI-assisted social engineering of the network team.

---

<!--index
{
 "url": "/2026/12/10/network-security-digest/",
 "date": "2026-12-10",
 "entries": [
  {
   "title": "CISA Adds Four Known Exploited Vulnerabilities to Catalog",
   "link": "https://www.cisa.gov/news-events/alerts/2026/12/10/cisa-adds-four-known-exploited-vulnerabilities-catalog",
   "source": "CISA Advisories",
   "relevance": "critical",
   "device_types": [
    "management-platform",
    "firewall"
   ],
   "vendors": [
    "Multiple"
   ],
   "cves": [
    "CVE-2026-0342",
    "CVE-2026-105519",
    "CVE-2026-136858",
    "CVE-2026-147577"
   ],
   "kev": true,
   "ai": false,
   "ai_angle": "",
   "summary": "CISA added four actively exploited flaws to KEV, including Palo Alto PAN-OS CVE-2026-0342 and Fortinet FortiManager/FortiAnalyzer CVE-2026-147577.",
   "ai_defense": false,
   "defense": null
  },
  {
   "title": "Critical Fortinet Flaw Allowing Unauthenticated Code Execution Under Active Exploitation",
   "link": "https://thehackernews.com/2026/12/critical-fortinet-flaw-allowing.html",
   "source": "The Hacker News",
   "relevance": "critical",
   "device_types": [
    "management-platform"
   ],
   "vendors": [
    "Fortinet"
   ],
   "cves": [
    "CVE-2026-147577"
   ],
   "kev": true,
   "ai": false,
   "ai_angle": "",
   "summary": "Fortinet confirmed in-the-wild exploitation of CVE-2026-147577, an authentication bypass in the FortiManager and FortiAnalyzer administrative interface rated CVSS 9.6.",
   "ai_defense": false,
   "defense": null
  },
  {
   "title": "Palo Alto Networks Warns of Exploited PAN-OS SAML Flaw That Can Disrupt Firewalls",
   "link": "https://thehackernews.com/2026/12/palo-alto-networks-warns-of-exploited.html",
   "source": "The Hacker News",
   "relevance": "critical",
   "device_types": [
    "firewall"
   ],
   "vendors": [
    "Palo Alto Networks"
   ],
   "cves": [
    "CVE-2026-0342"
   ],
   "kev": true,
   "ai": false,
   "ai_angle": "",
   "summary": "An improper signature-validation flaw in PAN-OS SAML authentication, CVE-2026-0342 (CVSS 8.3), is being exploited in the wild and can disrupt firewalls.",
   "ai_defense": false,
   "defense": null
  },
  {
   "title": "Hackers Exploit Cisco Secure Email Gateway Flaw That Can Grant Full Root Access",
   "link": "https://thehackernews.com/2026/12/hackers-exploit-cisco-secure-email.html",
   "source": "The Hacker News",
   "relevance": "critical",
   "device_types": [
    "other"
   ],
   "vendors": [
    "Cisco"
   ],
   "cves": [
    "CVE-2026-131530"
   ],
   "kev": true,
   "ai": false,
   "ai_angle": "",
   "summary": "Attackers are exploiting CVE-2026-131530 in Cisco Secure Email Gateway, where a crafted email header reaches the Anti-Spam engine and yields root command execution.",
   "ai_defense": false,
   "defense": null
  },
  {
   "title": "CVE-2026-0342 PAN-OS: Improper Signature Validation Vulnerability (Severity: HIGH)",
   "link": "https://security.paloaltonetworks.com/CVE-2026-0342",
   "source": "Palo Alto Networks PSIRT",
   "relevance": "critical",
   "device_types": [
    "firewall"
   ],
   "vendors": [
    "Palo Alto Networks"
   ],
   "cves": [
    "CVE-2026-0342"
   ],
   "kev": true,
   "ai": false,
   "ai_angle": "",
   "summary": "The Palo Alto Networks PSIRT advisory for CVE-2026-0342 confirms an improper signature-validation vulnerability in PAN-OS, rated high and now KEV-listed.",
   "ai_defense": false,
   "defense": null
  },
  {
   "title": "Fortinet warns of critical FortiManager flaw exploited in attacks",
   "link": "https://www.bleepingcomputer.com/news/security/fortinet-warns-of-critical-fortimanager-flaw-exploited-in-attacks/",
   "source": "BleepingComputer",
   "relevance": "critical",
   "device_types": [
    "management-platform"
   ],
   "vendors": [
    "Fortinet"
   ],
   "cves": [
    "CVE-2026-147577"
   ],
   "kev": true,
   "ai": false,
   "ai_angle": "",
   "summary": "Fortinet is warning customers that the critical FortiManager and FortiAnalyzer authentication bypass CVE-2026-147577 is being exploited in attacks.",
   "ai_defense": false,
   "defense": null
  },
  {
   "title": "Cisco warns of new Secure Email Gateway zero-day exploited in attacks",
   "link": "https://www.bleepingcomputer.com/news/security/cisco-warns-of-new-secure-email-gateway-zero-day-exploited-in-attacks/",
   "source": "BleepingComputer",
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
   "summary": "Cisco told customers to patch an actively exploited AsyncOS zero-day that gives attackers root-level command execution on Secure Email Gateway appliances.",
   "ai_defense": false,
   "defense": null
  },
  {
   "title": "Cisco Warns of Another Exploited Secure Email Gateway Vulnerability",
   "link": "https://www.securityweek.com/cisco-warns-of-another-exploited-secure-email-gateway-vulnerability/",
   "source": "SecurityWeek",
   "relevance": "critical",
   "device_types": [
    "other"
   ],
   "vendors": [
    "Cisco"
   ],
   "cves": [
    "CVE-2026-131530"
   ],
   "kev": true,
   "ai": false,
   "ai_angle": "",
   "summary": "Cisco warns that CVE-2026-131530 in Secure Email Gateway lets an unauthenticated remote attacker run arbitrary code with root privileges, and it is being exploited.",
   "ai_defense": false,
   "defense": null
  },
  {
   "title": "Fortinet Warns of Exploited FortiManager Vulnerability",
   "link": "https://www.securityweek.com/fortinet-warns-of-exploited-fortimanager-vulnerability/",
   "source": "SecurityWeek",
   "relevance": "critical",
   "device_types": [
    "management-platform"
   ],
   "vendors": [
    "Fortinet"
   ],
   "cves": [
    "CVE-2026-147577"
   ],
   "kev": true,
   "ai": false,
   "ai_angle": "",
   "summary": "The exploited FortiManager flaw CVE-2026-147577 is a critical improper-authentication issue reachable through crafted HTTP or HTTPS requests.",
   "ai_defense": false,
   "defense": null
  },
  {
   "title": "Attackers exploit Cisco Secure Email Gateway flaw that enables root access (CVE-2026-131530)",
   "link": "https://www.helpnetsecurity.com/2026/12/10/cve-2026-131530-cisco-email-gateway-exploitation/",
   "source": "Help Net Security",
   "relevance": "critical",
   "device_types": [
    "other"
   ],
   "vendors": [
    "Cisco"
   ],
   "cves": [
    "CVE-2026-131530"
   ],
   "kev": true,
   "ai": false,
   "ai_angle": "",
   "summary": "Cisco Secure Email Gateway CVE-2026-131530 is being exploited: a specially crafted email run through the appliance executes commands as root.",
   "ai_defense": false,
   "defense": null
  },
  {
   "title": "Fortinet, F5 and Palo Alto Networks confirm attacks on their products",
   "link": "https://www.helpnetsecurity.com/2026/12/10/fortinet-f5-palo-alto-attacks-confirmed/",
   "source": "Help Net Security",
   "relevance": "critical",
   "device_types": [
    "management-platform",
    "firewall",
    "load-balancer"
   ],
   "vendors": [
    "Multiple"
   ],
   "cves": [
    "CVE-2026-147577"
   ],
   "kev": true,
   "ai": true,
   "ai_angle": "One of the three confirmed-exploited products is F5's own AI security tier, AI Guardrails - AI-inspection appliances are now patched on the same urgency clock as firewalls.",
   "summary": "Fortinet, F5 and Palo Alto Networks all confirmed in-the-wild attacks on their products in the same week: FortiManager, BIG-IP APM and AI Guardrails, and PAN-OS.",
   "ai_defense": true,
   "defense": null
  },
  {
   "title": "F5 Patches Exploited BIG-IP APM, AI Security Vulnerabilities",
   "link": "https://www.securityweek.com/f5-patches-exploited-big-ip-apm-ai-security-vulnerabilities/",
   "source": "SecurityWeek",
   "relevance": "high",
   "device_types": [
    "load-balancer",
    "other"
   ],
   "vendors": [
    "F5"
   ],
   "cves": [],
   "kev": false,
   "ai": true,
   "ai_angle": "The exploited SSRF is in F5's own AI security products, AI Guardrails and AI Red Team - the control that inspects AI traffic sits inside the trust boundary and can be made to issue internal requests.",
   "summary": "F5 shipped patches for exploited flaws in BIG-IP APM and in its AI Guardrails and AI Red Team products, leading to remote code execution or server-side request forgery.",
   "ai_defense": false,
   "defense": null
  },
  {
   "title": "ZDI-26-1250: Arista NG Firewall upload Command Injection Remote Code Execution Vulnerability",
   "link": "http://www.zerodayinitiative.com/advisories/ZDI-26-1250/",
   "source": "Zero Day Initiative",
   "relevance": "high",
   "device_types": [
    "firewall"
   ],
   "vendors": [
    "Arista"
   ],
   "cves": [
    "CVE-2026-136817"
   ],
   "kev": false,
   "ai": false,
   "ai_angle": "",
   "summary": "ZDI disclosed CVE-2026-136817, an authenticated command injection in the Arista NG Firewall upload function that allows remote code execution.",
   "ai_defense": false,
   "defense": null
  },
  {
   "title": "Cisco Advance Notification for Publication of December 16, 2026, Security Advisories",
   "link": "https://sec.cloudapps.cisco.com/security/center/content/CiscoSecurityAdvisory/cisco-sa-notice-j8koP0jH",
   "source": "Cisco PSIRT",
   "relevance": "high",
   "device_types": [
    "firewall"
   ],
   "vendors": [
    "Cisco"
   ],
   "cves": [],
   "kev": false,
   "ai": true,
   "ai_angle": "Cisco explicitly frames the change in its disclosure process as a response to AI-accelerated vulnerability discovery, which is a signal to shorten patch SLAs for internet-facing firewalls.",
   "summary": "Cisco pre-announced that it will publish Secure Firewall ASA and FTD security advisories with fixed releases on 2026-12-16.",
   "ai_defense": false,
   "defense": null
  },
  {
   "title": "Out-of-bound write",
   "link": "https://fortiguard.fortinet.com/psirt/cvrf/FG-IR-26-281",
   "source": "Fortinet PSIRT",
   "relevance": "high",
   "device_types": [
    "other"
   ],
   "vendors": [
    "Fortinet"
   ],
   "cves": [],
   "kev": false,
   "ai": false,
   "ai_angle": "",
   "summary": "A Fortinet PSIRT advisory describes an unauthenticated out-of-bounds write in FortiMail, FortiVoice, FortiRecorder and FortiNDR allowing code execution over HTTP.",
   "ai_defense": false,
   "defense": null
  },
  {
   "title": "F5 Warns of Two Actively Exploited Flaws, Including Critical BIG-IP RCE Vulnerability",
   "link": "https://thehackernews.com/2026/12/f5-warns-of-two-actively-exploited.html",
   "source": "The Hacker News",
   "relevance": "high",
   "device_types": [
    "load-balancer",
    "other"
   ],
   "vendors": [
    "F5"
   ],
   "cves": [
    "CVE-2026-144435"
   ],
   "kev": true,
   "ai": true,
   "ai_angle": "This is a vulnerability in an AI security product itself: the guardrail appliance meant to police AI traffic was the exploited component, and its placement inside the network made SSRF useful to an attacker.",
   "summary": "F5 confirmed active exploitation of two flaws, including a critical BIG-IP RCE and CVE-2026-144435, an SSRF in the F5 AI Guardrails and AI Red Team web interface.",
   "ai_defense": true,
   "defense": {
    "solution": "F5 AI Guardrails and F5 AI Red Team",
    "what_it_does": "F5's AI security products, which the source describes through their web interface and a CAI_MODERATOR_ALLOW_WORKFLOW_PRIVATE_URL configuration option governing whether workflows may reach private URLs. The source covers them only as the subject of CVE-2026-144435, an actively exploited SSRF.",
    "defends_against": "AI-era application risk - guardrailing and adversarially testing AI systems. In this cycle the products are themselves the exploited surface.",
    "availability": "Shipping and deployed; the source states active exploitation but no release or availability date."
   }
  },
  {
   "title": "Check Point Research observed mass exploitation attempts of NemesIIS (CVE-2026-142748) impacting 11% of organizations worldwide",
   "link": "https://blog.checkpoint.com/security/check-point-research-observed-mass-exploitation-attempts-of-nemesiis-cve-2026-142748/",
   "source": "Check Point Blog",
   "relevance": "medium",
   "device_types": [
    "firewall"
   ],
   "vendors": [
    "Check Point"
   ],
   "cves": [
    "CVE-2026-142748"
   ],
   "kev": true,
   "ai": false,
   "ai_angle": "",
   "summary": "Check Point reported over 625,000 exploitation attempts in 30 hours against the ASP.NET/IIS NemesIIS flaw CVE-2026-142748 and says its gateway IPS and WAF block them.",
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
   "ai": false,
   "ai_angle": "",
   "summary": "Palo Alto Networks published CVE-2026-0343, an authenticated remote code execution issue in PAN-OS rated medium severity.",
   "ai_defense": false,
   "defense": null
  },
  {
   "title": "How Cisco doubled down on identity security in 2026",
   "link": "https://blogs.cisco.com/security/cisco-doubles-down-on-identity/",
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
   "ai_angle": "Cisco positions the portfolio expansion as a defence against AI-powered adversaries; the post describes a direction rather than a named capability.",
   "summary": "Cisco published a retrospective on expanding its identity security portfolio during 2026, framed as a response to AI-powered adversaries.",
   "ai_defense": true,
   "defense": {
    "solution": "Cisco identity portfolio (2026 expansion)",
    "what_it_does": "Cisco states it invested in and expanded its identity portfolio during 2026 to help defend against AI-powered adversaries. The source names no individual product, capability or date.",
    "defends_against": "AI-powered attacks on identity, which Cisco describes as under attack.",
    "availability": "described-only"
   }
  },
  {
   "title": "Zero Trust Is Not Enough for AI Security: How Agents Fail Together",
   "link": "https://blog.checkpoint.com/security/zero-trust-is-not-enough-for-ai-security-how-agents-fail-together/",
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
   "ai_angle": "Vendor research on emergent failure modes in multi-agent systems, with a published framework for assessing them - directly applicable to agent-driven network operations.",
   "summary": "Check Point Research argues zero trust is insufficient for multi-agent AI systems and publishes a GSF-Risk Framework covering ten failure modes between cooperating agents.",
   "ai_defense": true,
   "defense": {
    "solution": "GSF-Risk Framework",
    "what_it_does": "A framework from Check Point Research for understanding where failures in multi-agent AI systems originate, published alongside ten identified failure modes that emerge from interactions between authorized agents without an attacker or compromised identity.",
    "defends_against": "Emergent failure in systems of cooperating AI agents - agents sharing inaccurate information, influencing one another, or compounding decisions into larger failures.",
    "availability": "described-only"
   }
  }
 ]
}
-->

## How this was produced

- Feeds polled: 23 ok, 0 failed
- Raw items: 739 → in window: 102 → network-device relevant: 35 → published: 20
- Enrichment: CISA KEV, FIRST EPSS
- Analysis: `claude-code-action`

_Automated digest. Verify every version number against the vendor advisory before you schedule a change._

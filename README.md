# Awesome-Phishing-Email-Security

# Top Phishing & Email Security Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Secure Email Gateways, API-Based Post-Delivery Defense & Self-Hosted Mail Security*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Phishing & Email Security**. These tools protect organizations from phishing, business email compromise (BEC), malware, and account takeover—spanning traditional secure email gateways (SEGs) that filter mail before delivery, API-based platforms that inspect messages after they land in the mailbox, and self-hosted gateways that keep all mail flow on your own infrastructure.

**Examples** include Cloudflare Email Security, Proofpoint, Mimecast, Abnormal Security, Material Security, Sublime Security, IRONSCALES, Tessian, Avanan (Check Point Harmony), Microsoft Defender for Office 365, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **genuine open-source presence at the gateway and protocol layer**, though **API-based post-delivery defense has no open-source equivalent**. **Proxmox Mail Gateway** is the leading open-source email security solution—a full-featured mail proxy filtering spam, viruses, trojans, and phishing with a web quarantine interface . **MailHook** offers a self-hosted IMAP IDLE monitoring gateway with multi-engine scanning (Rspamd, ClamAV, YARA, URL feeds) and a quarantine dashboard . **Rspamd** and **SpamAssassin** remain the foundational open-source spam filtering engines . The gap versus SaaS is post-delivery API defense—no open-source project connects through Microsoft 365 or Google Workspace APIs to detect payload-free BEC after the message lands.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Microsoft Defender for Office 365](https://www.microsoft.com/)**  
  Native protection bundled with Microsoft 365. **Plan 1 at $2.00/user/month yearly; Plan 2 at $5.00** . Plan 2 is the hunting and XDR plan—Plan 1 is not that product . Native filtering blocks most bulk spam and known malware, but independent testing shows a measurable detection gap for targeted phishing and BEC that third-party layers address . **Best for**: Microsoft 365 tenants wanting baseline protection on the same bill.

- **[IRONSCALES](https://ironscales.com/)**  
  API-based email security sitting at the mailbox level inside Microsoft 365 or Google Workspace, designed to catch phishing, BEC, and impersonation missed by traditional gateways . Uses adaptive AI plus **crowdsourced threat intelligence from end-user reporting across 17,000+ customers**; **Themis virtual SOC** autonomously investigates and remediates threats . Publishes AWS bundles at a 50-user minimum: **Protect $3,600, Email Protect $4,200, Complete Protect $6,000/year** . **Best for**: cloud mailboxes wanting API-based post-delivery defense with crowd-sourced detection.

- **[Proofpoint Email Protection](https://www.proofpoint.com/)**  
  Enterprise secure email gateway with threat intelligence and DLP; now sells both gateway and API-based approaches . Common gateway choice where archiving and continuity matter .

- **[Mimecast Email Security](https://www.mimecast.com/)**  
  Gateway security with archiving and mail continuity; enterprise-standard SEG .

- **[Abnormal Security](https://abnormal.ai/)**  
  Behavioral AI to detect account takeover and BEC; frequently shortlisted for behavioral detection of business email compromise .

- **[Material Security](https://material.security/)**  
  API-first platform focused on the mailbox as a data store; **$4/$6 on the public page** . Positioned for organizations already in the mailbox needing post-delivery protection.

- **[Sublime Security](https://sublime.security/)**  
  API-based email security with a focus on customizable detection; rated **4.6/4.8 on Comparisec** . Also maintains **ICS phishing toolkit** for malicious calendar invites .

- **[Check Point Harmony Email (formerly Avanan)](https://www.checkpoint.com/)**  
  API email-security layer for Microsoft 365 and Google Workspace; consent to the tenant rather than changing MX . The 2026 product page is Harmony Email; Avanan is the older brand .

- **[Cloudflare Email Security (Area 1)](https://www.cloudflare.com/)**  
  Preemptive detection from the Area 1 acquisition; rated **4.4/4.5 on Comparisec** .

- **[Tessian (Proofpoint)](https://www.tessian.com/)**  
  Machine learning to stop misdirected mail and data loss; now part of Proofpoint .

## Open-Source GitHub Projects

- **[Proxmox Mail Gateway](https://www.proxmox.com/en/proxmox-mail-gateway)**  
  The **leading open-source email security solution**—a full-featured mail proxy deployed between the firewall and internal mail servers, filtering all incoming and outgoing traffic for spam, viruses, trojans, and phishing . **Version 9.1** (June 2026) runs on Debian 13.5 with SpamAssassin 4.0.2, ClamAV 1.4.4, PostgreSQL 17, and ZFS 2.4 . **Key features**: object-oriented rule system (WHO/WHAT/WHEN/ACTION), spam/virus/attachment quarantine with end-user access, **DKIM signing**, before-queue or after-queue filtering, LDAP/Active Directory integration, receiver verification, SPF, DNS blocklists, greylisting, SURBL, and auto-learning . **Pricing**: free and open-source (GNU AGPLv3); enterprise support subscription starts at **€190 per host per year** with unlimited users and domains . **Best for**: organizations wanting a full-featured, self-hosted SEG with enterprise support available.

- **[MailHook](https://github.com/izm1chael/mailhook)**  
  Self-hosted email security gateway that monitors IMAP mailboxes over **IDLE** and runs every incoming message through a **multi-engine scanning pipeline** . **Engines**: Rspamd (spam scoring), ClamAV (malware), YARA (custom rules), URL threat feeds (URLhaus, OpenPhish, PhishTank, ThreatFox), URL unshortening with SSRF-safe dialer, newly registered domain detection via RDAP, IP reputation (AbuseIPDB), VirusTotal/MalwareBazaar hash lookups, HTML smuggling and hidden-text heuristics . **Verdict engine** maps results to pass/flag/quarantine/delete and **fails closed** (quarantine for manual review) when a critical scanner is unavailable. Includes **quarantine workflow** (release, delete, re-scan) and a web dashboard. **No external database and no cloud dependency**; optional reputation services with API keys . **Best for**: teams wanting a self-hosted post-delivery scanner with no MX changes—works alongside existing mail flow.

- **[Rspamd](https://github.com/rspamd/rspamd)**  
  Advanced spam filtering system and email processing framework; the foundational open-source spam scoring engine used by MailHook and Proxmox Mail Gateway . **2.6k GitHub stars** . Modular, fast, and highly configurable.

- **[SpamAssassin](https://github.com/apache/spamassassin)**  
  Open-source anti-spam platform (Apache License 2.0) using rule-based filtering, Bayesian filtering, DNSBL, SURBL, header and MIME analysis . **345 GitHub stars** . Flexible for local mail servers; requires administrator configuration .

### Additional Strong Open-Source Options

- **Stalwart** — Self-hosted email and collaboration infrastructure (Rust) implementing **SPF, DKIM, DMARC, and ARC** to prevent sender spoofing; distributed architecture with peer-to-peer cluster coordination . **Best for**: teams wanting a modern mail server with built-in authentication protocols.
- **Mailu** — Complete containerized email distribution system with webmail, admin dashboard, **DKIM, SPF, and TLS** identity verification, and layered spam/malware filtering . **Best for**: self-hosted mail infrastructure with security built in.
- **Haraka** — Node.js mail server that filters spam, scans malware, and enforces **DKIM and DMARC** authentication policies . **Best for**: JavaScript-centric teams wanting a programmable SMTP server.
- **AgentJ** — Free anti-spam solution with human authentication and admin panel (AGPL, PHP) .
- **ASSP (Anti-Spam SMTP Proxy)** — Open-source SMTP proxy for spam filtering .
- **Spamscope** — Fast advanced spam analysis tool .

**Frameworks for building custom systems**: For a **full self-hosted SEG with web quarantine**, **Proxmox Mail Gateway** is the most complete open-source option—object-oriented rules, DKIM signing, LDAP integration, and enterprise support . For **post-delivery IMAP scanning without MX changes**, **MailHook** runs Rspamd/ClamAV/YARA/URL-feed engines and fails closed on scanner unavailability . For **spam scoring as a library**, **Rspamd** or **SpamAssassin** provide the detection engines . For **sender authentication protocols (SPF/DKIM/DMARC/ARC)**, **Stalwart**, **Mailu**, or **Haraka** implement them at the mail server layer . **No open-source project provides API-based post-delivery defense** equivalent to IRONSCALES, Material Security, or Abnormal Security—that architecture connects through Microsoft 365/Google Workspace APIs and has no self-hosted equivalent surfaced.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Gateway vs. API-based architecture is the critical distinction**: Secure email gateways (Proxmox Mail Gateway, Proofpoint, Mimecast) **change MX records** and filter mail before delivery . API-based platforms (IRONSCALES, Material Security, Abnormal, Avanan/Harmony) **connect through Microsoft 365 or Google Workspace APIs** and inspect messages after delivery without altering mail flow . Gateways block earlier; API tools deploy faster and can detect compromised internal accounts sending malicious mail .
- **No open-source API-based post-delivery defense exists**: The open-source projects listed (Proxmox Mail Gateway, MailHook, Rspamd, SpamAssassin) are **gateways and scanners**—they require MX changes or IMAP access. No open-source project connects through Microsoft 365/Google Workspace APIs to detect payload-free BEC after delivery, which is the core capability of IRONSCALES, Material Security, and Abnormal .
- **Microsoft 365 baseline matters**: Native Defender for Office 365 blocks most bulk spam and known malware, but independent testing shows a measurable detection gap for targeted phishing and BEC . Layering a third-party tool on top of native protection can mean paying twice for similar coverage—quantify incremental catch rate during proof of value .
- **Pricing varies significantly**: Microsoft Defender Plan 1 is **$2.00/user/month yearly**; IRONSCALES AWS bundles start at **$3,600/year for 50 users** . Proxmox Mail Gateway is free with enterprise support at **€190/host/year** . Model total cost against your mailbox count and architecture choice.

---

**Made for security operations leads, messaging administrators, and developers evaluating phishing defense and email security infrastructure.**  
Let's make email security choices more open, architecture-aware, and honestly scoped.

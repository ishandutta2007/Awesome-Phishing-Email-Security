![Awesome Phishing & Email Security Banner](assets/banner.svg)

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🛡️ Awesome Phishing & Email Security

## 📊 Sector Overview & Market Dynamics

The **Email Security market** is estimated at **$4.5–5.2B ARR (2024)**, growing ~12–14% YoY driven by BEC losses ($2.9B in 2023 per FBI IC3) and regulatory pressure (SEC, NIS2). The sector is **moderately concentrated**: the top 5 vendors (Microsoft, Proofpoint, Mimecast, Cisco, Fortinet) control ~60% of gateway revenue, but the **API-based post-delivery segment** (Abnormal, Material, IRONSCALES, Sublime) is **highly fragmented** with 10+ well-funded challengers and no clear winner-take-all dynamic—enterprises typically layer 2–3 solutions (native + gateway + API).

---

## 📋 SaaS/Hosted Platforms

| Product | Architecture | Starting Price (USD/year) | Free Tier / Trial | Company Size (Revenue/Valuation) | Best For |
|---------|--------------|---------------------------|-------------------|-----------------------------------|----------|
| [Microsoft Defender for Office 365](https://www.microsoft.com/) | Native (M365) | Plan 1: $24/user ($2/user/mo)<br>Plan 2: $60/user ($5/user/mo) | Included in M365 E3/E5; 90-day trial for Plan 2 | **$211B+ revenue** (Microsoft FY24) | M365 tenants wanting baseline protection on same bill |
| [Proofpoint Email Protection](https://www.proofpoint.com/) | SEG (MX) + API | ~$48–60/user (est. $4–5/user/mo) | 30-day free trial (full features) | **$1.3B+ revenue** (Proofpoint FY23, private) | Enterprises needing archiving, continuity, DLP |
| [Mimecast Email Security](https://www.mimecast.com/) | SEG (MX) + API | ~$48–72/user (est. $4–6/user/mo) | 30-day free trial | **$600M+ revenue** (Mimecast FY23, private) | Enterprise-standard SEG with archiving |
| [Cisco Secure Email (formerly IronPort)](https://www.cisco.com/) | SEG (MX) + Cloud | ~$36–60/user (est. $3–5/user/mo) | 30-day free trial (Cisco Secure Email Cloud) | **$57B+ revenue** (Cisco FY24) | Cisco shops wanting integrated security stack |
| [Fortinet FortiMail](https://www.fortinet.com/) | SEG (MX/VM/Cloud) | ~$1,500–3,000/appliance + $3–5/user/mo | 30-day eval (VM/Cloud) | **$5.3B+ revenue** (Fortinet FY24) | Fortinet Security Fabric customers |
| [Abnormal Security](https://abnormal.ai/) | API (Post-delivery) | ~$48–60/user (est. $4–5/user/mo) | 14-day free trial (full platform) | **$4.1B valuation** (Series C, 2024) | Behavioral AI for BEC/Account Takeover |
| [IRONSCALES](https://ironscales.com/) | API (Post-delivery) | Protect: $3,600/yr (50 users = $72/user)<br>Email Protect: $4,200/yr<br>Complete Protect: $6,000/yr | 14-day free trial | **$300M+ valuation** (Series C, 2022) | Crowd-sourced detection + virtual SOC |
| [Check Point Harmony Email (Avanan)](https://www.checkpoint.com/) | API (Post-delivery) | ~$36–48/user (est. $3–4/user/mo) | 30-day free trial | **$2.4B+ revenue** (Check Point FY24) | API-layer for M365/GWorkspace without MX change |
| [Material Security](https://material.security/) | API (Post-delivery) | $48/user (Essential) / $72/user (Complete) | 14-day free trial | **$800M+ valuation** (Series B, 2023) | Mailbox-as-data-store post-delivery protection |
| [Sublime Security](https://sublime.security/) | API (Post-delivery) | ~$36–48/user (est. $3–4/user/mo) | 14-day free trial + free tier (100 mailboxes) | **$100M+ valuation** (Series A, 2023) | Customizable detection + ICS phishing toolkit |
| [Cloudflare Email Security (Area 1)](https://www.cloudflare.com/) | API + Gateway | $3.00/user/mo ($36/user/yr) | Free tier: 50 mailboxes forever | **$1.3B+ revenue** (Cloudflare FY24) | Preemptive detection from Area 1 acquisition |
| [Tessian (Proofpoint)](https://www.tessian.com/) | API (Post-delivery) | ~$48–72/user (est. $4–6/user/mo) | 14-day free trial | Acquired by Proofpoint ($500M+, 2023) | ML for misdirected mail & data loss |

> **Architecture Key**: 🛡️ **SEG/Gateway** = Changes MX records, filters pre-delivery | 🔌 **API/Post-Delivery** = Connects via M365/GWorkspace APIs, inspects post-delivery | 🏠 **Native** = Built into email platform

---

## 🔓 Open-Source GitHub Projects

| Project | ⭐ GitHub_Stars | Description |
|---------|---------|-------------|
| [Rspamd](https://github.com/rspamd/rspamd) | [![GitHub Repo stars](https://img.shields.io/github/stars/rspamd/rspamd?style=social&color=white)](https://github.com/rspamd/rspamd/stargazers) | Advanced spam filtering system & email processing framework; foundational engine used by Proxmox & MailHook (2.6k★) |
| [Proxmox Mail Gateway](https://github.com/proxmox/pmg-docs) | [![GitHub Repo stars](https://img.shields.io/github/stars/proxmox/pmg-docs?style=social&color=white)](https://github.com/proxmox/pmg-docs/stargazers) | **Leading open-source email security solution** — full-featured mail proxy (spam, virus, phishing), web quarantine, DKIM, LDAP, AGPLv3 |
| [MailHook](https://github.com/izm1chael/mailhook) | [![GitHub Repo stars](https://img.shields.io/github/stars/izm1chael/mailhook?style=social&color=white)](https://github.com/izm1chael/mailhook/stargazers) | Self-hosted IMAP IDLE gateway with multi-engine scanning (Rspamd, ClamAV, YARA, URL feeds), quarantine dashboard, fails-closed |
| [Stalwart](https://github.com/stalwartlabs/mail-server) | [![GitHub Repo stars](https://img.shields.io/github/stars/stalwartlabs/mail-server?style=social&color=white)](https://github.com/stalwartlabs/mail-server/stargazers) | Modern Rust mail server with SPF/DKIM/DMARC/ARC, distributed P2P cluster coordination |
| [Mailu](https://github.com/Mailu/Mailu) | [![GitHub Repo stars](https://img.shields.io/github/stars/Mailu/Mailu?style=social&color=white)](https://github.com/Mailu/Mailu/stargazers) | Complete containerized email stack with webmail, admin dashboard, DKIM/SPF/TLS, layered spam/malware filtering |
| [Haraka](https://github.com/haraka/Haraka) | [![GitHub Repo stars](https://img.shields.io/github/stars/haraka/Haraka?style=social&color=white)](https://github.com/haraka/Haraka/stargazers) | Node.js SMTP server with spam filtering, malware scanning, DKIM/DMARC enforcement |
| [SpamAssassin](https://github.com/apache/spamassassin) | [![GitHub Repo stars](https://img.shields.io/github/stars/apache/spamassassin?style=social&color=white)](https://github.com/apache/spamassassin/stargazers) | Apache-licensed anti-spam platform: rule-based, Bayesian, DNSBL, SURBL, MIME analysis (345★) |
| [ASSP (Anti-Spam SMTP Proxy)](https://github.com/ASSP/ASSP) | [![GitHub Repo stars](https://img.shields.io/github/stars/ASSP/ASSP?style=social&color=white)](https://github.com/ASSP/ASSP/stargazers) | Open-source SMTP proxy for spam filtering |
| [AgentJ](https://github.com/agentj/agentj) | [![GitHub Repo stars](https://img.shields.io/github/stars/agentj/agentj?style=social&color=white)](https://github.com/agentj/agentj/stargazers) | Free anti-spam with human authentication & admin panel (AGPL, PHP) |
| [Spamscope](https://github.com/spamscope/spamscope) | [![GitHub Repo stars](https://img.shields.io/github/stars/spamscope/spamscope?style=social&color=white)](https://github.com/spamscope/spamscope/stargazers) | Fast advanced spam analysis tool |

> **Open-Source Reality Check**: The open-source ecosystem has **genuine gateway/scanner presence** (Proxmox, MailHook, Rspamd, SpamAssassin) but **no API-based post-delivery defense equivalent** to IRONSCALES, Material, or Abnormal—that architecture requires Microsoft 365/Google Workspace API access and has no self-hosted equivalent surfaced.

---

## 🤝 How to Contribute

1. **Fork** the repo
2. **Add/edit** entries in `README.md` (follow existing table format)
3. **Include**: name, link, 1–2 sentence description, architecture badge, pricing, free tier, company size
4. **Submit PR** with a short explanation

⭐ **Star the repo** if you find it useful!

---

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Gateway vs. API-based architecture is the critical distinction**: Secure email gateways (Proxmox, Proofpoint, Mimecast) **change MX records** and filter mail before delivery. API-based platforms (IRONSCALES, Material, Abnormal, Harmony) **connect through Microsoft 365 or Google Workspace APIs** and inspect messages after delivery without altering mail flow. Gateways block earlier; API tools deploy faster and can detect compromised internal accounts sending malicious mail.
- **No open-source API-based post-delivery defense exists**: The open-source projects listed are **gateways and scanners**—they require MX changes or IMAP access. No open-source project connects through Microsoft 365/Google Workspace APIs to detect payload-free BEC after delivery.
- **Microsoft 365 baseline matters**: Native Defender for Office 365 blocks most bulk spam and known malware, but independent testing shows a measurable detection gap for targeted phishing and BEC. Layering a third-party tool on top of native protection can mean paying twice for similar coverage—quantify incremental catch rate during proof of value.
- **Pricing varies significantly**: Microsoft Defender Plan 1 is **$2.00/user/month yearly**; IRONSCALES AWS bundles start at **$3,600/year for 50 users**. Proxmox Mail Gateway is free with enterprise support at **€190/host/year**. Model total cost against your mailbox count and architecture choice.

---

## 📈 Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Phishing-Email-Security&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Phishing-Email-Security&type=date&legend=top-left)
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Phishing-Email-Security&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Phishing-Email-Security&type=date&legend=top-left)

---

## ❤️ Support

Thank you for using **Awesome Phishing & Email Security**! 🙏

If this curated list helped you evaluate email security solutions, discover open-source alternatives, or understand the gateway vs. API architecture trade-offs—please consider:

- ⭐ **Starring** this repository
- 🍴 **Forking** to maintain your own curated list
- 🔗 **Sharing** with colleagues evaluating phishing defense
- ☕ **Buying a coffee** via [GitHub Sponsors](https://github.com/sponsors/ishandutta2007) to support ongoing maintenance

Your support keeps this list updated, accurate, and useful for security operations leads, messaging administrators, and developers navigating the email security landscape.

---

**Made for security operations leads, messaging administrators, and developers evaluating phishing defense and email security infrastructure.** 🛡️

Let's make email security choices more open, architecture-aware, and honestly scoped.

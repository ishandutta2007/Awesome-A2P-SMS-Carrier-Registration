![Awesome A2P SMS & Carrier Registration Banner](assets/banner.svg)

<p align="left">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# Awesome A2P SMS & Carrier Registration

## Top A2P 10DLC, TCR Compliance, SMPP Gateways & CPaaS Ecosystem

**Curated List of Enterprise SaaS Platforms & Open-Source GitHub Projects**  
*Focused on A2P 10DLC Brand & Campaign Vetting, The Campaign Registry (TCR), SMPP v3.4/v5.0 Gateways, High-Throughput SMS Routing, Opt-Out Management & Carrier Messaging Infrastructure*  
**Last updated: January 2027**

This repository tracks the leading **SaaS CPaaS platforms** and **open-source projects** for **A2P SMS & Carrier Registration**. Whether you are automating Application-to-Person (A2P) 10DLC brand and campaign vetting with The Campaign Registry (TCR), configuring direct SMPP/HTTP carrier connectivity, or building high-throughput SMS routing with automated `STOP`/`HELP` opt-out suppression and delivery receipt (DLR) tracking, this guide covers the essential tools across global telecom networks.



**Examples** include Twilio A2P 10DLC Registration, Bandwidth, Sinch, Vonage, Plivo, Telnyx, MessageBird (Bird), Infobip, ClickSend, and Sakari (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, high-throughput SMPP SMS gateways, telecom routing engines, multi-provider abstraction SDKs, and SMS compliance/opt-out workflows — ideal for telecom engineers, CPaaS developers, and backend teams building compliant, carrier-grade messaging pipelines.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## 📑 Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## 📊 Sector Overview & Market Dynamics

The global A2P SMS and CPaaS messaging market is estimated at **$75B–$85B+ annually**, driven by enterprise two-factor authentication (2FA), transactional alerts, and regulated 10DLC/TCR carrier compliance. The sector is **moderately fragmented**, with a handful of large-scale Tier-1 aggregators and CPaaS leaders (such as Twilio, Sinch, and Infobip) capturing significant enterprise volume while dozens of regional carriers, specialized compliance platforms, and open-source SMPP gateways serve niche verticals and cost-sensitive self-hosted deployments.

## ☁️ SaaS/Hosted Platforms

| Product | Description | Pricing | Free Tier Limit | Company Size (Revenue / Valuation) |
| --- | --- | --- | --- | --- |
| **[Twilio (A2P 10DLC & Trust Hub)](https://twilio.com)** | Industry-leading cloud communications platform featuring automated A2P 10DLC brand/campaign registration, Trust Hub vetting, Messaging Services, and global carrier routing. | From $0.0083/SMS (+ carrier fees) | 30-day free trial (100 SMS messages, 75 voice min, no CC required) | $4.4B+ annual revenue (NYSE: TWLO) |
| **[Sinch](https://sinch.com)** | Global CPaaS and enterprise messaging provider offering direct carrier connections, 10DLC/short-code registration workflows, RCS, and omnichannel APIs. | From $0.0075/SMS (+ carrier fees) | 14-day free trial (25 message credits / $2 test credit, no CC required) | $2.7B+ annual revenue (STO: SINCH) |
| **[Infobip](https://infobip.com)** | Global enterprise cloud communications platform with direct Tier-1 operator connections, local sender ID registration across 190+ countries, and A2P compliance management. | From $0.0075/SMS (pay-as-you-go) | 14-day free trial (15 free SMS, 100 emails/WhatsApp, no CC required) | $1.8B+ annual revenue ($1B+ valuation) |
| **[Vonage (Communications APIs)](https://vonage.com)** | Cloud communications platform delivering managed 10DLC brand and campaign compliance, number provisioning, and programmable SMS/MMS APIs. | From $0.0013/SMS (+ carrier fees) | 7-day free trial (test credits, verified numbers only, no CC required) | $1.4B+ annual revenue ($6.2B Ericsson acquisition) |
| **[Bandwidth](https://bandwidth.com)** | Tier-1 cloud communications carrier providing direct-to-carrier 10DLC Campaign Registry integration, toll-free verification, and high-throughput messaging APIs. | From $0.0040/SMS (+ carrier fees) | 30-day free trial (3,000 credits, verified number only, no CC required) | $700M+ annual revenue (NASDAQ: BAND) |
| **[Bird (formerly MessageBird)](https://bird.com)** | Global omnichannel communications and CRM platform supporting regulated A2P SMS routing, sender ID registration, and automated compliance workflows. | From $49/mo (Pro) | Free plan: up to 5 SMS/day | $500M+ est. rev ($3B+ valuation) |
| **[Telnyx](https://telnyx.com)** | Next-generation private network carrier and CPaaS offering self-service 10DLC brand/campaign registration, direct SMPP binds, and real-time messaging APIs. | From $0.0040/SMS (+ carrier fees) | $5 free testing credit (1 verified number, capped daily limits) | $150M+ est. rev |
| **[Plivo](https://plivo.com)** | Enterprise cloud messaging and voice platform featuring streamlined A2P 10DLC onboarding, Powerpack number pooling, and carrier-grade SMS delivery. | From $0.0077/SMS (+ carrier fees) | $10 free trial credit (no CC required) | $100M+ est. rev |
| **[ClickSend](https://clicksend.com)** | Cloud business communications gateway providing straightforward A2P 10DLC registration, bulk SMS/MMS campaigns, and REST/SMPP API integrations. | From $0.0080/SMS ($20 min top-up) | 14-day free trial ($2 AUD test credit) | $50M+ est. rev |
| **[Sakari](https://sakari.io)** | Cloud SMS marketing and business texting platform offering guided A2P 10DLC compliance registration, HubSpot/CRM integrations, and automated opt-out handling. | From $25/mo (includes 1 number) | 14-day free trial ($5 credit / 100 messaging credits, no CC required) | $10M+ est. rev |



## 🛠️ Open-Source GitHub Projects

- **[n8n](https://github.com/n8n-io/n8n)** [![GitHub_Stars](https://img.shields.io/github/stars/n8n-io/n8n?style=social&color=white)](https://github.com/n8n-io/n8n/stargazers)  
  Open-source workflow automation connecting webhook opt-in forms, TCR campaign status checks, and multi-carrier SMS fallbacks.

- **[Chatwoot](https://github.com/chatwoot/chatwoot)** [![GitHub_Stars](https://img.shields.io/github/stars/chatwoot/chatwoot?style=social&color=white)](https://github.com/chatwoot/chatwoot/stargazers)  
  Open-source omnichannel customer engagement platform supporting two-way SMS conversations via Twilio, Bandwidth, and custom webhook channels with opt-out workflows.

- **[Novu](https://github.com/novuhq/novu)** [![GitHub_Stars](https://img.shields.io/github/stars/novuhq/novu?style=social&color=white)](https://github.com/novuhq/novu/stargazers)  
  Open-source notification infrastructure unifying SMS providers (Twilio, Plivo, Telnyx, Vonage, Infobip) behind a single API with fallback routing and template governance.

- **[libphonenumber (Google)](https://github.com/google/libphonenumber)** [![GitHub_Stars](https://img.shields.io/github/stars/google/libphonenumber?style=social&color=white)](https://github.com/google/libphonenumber/stargazers)  
  Essential open-source library for parsing, formatting, validating, and identifying carrier/line-type metadata for international E.164 phone numbers prior to A2P dispatch.

- **[Apprise](https://github.com/caronc/apprise)** [![GitHub_Stars](https://img.shields.io/github/stars/caronc/apprise?style=social&color=white)](https://github.com/caronc/apprise/stargazers)  
  Universal open-source notification library supporting 90+ SMS and messaging gateways via a unified URL schema for reliable multi-provider delivery.

- **[Mautic](https://github.com/mautic/mautic)** [![GitHub_Stars](https://img.shields.io/github/stars/mautic/mautic?style=social&color=white)](https://github.com/mautic/mautic/stargazers)  
  Leading open-source marketing automation platform featuring native SMS campaign orchestration, contact consent tracking, and automated STOP/opt-out suppression lists.

- **[Apache Camel SMPP Component](https://github.com/apache/camel)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/camel?style=social&color=white)](https://github.com/apache/camel/stargazers)  
  Enterprise open-source integration component enabling declarative routing, transformation, and throttling between SMPP telecom carriers and enterprise message brokers.

- **[SMS-Gate / Android SMS Gateway](https://github.com/capcom6/android-sms-gateway)** [![GitHub_Stars](https://img.shields.io/github/stars/capcom6/android-sms-gateway?style=social&color=white)](https://github.com/capcom6/android-sms-gateway/stargazers)  
  Open-source lightweight REST-to-SMS gateway turning dedicated devices or local SIM modems into self-hosted programmatic messaging endpoints.

- **[FreeSWITCH](https://github.com/signalwire/freeswitch)** [![GitHub_Stars](https://img.shields.io/github/stars/signalwire/freeswitch?style=social&color=white)](https://github.com/signalwire/freeswitch/stargazers)  
  Open-source telecom switching engine supporting SIP MESSAGE and SMS-over-IP routing for carrier-grade voice and messaging deployments.

- **[Phonenumbers (Python Port)](https://github.com/daviddrysdale/python-phonenumbers)** [![GitHub_Stars](https://img.shields.io/github/stars/daviddrysdale/python-phonenumbers?style=social&color=white)](https://github.com/daviddrysdale/python-phonenumbers/stargazers)  
  Open-source Python port of Google's `libphonenumber` enabling pre-send E.164 normalization, country detection, and carrier lookup validation in compliance pipelines.

- **[Jasmin SMS Gateway](https://github.com/jookies/jasmin)** [![GitHub_Stars](https://img.shields.io/github/stars/jookies/jasmin?style=social&color=white)](https://github.com/jookies/jasmin/stargazers)  
  High-performance, enterprise-grade open-source SMS gateway built in Python/Twisted supporting SMPP v3.4 client/server binds, HTTP APIs, AMQP routing, and billing filters.

- **[PlaySMS](https://github.com/playsms/playsms)** [![GitHub_Stars](https://img.shields.io/github/stars/playsms/playsms?style=social&color=white)](https://github.com/playsms/playsms/stargazers)  
  Flexible open-source web-based SMS portal and multi-tenant gateway supporting SMPP, Kannel, Jasmin, and commercial CPaaS plugins for campaign and user management.

- **[Gammu](https://github.com/gammu/gammu)** [![GitHub_Stars](https://img.shields.io/github/stars/gammu/gammu?style=social&color=white)](https://github.com/gammu/gammu/stargazers)  
  Open-source SMS daemon and library for managing local GSM/LTE modems, contact groups, and automated keyword replies.

- **[smpp.js (node-smpp)](https://github.com/farhadi/node-smpp)** [![GitHub_Stars](https://img.shields.io/github/stars/farhadi/node-smpp?style=social&color=white)](https://github.com/farhadi/node-smpp/stargazers)  
  Pure JavaScript open-source SMPP v3.4/v5.0 protocol implementation for Node.js enabling developers to build custom carrier SMSC clients and servers.

- **[go-smpp](https://github.com/fiorix/go-smpp)** [![GitHub_Stars](https://img.shields.io/github/stars/fiorix/go-smpp?style=social&color=white)](https://github.com/fiorix/go-smpp/stargazers)  
  High-concurrency open-source SMPP v3.4 client and server library written in Go with automatic reconnection, rate limiting, and transceiver bind management.

- **[Kalkun](https://github.com/kalkun-sms/Kalkun)** [![GitHub_Stars](https://img.shields.io/github/stars/kalkun-sms/Kalkun?style=social&color=white)](https://github.com/kalkun-sms/Kalkun/stargazers)  
  Open-source web-based SMS management system backed by Gammu SMSD for managing local GSM/LTE modems and automated keyword replies.

- **[RestComm SMSC Gateway](https://github.com/RestComm/smscgateway)** [![GitHub_Stars](https://img.shields.io/github/stars/RestComm/smscgateway?style=social&color=white)](https://github.com/RestComm/smscgateway/stargazers)  
  Open-source carrier-grade Short Message Service Center (SMSC) supporting SS7/SIGTRAN, SMPP, SIP, and HTTP interfaces for telecom operators and CPaaS platforms.

- **[jSMPP](https://github.com/uudashr/jsmpp)** [![GitHub_Stars](https://img.shields.io/github/stars/uudashr/jsmpp?style=social&color=white)](https://github.com/uudashr/jsmpp/stargazers)  
  Mature, high-throughput open-source Java implementation of the SMPP protocol capable of handling thousands of SMS messages per second for carrier integrations.

- **[python-smpplib](https://github.com/podshumok/python-smpplib)** [![GitHub_Stars](https://img.shields.io/github/stars/podshumok/python-smpplib?style=social&color=white)](https://github.com/podshumok/python-smpplib/stargazers)  
  Clean, lightweight open-source Python library implementing the SMPP v3.4 protocol for direct carrier transceiver binds and delivery receipt (DLR) handling.

### 🧩 Additional Strong Open-Source Options

- **[Kannel](https://www.kannel.org)** — Battle-tested, ultra-fast open-source WAP and SMS gateway written in C widely used by telecom operators and aggregators for high-volume SMPP carrier connections.
- **[Smstools3](http://smstools3.kekekasvi.com)** — Reliable open-source SMS Gateway software for Linux/Unix systems interfacing with GSM/LTE modems for automated queue-based message dispatch.
- Many community **STOP/HELP keyword compliance middleware scripts** and **E.164 number validation + rate-limiting Redis pipelines**.



**Frameworks for building custom systems**: Combine **Jasmin SMS Gateway** or **Kannel** (SMPP carrier routing) with **libphonenumber** (E.164 number validation), **Novu** (multi-CPaaS failover & templates), and **Redis + PostgreSQL** (10DLC campaign throughput throttling & mandatory STOP/opt-out ledger) for a compliant open-source A2P messaging stack.



## 🤝 How to Contribute



1. Fork the repo.

2. Add/edit entries in `README.md` (follow existing format).

3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.

4. Submit PR with a short explanation.



Star the repo if you find it useful!



## ⚠️ Disclaimer



- This is a **community-curated** list — not exhaustive and not an endorsement.

- A2P SMS messaging is strictly regulated worldwide (US 10DLC / TCR, TCPA, CTIA guidelines, GDPR, and local telecom DND registries); sending unregistered traffic or ignoring `STOP`/`HELP` opt-out keywords can result in immediate carrier filtering, campaign suspension, and heavy statutory fines.

- Self-hosted SMPP gateways require secure VPN/TLS tunnels to carrier SMSCs, strict throughput rate limiting (MPS caps), and persistent opt-out suppression databases.



---



## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-A2P-SMS-Carrier-Registration&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-A2P-SMS-Carrier-Registration&type=date&legend=top-left)

**Made for telecom engineers, CPaaS developers, messaging architects, and open-source builders.**  
Let's make A2P SMS and carrier messaging infrastructure more open, compliant, and reliable.

## 💖 Support

Thank you for exploring **Awesome A2P SMS & Carrier Registration**! If you found this curated list helpful, please **star ⭐, fork 🍴, and share 📢** this repository with your team and community.

☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)**

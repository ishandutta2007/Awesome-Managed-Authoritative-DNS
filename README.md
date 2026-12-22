<p align="center">
  <img src="assets/banner.svg" alt="Awesome Managed Authoritative DNS" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🌐 Awesome-Managed-Authoritative-DNS

## 🚀 Top Managed Authoritative DNS Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Authoritative Name Servers, Anycast DNS Routing, DNSSEC Signing, GeoDNS & DNS-as-Code Automation*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Managed Authoritative DNS**. These systems host and serve authoritative DNS zones (`A`, `AAAA`, `CNAME`, `MX`, `TXT`, `SRV`, `CAA`, `SVCB/HTTPS`) with sub-millisecond Anycast resolution, automated DNSSEC key rotation, GeoDNS / latency-based traffic steering, health-checked failover, and declarative DNS-as-Code workflows.

**Examples** include Cloudflare DNS, Amazon Route 53, NS1 (IBM), Dyn (Oracle), Google Cloud DNS, Azure DNS, DNSimple, easyDNS, NextDNS, and Akamai Edge DNS (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for high-performance authoritative DNS servers (PowerDNS, Knot DNS, NSD, CoreDNS, BIND 9, Yadifa), DNS-as-Code / GitOps orchestration engines (DNSControl, OctoDNS, ExternalDNS), web-based DNS control panels (PowerDNS-Admin), and DNS benchmarking/security verification suites — ideal for network engineers, SREs, and cloud architects building resilient, self-hosted Anycast DNS infrastructure.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)
- [⚠️ Disclaimer](#️-disclaimer)

## 📊 Sector Overview & Market Dynamics

The global Managed DNS services market is estimated at **$1.5B–$2.5B+** (growing at ~12–15% CAGR), driven by cloud-native adoption, zero-trust/DNSSEC mandates, and DDoS resilience requirements. The sector is **moderately concentrated**: hyperscalers and major Anycast networks (Cloudflare, AWS Route 53, Akamai, Google, Azure) capture the majority of enterprise and developer volume, while specialized providers (NS1, DNSimple, easyDNS, NextDNS) thrive in niche traffic-steering, developer-experience, and privacy-focused segments.

## ☁️ SaaS/Hosted Platforms

| Provider | Description | Starting Pricing | Free Tier / Trial Limit | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Amazon Route 53](https://amazon.com)** | Highly available and scalable cloud DNS web service offering latency-based routing, GeoDNS, health-check failover, private VPC zones, and 100% availability SLA. | $0.50/hosted zone/month + $0.40 per 1M queries | No general free tier; hosted zones deleted within 12 hours are free, Alias queries to AWS resources are free, and up to 50 AWS endpoint health checks are free | ~$638B+ annual revenue (Amazon) |
| **[Google Cloud DNS](https://google.com)** | Low-latency, global Anycast authoritative DNS service featuring private zones, routing policies, managed DNSSEC, and tight Google Cloud IAM integration. | $0.20/managed zone/month + $0.40 per 1M queries | No permanent free tier; $300 free trial credit for 90 days for new GCP customers | ~$350B+ annual revenue (Alphabet) |
| **[Microsoft Azure DNS](https://microsoft.com)** | Cloud-hosted authoritative DNS service running on Microsoft's global Anycast name server network with Azure RBAC, private zones, and Traffic Manager integration. | $0.50/hosted zone/month (first 25 zones) + $0.40 per 1M queries | No permanent free tier; $200 free trial credit for 30 days for new Azure accounts | ~$245B+ annual revenue (Microsoft) |
| **[IBM NS1 Connect](https://ibm.com)** | Intelligent enterprise authoritative DNS and traffic-steering platform using real-time telemetry and Filter Chain routing to optimize global application delivery. | $108/month (Essentials plan) | Free Developer Account: 5M queries/month, 500 DNS records, 1 Filter Chain, 2 monitors; plus 30-day full-featured free trial | ~$62B+ annual revenue (IBM) |
| **[Oracle Cloud Infrastructure DNS (formerly Dyn)](https://oracle.com)** | Enterprise Anycast authoritative DNS network providing global traffic management, health-checked failover, secondary DNS, and DDoS protection. | $0.85 per 1M queries (Pay As You Go) | No standalone Always Free DNS quota; $300 free trial credit for 30 days (trial accounts limited to 5 public zones, 25,000 records/zone) | ~$53B+ annual revenue (Oracle) |
| **[Akamai Edge DNS](https://akamai.com)** | Carrier-grade cloud authoritative DNS service engineered for massive DDoS resilience, secondary DNS architectures, and global Anycast availability. | Enterprise contract (flat-rate per zone/scale, custom quote) | No permanent free tier; limited-time PoC/evaluation trials available via sales | ~$4.21B annual revenue (FY 2025) |
| **[Cloudflare DNS](https://cloudflare.com)** | Global Anycast authoritative DNS platform delivering sub-10ms resolution, built-in DDoS mitigation, one-click DNSSEC, and Terraform/API automation. | $20/month billed annually ($25/month monthly) for Pro plan | Unlimited DNS queries forever; limited to 200 DNS records per zone (post-Sep 2024) and 8-day DNS analytics retention | ~$2.17B annual revenue (FY 2025) |
| **[DNSimple](https://dnsimple.com)** | Developer-friendly hosted DNS and domain automation platform offering Anycast name servers, ALIAS records, one-click DNSSEC, and clean REST APIs. | $0/month base (Solo plan) + $0.50/hosted zone/month | 50,000 free queries/zone/month and up to 100 records/zone on Solo plan; 30-day free trial for paid tiers | ~$7M ARR (~$10M–$17M est. valuation, private) |
| **[easyDNS](https://easydns.com)** | Managed Anycast DNS provider featuring proactive failover monitoring, GeoDNS routing, secondary DNS redundancy, and integrated domain management. | $20/year (DNS Standard, without domain registration) | No permanent free standalone Anycast tier; 30-day free trial for Standard, Pro, or Enterprise tiers | Privately held, undisclosed (~300K domains, ~100K customers) |
| **[NextDNS](https://nextdns.io)** | Cloud-based programmable DNS service providing granular traffic filtering, encrypted DNS (DoH/DoT/DoQ), and custom rewrite rules across devices and networks. | $1.99/month ($19.90/year) for Pro plan | 300,000 queries/month forever (unlimited devices/configs; reverts to standard non-filtering resolver if exceeded) | Privately held, undisclosed (bootstrapped) |

## 🛠️ Open-Source GitHub Projects

Sorted by GitHub Stars_Count (descending):

- **[CoreDNS (`coredns/coredns`)](https://github.com/coredns/coredns)** [![GitHub_Stars](https://img.shields.io/github/stars/coredns/coredns?style=social&color=white)](https://github.com/coredns/coredns/stargazers)  
  CNCF graduated Go-based DNS server chaining modular plugins for Kubernetes service discovery, etcd/file/SQL authoritative zones, Prometheus metrics, and DNS-over-TLS/gRPC.

- **[ExternalDNS (`kubernetes-sigs/external-dns`)](https://github.com/kubernetes-sigs/external-dns)** [![GitHub_Stars](https://img.shields.io/github/stars/kubernetes-sigs/external-dns?style=social&color=white)](https://github.com/kubernetes-sigs/external-dns/stargazers)  
  Kubernetes SIGs project that automatically synchronizes exposed Kubernetes Services and Ingresses with external authoritative DNS providers.

- **[miekg/dns (`miekg/dns`)](https://github.com/miekg/dns)** [![GitHub_Stars](https://img.shields.io/github/stars/miekg/dns?style=social&color=white)](https://github.com/miekg/dns/stargazers)  
  The foundational Go DNS library powering CoreDNS and many custom authoritative/recursive DNS servers and clients.

- **[doggo (`mr-karan/doggo`)](https://github.com/mr-karan/doggo)** [![GitHub_Stars](https://img.shields.io/github/stars/mr-karan/doggo?style=social&color=white)](https://github.com/mr-karan/doggo/stargazers)  
  Modern CLI DNS client written in Go with human-readable and JSON output, supporting DoH, DoT, DoQ, and DNSSEC debugging.

- **[PowerDNS Authoritative Server (`PowerDNS/pdns`)](https://github.com/PowerDNS/pdns)** [![GitHub_Stars](https://img.shields.io/github/stars/PowerDNS/pdns?style=social&color=white)](https://github.com/PowerDNS/pdns/stargazers)  
  Industry-standard GPL-2.0 authoritative name server supporting SQL (PostgreSQL, MySQL, SQLite), LDAP, and LMDB backends, REST APIs, automated DNSSEC, and GeoIP routing.

- **[DNSControl (`StackExchange/dnscontrol`)](https://github.com/StackExchange/dnscontrol)** [![GitHub_Stars](https://img.shields.io/github/stars/StackExchange/dnscontrol?style=social&color=white)](https://github.com/StackExchange/dnscontrol/stargazers)  
  MIT-licensed opinionated Infrastructure-as-Code tool by Stack Exchange syncing declarative JavaScript DNS configs simultaneously across Cloudflare, Route 53, PowerDNS, BIND, and 30+ providers.

- **[OctoDNS (`octodns/octodns`)](https://github.com/octodns/octodns)** [![GitHub_Stars](https://img.shields.io/github/stars/octodns/octodns?style=social&color=white)](https://github.com/octodns/octodns/stargazers)  
  GitHub's open-source Python DNS-as-Code framework managing multi-provider authoritative DNS zones from YAML files with safe dry-run diffs and multi-CDN failover.

- **[PowerDNS-Admin (`PowerDNS-Admin/PowerDNS-Admin`)](https://github.com/PowerDNS-Admin/PowerDNS-Admin)** [![GitHub_Stars](https://img.shields.io/github/stars/PowerDNS-Admin/PowerDNS-Admin?style=social&color=white)](https://github.com/PowerDNS-Admin/PowerDNS-Admin/stargazers)  
  Full-featured web-based DNS control panel for PowerDNS Authoritative Server with RBAC, SAML/OAuth, and zone templating.

- **[q (`natesales/q`)](https://github.com/natesales/q)** [![GitHub_Stars](https://img.shields.io/github/stars/natesales/q?style=social&color=white)](https://github.com/natesales/q/stargazers)  
  Tiny, feature-rich command-line DNS client supporting DNS-over-QUIC, DoH, DoT, DNSSEC, and structured JSON output.

- **[ExaBGP (`Exa-Networks/exabgp`)](https://github.com/Exa-Networks/exabgp)** [![GitHub_Stars](https://img.shields.io/github/stars/Exa-Networks/exabgp?style=social&color=white)](https://github.com/Exa-Networks/exabgp/stargazers)  
  BGP Swiss army knife used to announce Anycast BGP IP prefixes across distributed authoritative DNS nodes with automated health-check withdrawal.

- **[DNSViz (`dnsviz/dnsviz`)](https://github.com/dnsviz/dnsviz)** [![GitHub_Stars](https://img.shields.io/github/stars/dnsviz/dnsviz?style=social&color=white)](https://github.com/dnsviz/dnsviz/stargazers)  
  Tool suite for visualizing and auditing DNSSEC authentication chains and zone configuration health.

- **[BIND 9 (`isc-projects/bind9`)](https://github.com/isc-projects/bind9)** [![GitHub_Stars](https://img.shields.io/github/stars/isc-projects/bind9?style=social&color=white)](https://github.com/isc-projects/bind9/stargazers)  
  Internet Systems Consortium's (ISC) foundational MPL-2.0 DNS suite providing full-featured authoritative zones, inline DNSSEC signing, Catalog Zones, and RPZ.

- **[deSEC Stack (`desec-io/desec-stack`)](https://github.com/desec-io/desec-stack)** [![GitHub_Stars](https://img.shields.io/github/stars/desec-io/desec-stack?style=social&color=white)](https://github.com/desec-io/desec-stack/stargazers)  
  Open-source, security-first authoritative DNS hosting stack with REST API, automated DNSSEC, and Dockerized deployment.

- **[NSD - Name Server Daemon (`NLnetLabs/nsd`)](https://github.com/NLnetLabs/nsd)** [![GitHub_Stars](https://img.shields.io/github/stars/NLnetLabs/nsd?style=social&color=white)](https://github.com/NLnetLabs/nsd/stargazers)  
  BSD-licensed authoritative-only, high-performance DNS server by NLnet Labs powering root and top-level domain (TLD) name servers worldwide.

- **[gdnsd (`gdnsd/gdnsd`)](https://github.com/gdnsd/gdnsd)** [![GitHub_Stars](https://img.shields.io/github/stars/gdnsd/gdnsd?style=social&color=white)](https://github.com/gdnsd/gdnsd/stargazers)  
  High-performance authoritative-only DNS server written in C with built-in GeoIP, weighted round-robin, and health-checked failover.

- **[Zonemaster (`zonemaster/zonemaster`)](https://github.com/zonemaster/zonemaster)** [![GitHub_Stars](https://img.shields.io/github/stars/zonemaster/zonemaster?style=social&color=white)](https://github.com/zonemaster/zonemaster/stargazers)  
  Open-source DNS delegation and DNSSEC quality validation suite maintained by AFNIC and The Swedish Internet Foundation.

- **[dnsperf (`DNS-OARC/dnsperf`)](https://github.com/DNS-OARC/dnsperf)** [![GitHub_Stars](https://img.shields.io/github/stars/DNS-OARC/dnsperf?style=social&color=white)](https://github.com/DNS-OARC/dnsperf/stargazers)  
  Industry-standard open-source authoritative DNS benchmarking tool measuring maximum queries-per-second (QPS), latency distributions, and packet loss.

- **[Knot DNS (`CZ-NIC/knot`)](https://github.com/CZ-NIC/knot)** [![GitHub_Stars](https://img.shields.io/github/stars/CZ-NIC/knot?style=social&color=white)](https://github.com/CZ-NIC/knot/stargazers)  
  High-performance, multi-threaded open-source authoritative DNS server developed by CZ.NIC featuring automatic DNSSEC signing, Zone-as-Code, and XDP/eBPF packet acceleration.

- **[nsedit (`tuxis-ie/nsedit`)](https://github.com/tuxis-ie/nsedit)** [![GitHub_Stars](https://img.shields.io/github/stars/tuxis-ie/nsedit?style=social&color=white)](https://github.com/tuxis-ie/nsedit/stargazers)  
  Lightweight PHP/JavaScript web interface for managing PowerDNS authoritative zones via REST API.

- **[OpenDNSSEC (`opendnssec/opendnssec`)](https://github.com/opendnssec/opendnssec)** [![GitHub_Stars](https://img.shields.io/github/stars/opendnssec/opendnssec?style=social&color=white)](https://github.com/opendnssec/opendnssec/stargazers)  
  Turnkey open-source DNSSEC signer and key management system integrating with HSMs (PKCS#11) for automated zone signing.

- **[Yadifa (`yadifa/yadifa`)](https://github.com/yadifa/yadifa)** [![GitHub_Stars](https://img.shields.io/github/stars/yadifa/yadifa?style=social&color=white)](https://github.com/yadifa/yadifa/stargazers)  
  Lightweight, multi-threaded BSD-licensed authoritative DNS server written in C by EURid with low memory footprint and dynamic zone updates.

**Frameworks for building custom systems**: Combine **PowerDNS Authoritative** or **Knot DNS** (with **PowerDNS-Admin** for multi-tenant UI/APIs) with **DNSControl / OctoDNS** (for GitOps zone management), **ExternalDNS** (for Kubernetes), and **ExaBGP** for a carrier-grade, self-hosted Anycast authoritative DNS platform.

## 🤝 How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## ⭐ Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Managed-Authoritative-DNS&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Managed-Authoritative-DNS&type=date&legend=top-left)
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Managed-Authoritative-DNS&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Managed-Authoritative-DNS&type=date&legend=top-left)

## 💖 Support

Thank you for checking out **Awesome-Managed-Authoritative-DNS**! 🙏 If you found this curated list helpful, please consider:
- ⭐ **Starring** the repository
- 🍴 **Forking** and contributing new projects or updates
- 📢 **Sharing** it with your network and DevOps/SRE colleagues
- ☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)**

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.

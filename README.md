# Awesome-Managed-Authoritative-DNS

# Top Managed Authoritative DNS Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Authoritative Name Servers, Anycast DNS Routing, DNSSEC Signing, GeoDNS & DNS-as-Code Automation*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Managed Authoritative DNS**. These systems host and serve authoritative DNS zones (`A`, `AAAA`, `CNAME`, `MX`, `TXT`, `SRV`, `CAA`, `SVCB/HTTPS`) with sub-millisecond Anycast resolution, automated DNSSEC key rotation, GeoDNS / latency-based traffic steering, health-checked failover, and declarative DNS-as-Code workflows.

**Examples** include Cloudflare DNS, Amazon Route 53, NS1 (IBM), Dyn (Oracle), Google Cloud DNS, Azure DNS, DNSimple, easyDNS, NextDNS, and Akamai Edge DNS (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for high-performance authoritative DNS servers (PowerDNS, Knot DNS, NSD, CoreDNS, BIND 9, Yadifa), DNS-as-Code / GitOps orchestration engines (DNSControl, OctoDNS, ExternalDNS), web-based DNS control panels (PowerDNS-Admin), and DNS benchmarking/security verification suites — ideal for network engineers, SREs, and cloud architects building resilient, self-hosted Anycast DNS infrastructure.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Cloudflare DNS](https://cloudflare.com)**  
  Global Anycast authoritative DNS platform delivering sub-10ms resolution, built-in DDoS mitigation, one-click DNSSEC, and Terraform/API automation.

- **[Amazon Route 53](https://amazon.com)**  
  Highly available and scalable cloud DNS web service offering latency-based routing, GeoDNS, health-check failover, private VPC zones, and 100% availability SLA.

- **[IBM NS1 Connect](https://ibm.com)**  
  Intelligent enterprise authoritative DNS and traffic-steering platform using real-time telemetry and Filter Chain routing to optimize global application delivery.

- **[Oracle Cloud Infrastructure DNS (formerly Dyn)](https://oracle.com)**  
  Enterprise Anycast authoritative DNS network providing global traffic management, health-checked failover, secondary DNS, and DDoS protection.

- **[Google Cloud DNS](https://google.com)**  
  Low-latency, global Anycast authoritative DNS service featuring private zones, routing policies, managed DNSSEC, and tight Google Cloud IAM integration.

- **[Microsoft Azure DNS](https://microsoft.com)**  
  Cloud-hosted authoritative DNS service running on Microsoft's global Anycast name server network with Azure RBAC, private zones, and Traffic Manager integration.

- **[DNSimple](https://dnsimple.com)**  
  Developer-friendly hosted DNS and domain automation platform offering Anycast name servers, ALIAS records, one-click DNSSEC, and clean REST APIs.

- **[easyDNS](https://easydns.com)**  
  Managed Anycast DNS provider featuring proactive failover monitoring, GeoDNS routing, secondary DNS redundancy, and integrated domain management.

- **[NextDNS](https://nextdns.io)**  
  Cloud-based programmable DNS service providing granular traffic filtering, encrypted DNS (DoH/DoT/DoQ), and custom rewrite rules across devices and networks.

- **[Akamai Edge DNS](https://akamai.com)**  
  Carrier-grade cloud authoritative DNS service engineered for massive DDoS resilience, secondary DNS architectures, and global Anycast availability.

## Open-Source GitHub Projects

- **[PowerDNS Authoritative Server (`PowerDNS/pdns`)](https://github.com)**  
  Industry-standard GPL-2.0 authoritative name server supporting SQL (PostgreSQL, MySQL, SQLite), LDAP, and LMDB backends, REST APIs, automated DNSSEC, and GeoIP routing.

- **[Knot DNS (`CZ-NIC/knot`)](https://github.com)**  
  High-performance, multi-threaded open-source authoritative DNS server developed by CZ.NIC featuring automatic DNSSEC signing, Zone-as-Code, and XDP/eBPF packet acceleration.

- **[NSD - Name Server Daemon (`NLnetLabs/nsd`)](https://github.com)**  
  BSD-licensed authoritative-only, high-performance DNS server by NLnet Labs powering root and top-level domain (TLD) name servers worldwide.

- **[CoreDNS (`coredns/coredns`)](https://github.com)**  
  CNCF graduated Go-based DNS server chaining modular plugins for Kubernetes service discovery, etcd/file/SQL authoritative zones, Prometheus metrics, and DNS-over-TLS/gRPC.

- **[BIND 9 (`isc-projects/bind9`)](https://isc.org)**  
  Internet Systems Consortium's (ISC) foundational MPL-2.0 DNS suite providing full-featured authoritative zones, inline DNSSEC signing, Catalog Zones, and RPZ.

- **[Yadifa (`yadifa/yadifa`)](https://github.com)**  
  Lightweight, multi-threaded BSD-licensed authoritative DNS server written in C by EURid with low memory footprint and dynamic zone updates.

- **[DNSControl (`StackExchange/dnscontrol`)](https://github.com)**  
  MIT-licensed opinionated Infrastructure-as-Code tool by Stack Exchange syncing declarative JavaScript DNS configs simultaneously across Cloudflare, Route 53, PowerDNS, BIND, and 30+ providers.

- **[OctoDNS (`octodns/octodns`)](https://github.com)**  
  GitHub's open-source Python DNS-as-Code framework managing multi-provider authoritative DNS zones from YAML files with safe dry-run diffs and multi-CDN failover.

- **[ExternalDNS (`kubernetes-sigs/external-dns`)](https://github.com)**  
  Kubernetes SIGs controller synchronizing exposed Ingresses, Services, and Gateway API routes automatically with PowerDNS, CoreDNS, Cloudflare, Route 53, and RFC 2136 servers.

- **[PowerDNS-Admin (`PowerDNS-Admin/PowerDNS-Admin`)](https://github.com)**  
  Popular open-source Python/Flask web control panel for PowerDNS featuring RBAC user management, SSO/SAML/OIDC login, zone templates, and full audit logging.

- **[gdnsd (`gdnsd/gdnsd`)](https://github.com)**  
  Fast, multi-threaded GPL-3.0 authoritative-only DNS server written in C specializing in MaxMind GeoIP-based dynamic traffic steering and active health-check failover.

- **[Technitium DNS Server (`TechnitiumSoftware/DnsServer`)](https://github.com)**  
  Cross-platform GPL-3.0 self-hosted authoritative and recursive DNS server with a modern web GUI, primary/secondary zone transfers, DNSSEC, and DoH/DoT/DoQ support.

- **[Designate (`openstack/designate`)](https://github.com)**  
  OpenStack's Apache-2.0 multi-tenant DNS-as-a-Service (DNSaaS) control plane orchestrating PowerDNS, BIND 9, and Knot DNS backends via REST APIs.

- **[Hickory DNS (`hickory-dns/hickory-dns`)](https://github.com)**  
  Memory-safe, asynchronous Rust DNS client, stub resolver, and authoritative name server supporting DNSSEC, DNS-over-HTTPS (DoH), and DNS-over-QUIC (DoQ).

- **[PolarDNS (`oryxlabs/PolarDNS`)](https://github.com)**  
  Specialized open-source Python authoritative DNS server designed for security researchers and protocol engineers to test DNS resolvers and malformed packet edge cases.

- **[dnspython (`rthalley/dnspython`)](https://github.com)**  
  Comprehensive ISC-licensed DNS toolkit for Python supporting zone transfers (AXFR/IXFR), dynamic updates (RFC 2136), DNSSEC validation, and DoH/DoT/DoQ queries.

- **[dnsperf & flamethrower (`DNS-OARC/dnsperf`)](https://github.com)**  
  Industry-standard open-source authoritative DNS benchmarking tools measuring maximum queries-per-second (QPS), latency distributions, and packet loss.

### Additional Strong Open-Source Options

- **[BIRD Internet Routing Daemon (`BIRD`)](https://nic.cz)** and **[ExaBGP (`Exa-Networks/exabgp`)](https://github.com)** for announcing Anycast BGP IP prefixes across distributed authoritative DNS nodes with automated health-check withdrawal.
- **[Zonemaster (`zonemaster/zonemaster`)](https://github.com)** for an open-source DNS delegation and DNSSEC quality validation suite maintained by AFNIC and The Swedish Internet Foundation.
- **[DNSViz (`dnsviz/dnsviz`)](https://github.com)** for visualizing and auditing DNSSEC authentication chains and zone configuration health.
- **[erugo / nsedit (`tuxis-ie/nsedit`)](https://github.com)** for a lightweight PHP/JavaScript web interface managing PowerDNS authoritative zones via REST API.
- **[doggo (`mr-karan/doggo`)](https://github.com)** and **[q (`natesales/q`)](https://github.com)** for modern CLI DNS debugging clients supporting JSON output, DNSSEC, DoH, DoT, and DoQ.

**Frameworks for building custom systems**: Combine **PowerDNS Authoritative** or **Knot DNS** (with **PowerDNS-Admin** or **Designate** for multi-tenant UI/APIs) with **DNSControl / OctoDNS** (for GitOps zone management), **ExternalDNS** (for Kubernetes), and **BIRD BGP** for a carrier-grade, self-hosted Anycast authoritative DNS platform.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.

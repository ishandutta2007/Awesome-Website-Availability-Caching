<p align="center">
  <img src="assets/banner.svg" alt="Awesome Website Availability & Caching" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# ⚡ Awesome-Website-Availability-Caching

## 🌐 Top Website Availability & Caching Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on CDN Caching, Origin Failover & Edge Availability*  

**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Website Availability & Caching**. These tools keep websites reachable and fast by caching content at the edge, serving stale copies when origins fail, and routing traffic intelligently across global points of presence.

**Examples** include Cloudflare Always Online, Fastly, Akamai, AWS CloudFront, Vercel Edge Network, Netlify Edge, Bunny.net, Imperva, KeyCDN, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This section is notably thin compared to other categories. Building a *global* CDN network requires physical infrastructure and peering relationships that no open-source project replicates. The open-source options listed here are primarily **self-hosted caching proxies and origin-mirroring tools**—useful for smaller deployments, homelabs, or as a pull-zone layer in front of a single origin. They do not replace a distributed CDN for global availability.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## 📋 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⚠️ Disclaimer](#️-disclaimer)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)



## 📊 Sector Overview & Market Dynamics

The global Content Delivery Network (CDN) and edge availability market is estimated at **$26.5 billion to $37.4 billion** in 2025–2026, driven by video streaming, edge compute, and integrated DDoS/WAF security. The sector is **moderately to highly concentrated** at the top—dominated by hyperscalers and major incumbents (Akamai, Cloudflare, AWS CloudFront)—while maintaining a competitive, fragmented long tail of developer-focused and regional providers (such as Fastly, Vercel, Netlify, Bunny.net, and KeyCDN).

## ☁️ SaaS/Hosted Platforms

| Product | Description | Starting / Tier Pricing | Free Tier / Trial Limits | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[AWS CloudFront](https://aws.amazon.com/cloudfront/)** | CDN with origin failover, high-speed origin routing, and bundled WAF, DDoS protection, Route 53, and S3 credits. | Flat-rate plans: **$15/mo** (Pro), **$200/mo** (Business), **$1,000/mo** (Premium); pay-as-you-go from **$0.085/GB** (NA/EU). | **Always Free:** **1 TB** data transfer out, **10M** HTTP/HTTPS requests, and **2M** CloudFront Function invocations/month. | **~$100B+ ARR** (AWS segment; Amazon >$600B rev) |
| **[Akamai](https://www.akamai.com/)** | Enterprise CDN (Ion, Dynamic Site Accelerator) with HTTP 103 Early Hints and EdgeWorkers for custom error responses when origins are down. | **Custom enterprise contracts** (volume-commit TB pricing); Akamai Cloud compute starts at **$5/mo** (Nanode 1GB). | **Sales-assisted trial:** **15 TB** allowance for Ion Standard CDN, or **30–60 day** trials for security tools; **$100** credit for Cloud compute. | **~$4.39B TTM rev** ($4.21B FY2025 rev) |
| **[Cloudflare Always Online](https://developers.cloudflare.com/cache/how-to/always-online/)** | Serves stale or Internet Archive-cached versions of popular pages when the origin is unreachable (connection errors, not 5XX). | **Pro:** **$20/mo** (annual) or **$25/mo** (monthly); **Business:** **$200/mo** (annual) or **$250/mo** (monthly). | **Free Forever:** **$0/mo**; Always Online crawls once every **30 days** (vs. 15 days on Pro, 5 days on Business); static pages only. | **~$2.5B–$2.7B TTM rev** ($2.17B FY2025 rev) |
| **[Fastly](https://www.fastly.com/)** | Programmable edge CDN with Full Site Delivery, WebSockets, TLS, Image Optimizer, and high-rate cache purging (12k–100k/hr). | Pay-as-you-go per GB & per 10k requests (region-dependent); legacy online accounts carried a **$50/mo** minimum. | **Free Tier:** Limited monthly allowance for Network Services & Compute upon sign-up; billed only if exceeding free allotments. | **~$730M–$746M** (2026 outlook; $624M FY2025 rev) |
| **[Vercel Edge Network](https://vercel.com/)** | Global delivery network with automatic routing, region failover, and Edge Middleware. | **Pro:** **$20/seat/mo** (includes $20 usage credit, 1 TB data transfer, and pay-as-you-go scaling). | **Hobby (Free Forever, non-commercial only):** **100 GB** data transfer, **1M** CDN requests, **1M** function invocations, **4 CPU-hours**/mo. | **~$500M–$700M ARR** ($9.3B valuation, Sept 2025) |
| **[Imperva](https://www.imperva.com/)** | Secure CDN combining caching, load balancing, failover, Cloud WAF, and a Waiting Room for peak traffic queuing. | **Quote-only enterprise tiers** (Pro, Business, Enterprise WAAP); annual platform commits typically **$10,000+/yr** based on clean bandwidth. | **30-day free trial** for Cloud Security/WAF & CDN (sales-assisted; capped at **100 Mbps** clean traffic threshold). | **~$500M rev** (acquired by Thales for **$3.6B**) |
| **[Netlify Edge](https://www.netlify.com/platform/core/edge/)** | Global edge network with atomic deploys, instant cache invalidation, and Edge Functions (70+ locations, 99.99% uptime SLA). | **Personal:** **$9/mo** (1,000 credits); **Pro:** **$20/mo** (3,000 credits, unlimited team members). | **Free Forever:** **300 credits/mo** hard cap (~15 GB bandwidth at 20 credits/GB, ~2 credits per 10k requests; sites pause if exhausted). | **~$100M–$130M ARR** (~$2B valuation) |
| **[Bunny.net](https://bunny.net/)** | Cost-effective CDN with Standard Network (full PoPs) and Volume Network (fewer PoPs, bulk delivery) plus Edge Storage. | Pay-as-you-go from **$0.01/GB** (Standard NA/EU) with a **$1/mo** minimum invoice; Storage from **$0.01/GB/mo**. | **14-day free trial** for CDN/Stream (no ongoing free CDN tier; **Bunny DNS** is free for up to **500 domains**). | **~$8M–$13M est. rev** (private; $6M Series A) |
| **[KeyCDN](https://www.keycdn.com/)** | Pay-as-you-go CDN with Pull/Push Zones, instant cache purging, custom TLS, and REST API. | **$0.04/GB** (first 10 TB NA/EU, down to $0.01/GB); **$4/mo** minimum usage fee; **$49** minimum prepaid credit top-up. | **14-day free trial** with **no credit card** required (includes full platform features, edge rules, and API). | **~$1M–$5M est. rev** (private, bootstrapped) |



## 🛠️ Open-Source GitHub Projects

- **[Caddy](https://github.com/caddyserver/caddy)** [![GitHub_Stars](https://img.shields.io/github/stars/caddyserver/caddy?style=social&color=white)](https://github.com/caddyserver/caddy/stargazers)  
  Modern, memory-safe web server and reverse proxy written in Go with automatic HTTPS, active/passive health checks, and origin failover; supports HTTP caching plugins (e.g., Souin) for edge-style caching.

- **[Traefik](https://github.com/traefik/traefik)** [![GitHub_Stars](https://img.shields.io/github/stars/traefik/traefik?style=social&color=white)](https://github.com/traefik/traefik/stargazers)  
  Cloud-native edge router and reverse proxy with dynamic service discovery, circuit breakers, retries, and health-check-based failover; extensible with caching middleware.

- **[Nginx](https://github.com/nginx/nginx)** [![GitHub_Stars](https://img.shields.io/github/stars/nginx/nginx?style=social&color=white)](https://github.com/nginx/nginx/stargazers)  
  High-performance HTTP server and caching reverse proxy (`proxy_cache`); supports `proxy_cache_use_stale` and `stale-if-error` directives to serve cached content during origin outages.

- **[Envoy](https://github.com/envoyproxy/envoy)** [![GitHub_Stars](https://img.shields.io/github/stars/envoyproxy/envoy?style=social&color=white)](https://github.com/envoyproxy/envoy/stargazers)  
  Cloud-native C++ edge and service proxy featuring advanced load balancing, outlier detection, circuit breaking, and HTTP caching filters for resilient origin failover.

- **[Pingora](https://github.com/cloudflare/pingora)** [![GitHub_Stars](https://img.shields.io/github/stars/cloudflare/pingora?style=social&color=white)](https://github.com/cloudflare/pingora/stargazers)  
  Cloudflare's open-source, memory-safe Rust framework for building fast, reliable, and programmable HTTP/1/2/3 proxies and caching layers at scale.

- **[HAProxy](https://github.com/haproxy/haproxy)** [![GitHub_Stars](https://img.shields.io/github/stars/haproxy/haproxy?style=social&color=white)](https://github.com/haproxy/haproxy/stargazers)  
  Industry-standard TCP/HTTP load balancer and reverse proxy with fast health checks, automatic origin failover, and built-in small-object HTTP caching.

- **[Varnish Cache](https://github.com/varnishcache/varnish-cache)** [![GitHub_Stars](https://img.shields.io/github/stars/varnishcache/varnish-cache?style=social&color=white)](https://github.com/varnishcache/varnish-cache/stargazers)  
  Established open-source HTTP accelerator and caching proxy with VCL programmability and **grace mode** to keep serving stale content when origin backends fail.

- **[Apache Traffic Server](https://github.com/apache/trafficserver)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/trafficserver?style=social&color=white)](https://github.com/apache/trafficserver/stargazers)  
  High-performance, modular HTTP/1.1 & HTTP/2 caching proxy and CDN origin/edge server designed for large-scale caching hierarchies.

- **[Souin](https://github.com/darkweak/souin)** [![GitHub_Stars](https://img.shields.io/github/stars/darkweak/souin?style=social&color=white)](https://github.com/darkweak/souin/stargazers)  
  RFC-compliant HTTP cache middleware for Caddy, Traefik, Nginx, and standalone Go proxies, supporting stale-while-revalidate, stale-if-error, and distributed cache backends.

- **[Abilian CDN](https://pypi.org/project/abilian-cdn/)** *(PyPI)*  
  Self-hosted content delivery service that caches files from S3 (or MinIO/Garage) on local disk and serves them with proper caching headers, byte ranges, signed URLs, and a **pull zone** feature that keeps serving cached copies when the origin goes down.

**Frameworks for building custom systems**: **Nginx** (`proxy_cache_use_stale`), **Varnish** (grace mode), and **Souin** (`stale-if-error`) can serve stale content when backends fail, while **Pingora** enables building custom Rust-based edge proxies. However, none of these provide the global edge network, automatic Internet Archive integration, or multi-PoP failover that commercial CDNs offer.



## 🤝 How to Contribute



1. Fork the repo.

2. Add/edit entries in `README.md` (follow existing format).

3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.

4. Submit PR with a short explanation.



Star the repo if you find it useful!



## ⚠️ Disclaimer



- This is a **community-curated** list — not exhaustive and not an endorsement.

- **Critical scope note**: Open-source projects listed here are self-hosted caching proxies or origin-mirroring tools, **not replacements for a global CDN**. They cannot provide multi-region edge distribution, DDoS absorption at carrier scale, or Internet Archive fallback. Use them for single-origin caching, homelabs, or as a pull-zone layer—not as a drop-in Cloudflare/Akamai alternative.

- Cloudflare Always Online has significant limitations: it only activates on origin *unreachability* (not 5XX errors), cannot serve dynamic content, and relies on Internet Archive crawls that may be up to 30 days stale on free plans .

- SaaS pricing and feature availability change frequently; the tiers and limits cited are from public documentation as of early 2026 and may not reflect current offerings.



## ⭐ Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Website-Availability-Caching&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Website-Availability-Caching&type=date&legend=top-left)

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Website-Availability-Caching&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Website-Availability-Caching&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome Website Availability & Caching**! 🙏

If you found this curated list helpful, please consider:
- ⭐ **Starring** the repository
- 🍴 **Forking** and contributing new tools or updates
- 📢 **Sharing** it with your team and community
- ☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)**

---

**Made for web operations engineers, homelab operators, and developers evaluating caching and availability strategies.**  

Let's make website caching and failover more transparent, self-hostable, and realistically scoped.

# Awesome-Website-Availability-Caching

# Top Website Availability & Caching Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on CDN Caching, Origin Failover & Edge Availability*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Website Availability & Caching**. These tools keep websites reachable and fast by caching content at the edge, serving stale copies when origins fail, and routing traffic intelligently across global points of presence.

**Examples** include Cloudflare Always Online, Fastly, Akamai, AWS CloudFront, Vercel Edge Network, Netlify Edge, Bunny.net, Imperva, KeyCDN, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This section is notably thin compared to other categories. Building a *global* CDN network requires physical infrastructure and peering relationships that no open-source project replicates. The open-source options listed here are primarily **self-hosted caching proxies and origin-mirroring tools**—useful for smaller deployments, homelabs, or as a pull-zone layer in front of a single origin. They do not replace a distributed CDN for global availability.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Cloudflare Always Online](https://developers.cloudflare.com/cache/how-to/always-online/)**  
  Serves stale or Internet Archive-cached versions of popular pages when the origin is unreachable; triggers only on connection failure (not origin 5XX errors), cannot serve dynamic content, and crawl intervals range from every 30 days (Free) to every 5 days (Business/Enterprise) .

- **[Fastly](https://www.fastly.com/)**  
  Programmable CDN with Full Site Delivery packages starting at 100M requests/month (Basic) up to 5B requests/month (Ultimate); includes WebSockets, TLS, Image Optimizer, and purge rates from 12k to 100k per hour depending on tier .

- **[Akamai](https://www.akamai.com/)**  
  Enterprise CDN with Ion and Dynamic Site Accelerator products; supports Early Hints (HTTP 103) to preload critical resources and EdgeWorkers for JavaScript compute at the edge, including custom error responses when origins are down .

- **[AWS CloudFront](https://aws.amazon.com/cloudfront/)**  
  Fixed-rate pricing plans ($0 free, $15 Pro, $200 Business, $1000 Premium) bundling CDN, WAF, DDoS protection, Route 53, and S3 credits with no overage fees; includes origin failover and high-speed origin routing .

- **[Vercel Edge Network](https://vercel.com/)**  
  Global delivery network with automatic routing, region failover, and Edge Middleware; Hobby tier includes 1M edge requests and 100 GB transfer, Pro ($20/month) includes 10M requests and 1 TB with pay-as-you-go overage .

- **[Netlify Edge](https://www.netlify.com/platform/core/edge/)**  
  Global edge network with atomic deploys, instant cache invalidation, and Edge Functions for request/response modification; High-Performance Edge offers 70+ locations and 99.99% uptime SLA .

- **[Bunny.net](https://bunny.net/)**  
  CDN with Standard tier for full network performance and Volume tier (fewer PoPs) at flat $5/TB for large file delivery; positioned as a cost-effective alternative for downloads and video .

- **[Imperva](https://www.imperva.com/)**  
  Secure CDN combining caching, load balancing, and failover with security integration; includes a Waiting Room for traffic queuing during peak periods or maintenance .

- **[KeyCDN](https://www.keycdn.com/)**  
  Pay-as-you-go CDN with Pull Zones (origin fetch) and Push Zones (uploaded content); supports instant cache purging, custom TLS, REST API, and multi-CDN strategies; minimum $49 credit purchase .

## Open-Source GitHub Projects

- **[Abilian CDN](https://pypi.org/project/abilian-cdn/)**  
  Self-hosted content delivery service that caches files from S3 (or MinIO/Garage) on local disk and serves them with proper caching headers, byte ranges, signed URLs, and download statistics. Includes a **pull zone** feature that mirrors an existing site and **keeps serving its copy when the origin goes down**—the closest open-source analogue to Always Online-style failover for a single-server deployment .

### Additional Strong Open-Source Options

- **Varnish Cache** — Established open-source HTTP accelerator/caching proxy; widely used in front of origins for high-performance caching, though it does not provide global distribution or automatic origin failover on its own.
- **Nginx (proxy_cache)** — Built-in caching reverse proxy capability; suitable for self-hosted pull-zone caching with stale-while-revalidate and stale-if-error directives for serving cached content during origin outages.
- **Apache Traffic Server** — Open-source caching proxy and CDN origin server; supports large-scale caching hierarchies, though configuration complexity is higher than Nginx or Varnish.

**Frameworks for building custom systems**: **Abilian CDN** is the most directly relevant open-source project for availability-focused caching, as it explicitly handles origin-down fallback via its pull zone mechanism . For production self-hosted caching, **Nginx** with `proxy_cache_use_stale` or **Varnish** with grace mode can serve stale content when backends fail. However, none of these provide the global edge network, automatic Internet Archive integration, or multi-PoP failover that Cloudflare Always Online and commercial CDNs offer.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Critical scope note**: Open-source projects listed here are self-hosted caching proxies or origin-mirroring tools, **not replacements for a global CDN**. They cannot provide multi-region edge distribution, DDoS absorption at carrier scale, or Internet Archive fallback. Use them for single-origin caching, homelabs, or as a pull-zone layer—not as a drop-in Cloudflare/Akamai alternative.
- Cloudflare Always Online has significant limitations: it only activates on origin *unreachability* (not 5XX errors), cannot serve dynamic content, and relies on Internet Archive crawls that may be up to 30 days stale on free plans .
- SaaS pricing and feature availability change frequently; the tiers and limits cited are from public documentation as of early 2026 and may not reflect current offerings.

---

**Made for web operations engineers, homelab operators, and developers evaluating caching and availability strategies.**  
Let's make website caching and failover more transparent, self-hostable, and realistically scoped.

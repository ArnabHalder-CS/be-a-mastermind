# Architecture Overview (₹0 Zero-Crash Split Stack)

**BE A MASTERMIND 2.0** separates high-bandwidth static pages from stateful security sandboxes so hundreds of concurrent students can browse docs and run browser labs on a zero-cost cloud tier.

```text
[ Student Browser ]
        │
        ├──▶ Cloudflare Pages (https://beamastermind.pages.dev/)
        │       • Static Showcase, Curriculum Guides, Legal Policies
        │       • Unlimited static bandwidth & edge caching (_headers / _redirects)
        │
        └──▶ Render Cloud Backend (https://rockbank-academy.onrender.com/)
                • Isolated Flask Cyber Range & Verification Engine
                • PostgreSQL persistence + per-visitor sandbox isolation
                • IP burst rate limiting + 15-minute in-memory TTL cleanup
                • Fast /health keep-alive route
```

## Key Engineering Choices
1. **Zero-Bandwidth Frontend Offload:** Static landing views, SEO assets (`sitemap.xml`, `robots.txt`), and learning guides live on Cloudflare Pages so traffic spikes never hit backend RAM.
2. **Per-Visitor Sandbox Isolation:** Each visitor receives an isolated sandbox context so students cannot interfere with one another or write outside intentional lab scopes.
3. **512MB RAM Protection:** Heavy target routes are protected by lightweight IP burst rate limiting and scheduled garbage collection for expired in-memory lab state.
4. **Cross-Origin Separation:** The showcase frontend sits on Cloudflare Pages while the authenticated training engine handles isolated origin sessions cleanly.

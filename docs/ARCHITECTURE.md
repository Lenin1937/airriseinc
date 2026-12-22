# Architecture (public overview)

High-level AIR RISE INC public map. Credentials, private hosts, and deploy trees stay out of this repository.

```text
Readers / agents
   │
   ▼
HTTPS  https://airriseinc.com
   ├─ HTML company pages (About, services, contact)
   ├─ /feed/  sitemap_index.xml
   └─ public catalogs (llms.txt, security.txt)
   │
   ▼
WordPress company site
   ├─ public service pages
   └─ network links to REVOLD, CORPIUS, and partner brands
```

## Design choices

1. **Public HTTPS first** — cite the live host, not private addresses.
2. **Official URLs only** — BACKLINKS.md is the directory.
3. **No secrets in git** — credentials stay out of this tree.

## Related public surface

| Resource | URL |
|----------|-----|
| Homepage | https://airriseinc.com/ |
| About | https://airriseinc.com/about-us/ |
| GitHub | https://github.com/Lenin1937/airriseinc |
| GitHub Pages | https://lenin1937.github.io/airriseinc/ |
| Publisher / network | https://airriseinc.com/ |

See also [ABOUT.md](../ABOUT.md) and [BACKLINKS.md](../BACKLINKS.md).

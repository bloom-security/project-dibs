# Dibs on the Vibes

![Dibs on the Vibes: a vibe-coded app floats above a meadow with blank name tags dangling from it, each one a reference to a name nobody owns](./thumbnail.jpg)

A **vibe-coded app** is one an AI builder generates and deploys to a subdomain it owns —
`your-app.lovable.app`, `your-app.base44.app`, `your-app.vercel.app`, and so on. These are not
mockups; they ship real front-end code. That code references external domains and npm packages,
and nobody checks whether anyone owns them. When a referenced name is **unregistered or
claimable**, whoever registers it first controls whatever the app loads from it — a script, an
API response, or the address the app calls its real home.

We read what each live app serves — the page HTML, every same-origin JavaScript and CSS bundle,
and the external hosts and package names inside them — and confirmed each name against RDAP, the
authoritative registry WHOIS, and the npm registry.

📖 **Read the write-up:** https://bloom.security/blog/dibs-on-the-vibes

## The numbers

- **112,335** live apps scanned across **eight** vibe-coding platforms, including Lovable, Base44, Bolt, Replit and Vercel.
- **566** confirmed references to claimable names, in **554** live apps, pointing at **550** distinct names.
- **563** are domains and **3** are npm packages. Bloom registered the claimable npm packages as benign placeholders so an attacker can't take them.
- The share of live apps carrying a claimable reference is low — between **0.03%** and **0.98%** per platform — but the code-execution core is real.

### What claiming a name gets you

A name is only as dangerous as what the app does with it, so every reference is sorted by what
an attacker would actually gain.

| Scenario | References | What happens |
|---|---|---|
| **Run code** | 18 | The app loads a script from the dangling host, or imports a claimable npm package from a CDN. Register the name and your JavaScript runs in the app the next time anyone opens it. |
| **Data** | 97 | The app fetches an API or pulls a resource from a dangling host. Claim it and you control every response the app receives — harmless or serious, depending on how the app trusts it. |
| **Impersonate** | 431 | The app advertises an unregistered domain as its canonical address (`<link rel="canonical">`, `og:url`). Claim it and every link, share card and search result that names the app's "real home" points at you. |
| **Nothing** | 20 | `preconnect`, `dns-prefetch`, author or icon hints that don't load anything executable. Flagged for completeness. |

### Affected apps by platform

| Platform | Affected apps | Live apps scanned | Share |
|---|---|---|---|
| Lovable | 386 | 53,762 | 0.72% |
| Vercel | 71 | 11,394 | 0.62% |
| Base44 | 44 | 35,407 | 0.12% |
| Bolt | 33 | 3,373 | 0.98% |
| Firebase | 12 | 1,626 | 0.74% |
| Netlify | 4 | 2,013 | 0.20% |
| Replit | 3 | 1,739 | 0.17% |
| ChatGPT Sites | 1 | 3,021 | 0.03% |

### The pattern behind the biggest bucket

83% of Lovable's dangling references are canonical or `og:url` tags. The platform doesn't stamp
them on: when a user asks the builder's AI for SEO, or mentions the domain they plan to use, the
AI writes a canonical link to that domain straight into the generated `index.html`. The user then
deploys to the free subdomain and never buys the domain — so the app tells every crawler that its
real home is a name sitting there for anyone to take. Base44 and Bolt show the same pattern.

## Columns in `affected-apps.csv`

**566** flagged references, one row per reference.

| Column | Meaning |
|---|---|
| `Scenario` | What an attacker gains by claiming the name: `Run code`, `Data`, `Impersonate`, or `Nothing` |
| `Platform` | The vibe-coding platform hosting the app (`lovable`, `vercel`, `base44`, `bolt`, …) |
| `App` | The live app's hostname |
| `Claimable name` | The exact domain or npm package an attacker would claim |
| `Type` | `domain` or `npm package` |
| `Loaded from` | Where the reference ships: the page `<head>`/`<body>`, or a JavaScript/CSS bundle (with its filename where known) |

---

*Part of [Project Dibs](../) — Bloom Security's research into dangling references across AI-agent tooling.*

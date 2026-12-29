# Project Dibs

**Calling dibs on the AI supply chain — before someone else does.**

🔗 **Project site:** https://project-dibs.bloom.security/

Project Dibs is Bloom Security's research into **rotsquatting**: dangling references buried in
AI-agent tooling — skills, model repos, generated apps, config files — that point at package,
namespace, image, or domain names which are **unregistered, abandoned, or re-claimable**.

When an agent follows one of these references (installs the package, pulls the image, clones the
repo, fetches the URL), it runs whatever is behind that name — with the user's permissions. If
the name is free, anyone can claim it and quietly become the code the agent executes. We find
those names, and where it helps, we **claim them defensively** so an attacker can't.

## Rotsquatting vs. slopsquatting

| | Slopsquatting | **Rotsquatting** |
|---|---|---|
| Bet | A name an LLM might *hallucinate* | A name that already *rotted* |
| Nature | Probabilistic | **Deterministic** |
| Evidence | Might be referenced someday | **Already shipped** in real artifacts |

These aren't guesses about what an agent might type. They're real references, already published
in real tools, pointing at names that can be registered today.

## Why it works

AI tooling is written fast and trusts names implicitly. A `SKILL.md` says `pip install <x>`; a
model's `trust_remote_code` imports `<y>`; a generated site loads `<z>` from a CDN. Nobody checks
whether `<x>`, `<y>`, or `<z>` is still owned by who the author thought — or owned by anyone at
all. In a proof of concept, defensively-registered dependencies drew roughly **200,000 downloads
in the first 48 hours** of being published — a measure of how blindly these references are pulled.

## What's in this repo

| Surface | Folder | Status |
|---|---|---|
| **Agent skills** (`SKILL.md` + bundled scripts/manifests) | [`skill-rotsquatting/`](./skill-rotsquatting/) | Published — 11,830 flagged references |
| **Agent instruction files** (`AGENTS.md`, `CLAUDE.md`, editor rules) | [`instructed-to-fail/`](./instructed-to-fail/) | Published — 276 flagged references |
| **Vibe-coded apps** (Lovable, Base44, Bolt, Vercel, …) | [`dibs-on-the-vibes/`](./dibs-on-the-vibes/) | Published — 566 flagged references |
| **Dev container and editor configuration** (`devcontainer.json`, `.vscode/extensions.json`) | [`over-extended/`](./over-extended/) | Published - 2,274 flagged references |

More surfaces from the research will be rolled out here over time.

---

*Research by [Bloom Security](https://bloom.security). For the full story, see the
[Project Dibs site](https://project-dibs.bloom.security/) and the
[blog](https://bloom.security/blog/skill-rotsquatting).*

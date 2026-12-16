# Skill Rotsquatting

![Skill rotsquatting: a SKILL.md tells an agent to install example-utils; the package has a new owner; the agent runs a stranger's code as you](./thumbnail.png)

AI agent **skills** (`SKILL.md` files and their bundled scripts/manifests) routinely tell an
agent to install a package, clone a repo, pull a Docker image, or fetch a URL. When the
referenced name is **unregistered, abandoned, or re-claimable**, anyone can take the name,
and the next agent that runs the skill silently executes a stranger's code — with the user's
permissions. We call this **rotsquatting**: squatting on references that have *rotted*.

Unlike slopsquatting (betting on names an LLM might *hallucinate*), rotsquatting is
deterministic — these are real references, already shipped in published skills, pointing at
names that can be claimed today.

📖 **Read the write-up:** https://bloom.security/blog/skill-rotsquatting

## What's in here

| File | What it is |
|---|---|
| [`affected-skills.csv`](./affected-skills.csv) | Every flagged dangling reference found across public skill sources (repositories with ≥10 stars). 11,830 rows. |
| `thumbnail.png` | The diagram above. |

The CSV is a snapshot of the live appendix, which Bloom keeps updated:
**[Google Sheet →](https://docs.google.com/spreadsheets/d/1hPtRuKkOTIoTnn9c8oFXjs67QYd3VVO7DiaOC6EzZ9g/edit?gid=1499414972#gid=1499414972)**

## The numbers

- **11,830** flagged references across **9,432** unique skills, pointing at **5,328** unique rotted names.
- **3,816 registerable** — the name can be claimed right now by anyone.
- **6,492 owner-controlled** — the parent/namespace is held by the project owner (lower risk, still worth watching).
- **1,522 protected by Bloom** — names Bloom has already claimed defensively so an attacker can't.

### Reference types

| Type | Count |
|---|---|
| GitHub repo / account / Pages | 4,846 |
| npm | 3,518 |
| PyPI | 1,669 |
| Homebrew | 516 |
| Domain | 726 |
| Docker / Docker Hub | 386 |
| Rust crate | 130 |
| Go module | 29 |
| Other (VS Code ext., RubyGems, JSR) | 10 |

## Columns in `affected-skills.csv`

| Column | Meaning |
|---|---|
| `Reference Status` | `Registerable`, `Owner-controlled`, or `Protected by Bloom` |
| `Skill Source` | Where the skill was published (GitHub, LobeHub, agentskills.sh, …) |
| `Skill` | The skill's path within its repository |
| `Repository stars` | Stars on the host repository (popularity / blast radius) |
| `Rotted Reference Type` | Ecosystem of the dangling reference (npm, PyPI, GitHub repo, domain, …) |
| `Rotted Reference Name` | The exact name an attacker would claim |

---

*Part of [Project Dibs](../) — Bloom Security's research into dangling references across AI-agent tooling.*

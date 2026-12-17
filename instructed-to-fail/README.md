# Instructed to Fail

![Instruction rotsquatting: an agent reads an instruction file full of commands and follows the trail of packages to a name nobody holds](./thumbnail.jpg)

Agent **instruction files** (`AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, editor rule files and
their relatives) are where a project tells a coding agent how to work in it: which commands
build and test the code, which tools to install, which documentation to read. An agent treats
the file as standing orders and follows it in every session - and nobody checks the names
inside it. When a file tells the agent to use a name that **no longer exists, or never did**,
anyone can register it, and the next agent that follows its instructions runs or trusts a
stranger's code - with the user's permissions. We call this **instruction rotsquatting**.

Unlike skills, which an agent loads only when a task calls for them, instruction files are
loaded **unconditionally**. The commands in them were correct for the author, in a checkout
with dependencies installed, on the day they were written. An agent in a fresh clone or a
cloud sandbox runs the same line with none of that context.

📖 **Read the write-up:** https://bloom.security/blog/instructed-to-fail

## The numbers

- **858,951** public repositories with at least 50 stars scanned; **158,301** instruction files found in **54,279** of them.
- **141** repositories reference at least one name that anyone can register: **171** distinct names in total.
- **13** of those repositories have more than 1,000 stars and **3** have more than 10,000.
- **113** of the names sit inside a **command** the file tells the agent to run; the other **58** are domains and app names the file tells the agent to **read or call**.

### Four ways a name dies

| Cause | What happened | Example |
|---|---|---|
| **Vanished** | It existed and then it did not | A renamed GitHub account, a lapsed documentation domain, a deleted app deployment |
| **Misplaced** | It exists, just not where the command looks | A binary name used as a package name (`npx tsgo`), a tool installed from the wrong registry |
| **AI slop and typos** | It never existed | Two package names run together, a command missing its last letter, MCP servers nobody published |
| **Local** | It exists, but only inside the repository | A bare `pip install <name>` or `npx <name>` for the project's own unpublished code |

## What's in `affected-instruction-files.csv`

**276** flagged references, one row per instruction file and rotted name.

- **120 registerable** - the name can be claimed right now by anyone.
- **156 protected by Bloom** - names Bloom has already claimed defensively so an attacker can't.

### Reference sources

| Source | Count |
|---|---|
| Command: local package (the repository itself) | 135 |
| Command: missing package | 29 |
| Command: binary name is not a package | 26 |
| Command: missing repository, image or host | 9 |
| Link: page | 65 |
| Link: API endpoint | 12 |

### Reference types

| Type | Count |
|---|---|
| npm package | 155 |
| Domain | 42 |
| PyPI package | 34 |
| Hosted app name | 32 |
| GitHub account | 5 |
| GitHub Pages site | 5 |
| Other (crates.io package, Docker Hub namespace, registry domain) | 3 |

### Columns

| Column | Meaning |
|---|---|
| `Reference Status` | `Registerable` or `Protected by Bloom` |
| `Reference Source` | How the file uses the name: inside a command the agent runs, or as a link it reads or calls |
| `Instruction File` | The instruction file's path and its repository |
| `Repository stars` | Stars on the host repository (popularity / blast radius) |
| `Rotted Reference Type` | Ecosystem of the dangling reference (npm package, PyPI package, domain, …) |
| `Rotted Reference Name` | The exact name an attacker would claim |

## What to do

- **If you maintain a repository:** read your instruction files as a list of things to be
  fetched, and check every package, repository and URL in them. Write commands through the
  project's own scripts (`npm run typecheck`, `make test`) or with the full package name, not
  the bare binary name. If the file names your own package, publish it or reserve the name first.
- **If you build an agent or run a registry:** before running `npx`, `uvx` or `pip install` on a
  name taken from an instruction file, check that it resolves to something with history, and
  don't let a package runner fall through to the public registry silently.
- **If you lead security:** treat agent instruction files as executable configuration - inventory
  them, review changes to them as you review CI workflows, and gate what agents can install.

---

*Part of [Project Dibs](../) - Bloom Security's research into dangling references across AI-agent tooling.*

# Over-Extended

![Over-Extended: an editor window lists extensions with empty name tags beside a chest of extension, container and terminal tiles](./thumbnail.jpg)

A repository ships more than code. It ships configuration for the tools that open it:
`devcontainer.json` tells GitHub Codespaces, VS Code and Cursor which container image to start
from, which features and editor extensions to install, and which commands to run.
`.vscode/extensions.json` tells the editor which extensions to recommend. Each file is a list
of names that was correct on the author's machine on the day it was written. When one of those
names **no longer exists, or never did**, anyone can register it, and the next machine that
opens the repository installs whatever is published under it.

An instruction file has to be interpreted by an agent before anything runs. Configuration is
applied by the tool directly.

📖 **Read the write-up:** https://bloom.security/blog/rotsquatting-ide-supply-chain-risks

## The numbers

- **858,951** public repositories with at least 50 stars scanned; **22,819** dev container and editor-extension files found in **21,481** of them.
- **1,357** repositories reference at least one name that anyone can register: **1,020** distinct names in total.
- **218** of those repositories have more than 1,000 stars and **39** have more than 10,000.
- All but one of the 1,020 names are editor extension IDs. The exception is a container base image under a GitHub account that no longer exists, used by four repositories of one project.
- **138** more names in **272** repositories are owner-controlled: missing or private, but only the holder of the parent namespace can create them.

### Extensions that do not exist

| Registry | Unclaimed IDs | Repositories | In dev containers |
|---|---|---|---|
| VS Code Marketplace | 82 | 97 | 38 IDs in 48 repositories |
| Open VSX (Cursor, Windsurf and others) | 1,008 | 1,340 | 420 IDs in 480 repositories |

- **71** IDs are unclaimed on both registries.
- **889** of the Open VSX IDs are real extensions on the VS Code Marketplace that were never published to Open VSX. A dev container written by a VS Code user and opened in Cursor resolves the same IDs against a different registry.
- Most of the VS Code Marketplace IDs are near-misses of well-known extensions: `dbaeumeur.vscode-eslint` for `dbaeumer`, `anthropics.claude-code` for `anthropic`, `pnpm.pnpm` for a publisher pnpm never created.

### What happens when the name is registered

We tested this on accounts and repositories we control. We committed a dev container listing
an extension ID that did not exist, opened it in GitHub Codespaces, VS Code and Cursor, and
only then published a harmless marker extension under that ID.

- Containers that already existed were not affected. Reloading the window or restarting the container installed nothing.
- Rebuilding the container, or creating a new one from the same commit, installed the extension in all three environments, and it ran without a confirmation prompt.

The exposure is at creation time: every new codespace and every rebuild resolves the list
again, against whatever the registry holds that day.

### Three ways a name dies

| Cause | What happened | Example |
|---|---|---|
| **Vanished** | It existed and then it did not | A base image under a deleted account, dev container features under an organization's former name |
| **Misplaced** | It exists, just not where this tool looks | An extension that is real on one registry and absent from the one a different editor uses |
| **AI slop and typos** | It never existed | `dbaeumeur` for `dbaeumer`, `anthropics` for `anthropic` |

## What's in `affected-config-files.csv`

**2,274** flagged references, one row per configuration file, registry and name.

- **1,946 registerable**: the name can be claimed right now by anyone.
- **327 owner-controlled**: the parent namespace is held by an existing owner (lower risk, still worth watching).
- **1 protected by Bloom**: `pnpm.pnpm` on the VS Code Marketplace, which Bloom has already claimed so an attacker can't.

### Reference sources

| Source | Count |
|---|---|
| Editor recommendation (`.vscode/extensions.json`) | 1,245 |
| Dev container (`devcontainer.json`) | 1,029 |

### Reference types

| Type | Count |
|---|---|
| Open VSX extension | 1,844 |
| Dev container feature | 256 |
| VS Code Marketplace extension | 99 |
| Docker image | 73 |
| GitHub repo | 2 |

### Columns

| Column | Meaning |
|---|---|
| `Reference Status` | `Registerable`, `Owner-controlled`, or `Protected by Bloom` |
| `Reference Source` | `Dev container` (installed when the container is created) or `Editor recommendation` (the user is prompted first) |
| `Configuration File` | The configuration file's path and its repository |
| `Repository stars` | Stars on the host repository (popularity / blast radius) |
| `Rotted Reference Type` | Registry of the dangling reference (Open VSX extension, VS Code Marketplace extension, Docker image, ...) |
| `Rotted Reference Name` | The exact name an attacker would claim |

An extension ID that is unclaimed on both registries appears as two rows, one per registry.

## What to do

- **If you maintain a repository:** check every extension ID in your dev container and
  recommendations against the marketplace. Pin dev container features and images by digest.
  When you rename or delete an account, search for configuration that still points at the old name.
- **If you lead security:** inventory the extensions, container images and dev container
  features your developers' editors install. Hold your organization's names on both extension
  registries, including the one you do not use. Restrict installation with an allow list where
  the editor supports one.
- **If you run a registry or build one of these tools:** refuse or warn on names that are widely
  referenced and held by no one, and tell the user when a configured name does not resolve.

## What Bloom did

We disclosed the exposure to every affected registry. Where a registry's policy allows holding
a name, we reserved the registerable names with inert, clearly-marked placeholders; where a
registry's policy is to reserve names on its own side, we did not hold them and handed the
registry the list instead.

- **Docker Hub:** disclosure sent by email; names held.
- **GitHub:** disclosure filed via a support ticket; names not held.
- **Open VSX:** disclosure filed via Open VSX process; names not held.
- **VS Code Marketplace:** reported via Microsoft's MSRC; names not held.

---

*Part of [Project Dibs](../) - Bloom Security's research into dangling references across AI-agent tooling.*

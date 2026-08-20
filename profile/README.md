<div align="center">

# smk-labs

**Tools built for one desk, then polished enough to hand over.**

macOS apps · Claude Code plugins · small command-line things

<br>

<img src="https://img.shields.io/badge/Persian%20and%20RTL-first--class-1f6feb?style=flat-square" alt="Persian and RTL: first-class">
<img src="https://img.shields.io/badge/dependencies-kept%20near%20zero-2da44e?style=flat-square" alt="Dependencies: kept near zero">
<img src="https://img.shields.io/badge/license-MIT-8250df?style=flat-square" alt="License: MIT">

</div>

## Everything here, in one table

| | Repo | What it is |
|:--:|---|---|
| <img src="https://img.shields.io/badge/Claude%20Code-D97757?logo=anthropic&logoColor=white&style=flat-square" alt="Claude Code" height="20"> | **[claude-plugins](https://github.com/smk-labs/claude-plugins)** <br> <sub>**start here**</sub> | **The marketplace, and the biggest thing here.** Twelve plugins for Claude Code (readable, decode, learnable, fig, spring-clean and more), plus one packaged from upstream. Add it once, then install whichever you want. |
| <img src="https://img.shields.io/badge/macOS-000000?logo=apple&logoColor=white&style=flat-square" alt="macOS app" height="20"> | **[zemzeme](https://github.com/smk-labs/zemzeme)** | Persian dictation for macOS. Double-tap right Command, talk, and the text lands at your cursor in any app. Free, no account, no key. |
| <img src="https://img.shields.io/badge/Claude%20Code-D97757?logo=anthropic&logoColor=white&style=flat-square" alt="Claude Code" height="20"> | **[claude-deck](https://github.com/smk-labs/claude-deck)** | Many Claude accounts side by side on one Mac or PC. A profile launcher, a usage dashboard, and `claude-sync`, which gives every account one shared session list. |
| <img src="https://img.shields.io/badge/macOS-000000?logo=apple&logoColor=white&style=flat-square" alt="macOS app" height="20"> | **[dnsrace](https://github.com/smk-labs/dnsrace)** | A local DNS resolver for macOS. It races 61 public resolvers on every query and keeps the first answer, so no single resolver can take your DNS down. |
| <img src="https://img.shields.io/badge/Claude%20Code-D97757?logo=anthropic&logoColor=white&style=flat-square" alt="Claude Code" height="20"> | **[claude-config](https://github.com/smk-labs/claude-config)** | This desk's `~/.claude`, versioned: the operating manual, agent skills, slash commands, and a settings template you can clone onto a new machine. |
| <img src="https://img.shields.io/badge/CLI-4EAA25?logo=gnubash&logoColor=white&style=flat-square" alt="Command line" height="20"> | **[backlog-overview](https://github.com/smk-labs/backlog-overview)** | One command tells you what is in progress across every project. Pure bash, no dependencies. |
| <img src="https://img.shields.io/badge/Claude%20Code-D97757?logo=anthropic&logoColor=white&style=flat-square" alt="Claude Code" height="20"> | **[claude-backlog-md](https://github.com/smk-labs/claude-backlog-md)** | Backlog.md task management as a plugin, plus a skill that turns messy docs into a clean backlog. Also in the marketplace. |
| <img src="https://img.shields.io/badge/Claude%20Code-D97757?logo=anthropic&logoColor=white&style=flat-square" alt="Claude Code" height="20"> | **[gstack](https://github.com/smk-labs/gstack)** | [Garry Tan's gstack](https://github.com/garrytan/gstack) workflow packaged as a plugin. Not our work: credit and ongoing development belong upstream. |

---

## Start here

<table>
<tr>
<td width="50%" valign="top">

### claude-plugins

**One marketplace for everything built here for Claude Code**: plugins, skills, commands, and agents, organized by category.

Add the marketplace once, then pick whichever plugins you want. In the **desktop app**:

```
Customize → Plugins → + → Add marketplace
      → Add from a repository
      → smk-labs/claude-plugins
```

Then `Browse plugins → readable → Install`, once per plugin.

In the terminal instead:

```
/plugin marketplace add smk-labs/claude-plugins
/plugin install readable@smk
```

<sub>Twelve plugins plus one packaged from upstream · nothing edits your <code>CLAUDE.md</code> behind your back</sub>

**[Browse the catalog, and how to keep it updated →](https://github.com/smk-labs/claude-plugins#install)**

</td>
<td width="50%" valign="top">

### Zemzeme (زمزمه)

**Persian dictation for macOS.** Double-tap right Command, talk, and the text lands at your cursor in any app, even full-screen.

Free: no account, no login, no key, no quota.

Version 2 makes one decision and derives the rest from it: cut the audio into ~7-second chunks at silence. Measurement showed quality collapses long before the server's own limit, so every seam-stitching mechanism version 1 had was repairing damage its own chunk length created.

```bash
curl -fsSL https://raw.githubusercontent.com/smk-labs/zemzeme/main/install.sh | bash
```

<sub>macOS 13+ · Objective-C · zero dependencies · one <code>clang</code> call to build</sub>

**[Read the whole story →](https://github.com/smk-labs/zemzeme)**

</td>
</tr>
</table>

---

## Inside the marketplace

Thirteen plugins, in [smk-labs/claude-plugins](https://github.com/smk-labs/claude-plugins).

| Plugin | What it does |
|---|---|
| **readable** | Replies as styled cards, so Persian and RTL render correctly instead of scrambling |
| **cursor-delegate** | Runs coding and writing work on a Cursor subscription's quota instead of Claude's |
| **decode** | A narrated tour of a codebase, for people who do not read code |
| **spring-clean** | Deep-cleans a repo, then leaves guardrails so it stays clean |
| **learnable** | Turns a subject into a course you actually finish, starting from a placement quiz |
| **fig** | Single-file looping animated SVGs for ideas that move: flows, retries, queues, fan-outs |
| **daily-tools** | Persian-first everyday helpers: swarm QA campaigns, prompt writing, plain-language steps |
| **getpix** | Free licensed images from five sources, no API keys, optimized into the project |
| **principles-first** | First-principles checks on a product or architecture call, before scope hardens |
| **open-design-guide** | 151 design systems with their real tokens, on hand while building UI |
| **portal-skills** | Platform and security work: GitLab CI, Helm charts, pod rightsizing, OWASP passes |
| **backlog-md** | Backlog.md task management, plus a skill that imports messy docs into a clean backlog |
| **gstack** | Garry Tan's 53-skill dev workflow, packaged. All credit upstream |

---

## How this is built

**Persian and right-to-left come first, not last.** Most tools treat RTL as a rendering bug to work around later. Here it is the case the thing was designed for, and English is what falls out of doing that properly.

**Every dependency has to earn its place.** Supply chain is the live attack surface today, and a package you never pull can neither break nor be poisoned. So the Mac app has none at all, the bash tools have none, and the rest keep a short leash.

> [!NOTE]
> Some repos in this organization are archived. They were retired on purpose, never dropped quietly, and each one's README names what replaced it.

<div align="center"><sub>Built by <a href="https://github.com/SMKeramati">Seyed M. Keramati</a>. Found a bug? Open an issue on the repo it belongs to.</sub></div>

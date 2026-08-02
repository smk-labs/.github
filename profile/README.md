# smk-labs

Everything [Seyed M. Keramati](https://github.com/SMKeramati) builds for Claude Code: plugins, skills, commands, and agents.

Persian and RTL are first-class here, not an afterthought.

## Start here

**[claude-plugins](https://github.com/smk-labs/claude-plugins)** is the marketplace and the full catalog.

```
/plugin marketplace add smk-labs/claude-plugins
```

A few of what is in it:

- **readable**: replies as styled cards, so Persian and RTL render correctly instead of scrambling.
- **cursor-delegate**: run coding and writing tasks on a Cursor subscription's quota instead of Claude's.
- **decode**: a narrated tour of a codebase, for people who do not read code.
- **spring-clean**: deep-clean a repo, then leave architecture tests so it stays clean.

## Tools, not plugins

- [claude-deck](https://github.com/smk-labs/claude-deck): run many Claude accounts side by side on one machine, with a usage dashboard. Ships `claude-sync`, which gives every account and profile the same Claude Code session list.
- [claude-config](https://github.com/smk-labs/claude-config): my `~/.claude`, versioned. Clone it as `~/.claude` on a new machine.
- [backlog-overview](https://github.com/smk-labs/backlog-overview): what is in progress across every project, in pure bash.

## Packaged from others

[gstack](https://github.com/smk-labs/gstack) packages [Garry Tan's gstack](https://github.com/garrytan/gstack) as a Claude Code plugin. Not my work; all credit and ongoing development belong upstream.

Archived repos here are retired on purpose. Each one's README says what replaced it.

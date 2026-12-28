---
owner: Maintainer
last_updated: 2026-12-24
update_trigger: Install steps, environment variables, or dev tooling changed
status: current
---

# lean-flow — Setup

Two audiences, and they need different things. **Consumers** install the plugin and never clone this
repo. **Maintainers** clone it, edit Markdown and request independent review. Everything below the first section
is maintainer-only.

## Install (consumers)

```bash
claude plugin marketplace add https://github.com/aldianriski/lean-flow
claude plugin install lean-flow@lean-flow
```

Codex installation → [`INSTALL.md`](../../INSTALL.md#codex).

Skills auto-discover from `skills/`. Nothing else is required — there is no build, no runtime, and no
configuration file to create.

**A live session keeps whichever installed copy it started with.** A plugin updated mid-session does
not take effect until the session restarts, and the old procedure keeps running with no error — the
diff simply reads as if the change were ignored. Check the freshness row `/prime` emits (base-dir
version vs `plugin.json`), or the base-dir version printed in every skill's invocation header. Never
trust `/plugin`'s "already at the latest version" report for this — it describes the marketplace, not
the session (L-021).

## Prerequisites (maintainers)

- **git**
- A host that supports independent reviewers. Git Bash and Bun are unnecessary for reviewing Markdown.
- **Bun**, only for the separately authorized `dist` build in the [deployment guide](../deployment/deployment-guide.md#release-steps).

## Install (maintainers)

```bash
git clone https://github.com/aldianriski/lean-flow
cd lean-flow
```

No `.env` — this repo has no environment configuration and therefore no `.env.example`.

## Validate

Follow [independent text review](../QA.md). Read the changed passages and the paths a user follows.
Leave validation scripts unused. Record the review directly in the task or sprint log. Live observations
require their own authorization and evidence.


---
owner: Maintainer
last_updated: 2026-12-14
update_trigger: An install command or a harness's skill spelling changes
status: current
---

# Install lean-flow

Choose your agent below for installation and skill invocation.

**Installing this for someone?** Run the commands you can run yourself, then tell them each step only
they can do, such as starting a new session or choosing the plugin in a menu.

## Claude Code

Add the marketplace and install the plugin:

```bash
claude plugin marketplace add https://github.com/aldianrizki/lean-flow
claude plugin install lean-flow@lean-flow
```

Start a new Claude Code session, then invoke skills with slash commands: the full form is `/lean-flow:prime`,
and `/prime` is shorthand for it.

The install holds only the plugin (about 100 files), built from the repository's `dist` branch. To update to
a new version, refresh the marketplace, update the plugin, then start a new session:

```bash
claude plugin marketplace update lean-flow
claude plugin update lean-flow@lean-flow
```

To try a local checkout instead, start Claude Code with `claude --plugin-dir /path/to/lean-flow`. If the
marketplace install is also present, disable it for that session so the checkout is the copy that loads.

## Codex

Add the GitHub repository as a Codex marketplace:

```bash
codex plugin marketplace add aldianrizki/lean-flow
```

Then start Codex, enter `/plugins`, select the **lean-flow** marketplace, and install and enable
**Lean Flow**. Start a new Codex session so its bundled skills are loaded.

Codex invokes skills with `$` mentions rather than custom slash commands. Plugin skills are
namespaced, so use `$lean-flow:prime` instead of `/prime`:

```text
$lean-flow:prime Prime this repository.
```

You can also enter `/skills` and select any `lean-flow:*` skill. The README's first example uses Claude Code's
full `/lean-flow:skill-name` form and the rest its `/skill-name` shorthand; in Codex, use the corresponding
`$lean-flow:skill-name` mention for either.

To try a local checkout, add a plugin entry with `"source": {"source": "local", "path": "<checkout>"}` to a
personal marketplace file (`~/.agents/plugins/marketplace.json`), then `codex plugin add lean-flow@personal`.
Adding the repository itself as a marketplace installs the published `dist` branch, not your checkout.

## Antigravity

Install from GitHub. Antigravity uses the repository's default branch, `main`.

```bash
agy plugin install https://github.com/aldianrizki/lean-flow
```

To use a local checkout, pass its repository root to the installer.

```bash
agy plugin install /path/to/lean-flow
```

Type `/<skill-name>` in Antigravity, for example `/orchestrator`.

Run `agy plugin validate --strict /path/to/lean-flow` to check the checkout; `--strict` also fails on
warnings, such as a file or field the loader ignores.

## Skills-folder hosts: DeepSeek Harness and Deep Code CLI

Copy or symlink each directory under `skills/*` from a lean-flow checkout of `main` into one of
your host's skills folders. Keep each skill directory intact, with its `SKILL.md` and references.
Project folders are relative to the project where you run the agent.

- **DeepSeek Harness (`dsh`)** — Use `~/.dsh/skills/` for user scope, or `.dsh/skills/` or
  `.agents/skills/` for project scope. Type `/<skill-name>`, for example `/orchestrator`.
  Not yet observed: no installable DeepSeek Harness release was found (2026-12-14).
- **Deep Code CLI** — Use `.deepcode/skills/` or `.agents/skills/` for project scope, or
  `~/.deepcode/skills/` or `~/.agents/skills/` for user scope. The first match wins. Type
  `/skills` to list skills and `/<skill-name>` to invoke one, for example `/orchestrator`.
  Unverified: not run yet.

## Host status

Observed on 2026-12-14 with the SPRINT-195 candidate of lean-flow 2.30.4, installed from a local checkout, on the
second-session demo (`examples/second-session/`). A step reads "unverified" only where it was not run.

Headless Claude Code was run again on 2026-12-15 with the 2.30.5 fix on Claude Code 2.1.347: the first turn stopped to
ask for approval and wrote nothing in 5 of 5 `quick` runs and 3 of 3 tracked runs. One `quick` run resumed with "approve" then built
and committed without a task file ([proof](docs/work/evidence/TASK-745/proof.md)). On 2026-12-28 the 2.31.0
instructions stopped in 5 of 5 calls, two of them resumed approvals ([proof](docs/work/evidence/TASK-748/proof.md)).

| Host | Version | Install | Discovery | Approval | Denial | First commit | Resume |
|---|---|---|---|---|---|---|---|
| Claude Code | 2.1.346 | pass | pass, 16 skills | pass | interactive: not run · headless: **fail** on 2.30.4, edits before approval; first turn fixed in 2.30.5, resume in 2.31.0 (note above) | pass | pass, 41 s |
| Codex | 0.177.3 | pass | pass, 16 skills | pass | pass | pass | pass, 53 s |
| Antigravity | not installed | not attempted (needs the owner's sign-in) | unverified | unverified | unverified | unverified | unverified |
| DeepSeek Harness | none | fail: no installable release found | unverified | unverified | unverified | unverified | unverified |
| Deep Code CLI | not installed | unverified | unverified | unverified | unverified | unverified | unverified |

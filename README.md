# Roy's Loop

Role rules for running software work through agents:

- **PMs** report the loop's state (running, stopped, blockers) and relay requests. They do not steer.
- **One Orca floating coordinator per project** owns the loop: it writes the goal's checklist, cuts the goal into small units, as fine whatever the worker's agent or model, each with a checklist of what proves its outcome written before it is handed out, keeps the plan as an Orca Task, hands a worker one unit at a time and reads each report against its checklist, turns what a unit proved into a constraint for later units, checks each PR's report, and decides by itself what a PR still needs, when it merges or closes, and the release scope. About a PR it asks Roy only when the goal's direction has to change. It tracks every worker, worktree, branch and shell the loop opens and takes in each ending as it arrives, so a loop ends only when every branch is merged or closed and just `main` is left.
- **Orca workers** take one unit at a time and answer its checklist item by item in their report. A unit that makes a change ends at its push. A review worker, on the coordinator's own agent and model, then opens the PR, reviews it once with its tool's review command (`/code-review <level> <PR number> --fix` in Claude Code, `/review` in Codex and OpenCode), brings back the CI result for the final head and runs the visual E2E.

No role adds a requirement. Only Roy's words make one, together with what they cannot work without; anything else an agent would add stays a one-line proposal in a report until Roy says so.

A defect that production cannot ship with is not a proposal. Every goal aims at a production deploy, so a confirmed one is fixed within the goal, wherever it is and however old, and the goal is not done while it is open. The exceptions are one that Roy's words rule out and one that another owner already has. The deploy itself still needs its own authorization.

It is a set of rules, not a process. It adds no scheduler, polling or daemon, and loading it changes nothing by itself.

In Claude Code the plugin also has one hook: after a context compaction it reminds a session that holds a role to read its role file again. It changes nothing by itself, and Codex and OpenCode get no hook.

The rules that bind every role are in [`plugins/roys-loop/skills/roys-loop/SKILL.md`](plugins/roys-loop/skills/roys-loop/SKILL.md). How each role carries them out is in [`references/`](plugins/roys-loop/skills/roys-loop/references/) beside it: `pm.md`, `coordinator.md` and `worker.md`, with `review.md` for the review and merge procedure and `updating.md` for changing the skill.

This repository is the single source. Every device installs from it.

## Install

### Claude Code

```sh
claude plugin marketplace add YCSE/roys-loop
claude plugin install roys-loop@roys-loop --scope user
```

To let Claude Code update it on its own, turn on auto-update for the `roys-loop` marketplace in `/plugin`, or set `"autoUpdate": true` on its entry under `extraKnownMarketplaces` in `~/.claude/settings.json`:

```json
"roys-loop": {
  "source": { "source": "github", "repo": "YCSE/roys-loop" },
  "autoUpdate": true
}
```

### Codex

```sh
codex plugin marketplace add YCSE/roys-loop
codex plugin add roys-loop@roys-loop
```

### OpenCode

OpenCode reads skills from a real folder, so keep a clone and copy the skill out of it:

```sh
git clone https://github.com/YCSE/roys-loop ~/.local/share/roys-loop
mkdir -p ~/.config/opencode/skills
rsync -a --delete ~/.local/share/roys-loop/plugins/roys-loop/skills/roys-loop/ ~/.config/opencode/skills/roys-loop/
```

## Update

After a new version is pushed:

| Tool | Command |
| --- | --- |
| Claude Code | `claude plugin marketplace update roys-loop` then `claude plugin update roys-loop@roys-loop --scope user` (or let auto-update do it) |
| Codex | `codex plugin marketplace upgrade roys-loop` then `codex plugin add roys-loop@roys-loop` |
| OpenCode | `git -C ~/.local/share/roys-loop pull`, then the `rsync` line above |

Running sessions keep the old text until they reload. In Claude Code, run `/reload-plugins`, then have the session load the skill again and read its role file again: a reload does not replace a role file it read earlier. [`references/updating.md`](plugins/roys-loop/skills/roys-loop/references/updating.md) has the steps.

## Changing the rules

Edit a clone and raise `version` in both `plugins/roys-loop/.claude-plugin/plugin.json` and `plugins/roys-loop/.codex-plugin/plugin.json`, so that `plugin update` sees a new release. Land the change on `main`: through a PR under rule 3 when the change runs inside the loop, or directly when Roy makes or orders it outside the loop.

Keep `SKILL.md` at 13,500 bytes or less:

```sh
wc -c plugins/roys-loop/skills/roys-loop/SKILL.md
```

After a context compaction a tool may keep only the start of a skill (Claude Code's documentation says the first 5,000 tokens), so a longer `SKILL.md` loses its tail in a long session. A rule that binds every role, or that must hold even when a role file was not read, goes in `SKILL.md`; how one role carries it out goes in that role's file. [`references/updating.md`](plugins/roys-loop/skills/roys-loop/references/updating.md) has the details.

The repository is public. Keep secrets, hostnames, personal paths and work records out of it.

## License

MIT. See [LICENSE](LICENSE).

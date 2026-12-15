# Claude Code: ask about a trusted project

Ask Claude Code a question about a trusted workspace using its configured tools. `claude-cli__ask(prompt)` returns the CLI’s text output. **This delegates a CLI run, not a read-only question.**

## Before use

This community draft needs the [literal argument executor in ZeroClaw #12744](https://github.com/zeroclaw-labs/zeroclaw/pull/12744) on native Unix. It is not available from the registry yet. The intended command **after acceptance** is `zeroclaw skills install claude-cli`. Review [the instructions](SKILL.md) and [the executable manifest](SKILL.toml) before installing. The skill does not install or authenticate Claude Code.

**Check policy before adding a grant.** Use a trusted-project profile with `level = "supervised"` (recommended); `readonly` cannot launch this tool. For an online call the active profile must already permit native execution without an OS sandbox: look for `sandbox_enabled = false` or `sandbox_backend = "none"` in `[risk_profiles.my_profile]`. A missing backend or automatic fallback to no sandbox does not count. Unsupported backends refuse the launch. Linux Bubblewrap can launch visible programs but blocks external networking. Never weaken a shared profile to make a call work.

Install a trusted `claude` launcher. In the **trusted profile used by the agent**, add the binding below. Replace `my_profile` and the path. If the table already exists, add just the key; keep other grants intact.

```toml
[risk_profiles.my_profile.skill_executable_grants]
claude-cli__ask = "/usr/local/bin/claude"
```

- **Upgrading?** Add the grant before first use. `allowed_commands` (even `*`) cannot authorize this launch. Review obsolete shell entries separately; legacy commands may still need them. Agent bundle exports omit these host-specific grants. Recheck them on the destination host. A delegated child cannot add or change a grant relative to its parent.
- **Check the launcher.** Keep `claude` in the manifest. The [executor](https://github.com/zeroclaw-labs/zeroclaw/blob/79fcdbb2389085d61a614efee524fd9c6746c207/docs/book/src/tools/skills.md#pass-text-as-one-executable-argument) uses the absolute grant, not `PATH`. Its last component must be `claude`. Inspect the resolved target (e.g. with `realpath`): `claude`, `claude-1.2.3` and `1.2.3` illustrate accepted names; a symlink to `cli.js` fails. Neither the tool name nor path pins contents. Review skill and launcher updates, targets, parent directories and dependencies. Do not trust an installation the agent can replace.
- **Approval is separate.** For mandatory approval prompts add `claude-cli__ask` to `always_ask` in the parent profile table, preserving existing entries. Confirm the whole task, workspace and data allowed to leave the machine. The grant does not approve the call and ZeroClaw does not approve each downstream action.

## What runs

```toml
argv = ["claude", "-p", "--", "{{prompt}}"]
timeout_secs = 3600
```

This follows [Anthropic’s print-mode guide](https://code.claude.com/docs/en/headless#basic-usage). `--` ends option parsing so even a question starting with `--version` remains text. For Claude Code 2.1.332 the skill omits `--bare` to use the operator’s normal setup, not a minimal CI environment. Check the defaults for your installed version. The CLI chooses the model, tools, permissions and session storage.

In that version, Claude starts in the agent’s workspace and skips the interactive workspace trust dialog in print mode. Review the actual checkout and configuration first: hooks may run, MCP servers may connect and `@file` references may attach content. Naming a path in the question does not select another working directory.

ZeroClaw passes the prompt as one argument without a shell. Never put credentials in arguments; other local processes may see them. Calls are synchronous. The one-hour wall-clock limit is not an idle timer; the channel may stop waiting sooner. Memory limits may stop a run; output can be truncated. A timeout does not undo actions.

## Check one call

Use a trusted, non-sensitive sample project with the named files. Example inputs for `claude-cli__ask`:

```json
{
  "prompt": "In this approved sample workspace, explain why the empty-input test passes. Use only src/parser.rs and tests/parser.rs. Cite both files. Do not edit files."
}
```

**Answer returned:** Verify the references in the tool result and inspect the tree for changes. A no-edit request is an instruction, not enforcement.

**Launch denied:** Check the tool key, resolved launcher, autonomy level, sandbox and path policy. Do not broaden shell permissions.

**CLI reports a login error:** The process started. Check the account available to the service user. The executor filters the environment; do not assume exported API keys are forwarded.

## Access and registry status

Unsandboxed native mode gives the CLI the service user’s access, not just the working directory. Do not use it with untrusted projects or requests. Bubblewrap requires the resolved executable, dependencies and agent workspace to be visible inside the sandbox. It adds no host mounts for the skill. Do not retry with weaker protections.

The draft declares `shell_exec` for launching the CLI and possible commands, `file_read` and `file_write` for project access and local state, and `web_fetch` to disclose outbound provider traffic. Configured tools can share additional context. These declarations do not confine the CLI.

The registry’s [file policy](https://github.com/zeroclaw-labs/zeroclaw-skills/blob/20e92e0edb6f1fe24e4e116fdf00d7173f39c2a3/.github/workflows/security-scan.yml#L45-L71) excludes `SKILL.toml`. Its [permission checks](https://github.com/zeroclaw-labs/zeroclaw-skills/blob/20e92e0edb6f1fe24e4e116fdf00d7173f39c2a3/.github/workflows/security-scan.yml#L419-L457) also block `shell_exec` with `web_fetch` and `shell_exec` with `file_write`. This example changes none of those checks.

# Antigravity CLI: ask about a trusted project

Ask Antigravity to compare approaches or explain code in the agent’s trusted workspace. `agy-cli__ask(prompt)` returns the CLI’s text output. **This delegates a CLI run, not a read-only question.**

## Before use

This community draft needs the [literal argument executor in ZeroClaw #12744](https://github.com/zeroclaw-labs/zeroclaw/pull/12744) on native Unix. It is not available from the registry yet. The intended command **after acceptance** is `zeroclaw skills install agy-cli`. Review [the instructions](SKILL.md) and [the executable manifest](SKILL.toml) before installing. The skill does not install or authenticate Antigravity CLI.

**Check policy before adding a grant.** Use a trusted-project profile with `level = "supervised"` (recommended); `readonly` cannot launch this tool. For an online call the active profile must already permit native execution without an OS sandbox: look for `sandbox_enabled = false` or `sandbox_backend = "none"` in `[risk_profiles.my_profile]`. A missing backend or automatic fallback to no sandbox does not count. Unsupported backends refuse the launch. Linux Bubblewrap can launch visible programs but blocks external networking. Never weaken a shared profile to make a call work.

Install a trusted `agy` launcher. In the **trusted profile used by the agent**, add the binding below. Replace `my_profile` and the path. If the table already exists, add just the key; keep other grants intact.

```toml
[risk_profiles.my_profile.skill_executable_grants]
agy-cli__ask = "/usr/local/bin/agy"
```

- **Upgrading?** Add the grant before first use. `allowed_commands` (even `*`) cannot authorize this launch. Review obsolete shell entries separately; legacy commands may still need them. Agent bundle exports omit these host-specific grants. Recheck them on the destination host. A delegated child cannot add or change a grant relative to its parent.
- **Check the launcher.** Keep `agy` in the manifest. The [executor](https://github.com/zeroclaw-labs/zeroclaw/blob/79fcdbb2389085d61a614efee524fd9c6746c207/docs/book/src/tools/skills.md#pass-text-as-one-executable-argument) uses the absolute grant, not `PATH`. Its last component must be `agy`. Inspect the resolved target (e.g. with `realpath`): `agy`, `agy-1.2.3` and `1.2.3` illustrate accepted names; a symlink to `cli.js` fails. Neither the tool name nor path pins contents. Review skill and launcher updates, targets, parent directories and dependencies. Do not trust an installation the agent can replace.
- **Approval is separate.** For mandatory approval prompts add `agy-cli__ask` to `always_ask` in the parent profile table, preserving existing entries. Confirm the whole task, workspace and data allowed to leave the machine. The grant does not approve the call and ZeroClaw does not approve each downstream action.

## What runs

```toml
argv = ["agy", "-p", "{{prompt}}"]
timeout_secs = 3600
```

This follows [Google’s single-prompt example](https://antigravity.google/docs/cli/headless/#run-a-single-prompt). AGY starts in the agent’s workspace. Naming a directory in the prompt does not switch to it. The configured model, effort, execution mode and terminal restrictions apply. A leading slash may invoke a command or expand a skill. In auto mode AGY can edit files or run commands without prompting again. A request for a plan does not force plan mode.

[Google’s FAQ](https://antigravity.google/docs/faq/#can-i-use-antigravity-cli-headless-mode-from-another-harness-or-share-accounts) permits calling the unmodified `agy -p` CLI as a tool or subagent from another harness. It does not permit turning AGY into a raw model proxy for an external agent loop or sharing, pooling or reselling individual entitlements across users.

ZeroClaw passes the prompt as one argument without a shell. Never put credentials in arguments; other local processes may see them. Calls are synchronous. The one-hour wall-clock limit is not an idle timer; the channel may stop waiting sooner. Memory limits may stop a run; output can be truncated. A timeout does not undo actions.

## Check one call

Use a trusted, non-sensitive sample project with the named files. Example inputs for `agy-cli__ask`:

```json
{
  "prompt": "In this approved sample workspace, compare empty-input handling in src/parser.rs with the expectation in tests/parser.rs. Cite both files. Do not edit files."
}
```

**Answer returned:** Verify the references in the tool result and inspect the tree for changes. A no-edit request is an instruction, not enforcement.

**Launch denied:** Check the tool key, resolved launcher, autonomy level, sandbox and path policy. Do not broaden shell permissions.

**CLI reports a login error:** The process started. Check the account available to the service user. The executor filters the environment; do not assume exported API keys are forwarded.

## Access and registry status

Unsandboxed native mode gives the CLI the service user’s access, not just the working directory. Do not use it with untrusted projects or requests. Bubblewrap requires the resolved executable, dependencies and agent workspace to be visible inside the sandbox. It adds no host mounts for the skill. Do not retry with weaker protections.

The draft declares `shell_exec` for launching the CLI and possible commands, `file_read` and `file_write` for project access and local state, and `web_fetch` to disclose outbound provider traffic. Configured tools can share additional context. These declarations do not confine the CLI.

The registry’s [file policy](https://github.com/zeroclaw-labs/zeroclaw-skills/blob/20e92e0edb6f1fe24e4e116fdf00d7173f39c2a3/.github/workflows/security-scan.yml#L45-L71) excludes `SKILL.toml`. Its [permission checks](https://github.com/zeroclaw-labs/zeroclaw-skills/blob/20e92e0edb6f1fe24e4e116fdf00d7173f39c2a3/.github/workflows/security-scan.yml#L419-L457) also block `shell_exec` with `web_fetch` and `shell_exec` with `file_write`. This example changes none of those checks.

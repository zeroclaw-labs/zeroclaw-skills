# Antigravity CLI: ask about a trusted project

Ask Antigravity to compare approaches or explain code in the agent’s trusted workspace. `agy-cli__ask(prompt)` returns the CLI’s text output. **This delegates a CLI run, not a read-only question.**

## Before use

This community draft needs the [literal argument executor in ZeroClaw #12744](https://github.com/zeroclaw-labs/zeroclaw/pull/12744) on native Unix. It is not available from the registry yet. The intended command **after acceptance** is `zeroclaw skills install agy-cli`. Review [the instructions](SKILL.md) and [the executable manifest](SKILL.toml) before installing. The skill does not install or authenticate Antigravity CLI.

Install a trusted `agy` launcher. In the **agent’s existing risk profile**, add the binding below. Replace `my_profile` and the path. If the table already exists, add just the key; keep other grants intact.

```toml
[risk_profiles.my_profile.skill_executable_grants]
agy-cli__ask = "/usr/local/bin/agy"
```

- **Upgrading from the earlier draft?** Configure this grant for the new build before first use. Listing `agy` in `allowed_commands`, even with `*`, does not grant execution. Seeing a tool listed does not mean it can launch.
- **Check the installation.** Keep `agy` in the manifest. The [executor](https://github.com/zeroclaw-labs/zeroclaw/blob/79fcdbb2389085d61a614efee524fd9c6746c207/docs/book/src/tools/skills.md#pass-text-as-one-executable-argument) resolves the granted absolute path, not a `PATH` lookup. Its last component must be `agy`. A symlink may resolve to `agy`, `agy-1.2.3` or `1.2.3` (illustrative dotted versions), not an arbitrary alias. Trust the registered skill, launcher, target, directories, dependencies and updater; do not grant an installation the agent can replace. A path does not pin file contents. The key identifies a registered name, not a signed package; review replacements and updates before use.
- **Approval is separate.** Require per-call approval for `agy-cli__ask` in supervised use. Confirm the task, workspace and material allowed to leave the machine. For mandatory prompts, add the tool name to `always_ask` in the parent `[risk_profiles.my_profile]` table, not inside the grants table. Preserve existing entries. The grant alone does not provide approval, and ZeroClaw does not approve each downstream CLI action.

## What runs

```toml
argv = ["agy", "-p", "{{prompt}}"]
timeout_secs = 3600
```

This follows [Google’s single-prompt example](https://antigravity.google/docs/cli/headless/#run-a-single-prompt). AGY starts in the agent’s workspace. Naming a directory in the prompt does not switch to it. The configured model, effort, execution mode and terminal restrictions apply. A leading slash may invoke a command or expand a skill. In auto mode AGY can edit files or run commands without prompting again. A request for a plan does not force plan mode.

[Google’s FAQ](https://antigravity.google/docs/faq/#can-i-use-antigravity-cli-headless-mode-from-another-harness-or-share-accounts) permits calling the unmodified `agy -p` CLI as a tool or subagent from another harness. It does not permit turning AGY into a raw model proxy for an external agent loop or sharing, pooling or reselling individual entitlements across users.

ZeroClaw passes the prompt as one argument without a shell. Never put credentials in arguments; other local processes may see them. Calls are synchronous. The one-hour wall-clock limit is not an idle timer; the channel may stop waiting sooner. A timeout does not undo earlier actions.

## Check one call

Use a trusted, non-sensitive sample project with the named files. Example inputs for `agy-cli__ask`:

```json
{
  "prompt": "In this approved sample workspace, compare empty-input handling in src/parser.rs with the expectation in tests/parser.rs. Cite both files. Do not edit files."
}
```

**Answer returned:** Verify the references in the tool result and inspect the tree for changes. A no-edit request is an instruction, not enforcement.

**Launch denied:** Check the tool key, launcher and sandbox in the active profile. Do not broaden shell permissions.

**CLI reports a login error:** The process started. Check the account available to the service user. The executor filters the environment; do not assume exported API keys are forwarded.

## Access and registry status

The two supported choices are explicit native execution without an OS sandbox and Bubblewrap. Native mode gives the CLI the service user’s access, not just the working directory. Do not use it with untrusted projects or requests. Bubblewrap requires the resolved executable, dependencies and agent workspace to be visible inside the sandbox. It adds no host mounts for the skill and blocks external networking, so do not expect an online provider reply. Do not retry with weaker protections.

The draft declares `shell_exec` for launching the CLI and possible commands, `file_read` and `file_write` for project access and local state, and `web_fetch` to disclose outbound provider traffic. Configured tools can share additional context. These declarations do not confine the CLI.

The registry’s [file policy](https://github.com/zeroclaw-labs/zeroclaw-skills/blob/20e92e0edb6f1fe24e4e116fdf00d7173f39c2a3/.github/workflows/security-scan.yml#L45-L71) excludes `SKILL.toml`. Its [permission checks](https://github.com/zeroclaw-labs/zeroclaw-skills/blob/20e92e0edb6f1fe24e4e116fdf00d7173f39c2a3/.github/workflows/security-scan.yml#L419-L457) also block `shell_exec` with `web_fetch` and `shell_exec` with `file_write`. This example changes none of those checks.

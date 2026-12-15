# Codex CLI: ask about a trusted project

Ask Codex about an explicitly selected, trusted Git checkout or worktree. `codex-cli__ask(checkout, prompt)` returns the CLI’s text output. **This delegates a CLI run, not a read-only question.**

## Before use

This community draft needs the [literal argument executor in ZeroClaw #12744](https://github.com/zeroclaw-labs/zeroclaw/pull/12744) on native Unix. It is not available from the registry yet. The intended command **after acceptance** is `zeroclaw skills install codex-cli`. Review [the instructions](SKILL.md) and [the executable manifest](SKILL.toml) before installing. The skill does not install or authenticate Codex CLI.

Install a trusted `codex` launcher. In the **agent’s existing risk profile**, add the binding below. Replace `my_profile` and the path. If the table already exists, add just the key; keep other grants intact.

```toml
[risk_profiles.my_profile.skill_executable_grants]
codex-cli__ask = "/usr/local/bin/codex"
```

- **Upgrading from the earlier draft?** Configure this grant for the new build before first use. Listing `codex` in `allowed_commands`, even with `*`, does not grant execution. Seeing a tool listed does not mean it can launch.
- **Check the installation.** Keep `codex` in the manifest. The [executor](https://github.com/zeroclaw-labs/zeroclaw/blob/79fcdbb2389085d61a614efee524fd9c6746c207/docs/book/src/tools/skills.md#pass-text-as-one-executable-argument) resolves the granted absolute path, not a `PATH` lookup. Its last component must be `codex`. A symlink may resolve to `codex`, `codex-1.2.3` or `1.2.3` (illustrative dotted versions), not an arbitrary alias. Trust the registered skill, launcher, target, directories, dependencies and updater; do not grant an installation the agent can replace. A path does not pin file contents. The key identifies a registered name, not a signed package; review replacements and updates before use.
- **Approval is separate.** Require per-call approval for `codex-cli__ask` in supervised use. Confirm the task, workspace and material allowed to leave the machine. For mandatory prompts, add the tool name to `always_ask` in the parent `[risk_profiles.my_profile]` table, not inside the grants table. Preserve existing entries. The grant alone does not provide approval, and ZeroClaw does not approve each downstream CLI action.

## What runs

```toml
argv = ["codex", "exec", "-C", "{{checkout}}", "--", "{{prompt}}"]
timeout_secs = 3600
```

This follows [OpenAI’s non-interactive guide](https://learn.chatgpt.com/docs/non-interactive-mode). ZeroClaw starts the process in the agent workspace. `-C` selects the Codex working root, so the agent workspace need not be a repository. Pass the approved **absolute Git checkout path** as `checkout`, even for an inline question. The input is a string, not proof of trust. Naming a path in `prompt` is not equivalent. `-C` neither confines Codex nor grants access. Keep the repository check enabled.

`--` ends option parsing. Do not pass a lone `-` as the prompt: Codex interprets it as a request to read stdin. Model, sandbox, approvals, integrations and session storage follow Codex settings. Review local instructions and integrations first; MCP servers may run outside the CLI’s command sandbox.

ZeroClaw passes the prompt as one argument without a shell. Never put credentials in arguments; other local processes may see them. Calls are synchronous. The one-hour wall-clock limit is not an idle timer; the channel may stop waiting sooner. A timeout does not undo earlier actions.

## Check one call

Use a trusted, non-sensitive sample project with the named files. Example inputs for `codex-cli__ask`:

```json
{
  "checkout": "/work/parser-pr-42",
  "prompt": "Explain why the empty-input test passes. Use only src/parser.rs and tests/parser.rs in this approved checkout. Cite both files. Do not edit files."
}
```

**Answer returned:** Verify the references in the tool result and inspect the tree for changes. A no-edit request is an instruction, not enforcement.

**Launch denied:** Check the tool key, launcher and sandbox in the active profile. Do not broaden shell permissions.

**CLI reports a login error:** The process started. Check the account available to the service user. The executor filters the environment; do not assume exported API keys are forwarded.

## Access and registry status

The two supported choices are explicit native execution without an OS sandbox and Bubblewrap. Native mode gives the CLI the service user’s access, not just the working directory. Do not use it with untrusted projects or requests. Bubblewrap requires the resolved executable, dependencies, agent workspace and the selected checkout to be visible inside the sandbox. It adds no host mounts for the skill and blocks external networking, so do not expect an online provider reply. Do not retry with weaker protections.

The draft declares `shell_exec` for launching the CLI and possible commands, `file_read` and `file_write` for project access and local state, and `web_fetch` to disclose outbound provider traffic. Configured tools can share additional context. These declarations do not confine the CLI.

The registry’s [file policy](https://github.com/zeroclaw-labs/zeroclaw-skills/blob/20e92e0edb6f1fe24e4e116fdf00d7173f39c2a3/.github/workflows/security-scan.yml#L45-L71) excludes `SKILL.toml`. Its [permission checks](https://github.com/zeroclaw-labs/zeroclaw-skills/blob/20e92e0edb6f1fe24e4e116fdf00d7173f39c2a3/.github/workflows/security-scan.yml#L419-L457) also block `shell_exec` with `web_fetch` and `shell_exec` with `file_write`. This example changes none of those checks.

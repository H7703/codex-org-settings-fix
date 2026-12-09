# codex-org-settings-fix

![Cover](cover.webp)

An agent skill that fixes the ChatGPT / Codex desktop app on Windows when it is
stuck at startup on **"Organization settings could not be loaded"** — "The app is
paused until your organization settings can be loaded safely" — and Retry does
nothing.

Chinese Windows shows the same dialog as 「无法加载组织设置 / 应用已暂停」.

## The actual cause (in the field case behind this skill)

Not the network, despite what the dialog says. A `CODEX_CLI_PATH` environment
variable — written by a third-party bridge app — pointed the desktop app at a
bridge executable that does not implement the startup policy-read protocol
(`phase=policy-read reason=protocol`, `runtimeSource=override` in the logs).
The skill also covers the dialog's other known local causes: duplicate keys in
`config.toml`, WSL mode, the deprecated `approval_policy = "untrusted"` value,
and a corrupted bundled-executable cache.

## What the skill does

1. Kills leftover app processes, then **reads the app's logs first** and names
   the cause from evidence — no guessing, no blind reinstalls.
2. Checks the environment variable, `config.toml`, and (with real connectivity
   tests) the network/proxy chain.
3. Applies **only the fix that matches**, after backing up every value and file
   it touches. Autostart entries are disabled reversibly, never deleted.
4. Verifies in fresh logs (`runtimeSource=bundled`, policy failures stop) and
   tells the user the long-term options, including how the problem can recur.

## Install

```bash
npx skills add H7703/codex-org-settings-fix
```

Or copy `skills/codex-org-settings-fix/` into your agent's skills directory
(`~/.claude/skills/`, `.agents/skills/`, `~/.openclaw/skills/`, …).

A Chinese version of the skill is kept at
[`skills/codex-org-settings-fix/SKILL.zh-CN.md`](skills/codex-org-settings-fix/SKILL.zh-CN.md).

## Field report

This skill was distilled from a real repair on 2026-12-09. The diagnosis and
repair were performed with **Marvis** — fittingly, the faulty `CODEX_CLI_PATH`
override had been written by Marvis's own Codex bridge; the Marvis agent found
it in the logs and removed it. Every step in the skill is reversible, and the
rollback commands are included.

## License

MIT

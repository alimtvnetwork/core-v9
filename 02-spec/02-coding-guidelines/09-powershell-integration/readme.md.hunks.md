# AI Merge Hunk Packet: `readme.md`

Preserve target-specific lines and incorporate upstream GitMap rules.

## Upstream Lines Absent Locally
```diff
+ | # | Specification | Scope |
+ |---|---------------|-------|
+ | 01 | [`readme.md`](./readme.md) | Entry point, CI/CD checklist, and PowerShell guideline index |
+ | 02 | [`02-engine-compatibility-and-strict-mode.md`](./02-engine-compatibility-and-strict-mode.md) | Dual PS 5.1 / `pwsh` 7+ compatibility, `Set-StrictMode`, UTF-8, TLS 1.2, and safe `$IsWindows` checks |
+ | 03 | [`03-native-command-and-python-invocation.md`](./03-native-command-and-python-invocation.md) | `NativeCommandError` `try/finally` wrapper, `WindowsApps` Python stub exclusion, and temp-`.ps1` timeout runner (`exit 124`) |
+ | 04 | [`04-manifest-driven-runner-and-error-bridge.md`](./04-manifest-driven-runner-and-error-bridge.md) | `run.config.json` / `deploy-manifest.json` loading, `GITMAP_REPORT_ERRORS=json` JSONL bridge, CI `-NonInteractive` bans on `Read-Host`, and checklists |
+ | PowerShell Integration Runner Spec | [../../11-powershell-integration/readme.md](../../11-powershell-integration/readme.md) |
```

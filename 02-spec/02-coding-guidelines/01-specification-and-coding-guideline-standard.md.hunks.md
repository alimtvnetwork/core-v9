# AI Merge Hunk Packet: `01-specification-and-coding-guideline-standard.md`

Preserve target-specific lines and incorporate upstream GitMap rules.

## Upstream Lines Absent Locally
```diff
+ ### R2: Strict Relative Git Paths Mandate (TOTAL BAN on Absolute Paths / `file:` URIs)
+ - ❌ **TOTAL BAN:** Never write absolute paths (`<drive>:/...`, `/d/...`, `/home/...`, `/Users/...`) or URI protocols (`file-uri:///...`).
```

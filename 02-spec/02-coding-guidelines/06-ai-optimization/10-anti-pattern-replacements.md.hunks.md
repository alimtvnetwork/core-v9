# AI Merge Hunk Packet: `10-anti-pattern-replacements.md`

Preserve target-specific lines and incorporate upstream GitMap rules.

## Upstream Lines Absent Locally
```diff
+ - [ ] `/goal` Prohibit absolute filesystem paths (`<drive>:/`, `file:` URI schemes) across all scripts, specs, and documentation, enforcing relative paths from repository root.
+ | ❌ Absolute filesystem paths (`<drive>:/`, `file:` URIs) | ✅ Relative Git-root paths<br>*(e.g. `02-spec/...`, `cli/...`)* | Ensures zero path leakage across host machines, container boundaries, and multi-node SSH cluster fleets. |
+ gitmap cat "![Attached Image 1](file-uri:///<drive>:/path/to/media_1792894009084_45b4893f.png)"
+ Hardcoding drive letters (`<drive>:/`), machine-specific home folders, or `file:` URIs breaks portability across machines, containerized runners, and multi-agent swarm environments.
+ [Spec File](<file-uri>:///repo-root/02-spec/21-app/314-overview.md)
+ Path: <USERPROFILE>/.gitmap/heatmap.db
```

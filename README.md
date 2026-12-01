# PBT Findings

Live catalog tracking defects discovered through **Property-Based Testing** (`fmbot-pbt`).

**Live site:** https://fermat-hkrc.github.io/pbt-findings/

## DTS Scoreboard (Decided Tickets)

| Status | Count |
|--------|------:|
| Confirmed and Fixed | 138 |
| Confirmed (awaiting fix) | 0 |
| Submitted (awaiting verdict) | 4 |
| Non-issue | 27 |

**Precision** (decided DTS): **83.6%** (`138 / (138 + 27)`).

## Reference Tables

- [DTS Bug Summary Table](docs/dts_bug_summary_table.md) ([中文](docs/dts_bug_summary_table.zh.md))
- [DTS Tickets by Detecting Property](docs/dts_bug_types.md) ([中文](docs/dts_bug_types.zh.md))
- [Finding Precision by Project](docs/finding_precision_by_project.md)

## Repository Layout

```text
content/
  issues/          # <PROJECT>-2026-<CATEGORY>-<NNN>.md — findings with YAML frontmatter
  pocs/            # Optional proof-of-concept inputs/harnesses per issue
docs/              # Cross-project summary tables
scripts/
  validate-issues.ts
src/               # Next.js static site generator
```

## Issue Frontmatter Schema

```yaml
---
id: OH-2026-DEVMGR-003
date: "2026-05-29"
repo: distributedhardware_device_manager
repo_url: https://gitcode.com/openharmony/distributedhardware_device_manager
title: "GeneratePinCode off-by-one loop condition returns short PIN"
cwe: CWE-193
cwe_name: Off-by-one Error
severity: HIGH            # HIGH | MEDIUM | LOW
status: CONFIRMED_FIXED   # CONFIRMED_FIXED | CONFIRMED_REAL | SUBMITTED | PENDING | CLOSED
internal_issue_id: DTS2026052974442
component: utils/src/dm_random.cpp
file_paths:
  - utils/src/dm_random.cpp
---

## Summary
...
## Vulnerable Code
...
## Suggested Fix
...
```

Only `CONFIRMED_FIXED` and `CONFIRMED_REAL` entries are rendered on the public site.

## Local Validation & Build

```bash
npm ci --ignore-scripts
npm run validate
npm run build      # static export to ./out
```

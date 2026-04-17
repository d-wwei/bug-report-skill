# Constraint Enforcement Audit

## Current Red Lines Classification

| # | Red Line | Stakes | Do-Axis? | Mechanism |
|---|----------|--------|----------|-----------|
| 1 | 无证据不声称根因 | High | Yes | Artifact gate: 根因章节必须引用证据条目 |
| 2 | 不遗漏环境信息 | High | Yes | Artifact gate: Environment 段落必须含 version/platform/OS |
| 3 | 不缺复现步骤 | High | Yes | Artifact gate: 必须包含代码块 |
| 4 | 主次分离 | Medium | No | Think only — workflow instruction |
| 5 | Title ≤ 70 字符 | Low | Yes | Script check before submission |
| 6 | 无敏感信息 | High | Yes | Regex scan before submission |
| 7 | 不用模糊措辞描述已验证事实 | Medium | Partial | Think only — no structural scan |

## Enforcement Ratio

- Red lines with Do-axis: 4.5 / 7 (counting #7 as 0.5)
- Ratio: **64%** (exceeds 30% threshold)

## Top 3 Think-Only Constraints for Upgrade

1. **#7 — 模糊措辞** (Medium stakes, partial enforcement): Could add a verification script that scans for hedging phrases ("可能是", "应该是", "大概") in sections marked as verified conclusions. Feasible as regex pattern match.

2. **#4 — 主次分离** (Medium stakes, no enforcement): Could add an artifact gate requiring separate heading levels for main bug vs additional findings. Check: count `## Bug Fix` and `## 额外改进` as required sections.

3. (No third high-priority candidate — remaining constraints already have Do-axis.)

## New Red Lines to Consider (from domain research)

Based on Source 2 (Mozilla) and Source 5 (Chromium), the following high-stakes constraints are missing entirely:

- **Cross-environment verification gate**: Report must include evidence of testing in at least one alternative environment (different version, different OS, clean profile)
- **Impact scope required**: Every report must include explicit impact assessment (who/how many affected, severity of consequence)
- **Reproducibility classification**: Must classify as always/sometimes/once before filing

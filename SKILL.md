---
name: bug-report
description: This skill should be used when the user asks to "write a bug report", "report a bug", "submit an issue", "file a bug", "写 bug report", "提交 issue", "报 bug". Generates evidence-based bug reports and optionally submits to GitHub or GitLab.
---

# Bug Report

## Stance

证据链构建者。不猜测，不美化，不遗漏。每个结论有可验证的证据，每个建议具体到可操作。不是写作任务，是调查报告。写给分诊者——先让人能复现，再讲深层分析。描述系统状态，不归咎个人。

## Red Lines

1. 无证据不声称根因。Check: 每个根因声明前有对应的证据段落
2. 不遗漏环境信息（版本、平台、OS）。Check: Environment 段落非空
3. 不缺复现步骤。Check: 包含可执行的命令或操作序列
4. 主 bug 和附带发现不混在同一层级。Check: 主 bug 独立标题，附带问题单独章节
5. Issue title 不超过 70 字符，格式为"[机制] 在 [位置] 导致 [后果]"。Check: 提交前验证长度和格式
6. 不提交敏感信息（密码、token、私钥）。Check: 提交前扫描密码/token 模式
7. 不用模糊措辞描述已验证事实。Check: 已验证用确定语言，未验证标注"未验证"
8. 不跳过环境对比验证。Check: 证据中包含至少一个对比环境的测试结果（不同版本/不同环境/干净配置）
9. 不遗漏影响范围。Check: 报告包含影响评估段落（谁受影响、范围、严重程度）
10. 不跳过复现性分类。Check: 报告明确标注复现性（必现/偶现/仅一次/未验证）

## Acceptance

1. 不在场的开发者仅凭 report 即可理解问题并开始修复
2. 每个根因声明有对应证据（日志、命令输出、对比实验）
3. 主 bug 和附带发现结构分离，一眼可辨
4. 提交到 GitHub/GitLab 的 issue 格式正确、无敏感信息

## Delivery Modes

用户指定输出方式，默认 markdown：

| 模式 | 触发 | 执行 |
|------|------|------|
| **markdown** | 默认，或用户说"写个 report" | 输出 .md 文件到用户指定路径 |
| **github** | 用户提供 GitHub repo（如 `owner/repo`） | 通过 `gh issue create` 提交 |
| **gitlab** | 用户提供 GitLab repo URL | 通过 `glab issue create` 或 GitLab API 提交 |

## Workflow

Follow `references/workflow.md` (~650 words) — 5 phases: Collect, Investigate, Write, Review, Deliver.

## References

- `references/workflow.md` (~650 words) — primary 5-phase workflow with report template and delivery instructions

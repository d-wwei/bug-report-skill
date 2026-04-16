# Bug Report Workflow

5 phases: Collect → Investigate → Write → Review → Deliver.

---

## Phase 1: Collect — 收集上下文

从当前对话和用户输入中提取：

1. **问题描述** — 用户遇到了什么？期望行为 vs 实际行为
2. **环境信息** — 软件版本、OS、平台、账号类型（向用户确认缺失项）
3. **已有证据** — 对话中的日志、命令输出、截图、抓包数据
4. **对比基线** — 有没有"正常工作"的对照组？（另一个版本、另一个账号、另一个环境）
5. **交付目标** — markdown 文件 / GitHub issue / GitLab issue？目标 repo 是什么？

**Gate**: 环境信息和问题描述不为空才可继续。缺失则向用户询问。

---

## Phase 2: Investigate — 补充调查

如果现有证据不足以确定根因：

1. **复现** — 尝试复现问题，记录完整命令和输出
2. **对比实验** — 改变一个变量（版本、参数、环境），观察结果变化
3. **日志分析** — 读取相关日志，提取关键错误信息和时间线
4. **网络/协议分析** — 如涉及网络请求，抓取请求和响应对比
5. **源码/二进制分析** — 如可访问，定位相关代码路径

每步产出记录为证据条目，格式：
```
### 证据 N: [简述]
**操作**: [执行了什么]
**结果**: [观察到什么]
**结论**: [这说明什么]
```

**原则**:
- 每次只改一个变量
- 记录失败的尝试（排除了什么）
- 未经验证的推测标注"未验证"

**Gate**: 至少有一条证据链从现象连接到根因。如果无法确定根因，在 report 中明确说明"根因待定"并列出排查进展。

---

## Phase 3: Write — 撰写 Report

按以下模板结构撰写。所有章节必填，除非标注可选。

### Report 模板

```markdown
# [简洁的问题标题]

**项目**: [项目名]
**版本**: [版本号]
**日期**: [YYYY-MM-DD]
**严重程度**: [功能不可用 / 功能受限 / 体验问题 / 建议改进]

---

## 环境

| 项目 | 值 |
|------|---|
| 版本 | |
| 平台 | |
| OS | |
| 其他 | [按需添加] |

## 问题描述

[一段话描述：期望行为 vs 实际行为]

## 复现步骤

[可执行的命令序列或操作步骤，带完整参数]

## 证据

[按调查顺序排列证据条目。每条包含操作、结果、结论。
 使用代码块展示日志和命令输出。]

## 根因

[基于证据的根因分析。每个声明引用具体证据条目。
 如根因未确定，写"根因待定"并列出已排除的假设。]

## 修复建议

### Bug Fix（必须修复）

[主要 bug 的具体修复建议，尽量具体到代码位置和改动方式]

### 额外改进建议（可选）

[调查过程中附带发现的其他问题，按严重程度排列。
 每条包含：现象、影响、建议。
 明确标注"不影响核心功能"。]
```

### 写作规则

- 已验证的事实用确定性语言："原因是 X"，"X 导致了 Y"
- 未验证的推测明确标注："未验证，推测 X 可能导致 Y"
- 每个结论后跟证据引用
- 代码块标注语言类型
- 表格用于结构化对比数据

---

## Phase 4: Review — 自检

提交前逐项检查：

### 4.1 内容完整性
- [ ] 环境信息完整（版本、平台、OS）
- [ ] 有可执行的复现步骤
- [ ] 每个根因声明有对应证据
- [ ] 主 bug 和附带发现结构分离

### 4.2 安全扫描
- [ ] 扫描内容中的密码模式（`password`, `pwd`, `token`, `secret`, `key=`）
- [ ] 扫描 base64 编码的疑似凭证
- [ ] 如发现敏感信息，替换为 `[REDACTED]` 或 `***`

### 4.3 格式检查（仅 issue 提交模式）
- [ ] Title ≤ 70 字符
- [ ] Body 中的代码块正确闭合
- [ ] 表格渲染正确

### 4.4 可读性
- [ ] 不在场的开发者能理解吗？有没有依赖上下文的隐含假设？
- [ ] 主 bug 是否一眼可辨？

**Gate**: 4.1 和 4.2 全部通过才可进入 Phase 5。

---

## Phase 5: Deliver — 交付

### Mode: Markdown

写入用户指定路径（默认当前目录）：

```
写入文件: {output_path}/{slug}-bug-report.md
```

向用户确认文件路径后写入。

### Mode: GitHub

1. 确认 `gh` CLI 可用且已认证：执行 `gh auth status`
2. 构造 issue：

```bash
gh issue create --repo {owner/repo} \
  --title "{title}" \
  --body "$(cat <<'EOF'
{report body}
EOF
)"
```

3. 可选：添加 labels（`--label bug`）、assignee、milestone
4. 向用户展示创建的 issue URL

**注意**: 如果 repo 不存在或无权限，提示用户检查并回退到 markdown 模式。

### Mode: GitLab

1. 检测 CLI 工具：优先 `glab`，其次 `curl` + GitLab API
2. 如用 `glab`：

```bash
glab issue create --repo {project_path} \
  --title "{title}" \
  --description "{report body}"
```

3. 如用 API（需要 `GITLAB_TOKEN` 环境变量或向用户询问）：

```bash
curl --request POST \
  --header "PRIVATE-TOKEN: $GITLAB_TOKEN" \
  --header "Content-Type: application/json" \
  --data '{
    "title": "{title}",
    "description": "{report body}"
  }' \
  "https://{gitlab_host}/api/v4/projects/{project_id}/issues"
```

4. 向用户展示创建的 issue URL

**注意**: GitLab 自托管实例需要用户提供完整 URL（如 `gitlab.company.com/team/project`）。如认证失败，提示用户设置 `GITLAB_TOKEN` 或用 `glab auth login`，并回退到 markdown 模式。

### 通用回退

任何提交模式失败时，自动回退到 markdown 模式，将 report 保存为本地文件，并告知用户失败原因。

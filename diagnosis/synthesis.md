# Synthesis

Cross-references: `structural-audit.md`, `layer-diagnosis.md`, `token-audit.md`, `platform-check.md`, `domain-research.md`, `constraint-enforcement-audit.md`.

---

## Rethinking Question 1: Does the workflow need structural redesign?

**Yes, partial redesign.** The current 5-phase linear pipeline (Collect → Investigate → Write → Review → Deliver) is sound in structure but missing a critical branching point.

Evidence from `domain-research.md`:
- Source 2 (Mozilla): Bug-type-specific evidence requirements — crash/performance/security each need different diagnostics
- Source 5 (Chromium): Cross-environment verification as a mandatory gate before filing
- Source 4 (Google VRP): "Write for the triager" — front-load reproduction, separate deep analysis

The redesign is **additive, not destructive**: keep the 5-phase skeleton, but add:
1. A bug-type classification step in Phase 1 (Collect)
2. Type-specific investigation guidance in Phase 2 (Investigate)
3. Cross-environment verification as a gate between Phase 2 and Phase 3
4. Impact assessment and reproducibility classification in Phase 3 template
5. Improved title format guidance in Phase 4 (Review)

## Rethinking Question 2: Are the skill's principles still valid?

**Yes.** The stance ("证据链构建者") and core principles (evidence-based, structured separation, no guessing) align perfectly with every expert source studied. Mozilla, Google, Chromium all emphasize evidence > speculation. No principle needs revision.

What needs addition (not replacement):
- "Write for the triager" mindset (from Google VRP) — compatible with existing stance
- Blameless system-state language (from NASA ASRS) — enhances existing "不美化" principle
- Defense layers thinking (from Swiss Cheese Model) — new dimension, not contradicting existing

## Rethinking Question 3: What does the quality bar look like?

From `layer-diagnosis.md`: Currently at **Layer 1** (principles correct but generic).

From `domain-research.md` expert workflow mapping: **3 major gaps, 3 moderate gaps, 4 minor gaps**.

Target: **Layer 2** — add scenario detection (bug-type routing) and type-specific patterns. Layer 3 (case library) is premature for a bug-report skill — unlike design, bug reports don't have "signature styles" that require case-level specificity.

From `token-audit.md`: ~2300 words of headroom available. Sufficient for Layer 2 content without restructuring.

From `constraint-enforcement-audit.md`: Enforcement ratio at 64% is healthy. New red lines from domain research should maintain ≥30% Do-axis coverage.

---

## Upgrade Priority

1. **Content: Layer 1 → Layer 2** (highest leverage) — add bug-type routing, type-specific investigation, cross-env verification gate
2. **Content: Template enhancement** — add impact assessment, reproducibility classification, improved title format, defense layers section
3. **Mechanical: Fix word count declaration** — trivial but misleading
4. **Architecture: Add new red lines** from domain research findings (cross-env verification, impact scope)
5. **Content: Enhance stance** — add "write for the triager" and blameless framing

---

## Architecture Prescription

### Defect A1: Add 3 new red lines (from domain-research.md gaps)

Current: 7 red lines. Target: 10.

New red lines:
1. **不跳过环境对比验证。** Check: 报告中包含至少一个对比环境的测试结果（不同版本/不同环境/干净配置）。Enforcement: Artifact gate — 证据章节必须包含对比实验条目。
2. **不遗漏影响范围。** Check: 报告包含影响评估（谁受影响、多少用户、严重程度）。Enforcement: Artifact gate — 影响范围段落非空。
3. **不跳过复现性分类。** Check: 报告明确标注复现性（必现/偶现/仅一次/未验证）。Enforcement: Report 模板必填字段。

### Defect A2: Strengthen title constraint

Current: "Title ≤ 70 字符" — length only, no quality constraint.
Fix: Add format guidance: "[具体机制] 在 [具体位置] 导致 [具体后果]" or "[Mechanism] in [location] causes [consequence]". Keep ≤ 70 char constraint.

### No other architecture defects (structural audit passed all 7 checks)

---

## Mechanical Prescription

### Issue M1: Word count misdeclaration

File: SKILL.md line ~45
Current: `references/workflow.md (~1800 words)`
Actual: ~490 words (will increase after content upgrade)
Fix: Update declared count to match actual after content changes.

### No other mechanical issues (platform-check clean, no broken cross-refs, no second-person style)

---

## Content Prescription

### Upgrade C1: Layer 1 → Layer 2 (Bug-Type Routing)

Evidence: `layer-diagnosis.md` — single template for all bug types. `domain-research.md` Source 2 (Mozilla) and Source 5 (Chromium) show category-specific evidence requirements.

**Action**: Add bug-type classification step to Phase 1 (Collect) with 4 scenario types:

| Bug Type | Key Evidence | Investigation Focus |
|----------|-------------|-------------------|
| Crash/Error | Stack trace, error log, core dump | Identify crash point, check version regression |
| Performance | Profiling data, baseline comparison, metrics | Quantify degradation, identify bottleneck |
| Logic/Behavior | Expected vs actual with specific inputs, state transitions | Isolate the variable that triggers wrong behavior |
| Security | PoC, attack surface, impact scope | Verify exploitability, assess blast radius |

Add type-specific guidance to Phase 2 (Investigate) — each type gets 2-3 sentences of targeted investigation strategy rather than the current generic 5-step list.

### Upgrade C2: Template Enhancement

Evidence: `domain-research.md` mapping table — 3 major gaps in template.

Add to Phase 3 template:
1. **复现性** field: 必现 / 偶现 / 仅一次 / 未验证
2. **影响范围** section: 谁受影响、范围、后果严重程度
3. **环境对比** in 证据 section: 至少一个对比环境的测试结果
4. **防线分析**（可选）: 哪些检查环节应该拦截这个问题但没有？（测试、code review、CI、监控）

### Upgrade C3: Stance Enhancement

Evidence: `domain-research.md` Source 4 (Google VRP) and Source 6 (NASA ASRS).

Current stance: "证据链构建者。不猜测，不美化，不遗漏。"
Enhanced: Add "写给分诊者——先让人能复现，再讲深层分析" and "描述系统状态，不归咎个人" dimensions.

### Upgrade C4: Review Phase Enhancement

Evidence: `domain-research.md` Source 4 (HackerOne title format).

Add to Phase 4 (Review):
- Title quality check: follows "[机制] 在 [位置] 导致 [后果]" format
- Impact statement present and specific (not "this is bad")
- Cross-environment verification evidence included

### Token Budget Assessment

Current: ~680 words always-loaded. Headroom: ~2300 words.
Estimated additions: ~400 words to SKILL.md (new red lines, enhanced stance), ~600 words to workflow.md (type routing, template additions, review additions).
Post-upgrade estimate: ~1680 words total. Well within 3000 word threshold.

---

## Verification: Architecture

Re-ran structural audit after fixes:

| Check | Result |
|-------|--------|
| Red lines >= 5 | PASS — 10 red lines (was 7) |
| Acceptance criteria >= 3 | PASS — 4 criteria |
| Stance defined (not role) | PASS — enhanced with "写给分诊者" and blameless framing |
| Referenced files exist | PASS |
| Writing style: imperative | PASS — no "you should" found |

## Verification: Mechanical

- Platform-specific tool names: "Write" appears only as phase name (false positive). No actual agent tool references. PASS.
- Word count declaration: SKILL.md now declares `~650 words`, actual is 650 words. PASS.
- Cross-references: `references/workflow.md` exists and is referenced correctly. PASS.

## Verification: Content

- Token audit: SKILL.md 218 words + workflow.md 650 words = 868 words always-loaded. Well within 3000 threshold. PASS.
- Layer assessment: Bug-type routing added (4 scenarios with type-specific investigation). Template enhanced with impact assessment, reproducibility classification, defense layers, cross-env verification. Upgraded from Layer 1 → Layer 2. PASS.
- New template sections: 复现性, 影响范围, 防线分析, 环境对比验证 — all present in workflow.md. PASS.

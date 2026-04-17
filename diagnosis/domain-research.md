# Domain Research

## Source 1: Bettenburg, Zimmermann et al. — "What Makes a Good Bug Report?" (IEEE TSE)
**Finding**: Surveyed 466 developers across Apache, Eclipse, Mozilla. Developers rated **steps to reproduce, stack traces, and test cases** as the three most valuable items — but these are simultaneously the hardest for reporters to provide. This is a structural mismatch, not a laziness problem. Their CUEZILLA tool predicted 31-48% of report quality from structural features alone.
**Implication**: The skill should actively *generate* hard-to-provide items (repro steps, stack traces, environment info) rather than just prompting for them. Quality is measurable and enforceable at submission time.

## Source 2: Mozilla Bugzilla (BMO) Bug Writing Guidelines
**Finding**: Mozilla mandates (a) reproducibility classification (consistent/occasional/impossible), (b) facts separated from speculation explicitly, (c) fresh-profile testing before filing Firefox bugs. Critically: **bug-type-specific evidence requirements** — crash bugs need Breakpad ID, memory bugs need about:memory output, performance bugs need profiling links, website bugs need reduced testcases. Not one template for all.
**Implication**: The skill needs bug-type routing with different evidence-collection workflows per category. Single-template is insufficient.

## Source 3: Microsoft CMMI + Guo/Zimmermann "Which Bugs Get Fixed" (ICSE 2010)
**Finding**: Microsoft's CMMI template forces **root cause classification** (Coding Error / Design Error / Spec Error / Communication Error / Unknown) and **discovery method** (how found). The Guo/Zimmermann study on Windows found: bugs with 1 reassignment are more likely fixed, but 2+ reassignments kill fix probability (bystander effect). Social factors (reporter reputation, evidence quality) significantly influence whether bugs get fixed.
**Implication**: Skill should classify root cause type and include enough precision for correct first-assignment. Evidence is the automated equivalent of reporter credibility.

## Source 4: Google VRP + HackerOne Bug Bounty Quality Systems
**Finding**: Google Cloud VRP uses a **quality multiplier** — high-quality reports get 1.2x bounty, low-quality get 0.8x. VRP champion: "Write for the triager, not the fixer" — prioritize reproduction steps over theory. Google prefers concise reports over 20-page papers. HackerOne mandates title format: "[Specific mechanism] in [specific location] causes [specific consequence]." Volume-to-depth shift: 8% fewer submissions, 2% more critical findings in 2024.
**Implication**: Front-load reproduction for triager. Separate deep analysis from core report. Include explicit impact scope. Title format matters.

## Source 5: Chromium Issue Tracker Guidelines
**Finding**: Chromium requires **cross-browser verification before filing** — mandatory gate. Bug only in Chrome = Chromium bug; bug in Chrome+Firefox = web standard issue. Category-specific diagnostic requirements for crashes, hangs, and security bugs separately. "Verified" is a separate state from "Fixed" — someone other than the fixer must confirm.
**Implication**: Skill should require cross-environment verification as a gate. Differentiate "I observed this" from "I verified this is specific to this tool/environment."

## Source 6: NASA ASRS / Aviation Safety Reporting — Cross-Disciplinary
**Finding**: NASA's ASRS (since 1976) treats each report as a learning artifact. Four design principles: voluntariness, independence from enforcement, feedback loops, near-miss capture. Swiss Cheese Model: a shipped bug requires multiple defense layers to fail simultaneously. "Just Culture" separates blame from learning.
**Implication**: Skill should include "defense layers" section (what checks should have caught this?), use blameless system-state language, and support "near miss" as a valid report category.

## Source 7: OSS Maintainer Perspective (arXiv 2024, 51+90 maintainers surveyed)
**Finding**: Biggest challenge: money-focused reporters submitting low-quality high-volume reports. Maintainers lack security background — reports assuming expertise fail. One thorough report beats five shallow ones. Reports need to be self-contained for general-purpose developers.
**Implication**: Optimize for depth over volume. Provide enough context for non-specialist readers. Include "where in the system does the fix belong" guidance.

---

## Expert-vs-Skill Workflow Mapping

| Expert Practice | Current Skill | Gap |
|----------------|---------------|-----|
| Bug-type routing (crash/perf/security/logic) with different evidence per type | Single template for all | **Major gap** — no scenario detection |
| Cross-environment verification before filing | Not required | **Major gap** — missing gate |
| "Write for the triager" — front-load repro | Repro steps present but not prioritized for triager | **Minor gap** |
| Title format: "[mechanism] in [location] causes [consequence]" | Title ≤ 70 chars only | **Moderate gap** — length constraint without quality constraint |
| Root cause classification (code/design/spec/communication) | Free-text root cause | **Moderate gap** |
| Impact scope assessment | Not present | **Major gap** |
| Defense layers analysis (what checks failed?) | Not present | **Moderate gap** — cross-disciplinary insight |
| Reproducibility classification (always/sometimes/once) | "复现步骤" required but no classification | **Minor gap** |
| Separate deep analysis from core report | Single document | **Minor gap** — acceptable for most use cases |
| Blameless system-state language | Stance says "不美化" but no explicit blameless framing | **Minor gap** |

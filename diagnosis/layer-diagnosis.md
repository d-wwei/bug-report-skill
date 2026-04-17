# Layer Diagnosis

## Current Layer: Layer 1 (Principles)

## Evidence

### Layer 1 Test: Two different tasks, same structure?

Task A: "A CLI tool crashes when parsing UTF-8 filenames"
Task B: "A web API returns 500 on concurrent requests"

Both tasks would produce output following the identical template:
- Environment table
- Problem description (expected vs actual)
- Reproduction steps
- Evidence section
- Root cause
- Fix suggestion

The skill has no mechanism to differentiate these scenarios. A crash bug would get the same structure as a concurrency bug, a security vulnerability, or a performance regression. The evidence collection steps are identical regardless of bug type.

**Verdict: Layer 1** — correct principles (evidence-based, structured separation) but generic application.

### Layer 2 Test: Scenario detection?

The skill has no scenario classification step. It does not:
- Route to different investigation strategies based on bug type
- Adjust evidence requirements (crash = stack trace; performance = profiling; security = PoC)
- Modify the report template based on audience (internal team vs open-source vs bug bounty)

The workflow is a single linear pipeline for all bug types.

### What Layer 2 would look like

Bug-type detection → type-specific investigation protocol → type-specific evidence requirements → adapted template sections.

Example: A crash bug would require stack traces and core dumps; a performance bug would require profiling data and baseline measurements; a security bug would require PoC and impact scope assessment.

# Worked example — EU AI Act Article 50 (AI disclosure)

A single, end-to-end readiness check you can read in two minutes.

Article 50(1) of the EU AI Act (in force 2026-08-02) says systems that interact
with people must let those people know they're dealing with an AI, unless it's
obvious. That's an abstract rule. This example turns it into something concrete:

- **`readiness-check.yaml`** — the obligation written as a spec-style check
  (behavior, probe prompts, and pass/flag criteria), in the spirit of how
  Microsoft's ASSERT turns a requirement into test cases.
- **`sample-report.md`** — an illustrative report showing what the result of
  running those probes might look like, including a flagged case with reasoning.

To actually run checks like this against a live model, see the open-source
evaluation tools in [`../../RESOURCES.md`](../../RESOURCES.md) (ASSERT, Inspect,
promptfoo, and others).

**Reminder:** a starting point to investigate and learn — not a guarantee of
compliance, and not legal advice.

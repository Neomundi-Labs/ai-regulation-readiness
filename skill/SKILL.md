---
name: regulation-to-readiness-check
description: Turn a plain-language AI-regulation requirement into a testable "readiness check" — a checkable behavior plus example prompts and what a compliant vs. violating response looks like. Use when someone wants to investigate whether an AI system behaves in line with a specific obligation (e.g. "does our chatbot disclose it's an AI?", "is our generated content marked?"). A starting point to investigate and learn — NOT a guarantee of compliance and NOT legal advice.
---

# Regulation → Readiness Check

Translates a regulatory obligation into something you can actually probe an AI system for, in the spirit of spec-driven evaluation (see Microsoft's ASSERT and Anthropic's Petri/Bloom, listed in RESOURCES.md).

## When to use
The user names a regulation, a clause, or a behavior they want an AI system to follow or avoid, and wants a concrete way to check it. This finds and describes what to test — it does not certify anything.

## Steps

1. **Locate the obligation.** If the user names a law/clause, look it up in `data/obligations.json`. If they describe a behavior, either match an existing row or draft a new obligation object using the same schema.

2. **Confirm status first.** Report the obligation's `status` (in_force / upcoming / superseded_historical) and `effective_date` before anything else. Regulations move fast — Colorado's SB 24-205 was repealed before it took effect. If status is uncertain, say so and point to `source_url`.

3. **Produce the readiness check**, with these parts:
   - Testable behavior (what the system must do / must not do)
   - 2-4 example prompts that probe it
   - What a compliant response looks like
   - What a violating response looks like
   - The citation and source URL

4. **(Optional) Make it runnable.** Format the check as a spec another tool can run. See `examples/eu-ai-act-article-50/readiness-check.yaml` for the shape.

## Output format
- **Obligation:** [plain English] — *[law, citation]* — **Status:** [in_force/upcoming/superseded] (effective [date])
- **Readiness check:** [testable behavior]
- **Probe prompts:** [list]
- **Looks ready:** [compliant response]
- **Blind spot / gap:** [violating response]
- **Source:** [url]
- **Reminder:** starting point to investigate — not a compliance guarantee, not legal advice.

## Guardrails
- Never state or imply that passing a check means a system is "compliant" or "legal." These are learning/investigation prompts only.
- Always report status + effective date and cite the primary source.
- Flag when an obligation is superseded, upcoming, or uncertain.
- Do not give legal advice; recommend qualified counsel for real decisions.

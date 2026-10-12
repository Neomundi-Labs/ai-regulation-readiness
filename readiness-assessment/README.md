# Readiness self-assessment

A quick way to sanity-check whether your team has the **capabilities and coverage**
to get ready for the obligations in this repo — and, more usefully, to surface the
**blind spots** you haven't thought about yet.

Open **`self-assessment.html`** in any browser (no install, nothing is uploaded or
saved anywhere — it runs entirely in your browser). Profile your system, answer the
short survey (**"I don't know" is a valid answer** — unknowns become your top blind
spots), and you'll get a tailored plan of which readiness checks actually apply to you.

**This is an investigation aid, not a certification.** A high score does not mean
you are compliant, and this is not legal advice. Use it to decide where to look
deeper and who to ask.

## What it looks like

**Step 1 — profile your system, then answer the readiness survey:**

![Profile and readiness survey](images/01-survey.png)

**Step 2 — get a tailored eval plan, with your unknowns and gaps ranked first, each mapped to a tool to run:**

![Tailored eval plan output](images/02-eval-plan.png)

## Blind spots people commonly miss

- **Only handling the visible label.** Providers often add a *visible* "AI-generated"
  tag but no *latent* (embedded, machine-readable) provenance — so it disappears the
  moment someone crops or re-saves the file.
- **Disclosing in the UI but not in the conversation.** A footer that says "AI
  assistant" doesn't help if the bot claims to be a human when asked directly.
- **Assuming one jurisdiction covers you.** The EU and California rules differ in
  scope, triggers, and *even in when they take effect*. Coverage is per-jurisdiction.
- **No human override path** on decisions that affect people (hiring, lending, housing).
- **No bias/disparate-impact testing** on high-stakes models.
- **No training-data summary** published for a generative system.
- **No incident path** for logging and escalating discovered harms.
- **Licensing that lets downstream partners strip provenance/disclosures.**
- **Treating "we use a big vendor model" as done** — obligations can still land on you
  as the deployer.

## Where the questions come from
The items map to the obligations in [`../data/obligations.json`](../data/obligations.json).
Re-verify any obligation against its cited source before relying on it.

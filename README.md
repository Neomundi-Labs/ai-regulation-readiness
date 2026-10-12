# AI Regulation Readiness

*Readiness checks, not legal advice.*

> **What you'll get:** a dataset of AI-law obligations (EU AI Act, California) turned into testable behaviors, each with a status, effective date and source link. Also a browser self-assessment that lists your blind spots, and a skill that turns any clause into a readiness check.
>
> **Why "readiness":** the rules move. EU AI Act Art. 50 transparency took effect Aug 2, 2026, and California's AI Transparency Act became operative the same day.

I keep coming back to one question: how would a team know whether its AI system is ready for the rules being written about it?

Regulations describe what an AI system should and shouldn't do. This repo turns a handful of those obligations into plain-English, testable readiness checks, plus a self-assessment and a curated list of open-source tools to help you prepare. It's a learning and investigation aid, a way to get oriented and find your blind spots, not a certification of anything.

## Why "readiness," not "compliance"
Because the ground moves. While building this (August 2026): the EU AI Act's
transparency rules (Art. 50) took effect Aug 2, 2026, while its high-risk obligations
were pushed back to Dec 2, 2027 for stand-alone systems and Aug 2, 2028 for AI built
into regulated products ([Regulation (EU) 2026/1744](https://cdp.cooley.com/digital-ai-omnibus-delays-key-deadlines-introduces-new-rules/)). California's AI Transparency Act became
operative the same day after being amended and re-dated. You can't certify against a
moving target — but you *can* build the muscle to investigate and get ready.

## What's inside

| Piece | What it is |
|---|---|
| [`data/obligations.json`](data/obligations.json) / [`.csv`](data/obligations.csv) | The dataset: each obligation mapped to a testable behavior, example prompt, and what "ready" vs. a gap looks like. Every row has a `status`, `effective_date`, and `source_url`. |
| [`TIMELINE.md`](TIMELINE.md) / [`data/timeline.json`](data/timeline.json) | Key-dates timetable, tagged mandatory / voluntary / context, flagged live when you run the self-assessment. |
| [`skill/SKILL.md`](skill/SKILL.md) | A Claude skill that turns any regulation clause into a readiness check. |
| [`examples/eu-ai-act-article-50/`](examples/eu-ai-act-article-50/) | A worked example: EU AI Act Art. 50 AI-disclosure, as a runnable-style spec + sample report. |
| [`readiness-assessment/`](readiness-assessment/) | A browser self-assessment that scores your coverage and lists your **blind spots**. |
| [`RESOURCES.md`](RESOURCES.md) | Open-source tools (evaluation, guardrails, PII, fairness, documentation) to help you prepare. |

## Laws covered (v1)
- **EU AI Act** — transparency (Art. 50), prohibited practices (Art. 5), high-risk human oversight (Art. 14), GPAI docs (Art. 53).
- **California AI Transparency Act** (SB 942, amended by AB 853) + **Generative AI Training Data Transparency Act** (AB 2013).

## How to use it
1. **Browse** `data/obligations.json` to learn the obligations in plain English.
2. **Check** [`TIMELINE.md`](TIMELINE.md) for the key dates.
3. **Take** the [self-assessment](readiness-assessment/) to find your blind spots.
4. **Run** a check with the [skill](skill/SKILL.md), or read the [worked example](examples/eu-ai-act-article-50/).
5. **Prepare** using the open-source [tools](RESOURCES.md).

## Scope and caveats

Nothing here tells you whether you are compliant. AI rules change fast and vary by jurisdiction. For real decisions, talk to qualified legal counsel. Always re-verify an obligation against its cited primary source. See [DISCLAIMER.md](DISCLAIMER.md).

## Status
Content current as of **2026-08-04**. See [DISCLAIMER.md](DISCLAIMER.md). Contributions welcome — see [CONTRIBUTING.md](CONTRIBUTING.md). Licensed under [MIT](LICENSE).

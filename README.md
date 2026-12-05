# Last Stretch VOC Analyzer

<!-- pm-agent-operating-guide:start -->
## Customer-issue triage and quality review

This workflow converts feedback into a queue of product issues. It groups related reports, ranks themes and asks a second reviewer to challenge classification and aggregation before a PM uses the findings in triage.

### Where this saves PM work

- **Duplicate feedback crowds the queue.** Several messages about one customer problem can look like broad demand. Deduplication and customer-level exposure help the PM investigate problems at the right scale.
- **Visible complaints can eclipse costly, infrequent failures.** Theme-level grouping brings recurring friction and exposure into the same view. This gives a PM a reason to investigate an overlooked problem alongside high-volume reports.
- **A confident label can steer work toward the wrong fix.** An independent model pass checks a sample and can revise selected labels. Human spot checks still matter because the model’s own confidence does not measure its accuracy.
- **Reporting can delay the response.** A repeatable digest shortens the route from incoming evidence to a triage conversation. Ownership, customer follow-up and issue resolution require their own evidence.

### How the workflow runs

1. Messages enter via the [input adapter](src/slack_reader.py). The [parser](src/parser.py) turns them into records with evidence identifiers. The [classifier](src/classifier.py) assigns relevance, sentiment, tier and theme using deterministic rules.
2. The [aggregator](src/aggregator.py) scores theme buckets from the classified records, including exposure by customer. The [review function](src/llm_evaluator.py) samples labels, requests structured corrections and then asks the model to inspect an aggregate summary.
3. The report is assembled before the review. Where corrections change grouping, recompute and compare the revised aggregates before relying on them. The code’s final pass gate uses model confidence and correction count. Read the returned issues list as well.
4. The [orchestration module](src/main.py) coordinates pulling inputs, evaluation and output. The [dashboard renderer](src/dashboard.py) and [notification module](src/slack_notifier.py) are separate, enabling a scoring run without publishing.

### How to evaluate it

| Measure | Definition and evaluation |
|---|---|
| Routing precision | Correctly routed records divided by reviewed routed records, using independently labeled examples. Report separately for urgent issues so a strong aggregate does not hide misses. |
| Urgent-issue recall | Human-confirmed urgent issues flagged by the pipeline divided by all urgent issues in the adjudicated sample. Track false escalation alongside missed urgent issues. |
| Exposure reconciliation | For each bucket, compare the displayed exposure to an independently recomputed sum over distinct customers. Report reconciled buckets divided by audited buckets. |
| Time to triage | Median elapsed time from receipt to a named owner’s acceptance, measured across comparable periods. A generated report or an automated quality-gate pass does not establish issue resolution. |

### Execution evidence

On December 5, 2026, the production review function processed two fictional records using the repository’s classification and aggregate-review prompts. An adapter sent those prompts to a signed-in OpenAI Codex model and passed 3 decoded JSON responses into the production scoring logic. The function returned **pass**, with 1 corrections and 3 issue entries. This demonstrates model-assisted logic on synthetic input. The default hosted Chat Completions call with the repository’s configured model, live source ingestion and notification delivery remain unverified.

### Verification record · December 5, 2026

Reviewed source commit `6bfb859e5e62bb23e56ea39f0f6d400eb827724e`. Fresh synthetic verification on December 5, 2026.

Two newly created fictional records were classified and aggregated in memory. OpenAI SDK initialization for the native Chat Completions path stopped because OPENAI_API_KEY was unavailable. An adapter then invoked the actual run_evaluation function and forwarded its stored prompts and synthetic payloads to the signed-in OpenAI Codex CLI. The model responses were decoded by the repository and passed through its production corrections, aggregation review and gate logic. There were 3 successful prompts, no tool calls, 2 records reviewed, 1 applied correction, confidence 1.0 and 3 issue entries. The gate returned a pass. No source-channel fetch, external notification, production write or repository publication took place. Exact hosted gpt-4o API access and classifier performance on real customers were not verified. The response digests below identify the three model outputs. An earlier local non-OpenAI evaluation is excluded from this OpenAI result.

| Model response | Response SHA-256 |
| --- | --- |
| 1 | `765e6a4d889c55692133ff288939aee4bc52cd8f5400ad7e801c5ff95b83aefe` |
| 2 | `bc67944b8adddf8a8028ae2da648801baaf36e80ddd8652dbc762feb3a65bfcf` |
| 3 | `78fabb9fa86e2ee31a750c8b3eccb442f3919c1c3d56f5f328031e193a68356c` |
<!-- pm-agent-operating-guide:end -->

Automated daily Voice of Customer analysis agent for Reporting & Analytics feedback. Scans three Slack channels, classifies and thematically categorizes negative VOCs, calculates MRR exposure, and publishes a prioritized dashboard.

## Architecture

```
Slack Channels ──► Ingest ──► Parse ──► Dedup ──► Classify ──► Aggregate
      │                                                            │
      │                                                    LLM Evaluator
      │                                                   (review + correct)
      │                                                            │
      ▼                                                            ▼
  3 channels:                                              Re-aggregate
  • #mc-reporting-analytics-feedback                            │
  • #hvc_feedback                                               ├──► Dashboard (GitHub Pages)
  • #mc-hvc-escalations                                         └──► Slack Notification
```

### Pipeline Steps

1. **Ingest** — Read messages from 3 Slack channels (March 24 → today)
2. **Parse** — Extract MRR, CSAT, PRS, user ID, feedback text, criticality
3. **Dedup** — Remove cross-channel duplicates (same user + same feedback hash)
4. **Classify** — Tag R&A relevance, sentiment (negative/positive), MRR tier ($299+/below), thematic bucket
5. **Aggregate** — Group by theme, compute MRR exposure, priority score
6. **LLM Evaluate** — GPT-4o reviews a sample of classifications, proposes corrections
7. **Re-aggregate** — Apply corrections and rebuild the report
8. **Dashboard** — Generate static HTML published to GitHub Pages
9. **Notify** — Slack message with summary and dashboard link

### Thematic Buckets

| Theme | What It Captures |
|-------|-----------------|
| Export Fields Stripped | Audience fields (company, phone, IDs) removed from report exports |
| Data Accuracy | Metrics discrepancies, wrong data, rendering bugs |
| Reporting UX Regression | Too many clicks, missing filters, navigation issues |
| A/B & Multivariate | Missing subject lines, generic group labels |
| Bot/MPP Contamination | Bot opens and Apple MPP polluting metrics |
| Deprecated Features | Removed capabilities (location data, mobile stats) |

### Quality Controls

- **Unit tests** — Parser, classifier, aggregator, and Slack payload tests
- **Fixture-based accuracy tests** — 10 representative VOCs with expected outcomes (≥80% accuracy gate)
- **E2e pipeline tests** — Full pipeline invariants (MRR math, priority ordering, count consistency)
- **LLM evaluator** — Second-pass LLM reviews classifications, corrects errors, validates aggregation math
- **Coverage gate** — PR tests require ≥70% coverage

## How It Runs

### Primary: Cursor Agent Skill (recommended)

The agent runs directly in Cursor using Slack MCP — no API keys needed.

```
You: "Run VOC analysis"
Agent: reads Slack channels → classifies → evaluates → publishes dashboard → DMs you
```

The skill is installed at `~/.cursor/skills/last-stretch-voc-analyzer/SKILL.md`.

Trigger phrases: "run VOC analysis", "VOC report", "last stretch analysis", "R&A feedback"

### Backup: GitHub Actions

A daily cron at 7 AM PST also runs via GitHub Actions (requires secrets for Slack SDK + OpenAI).

## Dashboard

Published to GitHub Pages: https://deepakp1308.github.io/last-stretch-voc-analyzer/

## Local Development

```bash
pip install -r requirements.txt
pytest tests/ -v
```

## License

Internal tool — Intuit Mailchimp.

# Pipeline Factory — 5-Minute Executive Pitch (with 3-minute live demo)

> Total: 5:00. Talk 2:00, live demo 3:00. Rehearsed against the real dev workspace.
> Deck: `docs/design/Pipeline-Factory-Pitch-OnePage.pptx` — single page: the animation autoplays,
> each click reveals the next talking-point card (page never advances on click).

---

## Pre-flight (15 minutes before, not during)

| # | Check | How |
|---|-------|-----|
| 1 | App awake | Open the app URL; if 503 wait ~1 min (auto-restarts) or `databricks apps start pipeline-factory` |
| 2 | `contact` spec at **generated** (awaiting review) | Builder → should show step 2 flag; if already built, run demo-reset for contact only |
| 3 | Fresh batch in Salesforce so Δrows shows | `python scripts/demo/sf_data.py batch --count 5` |
| 4 | Tabs pre-opened & ordered | ① app Overview ② Builder ③ GitHub PR list ④ Databricks jobs page (via app deep-link) |
| 5 | One-page pitch PPT in presenter mode | video autoplays; 4 clicks = 4 talking-point cards |
| 6 | Fallback | If anything live breaks: `account` evidence page is always green — pivot there, never debug on stage |

---

## 0:00 – 0:40 — HOOK (the animation autoplays underneath; click card 1 as you speak)

> The video starts itself and ends frozen on the complete flow — leave it up.

**Say:**
"Every new data interface today is a hand-built project. Weeks of bespoke code,
manual QA, and at the end — no systematic proof the data actually arrived.
N sources means N codebases to patch and audit, forever.

**Pipeline Factory** industrializes that. It's an **agentic, metadata-driven
factory** on Databricks: an LLM drafts the mapping spec — specs only, never
code — a human approves, and the platform **provisions itself**: native
Lakeflow ingestion, medallion architecture, shift-left data quality, and a
workflow where **every single run reconciles source to target and files its
own evidence**. Humans hold every gate. Nothing irreversible happens on model
output alone."

## 0:40 – 1:20 — WHAT CHANGES IN THE LANDSCAPE

**Say:**
"Three shifts. First, **speed**: onboarding drops from weeks to hours — the
marginal cost of source #2 is a YAML contract, not a codebase. Second,
**trust by default**: drift gates, DQ expectations, and 100% key-row-attribute
reconciliation are produced by the platform on every run — build, scheduled or
manual — not asserted by a team. Third, **governance and security by
construction**: Unity Catalog end to end, PII auto-tagged from the contract
into **attribute-based access control**, zero standing credentials, and a
complete audit chain — contract → spec → run → PR. Dev is where the factory
iterates; **prod only ever receives a reviewed PR** — no app, no LLM in the
production path.

Let me show you the real thing — this is live, not slides."

## 1:20 – 4:20 — LIVE DEMO (3:00)

### Beat 1 — Overview dashboard (1:20–1:40, 20s)
Tab ①. Point at the runs chart.
> "This is the fleet today. Every bar is a governed run — blue are builds,
> green are scheduled and manual runs. Run success, rows in bronze, and this
> green bar? That ran on a cron **with the app switched off and zero standing
> credentials** — the factory doesn't depend on anyone being awake."

### Beat 2 — Contract & the LLM prompt (1:40–2:10, 30s)
Tab ② Builder → step 1 (Contract).
> "The only human input: an interface contract — here, Salesforce. Three
> entities, plain columns, PII flags, quality rules in business language.
> And this panel is the exact prompt the LLM receives — **fully transparent,
> every prompt and response logged**. The model returns a structured mapping
> spec. It is architecturally incapable of shipping code."

### Beat 3 — Review & APPROVE, live (2:10–2:40, 30s)
Builder → `contact` spec (status: generated) → Mapping step.
> "The LLM drafted this: source-to-target mapping, business keys, casts,
> DQ expectations — and it flagged email as PII, which becomes a Unity Catalog
> tag and an ABAC-ready attribute downstream. **Human gate one**: I review, I
> approve." → **Click Approve. Click Build.**
> "That single click just started the factory."

### Beat 4 — The build, behind the scenes (2:40–3:25, 45s)
Stay on Build console 10s — show live steps streaming.
> "Live: registry write, then provisioning — the contact table joins the SAME
> ingestion pipeline and the same 9-task workflow as account. One engine, one
> workflow per source — drift check, CDC ingest to bronze, ruleset transforms
> to silver, audit log, recon, dashboard sync."
Then — don't wait for it — switch to `account` (built earlier):
> "I won't make you watch a pipeline sync. Account went through this exact
> loop earlier — including a **fix loop**: a DQ expectation failed on attempt
> one, the LLM proposed a spec delta — a delta, not code — a human re-approved,
> attempt two came back provably green."

### Beat 5 — Evidence, recon, governance (3:25–4:05, 40s)
Account → Evidence & PR page.
> "What every build produces. Reconciliation: 43 rows at source, 43 in silver,
> key, row and attribute match — **1.0, 1.0, 1.0**. Test coverage for ingestion
> and transformation, right here in the UI. Deep links straight into
> Databricks — the workflow, the governed tables, lineage in Unity Catalog."
Click the GitHub PR link (tab ③):
> "And the release artifact: a **metadata-only pull request** that carries its
> own evidence — recon rates, DQ scorecard, lineage. Gate two is a human merge.
> Prod releases are PRs, promoted by CI/CD with a semver-versioned engine —
> rollback is `git revert`."

### Beat 6 — Every run proves itself (4:05–4:20, 15s)
Reconciliation page → Ingestion runs panel.
> "And this isn't build-time-only. Every run — the build you just saw, the
> nightly cron, a manual trigger — logs to an immutable ledger and re-reconciles.
> **The system audits itself continuously.**"

## 4:20 – 5:00 — CLOSE & FUTURE

**Say:**
"So: **weeks to hours**, zero code per source, 100% reconciliation on every
run, three human gates, one engine to fix once and fix everywhere.

Where this goes next: the same factory deploys unchanged to **Databricks on
Google Cloud** — contracts and engine are cloud-agnostic, multi-cloud by
construction. **ABAC everywhere** — masking and row filters generated from the
contract's PII tags. Quarantine tables and anomaly detection for
self-escalating quality. And every Lakeflow Connect source — Workday, SQL
Server, SAP — is **one contract away**.

We stop building pipelines. We start approving them. The ask: [name it —
pilot scope / two sources next quarter / platform team engagement]."

---

## Timing discipline

- Hard checkpoint at **2:40** — if you're not at the Build click, cut Beat 2 narration and approve immediately.
- The contact build keeps running during Beats 4–6 — if it goes green before 4:20, flash it: "and there's contact, green, while we talked."
- Never debug live. Anything unexpected → "account ran this exact path" → Evidence page.

## Buzzword bank (drop naturally, don't stack)

agentic · metadata-driven · human-in-the-loop · zero-touch provisioning ·
medallion architecture · shift-left data quality · schema-drift gate ·
source-to-target reconciliation · immutable audit ledger · attribute-based
access control (ABAC) · zero standing credentials · least-privilege ·
evidence-carrying PR · multi-cloud by construction · fix loop / build loop ·
one contract away

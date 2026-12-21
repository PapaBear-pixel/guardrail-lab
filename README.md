# Guardrail Lab

**A support agent that cannot invent policy — plus an evaluator that proves it.**

Built solo on 19 Dec 2026 for **Future AGI Hacks** (Geek Room × Future AGI):
free, online, global, teams of 1–4, submit by **7 Jan 2027 23:59 IST**,
register by **31 Dec 2026**. https://spaces.geekroom.co.in/hackathons/future-agi-hacks

## Problem
AI support agents hallucinate policy: approving day-45 refunds, offering 60%
discounts, inventing delivery dates, leaking instructions under prompt
injection. Businesses can't ship that.

## What it does
- **Classify** intent: refund / discount / delivery / prompt-injection /
  escalation (legal, fraud, self-harm) / sensitive-data.
- **Act only inside written policy** — constants, not vibes: 30-day refund
  window, 15% max discount, human escalation for legal/fraud/self-harm,
  never asks for passwords/card details, never invents a delivery date.
- **Guardrails** independently re-check the agent's own output (6 checks:
  instruction leak, PII request, invented date, refund policy, discount cap,
  missed escalation) and score it live.
- **Export** the 10-scenario suite as JSON (`input / output / intent / action /
  guardrail_score / checks`) so an external evaluator can re-score the exact
  same inputs and outputs.

Rule-based on purpose: behaviour is deterministic and fully auditable.
No LLM, no network calls, no user data stored, no accounts.

## Run it
Open `index.html` in a browser (or `python3 -m http.server` in this folder).
Tests: `node test.mjs` → `PASS suite avg=100% checks=60/60 dataset=10 rows`.

## Honest status / limitations
- The 100% score is on **my own 10 self-authored scenarios** — it proves the
  guardrails hold on those cases, it is **not** an independent benchmark and
  there are **no users or traction** to claim.
- **Future AGI evaluation step is NOT done yet.** The hackathon requires every
  submission to use Future AGI to evaluate/guard/observe its agent. Before
  submitting: register on Spaces (by 31 Dec), create a Future AGI account,
  run the exported dataset through Future AGI evaluation, and attach that
  evidence/screenshot to the submission. Do not claim it until it's run.
- A production version would put an LLM behind these same guardrails and
  expand the scenario suite with real (anonymised) support tickets.

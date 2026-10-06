# Multi-Agent-Decision-Support
The LangFlow Multi-Agent Decision Copilot implements a multi-agent orchestration architecture where each sub-task is handed off to a specialized agent.   

# LangFlow Multi-Agent Decision Copilot

A modular, multi-agent decision support system built using **LangFlow** and **OpenAI**. This platform decomposes complex product decision-making into specialized, single-responsibility AI agents—transitioning from a brittle single-agent baseline to a robust, red-teamed multi-agent pipeline integrated with **Notion**.

---

## Overview

In traditional workflows, a single LLM agent attempts to plan, research, analyze, critique, revise, and publish in a single step—resulting in prompt overload, opaque reasoning, and hallucinated metrics.

The **LangFlow Multi-Agent Decision Copilot** implements a multi-agent orchestration architecture where each sub-task is handed off to a specialized agent.

### Key Benefits of Multi-Agent Orchestration

* **No Overloading:** Each agent focuses strictly on a single operational domain.


* **Easy Debugging:** Step-by-step visibility makes it easy to trace and fix errors upstream.


* **Modular Refinement:** Individual agents can be tuned, swapped, or A/B tested without breaking the rest of the flow.


* **Failure Isolation:** An issue in one stage is caught by guardrails before corrupting final outputs.



---

## Architecture Diagram

```
                                [ Chat Input (Decision Brief) ]
                                               │
                                               ▼
                                      [ 1. Planner Agent ]
                                               │
                                               ▼
                                     [ 2. Researcher Agent ]
                                               │
                       ┌───────────────────────┴───────────────────────┐
                       ▼                                               ▼
        [ 3A. Analyzer A (Customer/Revenue) ]       [ 3B. Analyzer B (Risk/Reliability) ]
                       │                                               │
                       └───────────────────────┬───────────────────────┘
                                               ▼
                                    [ 4. Synthesis Agent ]
                                               │
                                               ▼
                                      [ 5. Critic Agent ]
                                               │
                                               ▼
                                     [ 6. Reviser Agent ]
                                               │
                                               ▼
                                   [ 7. Confidence Scorer ]
                                               │
                                               ▼
                                    [ 8. Publisher Agent ]
                                               │
                                               ▼
                                 [ Notion Decision Memo Page ]

```

---

## Tech Stack & Tools

* **Orchestration & Flow Builder:** LangFlow


* **LLM Models:** OpenAI (`gpt-4o-mini` / `gpt-4o`)


* **Knowledge Store & Output Workspace:** Notion (Decision Brief & Decision Memo databases)



---

## Progressive Build Demos

The repository demonstrates a step-by-step build across 7 progressive stages:

### Demo 0: Setup & Workspace Orientation

Sets up the Notion Decision Brief and Decision Memo templates and establishes operational guardrails, cost/latency targets, and evaluation metrics.

### Demo 1: Single-Agent Baseline

Establishes the baseline flow (`Chat Input → Single Agent → Chat Output`). Exposes single-agent limitations such as unvetted assumptions, missed constraints, and hallucinated numbers.

### Demo 2: Planner Agent

Replaces the direct memo generator with a dedicated **Planner** that outputs crisp bullet lists for `TASK_DECOMPOSITION`, `MISSING_INFO`, and `DECISION_CRITERIA` (set to `Temperature = 0.2`).

### Demo 3: Researcher Agent

Adds a **Researcher** node that receives the Brief and Plan to separate content strictly into `FACTS` (explicitly stated only), `ASSUMPTIONS`, `UNKNOWNS`, and `RISK_TRIGGERS`.

### Demo 4: Shared Analyzer

Introduces an **Analyzer** agent that merges Brief, Plan, and Research into a structured decision memo complete with explicit gain vs. risk trade-offs.

### Demo 5: Isolated vs. Shared Analyzer (A/B Quality Testing)

Builds an `Analyzer_Isolated` node that reads only the raw brief. Directly compares output quality, latency, and token cost between shared and isolated contexts.

### Demo 6: Full Multi-Agent Pipeline with Quality Gates

Builds the complete end-to-end orchestration pipeline:

1. **Parallel Analyzers:** `Analyzer_A` (Customer/Revenue lens) and `Analyzer_B` (Risk/Reliability/Privacy lens) process data concurrently.


2. **Conflict-Resolving Synthesis:** Merges both lenses using at least two explicit conflict resolution statements (`A says X, B says Y, We choose Z because...`).


3. **Red-Team Critic:** Evaluates the draft for unsupported claims, missing privacy/SRE guardrails, and sets an `ESCALATE (Yes/No)` flag.


4. **Single-Pass Reviser:** Corrects the memo based on critic feedback without inventing facts.


5. **Confidence Scorer:** Assigns a `CONFIDENCE_SCORE (0-100)` and outputs 3 concrete actions to increase confidence.


6. **Publisher:** Formats the final memo and confidence report into paste-ready text blocks.



### Demo 7: Export to Notion

Copies the final output from the Publisher into the Notion Decision Memo workspace for asynchronous team review.

---

## Agent System Prompts

```text
ROLE: Planner Agent for product decisions.
INPUT: Decision Brief.
OUTPUT: Return EXACTLY these sections:

TASK_DECOMPOSITION (5-8 bullets):
Each bullet is a concrete sub-task a PM/TPM would do.

MISSING_INFO (bullets):
Missing inputs needed to make the decision responsibly.

DECISION_CRITERIA (3-6 bullets):
Criteria we should optimize for (e.g., reliability, trust, revenue).

Decision Brief:
{brief}

Rules:
- Do NOT recommend an option yet.
- No invented metrics.
- Use crisp bullets, not paragraphs.

```

```text
ROLE: Researcher Agent.
You will receive:
1) Decision Brief
2) Planner output

Return EXACTLY:
FACTS (only explicitly stated):
ASSUMPTIONS (label assumptions):
UNKNOWNS / QUESTIONS (what must be answered):
RISK_TRIGGERS (bullets): Conditions that would make this decision unsafe (e.g., privacy not approved)

Decision Brief:
{brief}

Planner output:
{plan}

Rules:
- If it's not explicitly stated, it cannot be a FACT.
- Do NOT recommend an option.
- No invented numbers.

```

```text
ROLE: Synthesis agent.
You will receive two memos:
- Memo A (Customer lens)
- Memo B (Risk lens)

Your job:
- Produce ONE coherent memo
- Resolve conflicts explicitly ("A suggests X, B warns Y; we choose Z because...")
- Keep structure strict

Memo A: {memo_a}
Memo B: {memo_b}

Output EXACTLY:
RECOMMENDATION (1-2 lines)
OPTIONS_CONSIDERED (A/B/C)
TRADEOFFS (bullets)
RISKS_AND_MITIGATIONS (bullets)
ASSUMPTIONS_AND_UNKNOWNS (bullets)
NEXT_STEPS (owner + timeline bullets)

Rules:
- Do NOT concatenate; synthesize and resolve.
- Include at least 2 explicit conflict-resolution sentences.
- No invented facts.

```

```text
ROLE: Critic agent (red-team reviewer).
Input: Draft memo.

Return EXACTLY:
CRITIQUES (top 5 bullets)
MISSING_INFO (bullets)
HALLUCINATION_RISKS (bullets: what might be unsupported)
ESCALATE (Yes/No) + reason
WHAT_WOULD_CHANGE_MY_MIND (bullets)

Draft memo:
{draft}

Rules:
- Be tough and specific.
- Assume the memo is wrong until proven otherwise.
- If privacy/reliability constraints are not addressed, set ESCALATE = Yes.
- Do NOT rewrite the memo.

```

```text
ROLE: Confidence scorer.
Input: Revised memo.

Return EXACTLY:
CONFIDENCE_SCORE (0-100):
WHY (3 bullets):
WHAT_WOULD_INCREASE_CONFIDENCE (3 bullets):

Memo:
{memo}

Rules:
- Score must drop when key constraints lack evidence.
- "Increase confidence" must be specific (e.g., run load test, obtain privacy sign-off).

```

---

## Troubleshooting & Debugging

| Failure Mode | Symptom | Fix / Prompt Adjustment |
| --- | --- | --- |
| **Planner misses constraints** | Memo ignores key requirements from brief | Add to Planner: *"MUST address every constraint in brief."*<br> |
| **Researcher invents facts** | Memo claims unstated numbers | Add to Researcher: *"If not EXPLICITLY stated, it is an ASSUMPTION."*<br> |
| **Synthesis just merges** | Vague "consider both options" output | Require: *"A says X; B says Y; We choose Z because..."*<br> |
| **Critic too polite** | Feedback is generic ("Overall good") | Add to Critic: *"Assume memo is WRONG until proven. Be tough and specific."*<br> |
| **Reviser ignores critique** | Memo remains unchanged after pass | Add to Reviser: *"Address EACH critique explicitly; move missing info into Assumptions/Unknowns."*<br> |
| **Inflated confidence score** | Polished memo gets 90+ score despite missing data | Enforce: *"Unverified privacy/reliability constraints MUST cap the score."*<br> |

---

## Notion Database & Template Setup

To utilize this agent flow, set up two Notion templates:

### 1. Decision Brief Template (Input Page)

* **Title / Decision Name**

* **Problem Statement & Scope**

* **Constraints** (Latency budgets, capacity, privacy)


* **Options Considered** (Option A, B, C)


* **Data & Known Evidence**

* **Stakeholders & Approvers**


### 2. Decision Memo Template (Output Workspace)

* **Recommendation**

* **Options Considered & Trade-offs**

* **Risks & Mitigations**

* **Assumptions & Unknowns**

* **Next Steps (Owner + Timeline)**

* **Escalate? (Yes/No + Reason)**

* **Confidence Score & Rationale**

* **What Would Increase Confidence**

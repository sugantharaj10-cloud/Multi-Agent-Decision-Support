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


### Prerequisites & Credentials

| Service | Purpose | Required Credentials / Scope |
| --- | --- | --- |
| **LangFlow** | Orchestration & Multi-Agent Flow Builder | Local Instance or Hosted Environment |
| **OpenAI** | LLM Engine | API Key (gpt-4o-mini / gpt-4o) |
| **Notion** | Workspace & Async Review | Integration Token & Target Database Access |

---

## Repository Contents

* `README.md` — Complete architecture overview, system design, and component breakdown[cite: 66].

* `Decision Brief` — Input template structure and guidelines for drafting product decision briefs[cite: 65].

* `Multi-Agent.pdf` — Detailed guide and workflow documentation covering the step-by-step multi-agent architecture[cite: 65].

* `Notion Output.pdf` — Sample output specifications and decision memo templates formatted for direct Notion export[cite: 65].

* `Prompt Library for Multi-Agent LangFlow Demo.pdf` — Complete collection of system prompts, constraints, and instructions for all pipeline agents[cite: 65].


---


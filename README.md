# Agentic AI: Router and Planning Agents with Evaluation

Two agents from LinkedIn Learning's **"Agentic AI: Build Your First Agentic AI System"** course, adapted to the Anthropic API (Claude) and evaluated with traces in Arize Phoenix. Each follows the course's observe → analyze → improve loop: build a baseline prompt, evaluate it on labeled test cases, inspect failures in traces, then make targeted fixes and measure again.

> **Attribution and license.** The notebooks are modified copies of the course's exercise files ([LinkedInLearning/agentic-ai-build-your-first-agentic-ai-system-4645038](https://github.com/LinkedInLearning/agentic-ai-build-your-first-agentic-ai-system-4645038)), which are licensed by LinkedIn for practicing the course (see that repository's `LICENSE` and `NOTICE`). The course data (SOP documents and test cases) is **not** included here. Lesson text, structure and test design belong to the course authors. My changes are the adaptation to Claude, the evaluation runs and the results below.

---

## 1. Router agent — *Action autonomy*
[`notebooks/01_router_agent_action_autonomy.ipynb`](notebooks/01_router_agent_action_autonomy.ipynb) · [Colab](https://colab.research.google.com/drive/1I80ckU9ryfHVUfMqEMP7iolERSTk8-jI?usp=sharing)

A customer-support agent that routes each message to one department: billing, technical support, account management, product inquiry or escalation. It is the simplest rung of the course's "autonomy ladder": one action, clear categories.

| | Overall accuracy (30 test cases) |
|---|---|
| Prompt 1 (baseline, minimal prompt) | **70.0%** (21/30) |
| Prompt 2 (revised after Phoenix failure analysis) | **80.0%** (24/30) |

- Most baseline errors were messages wrongly sent to *Escalation* (shipping-address updates, refund status, promo codes, loyalty points, price complaints) or confused between account and technical support (login and password issues).
- Prompt 2 fixed 6 cases and left 3 still failing (promo-code error, missing loyalty points, price complaint).

## 2. Planning agent — *Planning autonomy*
[`notebooks/02_planning_agent_planning_autonomy.ipynb`](notebooks/02_planning_agent_planning_autonomy.ipynb) · [Colab](https://colab.research.google.com/drive/16I9Fgz62zVEBEtFM6Exx8QkMmLCkLsoP?usp=sharing)

Adds retrieval and multi-step planning: given a customer message, the agent retrieves relevant standard operating procedures (SOPs) with **BM25** over a 9-SOP knowledge base and generates a step-by-step plan. It is evaluated on 22 grounded test cases.

| | SOP retrieval recall |
|---|---|
| Prompt 1 (top-K = 2) | **53.8%** |
| Prompt 2 (top-K = 4) | **75.8%** |

Recall = the share of the expected SOPs that were retrieved for each case, averaged over cases.

## Stack
Python · Anthropic API (Claude) · `rank-bm25` · pandas · Arize Phoenix (tracing and observability) · Google Colab

## Known issues in the notebooks (not fixed)
These are real, and I list them instead of hiding them:
- **Plan-alignment LLM judge was not measured.** The "Plan Alignment" metric (an LLM-as-judge) returned no usable ratings in my run, so it printed 0/22 for every bucket. Only the retrieval-recall result above is valid.
- **Stale model labels.** Several markdown and print labels still say `gpt-4o`, `gpt-4o-mini` or `gpt-5` from the original course. The agents themselves call Claude (`claude-sonnet-5-5`, and `claude-opus-5-5` for Prompt 2 of the planning agent), but the plan-alignment judge cell still uses an OpenAI model.
- **Stale takeaway text.** The router notebook's closing text says "~93% accuracy", which is the course's original number. My measured result is 70% → 80%.
- **Prompt 2 changed two things at once** in the planning notebook (top-K from 2 to 4, and the generator model), so the recall gain is mainly attributable to the larger K, not the model change.
- Small test sets (30 and 22 cases) mean the percentages are indicative and not statistically tight.

## Running it
Open the Colab links, add `ANTHROPIC_API_KEY` (and `OPENAI_API_KEY`, which the judge cell uses) as Colab secrets, and supply the course exercise files and data from the original repository. No API keys are stored in these notebooks.

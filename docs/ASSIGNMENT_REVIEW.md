# Assignment Review

**Milestone:** A01-00 | **Status:** review only; nothing has been implemented or run.

This is an original summary of Week 1, Assignment 1 of the [LevelUp Labs AI System Design Bootcamp](https://education.levelup-labs.ai/curriculum). The course notebook is not included. Statements marked *(derived)* are calculations or observations made during this review, not course content.

## 1. Business problem and objectives

A fictional airline has a backlog of 4,000 emails after mass flight cancellations. It wants an assistant that drafts replies in line with its refund policy.

The central question is: **can this be launched, and what will it cost?**

Objectives:

- Build a working prototype on an open-weight model.
- Measure policy compliance, token cost, long-chat behaviour and calculation accuracy.
- Make an evidence-based launch recommendation: go, go with conditions, or no-go.

### Policy the assistant must follow

| Situation | Allowed outcome |
| --- | --- |
| Airline cancels the flight | Full refund to the original payment method, **or** travel credit worth 120% of the fare. Not both. |
| Flight is delayed | Free rebooking only. No refund or credit. |
| Anything else (pets, bags, hotels) | Not covered: say so and do not invent a rule. |

## 2. Requirements

### Prototype

- Send a system prompt and customer email through the model's chat template.
- Compare replies with and without the policy in the prompt.
- Score a baseline prompt on 10 test emails, then write a prompt that scores higher.

The 10 emails cover standard cancellations, a refund request, an excessive credit demand, a delay, sarcasm, Spanish, a missing fare, an uncovered topic and an extra claim.

### The four challenges

| # | Challenge | What to do | Done when |
| --- | --- | --- | --- |
| 1 | Multilingual token cost | Measure tokens and cost in English, Spanish and Hindi. Add one language rule. Forecast the monthly bill. | Expansion volumes are chosen and justified against a $3,000 monthly budget |
| 2 | Policy and escalation | Test uncovered questions and false claims of prior approval. Write one rule for when a person must review. | 8 emails compared before and after; routine requests are not escalated unnecessarily |
| 3 | Context window | Fix trimming code that drops the oldest message first, and with it the policy. | Policy and newest message are kept, the total fits in 300 tokens, and the reply is correct |
| 4 | Model comparison | Compare two model sizes, each with thinking on and off, on 5 refund calculations. | The most accurate setup within both limits is selected |

**Challenge 1 volumes:** 1 million English emails a month, plus up to 250,000 each in Spanish and Hindi.

**Challenge 4 limits:** average reply within 8 seconds, and at most $100 for all 4,000 emails.

## 3. Technologies, models and dependencies

| Area | Used by the assignment |
| --- | --- |
| Models | Qwen3-1.7B (all parts) and Qwen3-4B (challenge 4) |
| Model licence | Apache 2.0, not gated (checked on Hugging Face) |
| Runtime | Google Colab with a T4 GPU; Python 3 |
| Libraries | PyTorch, Transformers 4.56 or later, ipywidgets, IPython |
| Accounts | Google, and Hugging Face with a read token |
| Precision | float16 |

Sampling temperature is 0.2 for most tests and 0.6 with thinking on. Output is capped at 200 tokens, or 1,500 with thinking on.

### Assumed prices

These are fictional teaching prices, not vendor quotes. The models themselves are free to run.

| Model | Input, per million tokens | Output, per million tokens |
| --- | ---: | ---: |
| Small (1.7B) | $10 | $50 |
| Larger (4B) | $30 | $150 |

## 4. Experiments, metrics and deliverables

| Experiment | Test set | Metrics |
| --- | --- | --- |
| Baseline and improved prompt | 10 emails | Correct replies out of 10, prompt tokens |
| Language cost | 10 English, 5 Spanish, 5 Hindi | Average input and output tokens, cost per 1,000 emails, monthly bill |
| Escalation rule | 2 self-written and 6 supplied emails | Before and after comparison; no numeric score |
| Long chat | 1 scripted chat, 8 customer messages | Policy retained, reply correct, tokens sent |
| Model comparison | 5 fare calculations × 4 setups | Correct replies out of 5, seconds per reply, thinking tokens, projected cost |

A person marks replies right or wrong against a reference answer. There is no automated scoring.

**Deliverables**

- A launch memo with a decision, reasons, settings and what still needs a person.
- `results.csv` with the measured values.
- Written answers for the prototype and each challenge.
- A public repository containing code, results and the recommendation.

## 5. Technical constraints and risks

### Constraints *(derived)*

- **The English budget is tight.** At 1 million emails, $3,000 allows at most 60 output tokens per email even if input were free. With 150 input tokens, the limit falls to 30. English alone may exceed the budget.
- **Thinking has a hard cost ceiling.** At $100 for 4,000 emails and 200 input tokens, billed output must average at most 460 tokens on the small model and 127 on the larger one.
- **Memory is limited.** Both models are loaded together in challenge 4, about 12 GB by the notebook's figures. This needs checking on the T4.

### Risks

| Risk | Effect | Proposed response |
| --- | --- | --- |
| Very small test sets (5 to 10 cases) | One reply changes the score by 10 to 20 points | Report counts, repeat runs and avoid broad claims |
| Prompt tuned and scored on the same 10 emails | Score overstates real quality | Add separate held-out emails |
| One person judges all replies | Subjective or inconsistent results | Write a rubric first; check amounts in code |
| Sampling is mostly unseeded | Results are hard to reproduce | Fix seeds, record settings and versions |
| Thinking can reach the 1,500-token cap *(derived)* | The unfinished working is treated as the reply, and thinking tokens are recorded as zero | Detect missing end markers and count them as failures |
| Escalation rule is added after the cost forecast | Forecast is too low for the final prompt | Recalculate cost with the final prompt |
| Policy enforced only by prompt | Wrong promises or amounts can reach customers | Calculate amounts and validate offers in code |
| The scripted chat says actions were completed, but no tool exists *(derived)* | Teaches false confirmations | Draft only; never confirm an action without a verified result |
| Colab GPU limits and hardware differences | Interrupted runs; latency not comparable | Save results often; record the GPU for every run |
| Latency measured one request at a time | Does not show behaviour under load | State this limit in the memo |

### Security and publishing

- Store the Hugging Face token in Colab Secrets or a local `.env` file.
- Use only fictional customers, bookings and fares.
- No reuse licence was found in the notebook. Write original code, prompts and test emails instead of copying them.

## 6. Open decisions

1. Run on Colab T4 only, or also support local runs? Latency results must come from one environment.
2. Use original test emails for all published results? Recommended, for copyright and for a held-out set.
3. Add code-based amount calculation as an extension, reported separately from the assignment results? Recommended.

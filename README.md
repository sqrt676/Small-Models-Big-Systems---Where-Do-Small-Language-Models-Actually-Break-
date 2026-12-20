# Small Models, Big Systems: Where Do Small Language Models Actually Break?

**PyCon US 2027 · Poster**

## The routing problem

Small Language Models (SLMs) offer an attractive operating point for multi-agent systems: lower cost, shorter latency, and smaller deployment footprints. Yet model size does not directly define task reliability.

The central question is no longer whether a small model can complete a task. It is **when delegation is safe, where quality begins to degrade, and whether selective escalation preserves both correctness and efficiency**.

This project studies that decision boundary through controlled task-level evaluation and adaptive model routing.

## What makes a task model-sized?

| Capability | Common multi-agent task | Typical risk |
| --- | --- | --- |
| Classification | Label intent or route a request | Oversimplified or inconsistent categories |
| Extraction | Convert text into typed fields | Missing fields or invalid structure |
| Tool selection | Choose an operation and arguments | Wrong tool or malformed parameters |
| Summarization | Compress bounded context | Lost constraints or hallucinated detail |
| Reasoning | Resolve multi-step dependencies | Invalid intermediate conclusions |
| Planning | Coordinate a sequence of actions | Compounding errors across steps |

Small models may excel at stable, well-defined operations while struggling as ambiguity, context length, or reasoning depth increase. The routing policy should learn or encode this boundary rather than replace judgment with a model-size assumption.

## The routing lattice

```text
                    ┌─────────────────────────┐
                    │ Task + context + policy │
                    └────────────┬────────────┘
                                 │
              ┌──────────────────┼──────────────────┐
              ▼                  ▼                  ▼
         SLM-only          Rule router       Escalation
              │                  │                  │
              └──────── score task output ──────────┘
                                 │
                     ┌───────────┴───────────┐
                     ▼                       ▼
                  Accept                  LLM fallback
```

A larger model is a fallback resource, not the default answer. Effective routing depends on explicit quality checks, measured thresholds, and a safe response when the fallback is also uncertain.

## Experimental policies

Each policy is evaluated on the same task set:

| Policy | Behavior | Decision boundary tested |
| --- | --- | --- |
| SLM-only | Send every task to the smaller model | Baseline quality and failure modes |
| LLM-only | Send every task to the larger model | Quality reference and maximum-cost baseline |
| Rule router | Route by task type and context constraints | The value of transparent, inexpensive rules |
| Escalation router | Try the SLM, then escalate on policy failure | Whether selective fallback improves the trade-off |

A more sophisticated router must justify its complexity through measurable gains. Its own routing errors should be distinguishable from model errors.

## Evaluation dimensions

| Dimension | Measure | Interpretation |
| --- | --- | --- |
| Task quality | Exact match, task score, or schema validity | Must match the semantic properties of the task |
| Reliability | Parse errors, invalid tool calls, retries, timeouts | Measures whether an answer completes safely |
| Latency | Median and p95 end-to-end duration | Includes routing, validation, and escalation |
| Token use | Input and output tokens per successful task | Accounts for retries and fallback calls |
| Cost | Estimated cost per successful task | Uses the recorded provider or local pricing assumptions |
| Escalation | Escalation rate and post-escalation success | Separates routing misses from model capabilities |

Aggregate metrics can hide important behavior. Results should remain attributable to the task type, model version, policy, prompt, decoding configuration, and run.

## Illustrative routing rule

```python
def select_model(task_type: str, context_tokens: int, needs_reasoning: bool) -> str:
    simple_tasks = {"classification", "entity_extraction", "formatting"}

    if task_type in simple_tasks and context_tokens < 4_000 and not needs_reasoning:
        return "slm"

    return "llm"


assert select_model("classification", 500, False) == "slm"
assert select_model("multi_step_reasoning", 500, True) == "llm"
```

This example is intentionally transparent. A complete router may also check structured-output validity, confidence signals, tool-call correctness, and bounded retry behavior. More complex policy logic should be evaluated against simple baselines on identical tasks.

## Failure signatures

- A plausible answer violates the requested JSON schema.
- A small model selects the wrong tool while explaining the choice confidently.
- A larger model improves quality but eliminates the latency advantage.
- An escalation consumes cost without resolving the underlying ambiguity.
- A routing rule performs well on aggregate while failing consistently on a specific task class.
- Retry and fallback behavior introduces overhead that changes the efficiency comparison.

The poster treats these as first-class outcomes rather than excluding them from the success rate.

## Experimental artifacts

The research program is designed around reproducible evidence:

- Public, licensed, or synthetic task sets.
- Versioned prompts and decoding configurations.
- Named model and provider versions.
- Per-task results, failures, timing, and token accounting.
- Routing baselines and escalation thresholds.
- Comparative charts and a methodology summary.
- Tests for schema validity and routing invariants.

Reporting should preserve provenance from the dataset and prompt through to the cost and quality calculation.

## Reproducibility and data policy

Experiments use public, licensed, or synthetic inputs. API keys, private prompts, proprietary datasets, and employer information do not belong in the repository. Model versions, provider behavior, pricing assumptions, hardware, and run dates remain part of the experimental record.

This is an independent community research project and is not an employer-endorsed benchmark.

## The key poster takeaway

The optimal model is not a fixed property of the task class. It is a function of the quality threshold, latency budget, cost ceiling, context, and operational consequences of failure.

A good routing system makes that trade-off measurable—and makes escalation a controlled engineering decision rather than an expensive default.

## Conference context

- **Event:** PyCon US 2027
- **Format:** Poster
- **Topic:** SLM/LLM trade-offs, routing, agent reliability, and measured efficiency
- **Author:** Sumit Pandey ([`@sqrt676`](https://github.com/sqrt676))

# Small Models, Big Systems: Where Do Small Language Models Actually Break?

**PyCon US 2027 | Poster | Research and experiment companion**

Small Language Models (SLMs) are attractive building blocks for multi-agent applications: they can be cheaper and faster than frontier LLMs on some tasks. But smaller is not automatically better. The interesting question is which tasks can safely be delegated to an SLM, and when routing to a larger model justifies its cost.

This repository accompanies a PyCon US 2027 poster investigating that question through task-level evaluation and model-routing experiments. It builds on earlier exploration of collaborative SLM architectures presented at PyCon US 2025.

> **Project status:** Initial research repository. The experiment design below describes planned work. Runnable model benchmarks and measured results are not yet published here. Results will be added only after experiments are executed and documented.

## Questions being investigated

1. Which agent tasks are good candidates for small models: classification, structured extraction, tool selection, or summarization?
2. Where do SLMs begin to fail: ambiguous instructions, long context, multi-step reasoning, invalid tool calls, or structured-output errors?
3. Can a simple router preserve answer quality while reducing average latency and cost?
4. How often does escalation to a larger model help, and how much does it cost?

## Comparison design

Evaluate four policies on the same task set:

| Policy | Behavior | What it tests |
| --- | --- | --- |
| SLM-only | Send all tasks to a selected smaller model | Lower-cost baseline and failure modes |
| LLM-only | Send all tasks to a selected larger model | Quality and cost reference |
| Rule-based routing | Route by task type or known constraints | Value of a transparent, inexpensive router |
| Escalation routing | Try an SLM and escalate when checks fail | Whether selective fallback improves the trade-off |

The routing rule is itself an experimental variable. A more complicated router should earn its place by improving measurable outcomes, not just by adding architecture.

## Evaluation plan

| Dimension | Proposed measure | Caveat |
| --- | --- | --- |
| Task quality | Exact match, task-specific scoring, structured-output validity | Metric choice depends on the task |
| Reliability | Timeouts, parse failures, invalid tool calls, retries | Report failures, not only successful responses |
| Latency | Median and p95 end-to-end duration | Include routing and retry overhead |
| Token usage | Input/output tokens per successful task | Use consistent accounting |
| Cost | Estimated cost per successful task | Record model pricing and assumptions |
| Escalation | Escalation rate and success after escalation | Separate router mistakes from model mistakes |

Each published result should identify the model and version, dataset source, task count, prompt, decoding configuration, hardware or provider, run date, and scoring method. Where appropriate, report multiple runs instead of one favorable output.

## Tiny routing illustration

The following is routing logic for illustration, not benchmark evidence:

```python
def select_model(task_type: str, context_tokens: int, needs_reasoning: bool) -> str:
    simple_tasks = {"classification", "entity_extraction", "formatting"}
    if task_type in simple_tasks and context_tokens < 4_000 and not needs_reasoning:
        return "slm"
    return "llm"


assert select_model("classification", 500, False) == "slm"
assert select_model("multi_step_reasoning", 500, True) == "llm"
```

A real router would also need schema checks, confidence or uncertainty signals, measured thresholds, and safe fallback behavior.

## Failure cases worth studying

- An SLM gives a plausible answer but violates the requested JSON schema.
- A smaller model selects the wrong tool while confidently explaining its choice.
- Routing to a large model improves accuracy but erases expected latency savings.
- A retry or escalation increases cost without resolving the underlying ambiguity.

## Planned repository additions

- Public or appropriately licensed evaluation tasks and scoring rules.
- Adapters for selected SLM and LLM backends.
- Routing baselines with reproducible configuration.
- Per-task results in CSV or JSON, including failures and timing.
- Benchmark scripts, tests, charts, and a methodology/results summary.

**No comparative claims should be inferred until those artifacts are published.**

## Reproducibility and data policy

Experiments should use public, licensed, or synthetic inputs. Do not commit API keys, private prompts, proprietary datasets, or employer information. Results and pricing assumptions should be versioned with the experiment date.

This is an independent community research project, not an employer-endorsed benchmark.

## Conference context

- **Event:** PyCon US 2027
- **Format:** Poster
- **Topic:** SLM/LLM trade-offs, routing, agent reliability, and measured efficiency
- **Author:** Sumit Pandey ([@sqrt676](https://github.com/sqrt676))

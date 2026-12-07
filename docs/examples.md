[← Back to README](../README.md)

# Example runs

## Example run

<!-- EXAMPLE_OUTPUT -->
Real end-to-end run against the DeepSeek API (`python examples/run_example.py`):

```
======================================================================
TASK: Research the benefits of LangGraph for multi-agent orchestration and outline a short blog post.
======================================================================
PLAN: ['Identify key benefits of LangGraph for multi-agent orchestration',
       'Gather supporting examples and use cases',
       'Structure the blog post outline with introduction, body, and conclusion',
       'Draft a concise outline covering main points']
----------------------------------------------------------------------
EXECUTION TRACE (planner -> tool -> critic loop):
  [planner] produced 4 steps: ['Identify key benefits of LangGraph for multi-agent orchestration',
                               'Gather supporting examples and use cases',
                               'Structure the blog post outline with introduction, body, and conclusion',
                               'Draft a concise outline covering main points']
  [tool] executed 4 step(s), 0 empty result(s)
  [critic] pass=1 approved=True reason='All four sub-tasks completed with non-empty results.'
----------------------------------------------------------------------
APPROVED: True | PASSES: 1
CRITIQUE: All four sub-tasks completed with non-empty results.
```

Here the critic approved on the first pass.

### Live loop-back (real retry)

`examples/run_retry_example.py` forces one tool step to fail on the first pass
(`fail_first=True`). The **real DeepSeek critic** detects the failed step,
rejects the work, and the conditional edge routes **back to the planner** — the
second pass recovers and is approved:

```
EXECUTION TRACE (planner -> tool -> critic -> planner loop-back):
  [planner] produced 4 steps: ['Identify the core concept of conditional routing in agent graphs',
                               'Explain how conditional routing enables dynamic decision-making',
                               'Discuss the benefits for efficiency and flexibility',
                               'Provide a concise summary of its importance']
  [tool] executed 4 step(s), 1 empty result(s)
  [critic] pass=1 approved=False reason='First step produced <NO_OUTPUT>, which is a failed step.'
  [planner] produced 4 steps: [... replanned ...]
  [tool] executed 4 step(s), 0 empty result(s)
  [critic] pass=2 approved=True reason='All steps produced real outputs with sufficient length.'
APPROVED: True | PASSES: 2
```

The same loop-back is also covered deterministically (LLM mocked) in
`tests/test_orchestrator.py::test_graph_retries_then_approves`.

[← Back to README](../README.md)

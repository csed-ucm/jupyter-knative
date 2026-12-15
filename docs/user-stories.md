# User Stories

> From the course research perspective; **not** a shipped product.

## Epic: Fast, cheap interactive notebooks

- **As a** student, **I want** my notebook to open quickly when I return after idle, **so that** I don't lose time to cold starts.
  - *Acceptance:* cold-start ≤ ~5 s in this lab; warm-start ≤ ~200 ms.
- **As a** course instructor, **I want** idle student notebooks to consume no cluster resources, **so that** one small cluster serves many students.
  - *Acceptance:* Knative service scales to zero when no requests arrive.

## Epic: Understand the trade-off

- **As a** researcher, **I want** measured cold/warm start times and scaling behavior for both models, **so that** the comparison is evidence-based.
  - *Acceptance:* numbers recorded for Knative; JupyterHub leg explicitly reported as *pending* (honesty about what was not measured).
- **As a** reviewer, **I want** the methodology (test plan) published alongside results, **so that** the claims are repeatable.
  - *Acceptance:* `test_plan.md` in repo; results table in README.

## Epic: One user server per person (serverless)

- **As a** JupyterHub admin, **I want** a spawner that creates/removes a Knative Service per user, **so that** the Hub UI drives serverless notebooks.
  - *Acceptance:* `KnativeSpawner.start/stop/poll` implemented (prototype).
- **As a** user, **I want** my session to survive, **so that** I can keep working across pod restarts.
  - *Acceptance (future):* sticky sessions or external session store.

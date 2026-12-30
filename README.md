Proposed execution layer for the [Verifiable Obligations Framework](https://github.com/jan-mcsweeney/governance-lifecycle-architecture).

# Governance Lifecycle — Execution and Assurance

**Status: Concept / Proposed Architecture.** This repository is a statement of architectural direction, not working software. Nothing here is implemented. It describes what an executable layer over the existing governance models would do, and why the existing work already implies it.

## What this is

Model 1 is the reference architecture: a governance lifecycle, an issue-scoring engine, and an obligation register. Model 2 is the reasoning layer: why the architecture is built as it is, what it cannot yet express, and the case against it, worked against primary legal instruments.

Both are readable *and runnable* — their checkers re-derive each result from the published rules. What neither does is *run the governance process itself*: take a live obligation or observation, move it through the lifecycle, record the decisions made, and measure how well the process performed.

Model 3 is the proposed layer that would. It is described here before it is built, so that the architectural intention is visible and connected to the work it rests on.

## Why it follows from Models 1 and 2

The three capabilities below are not a wishlist. Each is already latent in Models 1 and 2; Model 3 would make it executable.

1. **Workflow execution.** Model 1's lifecycle already defines the stages — admissibility gate, controls, evidence, assurance — and the scoring engine already derives a tier and a next action from an observation. What is missing is the step that *applies* them: routing a finding to the right disposition, recording the decision and who made it, and carrying the item through the stages rather than describing them. The logic exists; the execution does not.

2. **Dependency-aware assurance.** Model 2's register already records `depends_on` relationships between obligations, and its coverage checker already reports where an obligation is uncarried, unevidenced or unassured. What is missing is the step that *reasons across* those relationships at runtime: tracing how a dependency or a coverage gap in one entry bears on the assurance posture of another. The structure is machine-checkable today; Model 3 would act on it.

3. **Performance measurement.** Model 2 names what good governance evidence requires — contemporaneity, traceability, independent assurance, proportionate effort. What is missing is the step that *measures* them: processing time, evidence completeness, traceability of a decision back to its basis, and the human-review effort a process actually consumed. These are the measures by which an operational governance process is judged, and none of them can be taken until the process runs.

## Scope and honesty

- These are **proposed capabilities**, not completed functionality. No part of this is implemented.
- This README makes **no performance claims**. The measures in capability 3 are what *would* be measured, not results.
- There is **no delivery commitment** — no roadmap, no dates. A working demonstration, if built, would provide stronger evidence than this statement of intent, and would be added only when it exists.

## Related work

- **Model 1 — reference architecture:** [governance-lifecycle-architecture](https://github.com/jan-mcsweeney/governance-lifecycle-architecture) 
- **Model 2 — reasoning layer:** private repository (available on request).

## A caution

This repository is a worked statement of architectural direction. It is not legal advice, and it is not a substitute for reading the instruments the governance models address or taking advice on their application to a particular organisation.

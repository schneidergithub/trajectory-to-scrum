# trajectory-to-scrum

Convert trajectory logs to a Scrum board.

## Purpose

Transform successful AI benchmark executions into reusable, model-neutral project plans that local or cloud-based LLM agents can use to perform similar tasks with less exploratory reasoning.

## Approach

1. Import a benchmark task, its passing trajectory or trajectories, and supporting evaluation evidence.
2. Analyze the successful method, dependencies, artifacts, and useful recovery steps.
3. Reconstruct a roadmap, epics, sprint goals, and refined user stories.
4. Specify implementation steps, acceptance criteria, verification methods, ideal assignee job titles, and required capabilities.
5. Extract repeatable operations into scripts, skills, or other reusable tools where appropriate.
6. Test the reconstructed plan on fresh inputs and record its results independently of the original benchmark pass.

The long-term goal is a searchable repository of validated plans that agents can discover and adapt to similar tasks. Harbor is the initial candidate source; the representation should remain independent of benchmark providers and model runtimes.

## First increment

Select one benchmark task with an accessible, verified passing trajectory and suitable reuse permissions. Manually reconstruct its plan, then compare agent execution with task-only instructions, a raw trajectory, and the refined plan.

## Project status

Initial concept. No benchmark trajectories or validated plans have been imported yet. A repository-first prototype will precede any website, desktop app, or automated conversion pipeline.

See [AGENTS.md](AGENTS.md) for agent guidance.

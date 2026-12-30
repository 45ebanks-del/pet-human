# Pet Human — Prototype Roadmap

## Objective

Build a small, testable simulation that demonstrates the central promise of Pet Human: independently generated people make understandable decisions, remember experiences, develop relationships, and continue living as simulated time advances.

The first prototype is not a visual game. It is a simulation laboratory.

## Milestone 0 — Project foundation

- Establish a Python 3.11+ package.
- Add pytest and project configuration.
- Define versioned data models.
- Add seeded random-number handling.
- Add structured event and activity-log formats.
- Add a minimal command-line runner.

**Exit condition:** a character can be generated from a seed, serialised, loaded, and reproduced in a test.

## Milestone 1 — A person with a day

- Generate continuous personality traits.
- Generate preferences and a small set of routines.
- Add needs and emotional state.
- Define a small world with home and a few public locations.
- Implement a small action set: sleep, eat, relax, work, visit a place, and socialise.
- Add utility-based action selection.

**Exit condition:** multiple generated characters produce recognisably different daily activity logs from the same starting conditions.

## Milestone 2 — Memory and relationships

- Add episodic memories.
- Add directed relationship state.
- Record social encounters and meaningful events.
- Use memories and relationships to influence decisions.
- Allow player suggestions to be accepted, postponed, or rejected.
- Apply relationship consequences to repeated unwanted pressure.

**Exit condition:** a character's past experiences produce observable differences in later decisions and interactions.

## Milestone 3 — Offline life

- Add event scheduling and activity completion.
- Advance characters by elapsed time.
- Resolve missed time chronologically.
- Add a readable catch-up summary.
- Test short and long periods of absence.

**Exit condition:** closing the simulation and advancing time produces a coherent sequence of events without per-second updates.

## Milestone 4 — Independence and awareness

- Add independence as a separate state dimension.
- Add awareness evidence and progression.
- Add character-specific susceptibility and interpretation.
- Add rare awareness behaviours.
- Prototype the Men in Black containment consequence.

**Exit condition:** characters respond differently to the same unusual events, and awareness escalation is traceable to accumulated evidence.

## Milestone 5 — Simulation experiments

Run many seeded characters over hundreds or thousands of simulated days.

Measure and inspect:
- activity diversity;
- need satisfaction;
- mood stability and variation;
- relationship trajectories;
- frequency of accepted and rejected suggestions;
- independence development;
- memory creation and retrieval;
- awareness escalation frequency;
- event counts and catch-up performance.

Use logs and aggregate metrics to find degenerate behaviours, repetitive loops, and unrealistic outcomes.

**Exit condition:** the simulation produces varied, coherent lives without frequent deadlocks, runaway values, or arbitrary state changes.

## Out of scope for the first prototype

- 3D or 2D character graphics;
- animation and camera controls;
- mobile app implementation;
- accounts and online services;
- player-to-player encounters;
- real-world location integration;
- LLM-driven dialogue;
- monetisation systems.

These can be considered after the simulation demonstrates that the characters are interesting without presentation tricks.

## Development principle

Build the underlying person before building the interface around them. If the headless simulation is not interesting to inspect, rendering it will not solve the core problem.

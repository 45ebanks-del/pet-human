# Pet Human / Alt-Ego — Prototype Roadmap

**Naming status:** Pet Human is the working title; Alt-Ego remains an alternative under consideration.

## Objective

Build a small, testable simulation that demonstrates the central promise of Pet Human: independently generated people make understandable decisions, remember experiences, develop relationships, and continue living as simulated time advances.

The first development phase has two complementary proofs: a simulation laboratory to validate autonomous behaviour, and a focused visual slice to validate the emotional connection created by the human's appearance and presence.

## Milestone 0 — Project foundation

- Keep the simulation core independent of any game engine.
- Record the current platform direction as iPhone-first, with Android compatibility considered in architecture.
- Evaluate Unreal Engine 5 as the leading engine candidate through a small mobile rendering test.
- Define a target iPhone device range before committing to production rendering settings.

**Exit condition:** the project has a reproducible simulation foundation and an evidence-based decision on the initial mobile rendering approach.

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

## Milestone 5 — Visual proof of presence

Build a small Unreal Engine prototype, if the engine evaluation supports the target devices:

- one detailed, rigged human character;
- expressive facial states, eye movement, blinking, and gaze;
- natural idle behaviour, gestures, and movement transitions;
- one small, convincingly lived-in apartment;
- a camera and observation model that supports the game's unusual player-character relationship;
- a simple interface that displays simulation-driven activity and state.

Test visual quality, frame pacing, memory use, thermal behaviour, and battery impact across the intended iPhone range. The prototype should establish a scalable visual target rather than depend on one flagship device.

**Exit condition:** the character feels present and expressive on supported iPhones, with a credible performance path.

## Milestone 6 — Simulation experiments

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

## Out of scope for the initial simulation prototype

- production-quality environments and content;
- complete mobile application and store release;
- accounts and online services;
- player-to-player encounters;
- real-world location integration;
- LLM-driven dialogue;
- monetisation systems.

These can be considered after the simulation demonstrates that the characters are interesting without presentation tricks.

## Development principle

Build the underlying person and prove their visual presence in parallel. Simulation creates believable agency; presentation makes that person emotionally legible to the player. Neither should be used to disguise weaknesses in the other.
undefined

## Milestone 7 — Story events and intervention

- Add a small set of meaningful story-event types with developing, open, and resolved states.
- Add event-linked player input such as asking, listening, or offering a suggestion.
- Ensure the human evaluates input through the normal decision system and can reject it.
- Resolve events during offline catch-up without requiring the player to open the app.
- Generate retrospective reports for events the player did not participate in.
- Add notification eligibility rules for genuinely significant events, separate from event resolution.
- Test that repeated catch-up or client retries cannot resolve an event twice.

**Exit condition:** the same story event produces a coherent outcome whether the player intervenes while it is open or returns after it has resolved; neither path makes the human's agency feel cosmetic.



### Interior-first visual prototype refinement

The visual proof should be explicitly interior-focused. Build one polished, lived-in apartment rather than a broad environment. Include a small number of rooms that support everyday routines, a persistent arrangement of furniture and possessions, and clear opportunities for the human to alter their surroundings over time. Use the apartment to test:
- believable room scale, materials, lighting, and environmental detail;
- a detailed human performing ordinary indoor activities;
- interactions with furniture, appliances, and personal objects;
- persistent changes to room layout and displayed possessions;
- intimate camera framing and natural transitions between activities.

Once the apartment is convincing, add a small number of distinct indoor destinations—such as a café, workplace, or friend's home—to prove that the location system can support variety without requiring a seamless open world. Treat realistic life-simulation games such as inZOI as a quality reference, not an instruction to reproduce their art direction or scope.


## Milestone 8 — Object affordances and emergent room interactions

Build the first shared-room experiment around objects as active simulation systems.

- Define stable, data-driven object types and reusable affordance definitions.
- Implement direct interactions such as sitting, relaxing, preparing a drink, drinking, picking up, placing, and offering.
- Apply contextual modifiers to needs, comfort, mood, short-term desires, and action utility.
- Model object state, including occupancy, contents, availability, and location.
- Allow nearby characters to observe interactions and independently respond to them.
- Emit structured interaction events for memory, relationship, and presentation systems.
- Add validation for competing use of objects and interrupted interactions.
- Provide an observer/debug view showing each character's state, candidate actions, decision scores, active affordances, object state, and recent events.

**Exit condition:** several independently simulated characters can share a furnished room and produce coherent, non-scripted interaction chains. Objects create opportunities and influence state, but characters remain free to ignore, pursue, or interpret those opportunities differently.

## Milestone 9 — Social ecosystem and gossip

Build a small, simulation-grounded social network that makes the wider world interesting to observe.

- Add character contact details and communication relationships.
- Implement direct messages, invitations, replies, and ignored or delayed messages.
- Add a basic social-media model with audience visibility, posts, comments, and reactions.
- Tie every message and post to real character state, events, knowledge, and motivations.
- Add character-specific communication and posting tendencies.
- Track what each character knows, how they learned it, and whether information is certain, inferred, or gossip.
- Give the player a filtered view through their human's participation, permissions, public activity, and voluntary sharing.
- Create small emergent story chains spanning in-person meetings, messages, social posts, plans, and relationship changes.
- Keep observation separate from intrusive intervention in the awareness system.

**Exit condition:** several characters can develop a coherent social story across in-person interactions and digital communication. The player can discover clues and gossip without receiving omniscient access, and all visible information is consistent with what the human could know or observe.

### Later online extension

Once the local social simulation is reliable, extend it to encounters between characters associated with different player accounts. Shared interactions must be server-authoritative and consistent across clients. Owners can influence their own character but cannot command another player's character. Privacy, visibility, consent, and abuse protections must be designed before real-world proximity features are introduced.

## Milestone 10 — Popularity, reputation and public attention

Extend the shared social simulation so that humans can become recognised within communities and, in some cases, become widely known.

- Add distinct recognition, reputation, influence, social-reach, and notoriety dimensions.
- Segment recognition and reputation by relevant audiences or communities rather than relying on one global score.
- Link changes to real events such as creative work, professional achievements, public appearances, posts, recommendations, criticism, and social encounters.
- Let other characters independently decide whether to follow, share, praise, criticise, invite, collaborate, or ignore.
- Model both opportunities and costs of attention, including invitations, collaborations, pressure, gossip, unwanted attention, and relationship strain.
- Make the human's personality and preferences influence whether they seek, enjoy, tolerate, or avoid fame.
- Connect exploitative popularity farming to the existing awareness and UEA systems through contextual evidence and patterns of behaviour.
- Ensure ordinary posting, legitimate promotion, fame, high engagement, and purchases do not trigger UEA scrutiny by themselves.
- Add privacy and audience tests, including opt-in rules for any real-world identity linkage involving public figures or celebrity players.

**Exit condition:** characters can become locally or widely recognised through believable simulated activity; attention produces both opportunities and complications; popularity remains contextual and cannot be directly purchased or safely manufactured by overriding other characters' autonomy.

## Milestone 11 — Cross-platform foundations and iPhone-first validation

Build the project so that the first release can target iPhone without making the simulation or core game architecture iOS-exclusive.

- Keep simulation, save data, social rules, and gameplay services platform-independent.
- Define platform adapters for notifications, authentication, purchases, permissions, and lifecycle events.
- Use Android as the available day-to-day development and testing device while maintaining an iOS build and compatibility path from the beginning.
- Validate Unreal Engine rendering and performance against a defined range of iPhones, not only a flagship device.
- Add remote real-device testing and external iOS testers to the validation workflow.
- Test frame pacing, memory, thermal behaviour, battery impact, app suspension/resumption, notification delivery, and purchase flows on iOS.
- Reserve physical iPhone testing for important integration milestones and release-candidate validation.

**Exit condition:** the same core simulation and gameplay contracts work across Android and iOS, and the iPhone release candidate passes real-device performance and lifecycle testing.

## Milestone 12 — UEA developer operations and audit controls

Implement the real administrative layer behind the fictional User Enforcement Agency.

- Restrict UEA jobs, investigation tools, and enforcement interfaces to authenticated developer accounts.
- Add server-side role-based, least-privilege permissions for simulation inspection, awareness investigation, popularity-abuse review, account enforcement, and UEA configuration.
- Separate test/staging environments from production and provide safe simulation fixtures for abuse-pattern testing.
- Make inspection read-only by default; require explicit permission and reason for state-changing operations.
- Record privileged actions in tamper-resistant audit history, including actor, reason, timestamp, target, operation, and outcome.
- Ensure ordinary player accounts and client-side state cannot grant or impersonate developer authority.
- Test permission boundaries, denied access, audit completeness, and the distinction between legitimate popularity growth and exploitative manipulation.

**Exit condition:** only authorised developer roles can access UEA operational functions; every privileged action is attributable and auditable; live character state cannot be silently altered.


## Milestone 13 — Contextual emotions and causal tracking

Build emotional state as a traceable consequence of events and character interpretation, then connect it to autonomous decision-making.

- Define versioned emotional-cause records with emotion type, intensity, context, originating event, related entities, character belief, confidence/provenance, duration, decay, and resolution.
- Separate objective world events from each character's observations, interpretations, and beliefs.
- Support multiple simultaneous and conflicting emotions arising from the same event.
- Implement event-driven creation, reinforcement, reduction, resolution, and reinterpretation of emotional records.
- Connect contextually relevant emotions to action utility without double-counting derived mood values.
- Add emotional attribution to people, places, objects, activities, and institutions.
- Preserve resolved causes in episodic history so that later memories and conversations can refer to them.
- Extend the observer/debug tools to trace a decision back through emotional influences, beliefs, memories, and originating events.
- Test varied responses to identical events, belief uncertainty, emotional decay, resolution, and reproducibility across seeded simulations.

**Exit condition:** characters' emotions have identifiable causes and contexts; their actions respond to what they believe and feel; subsequent events update those emotions coherently; developers can trace the causal path behind a decision.


## Milestone 14 — Simulation observability, decision replay and counterfactual analysis

**Objective:** Make autonomous character behaviour explainable, reproducible, and experimentally testable without compromising simulation independence or character agency.

Deliverables:

1. **Immutable decision traces**
   - Capture decision-time state, candidate actions, rejected preconditions, utility breakdowns, relevant memories/relationships/contextual emotions, random state, and selected outcome.
   - Version trace schemas and preserve the character's knowledge and beliefs as they existed at decision time.
2. **Character inspector**
   - Inspect needs, activity, location, emotions and their causes, memories, relationships, affordances, candidate actions, and recent causal history.
   - Clearly distinguish world truth from character belief and knowledge.
3. **Deterministic replay**
   - Restore a checkpoint and reproduce the same event sequence with the same simulation version, inputs, and random state.
   - Detect and explain the first divergence.
4. **Counterfactual experiments**
   - Branch from a checkpoint, change controlled variables, and compare decisions and downstream outcomes against the canonical run.
   - Keep experimental branches isolated from live character history.
5. **Causal graph and multi-character timeline**
   - Trace events through interpretations, emotions, decisions, actions, memories, and relationship changes.
   - Compare how multiple characters interpret and respond to the same event.
6. **Behaviour diagnostics**
   - Flag possible loops, repetitive routines, contradictory beliefs, impossible object states, implausible knowledge, and runaway values for review.
   - Report evidence without silently rewriting simulation state.

**Acceptance criteria:**
- A recorded decision can be explained from structured trace data without reconstructing its causes from later state.
- Replaying a checkpoint under the same version and inputs reproduces the original decisions and outcomes within documented determinism guarantees.
- A deliberate input or random-state change produces a detectable divergence with a useful explanation.
- A counterfactual experiment can isolate a variable and compare downstream behaviour without changing canonical history.
- Developers can inspect why different characters reacted differently to the same shared event.
- Observability tools do not influence decisions, leak private information to ordinary players, or grant characters knowledge they did not have.

This milestone supports all character-system work and should be introduced alongside the first autonomous decision engine, then expanded as memories, contextual emotions, social interactions, and object affordances mature.

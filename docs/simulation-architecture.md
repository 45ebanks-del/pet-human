# Pet Human / Alt-Ego — Simulation Architecture

**Naming status:** Pet Human is the working title; Alt-Ego remains an alternative under consideration.

## 1. Architecture goals

The simulation core should be developed independently and remain testable without a graphics engine, mobile application, network service, or language model. A headless Python prototype remains useful for rapid experimentation, seeded simulations, and system tests. In parallel, a small visual proof should validate the human's appearance, facial animation, body language, and emotional presence on target iPhones.

The architecture should support later presentation and online layers without making them dependencies of the simulation core.

Primary goals:
- keep character state authoritative and explicit;
- separate decision-making from dialogue;
- make time advancement event-driven;
- make simulations reproducible with seeds;
- make decisions and state changes inspectable;
- keep systems independently testable.

## 2. Conceptual components

### Character model
Owns persistent character data: identity, personality, preferences, needs, emotional state, possessions, location, activity, plans, and timestamps.

### Needs and emotion system
Updates need pressures and emotional state in response to time and events.

### Memory system
Creates, retrieves, and ages episodic memories. It provides relevant memories to decision-making and dialogue.

### Relationship system
Tracks directed relationship dimensions and applies changes from interpreted events.

### Awareness system
Evaluates evidence of an external observer and updates the character's awareness state.

### Decision engine
Builds viable actions, scores them, chooses an action, and records the factors that influenced the choice.

### World and event system
Owns locations, opportunities, scheduled events, and event resolution.

### Simulation orchestrator
Advances time, processes events in order, coordinates systems, and persists the resulting state.

### Presentation and dialogue adapters
Convert state and event history into activity logs, UI views, and eventually dialogue. These layers must not own core simulation truth.

## 3. Suggested dependency direction

The simulation orchestrator coordinates the systems. Systems operate on explicit character and world state and exchange structured events or results.

A useful conceptual flow is:

Character state + world context + memories + relationships
→ candidate actions
→ utility scoring
→ selected action
→ event resolution
→ updated character state and memories
→ activity log and presentation

Awareness observes relevant events alongside the other systems. It is not a replacement for the decision engine.

## 4. Event-driven time

A character should store:
- last simulated timestamp;
- current activity and its expected end time;
- scheduled future events;
- current location;
- current needs and emotional state;
- current plans and relevant context.

When advancing to a target time, the orchestrator processes the next event due before that target. It updates state to the event time, resolves the event, and continues until the target is reached.

A simplified loop:

1. Find the next scheduled event or activity completion.
2. Advance time-dependent values to that timestamp.
3. Resolve the event.
4. Apply resulting state changes and memories.
5. Re-evaluate decisions if necessary.
6. Schedule the next event.
7. Repeat until the requested target time is reached.

Avoid simulating every second. Use meaningful event boundaries and periodic coarse updates only where needed.

## 5. Structured events

Events should be explicit data, not just strings in a log. An event can contain:
- unique identifier;
- timestamp;
- event type;
- participants;
- location;
- relevant objects;
- outcome;
- cause or initiating action;
- visibility to each participant;
- metadata needed by systems.

Systems can subscribe to or process event types they care about. For example, a social encounter may update memories and relationships, while an unexplained object movement may also contribute evidence to awareness.

The event log should make it possible to reconstruct why an outcome occurred.

## 6. Decision scoring

An action evaluator should expose its score components. For example:

- need satisfaction;
- preference match;
- social opportunity;
- memory influence;
- mood influence;
- schedule compatibility;
- player suggestion influence;
- risk, effort, or inconvenience.

The final score can combine weighted terms and controlled noise. The weights should be configurable and tested. Avoid hard-coding a single universal priority order.

The selected action should include a trace explaining the leading factors. This is essential for balancing and debugging.

## 7. Determinism and random state

Use an explicit random-number generator associated with a simulation or character seed. Do not rely on uncontrolled global randomness.

Tests should be able to reproduce:
- generated character traits;
- candidate action scores;
- selected actions;
- event sequences;
- awareness changes.

Where independent character streams are needed, derive stable sub-seeds from the root seed and character identifier.

Determinism should be preserved across a given version of the simulation. If an algorithm change intentionally changes outcomes, update the simulation version and tests accordingly.

## 8. Persistence

The prototype can initially serialise state to JSON. Keep the data model versioned so that future schema changes can be migrated.

Persist enough information to resume accurately:
- character state;
- current activity;
- scheduled events;
- last simulated timestamp;
- random generator state or a reproducible event-seed strategy;
- memories and relationship data;
- simulation schema/version.

Do not persist derived presentation strings as the source of truth.

## 9. Testing strategy

Use unit tests for individual systems and integration tests for event sequences.

Important tests include:
- identical seeds and inputs produce identical initial characters;
- a character can reject a player suggestion;
- an unwanted repeated suggestion can affect relationship state;
- memories influence later decisions;
- relationships are directional;
- a character can become more independent without becoming unhappy;
- awareness increases in response to relevant repeated evidence;
- ordinary events do not automatically cause awareness escalation;
- offline catch-up processes events chronologically;
- long absences are bounded and do not create runaway event counts;
- dialogue or log generation cannot mutate authoritative state.

## 10. Game client and platform direction

The current direction is an iPhone-first client, with Android compatibility kept possible through clean separation of platform-specific presentation and services. Unreal Engine 5 is the leading engine candidate, subject to a focused mobile rendering and performance prototype.

The client is responsible for rendering the character and world, animation, camera behaviour, audio, UI, and player input. It consumes simulation state and events through a defined interface. It must not independently decide what the human thinks, feels, remembers, or does.

The simulation should expose versioned state snapshots and event updates through an API boundary. The first local prototype can use an in-process adapter or lightweight local API; a production online architecture can later move authoritative simulation to backend services. Avoid coupling core simulation types to Unreal-specific classes or APIs.

Mobile performance must be treated as a design constraint from the start: scalable rendering quality, level-of-detail, animation budgets, memory limits, thermal behaviour, battery use, and support for a defined range of iPhone models all need validation.

## 11. Future extension points

The following should remain outside the simulation core, even while separate prototypes are explored:
- graphical character rendering;
- mobile UI and notifications;
- remote dialogue generation;
- accounts and cloud persistence;
- multiplayer encounters;
- real-world proximity features;
- economy, monetisation, and live operations.

The core should expose clean interfaces so these can be added without rewriting character logic.


## 12. Story-event scheduling and player input

The event scheduler must support story events that can remain open for a limited in-world period and then resolve independently of the client. The simulation—not push notification delivery—owns event state and deadlines. Notifications are presentation hints generated from eligible events; they are not the source of truth.

When the player responds, the client submits an event identifier and a typed input (for example, a question, supportive response, or suggestion). The simulation validates that the event is still open and that the input is allowed, then records it as context for the character's decision process. If the event has already resolved, the input must not retroactively rewrite the outcome.

During offline catch-up, the orchestrator processes event creation, intervention-window expiry, and resolution in chronological order. Event resolution must be idempotent and persist its outcome so retries or repeated app launches cannot resolve it twice. A retrospective report is derived from the authoritative event outcome and the character's perspective; it is not a second simulation of the event.

A useful story-event record includes an ID, type, participants, timestamps, lifecycle state, context, current character intention, permitted intervention types, player input, interpretation, resolution, causal factors, and generated memory/relationship effects. Exact schemas should be versioned with the rest of the simulation data.


## 13. Interior presentation and environment data

The presentation layer should support an interior-first world. The simulation identifies a location and its meaningful state; the client loads and presents the corresponding room or venue. Keep location identity and simulation affordances independent of engine-specific scene assets.

A location model may describe its stable identity, room graph, available interactions, owned or present objects, occupants, and persistent environmental changes. Furniture and props should have stable identifiers so that movement, acquisition, removal, or display changes can be persisted and represented consistently after reload. Only changes with gameplay or narrative significance need to become simulation events; transient rendering details remain client-side.

The human's home should be a persistent environment. Character decisions can change its arrangement and contents over time. Environmental changes may reflect routines, preferences, memories, relationships, or life events. The presentation client renders that authoritative state using modular room, furniture, lighting, material, and prop assets.

The initial visual prototype should avoid a seamless outdoor world. A small set of high-quality interiors with controlled transitions is sufficient to test character presence, social interactions, and the sense of a life unfolding across locations. This permits focused optimisation of lighting, materials, geometry, animation, memory use, and thermal performance on target iPhones.


## 14. Object affordance and modifier system

Add an object system between world state and action evaluation. It exposes the actions currently supported by objects, validates whether an interaction is possible, resolves its effects, and emits structured events for other simulation systems.

Conceptual flow:

Object state + location context + character state
→ available affordances
→ candidate actions in the character decision engine
→ utility scoring and selection
→ interaction validation
→ object and character state updates
→ structured event
→ observer interpretation, memory, relationship, and presentation updates

### Object model

An object should have a stable ID, type, location/placement, current state, and data-driven affordances. Object-specific state may include occupancy, condition, cleanliness, temperature, contents, quantity, ownership, and personal associations. Keep stable simulation properties separate from engine-specific mesh, material, animation, and physics data.

### Affordance definitions

An affordance describes:
- action identifier and eligible object types;
- preconditions and availability constraints;
- required participants, tools, or object slots;
- expected duration and interruption rules;
- possible state modifiers and their duration;
- object-state transitions;
- events emitted on start, completion, interruption, or failure.

Modifiers should be composable and contextual. They may change needs, emotional state, short-term desires, action utility, or social opportunities. Character preferences, traits, current state, and circumstances can scale or reinterpret an effect. Use explicit bounds, decay, and stacking policies to prevent runaway values.

### Observation and event processing

Object interactions produce structured world events. Characters within a suitable perception context may observe them and independently interpret their significance. Observing another person drink could increase interest or desire; seeing someone use a valued possession could affect social interpretation. Do not apply the actor's direct effects to observers.

The event should identify the actor, object, affordance, participants, location, timing, outcome, and relevant visibility/perception context. Memory, relationship, and emotion systems consume the event according to each character's perspective.

### Consistency and testing

Object availability and state transitions must be resolved by the authoritative simulation. Two characters must not occupy a single-seat chair simultaneously, and a consumed or moved object must not remain available at its previous location. Interaction resolution should be deterministic under the simulation seed and safe during save/load and offline catch-up.

Test at minimum:
- an affordance is offered only when its preconditions are met;
- direct interaction changes the actor's state and object state correctly;
- modifiers vary appropriately with preferences and context;
- observers can notice and interpret an interaction without receiving direct effects;
- object contention is resolved consistently;
- interrupted interactions leave valid object and character state;
- emitted events can update memories and relationships without duplicate application.

## Shared social simulation and information visibility

The social ecosystem should be built on the same authoritative event and character-state systems as everyday life. Messaging, social-media activity, gossip, and in-person encounters are not independent narrative generators; they are ways characters communicate or learn about events that have actually occurred.

### Social event model

A social event may include:
- event ID and type;
- timestamp and location or communication channel;
- initiating character and participants;
- content or action, represented as structured data before presentation;
- participant knowledge and visibility/audience rules;
- relationship context and relevant memories;
- delivery, response, and read/seen state where appropriate;
- causal links to the events that prompted it.

Examples include a meeting, message sent, message received, invitation, post published, comment, rumour shared, plan changed, or relationship milestone.

### Knowledge and visibility

Separate world truth from what each character knows and what the player is allowed to see. A character's knowledge should be updated only through observation, communication, or reasonable inference. The player-facing client receives a filtered view based on the human's participation, permissions, and what the human chooses to share.

Do not model social media as an omniscient event log. Public, follower-limited, private, and direct communication have different audiences. Gossip should carry provenance and confidence so that a character can repeat something inaccurately without the simulation treating it as confirmed truth.

### Communication decisions

Sending, answering, ignoring, delaying, or composing a message should be candidate actions in the normal decision system. Their utility can depend on urgency, personality, social obligation, emotional state, relationship, current activity, and memory. Posting frequency and content should reflect individual preferences and circumstances.

Presentation text can be generated from structured communication intent and context, but dialogue generation must not create authoritative events or grant characters knowledge they do not possess.

### Cross-account encounters

For online encounters between characters owned by different players, a server-authoritative service must resolve the shared interaction and persist one consistent event history. Each client receives the same outcome filtered through its own character's knowledge and visibility permissions. Player input is attached to the relevant character and evaluated by that character's decision process; it cannot directly mutate another player's character.

### Testing requirements

Test that:
- private messages are visible only to permitted participants;
- public and audience-limited posts respect visibility rules;
- characters cannot refer to information they have not learned;
- gossip preserves source and uncertainty;
- message and post decisions vary with personality and context;
- social events create consistent memories and relationship effects;
- cross-account encounters resolve once and produce consistent outcomes;
- presentation or LLM-generated text cannot invent authoritative social events.

## Popularity, reputation and UEA safeguards

Popularity should be represented as simulation state derived from social events, not as a client-side counter. Keep recognition, reputation, influence, social reach, and notoriety separate and, where appropriate, segmented by audience or community.

Popularity updates should be causally linked to events such as public posts, creative work, professional achievements, public appearances, recommendations, criticism, and social encounters. Each event should record its audience, visibility, source, participants, and the characters who could plausibly learn about it. Audience exposure and character knowledge must remain distinct: a post can be visible to an audience without every member having read or understood it.

The simulation should model attention as both opportunity and cost. Increased recognition can generate invitations, messages, collaborations, and encounters, while also increasing pressure, gossip, unwanted attention, and relationship strain. The human's personality and preferences determine how they respond; popularity must not be a universal happiness bonus.

### Anti-exploitation and UEA

The UEA should evaluate patterns of intrusive manipulation intended to manufacture social outcomes. Relevant evidence may include repeated forced encounters, coerced endorsements, manipulation of characters into praise, or exploitative engagement loops. Such evidence can feed the existing awareness system; the UEA should not be a simplistic threshold triggered by a high popularity value.

Legitimate promotion, frequent posting, high engagement, fame, and ordinary purchases are not violations by themselves. Do not allow direct purchases of popularity, followers, favourable opinions, affection, obedience, or immunity from UEA consequences.

All popularity and UEA changes must be explainable through structured events and causal traces. The presentation layer may display a simplified summary, but cannot independently award popularity or decide that abuse occurred.

## Platform boundary and cross-platform services

The simulation and authoritative game rules must not depend on a specific mobile operating system. Character state, memories, relationships, popularity, awareness, event resolution, save data, and social visibility rules should use versioned platform-neutral models and service contracts. The client adapts those models to its platform; platform-specific services such as notifications, authentication, in-app purchases, permissions, and device capabilities sit behind explicit adapters.

The current release strategy is iPhone-first, while Android is the primary available day-to-day development device. This must not create an Android-only prototype that later requires a rewrite for iOS. Maintain an iOS build and compatibility-validation path early, including checks for rendering features, memory, thermal behaviour, frame pacing, battery use, app lifecycle, permissions, and store integration. Use remote device testing and external testers to broaden coverage, then validate release candidates on physical iPhones.

## UEA administrative security model

UEA administrative functionality is a privileged service boundary, not a player-accessible game feature. Authenticate developer identities separately from ordinary player accounts and enforce role-based, least-privilege permissions on the server. Suggested permission domains are simulation inspection, awareness investigation, popularity-abuse review, account enforcement, and UEA configuration. Sensitive operations require an explicit reason and produce immutable audit records containing actor, permission, target, timestamp, operation, and outcome.

Keep test, staging, and production environments isolated. Developer tools should default to read-only inspection; state-changing operations require explicit permission and confirmation. Never allow a client-side flag, hidden menu, or ordinary account attribute to grant UEA authority. Administrative intervention must not silently rewrite character history: record any approved intervention as a traceable system event, with appropriate access controls. Protect audit records from modification by the account being investigated.


## Contextual emotion and causal event model

Emotional state must be represented as a set of contextual, causally grounded responses rather than only a small collection of global scalar values. A global mood summary may be derived for presentation or high-level decision-making, but it must not replace the underlying emotional records.

### Causal chain

1. **Event:** something happens in the world or through a character's action.
2. **Interpretation:** the character perceives and interprets the event using only available information, beliefs, personality, and memories.
3. **Emotional response:** one or more emotions are created or modified, each linked to the relevant context and cause.
4. **Decision:** active emotions influence the utility of possible actions alongside needs, personality, relationships, memories, and opportunities.
5. **Action and outcome:** the character acts, or chooses not to act; the result emits further events.
6. **Update:** later evidence can reinforce, diminish, resolve, or reinterpret previous emotional causes.

This is a causal feedback loop, not a fixed scripted sequence. Different characters can interpret the same event differently and experience multiple, even conflicting, emotions.

### Suggested emotional-cause record

An emotional record should support fields equivalent to:

- stable record identifier;
- emotion type, intensity, and optional valence/arousal representation;
- originating event identifier and creation time;
- context/topic identifier;
- related entity identifiers (people, places, objects, organisations, activities);
- character interpretation or belief;
- confidence in the belief and provenance of the information;
- duration, decay model, and resolution state;
- links to associated episodic memories and later events.

Use structured, versioned data models. Avoid embedding mutable prose as the only source of truth. Natural-language explanations can be generated for debugging or presentation from structured records, but must not become authoritative state.

### Actual state, perception, and belief

Keep world facts separate from what each character has observed, been told, inferred, or believes. A character may be anxious about a manager's reaction without knowing the manager's actual opinion. Decisions must be based on the character's knowledge and beliefs, with uncertainty represented explicitly. Information provenance should be retained so that gossip, inference, direct observation, and reliable communication are not treated as equivalent.

### Example: missing a work shift

A missed-work-shift event can create different emotional records according to context. A character escaping a hostile workplace may feel relief; another who depends on the income may feel immediate financial anxiety; another may feel guilt about colleagues covering the shift. These emotions can coexist. Subsequent events—manager contact, a warning, lost pay, reassurance, or no consequence—update only the relevant causes and beliefs. The event itself must not map to a hard-coded universal stress increase.

### Decision integration and lifecycle

Action utility should query emotional records relevant to the candidate action and its context. Emotional influence should be bounded, explainable, and subject to decay or resolution rules. Avoid double-counting the same underlying cause through multiple derived mood variables. A resolution event should not erase history: it may reduce an active emotion while preserving the memory and causal record.

Add causal traces to the simulation observer. For each decision, developers should be able to inspect which emotional records influenced the action score, their originating events, relevant beliefs, and any competing emotional effects. This is essential for diagnosing apparently irrational behaviour and distinguishing simulation bugs from plausible character choices.

### Testing requirements

- The same event can produce different emotional responses for different characters.
- Multiple conflicting emotions can coexist without being flattened into one value.
- A character acts on their own beliefs, not hidden world facts.
- Later evidence can resolve or revise an emotional response without deleting its history.
- Emotional records decay or persist according to explicit rules.
- Contextually relevant emotions influence action selection, while irrelevant emotions do not dominate unrelated decisions.
- Causal traces explain how events and emotional records affected a selected action.
- Replaying a seeded scenario produces reproducible causal histories.


## Simulation observability, decision replay and counterfactual analysis

A dedicated developer observability layer is required to understand and improve emergent behaviour. It must inspect the authoritative simulation without becoming part of its decision-making logic. The observability system is a development tool, not an omniscient player-facing interface.

### Immutable decision traces

Every meaningful autonomous decision should produce an immutable, versioned trace containing:

- decision ID, timestamp, simulation version, character ID, and random seed or deterministic random-stream position;
- the relevant input-state snapshot or stable references to a reproducible snapshot;
- candidate actions considered and any actions rejected by preconditions;
- utility components and weights for each candidate;
- relevant needs, preferences, personality factors, memories, relationships, contextual emotions, beliefs, environmental affordances, and active events;
- the selected action, resulting event, and any subsequent state changes.

The trace must preserve what the character knew or believed at decision time, rather than silently substituting later world knowledge. It should explain which factors influenced an outcome and which plausible alternatives were considered. Store structured data as the source of truth; human-readable explanations are derived views.

Traces should be immutable so later state changes cannot rewrite the explanation of an earlier decision. Retention and sampling can be configurable for scale, but development and test runs should be able to capture complete traces.

### Character inspector

A developer should be able to select a character and inspect a time-specific view of:

- current needs, activity, location, plans, and emotional state;
- active contextual emotions, their causes, beliefs, and related people or places;
- memories and relationships relevant to recent decisions;
- available object affordances and environmental constraints;
- candidate actions, utility breakdowns, selected action, and decision explanation;
- recent events and causal links between events, interpretations, emotions, memories, and actions.

The inspector must distinguish authoritative world facts from the character's knowledge, assumptions, and beliefs. It should expose provenance and timestamps so apparent contradictions can be understood rather than hidden.

### Deterministic replay

A developer should be able to replay a simulation from a recorded checkpoint using the same simulation version, inputs, event ordering, and random state. Replay should reproduce the same decisions and outcomes within the determinism guarantees of that version.

A replay should identify the first divergence if results differ, including changes to input state, event ordering, random state, code/version, or external dependencies. Replay must run in an isolated development context and must never mutate a live character's authoritative history.

### Counterfactual experiments

The tooling should support controlled experiments that branch from a checkpoint and change one or more explicitly recorded variables. Examples include removing a particular work-related anxiety, changing a relationship value, making an object unavailable, or withholding a piece of information.

The system can then compare candidate scores, selected actions, event sequences, and downstream effects between the original and altered runs. Counterfactual results are experimental alternatives, not events that happened in the character's canonical history. Each branch records its changed assumptions and experiment identifier.

### Causal graph and multi-character timelines

Provide a navigable causal view linking:

Event → Character interpretation/belief → Emotional response → Decision → Action/outcome → Memory and relationship updates.

The graph should support links across characters and shared events. A multi-character timeline should make it possible to compare how different people witnessed, learned about, and interpreted the same event, and how those differences led to distinct emotional responses and actions.

### Behaviour diagnostics

Automated diagnostics should identify suspicious or low-quality patterns for developer review, including repetitive routines, decision loops, contradictory beliefs, unresolved emotional states that persist unexpectedly, impossible object contention, implausible knowledge, and runaway or oscillating values.

Diagnostics should report evidence and affected traces rather than silently correcting character behaviour. Thresholds must be configurable and tested to avoid treating unusual but valid personalities as defects.

### Isolation, privacy and testability

Observability access is restricted to authorised developer roles and follows the UEA governance model. Access to private character data and live inspection must be least-privilege, logged, and separated from ordinary player features. Test and staging environments should be the default for replay and counterfactual work.

Required tests include trace completeness and immutability, deterministic replay, first-divergence reporting, counterfactual branch isolation, causal-link integrity, multi-character perspective separation, and diagnostic false-positive handling. The observability layer must not change simulation outcomes or grant characters information they did not possess.

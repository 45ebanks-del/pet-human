# Pet Human / Alt-Ego — Gameplay Systems

**Naming status:** Pet Human is the working title; Alt-Ego remains an alternative under consideration.

This document describes the intended simulation systems and how they should interact. It is a design specification, not a claim that these systems have already been implemented.

## 1. Character generation

Each human is procedurally generated from a seed. Generation should create an individual rather than selecting a fixed archetype.

A character contains:
- identity and appearance data;
- continuous personality traits;
- preferences and aversions;
- needs and current emotional state;
- routines and activity capabilities;
- possessions;
- relationships;
- episodic memories;
- current location and activity;
- relationship state with the player;
- independence and awareness state.

A seed should make generation reproducible for tests and debugging.

### Personality

Personality traits are continuous values, not rigid labels. Initial candidates include:
- sociability;
- curiosity;
- impulsiveness;
- patience;
- independence;
- emotional sensitivity;
- conscientiousness;
- humour.

Traits influence decisions and interpretation; they should not dictate behaviour absolutely. Two people with similar traits can still develop differently because their experiences and memories differ.

### Preferences

Preferences are distinct from personality. A character may like a particular food, music style, activity, place, or kind of company. Preferences can be discovered through observation and interaction. Some may change after meaningful experiences.

## 2. Needs and emotional state

Needs represent pressures that can motivate activity, such as hunger, rest, social contact, comfort, stimulation, and personal goals.

Emotional state represents how the character currently feels. It may include mood, stress, confidence, loneliness, excitement, frustration, or other suitable dimensions.

Needs and emotions must not be treated as interchangeable:
- a character can be hungry but cheerful;
- a character can have their needs met but feel lonely;
- a positive event can improve mood without removing the underlying need.

Avoid turning every internal dimension into a visible player-facing meter. Much of the character's state should be inferred from behaviour and conversation.

## 3. Decision-making

The character chooses from actions that are currently possible.

A candidate action receives a utility score based on factors such as:
- current needs;
- personality;
- preferences;
- mood and stress;
- available time and location;
- relationships and social opportunities;
- memories and past outcomes;
- current plans;
- player suggestions.

The highest-scoring action should not always win deterministically. Controlled randomness can create variation while keeping decisions explainable and testable.

Player suggestions enter this same decision process. They can increase the utility of an action, but should not override every other consideration. Repeated unwanted suggestions may create pressure or resentment.

The decision engine should return a structured decision with reasons or contributing factors available for debugging. Dialogue should not be responsible for deciding what the character does.

## 4. Episodic memory

Memories represent events rather than only accumulated relationship scores.

A memory should record, where relevant:
- what happened;
- who was involved;
- where it happened;
- when it happened;
- emotional impact;
- perceived importance;
- the character's interpretation.

Memories can fade or become less accessible, but highly significant events should persist longer. Repeated events may reinforce a pattern.

Characters can interpret the same event differently. A memory stores the character's perspective, not necessarily an objective account. Later systems may allow incomplete recall or mistaken interpretations, but these should be deliberate mechanics rather than random corruption.

Memories influence future decisions, expectations, trust, and dialogue.

## 5. Relationships

Relationships are directed and multi-dimensional. Character A's view of character B need not match B's view of A.

For the player relationship, track separate dimensions such as:
- trust;
- affection;
- familiarity;
- respect;
- resentment;
- perceived pressure.

For relationships between simulated humans, use a suitable subset of these dimensions and allow relationships to change through shared events and remembered interactions.

Relationship changes should normally arise from events and interpretations, rather than arbitrary periodic drift.

## 6. Independence

Independence describes how much the human's choices and plans are self-directed rather than centred on the player's input.

It may affect:
- how often suggestions are considered;
- willingness to disagree;
- initiative in making plans;
- time spent away from home;
- pursuit of personal goals;
- willingness to maintain boundaries.

Independence is not a penalty state. It can be a sign of personal growth and a healthy relationship.

## 7. Awareness

Awareness is a hidden progression system, separate from independence and ordinary curiosity.

Suggested conceptual stages:
1. Unaware — events are interpreted normally.
2. Suspicion — unusual patterns begin to stand out.
3. Recognition — the character increasingly attributes events to an external presence.
4. Consciousness — the character understands or strongly believes they are being observed or influenced from outside their world.
5. Containment — the Men in Black intervene and the character's playable story ends.

These are design labels. The implementation may use a continuous internal value, thresholds, and contextual evidence rather than a simple visible level.

Awareness events should be recorded with their context. Repetition, salience, character traits, and alternative explanations should affect progression. A single strange event should not necessarily cause a major jump.

At high awareness, the game can introduce unusual behaviour such as camera-facing looks, comments, attempts to test the environment, or objects thrown toward the viewpoint. These should be rare and earned by the simulation.

The Men in Black are a consequence and a mystery, not a routine enemy encounter. The exact presentation and any future recovery or legacy mechanics remain open design decisions.

## 8. Locations, routines, and possessions

The world initially uses a fictional neighbourhood with locations such as:
- home;
- coffee shop;
- park;
- gym;
- arcade;
- library;
- shopping district;
- friends' homes.

Characters develop favourites based on preferences, experiences, and social connections. Locations provide opportunities and constraints for decisions.

Possessions can have practical and emotional value. Losing, moving, gifting, or repeatedly interfering with a valued object can affect mood, memory, and trust. Possessions may also become evidence in awareness progression.

The initial prototype can use abstract location identifiers and a small set of simulated places.

## 9. Offline progression

The simulation should be event-driven rather than advancing every character every second.

Each character stores a last simulated timestamp and enough state to resume. When time advances:
1. identify scheduled events and relevant state transitions;
2. resolve them in chronological order;
3. update needs, emotions, relationships, and memories;
4. select new actions when the current activity ends or conditions change;
5. schedule subsequent events;
6. produce a concise activity history for the player.

The same elapsed interval and seed should produce reproducible results when the same inputs are supplied.

The simulation must handle long absences without generating an unreasonable number of tiny events. It should support bounded catch-up, summarisation, and sensible rules for missed or stale events.

## 10. Dialogue and presentation

Presentation is responsible for communicating the human's state through animation, gaze, posture, facial expression, environment, and dialogue. These are not merely cosmetic: they are essential signals through which the player learns to read and connect with the character.

Facial and body animation should respond to authoritative simulation state and events. For example, a character's remembered experience, current mood, trust, and awareness can influence gaze, expression, distance, and gestures. Presentation must not invent underlying feelings or decisions that contradict simulation state.

Dialogue is an expression layer. It communicates the character's current state, memories, opinions, and intentions.

A dialogue model may eventually help produce varied natural language, but it must not be the authority for:
- changing needs or relationships;
- creating memories that did not occur;
- choosing actions;
- changing personality;
- advancing awareness.

Those changes belong to deterministic or explicitly controlled simulation systems. Dialogue can propose an interpretation, but the simulation validates it before it becomes state.

## 11. Social and multiplayer layer

A later online version may allow characters owned by different players to encounter each other.

The system must be server-authoritative so that both characters receive a consistent outcome from an encounter. Location-based features should be opt-in and privacy-preserving. The game should not expose a player's precise real-world location or require public location sharing.

Characters should independently decide whether to engage, exchange details, form relationships, or arrange future meetings. Owners can observe, but cannot dictate another character's response.

This layer is deliberately outside the first prototype.
\n## Gameplay loops in the first playable slice\n\nThe first playable experience should demonstrate a small number of connected loops rather than attempt to implement the entire life simulation. Prioritise: (1) daily interaction, (2) needs and autonomous lifestyle decisions, and (3) relationship consequences. A simple discovery event should demonstrate that the human can do something meaningful while the player is away.\n\nPersonalisation and the full awareness/containment system can follow once the core character loop is credible. However, the architecture should leave room for them from the start. Awareness should be tested as a consequence of behaviour and interpretation, not as a spending counter; ordinary cosmetic or home purchases must not automatically increase it.\n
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

## 12. Time-sensitive event and intervention system

The world/event system may create a **story event** when a meaningful situation develops. A story event differs from a simple activity log entry: it has a current state, a possible decision or outcome, and—where appropriate—a period during which player participation can still matter.

A conceptual lifecycle is:
1. **Developing:** circumstances are forming and the human has not necessarily made a firm decision.
2. **Open for participation:** the event is surfaced to the player because a meaningful conversation or suggestion could still be relevant.
3. **Resolved:** the human reaches or acts on an outcome, with or without player input.
4. **Reported:** the player receives an account of the outcome, immediately or on their next visit.

Not every event needs every stage. Some events should resolve without notification or an intervention window.

### Player intervention

Player input is recorded as an event-linked conversation, question, or suggestion. It is passed into the human's normal decision process as context and a possible influence—not as a scripted branch or direct override. The simulation evaluates the input alongside the human's intention, personality, needs, memories, relationships, and available options.

The event should preserve its causal history: what the human was considering before the intervention, what the player said or suggested, how the human interpreted it, and why the final outcome occurred. This supports coherent follow-up dialogue and episodic memory.

### Event data

A story-event record should include, as applicable:
- stable event identifier and schema/version;
- event type and participants;
- creation, opening, and resolution timestamps;
- current lifecycle state;
- situation and relevant context;
- the human's current intention or decision state;
- valid intervention types and any in-world opportunity window;
- player input and the human's interpretation;
- final outcome, causal factors, and visibility/reporting state;
- memory and relationship effects generated by the outcome.

The event's resolution must be authoritative and idempotent: reopening the app or processing catch-up more than once must not resolve the same event twice or create contradictory outcomes.

### Catch-up and reports

When offline progression reaches an event's resolution point, the simulation resolves it chronologically without waiting for the player. On return, a report can summarise what happened, what the human decided, and any consequences. The report should distinguish known facts from the human's interpretation and should respect that the human may not share everything.


## 13. Interior spaces and persistent homes

The initial world presentation is interior-focused. The first location is the human's home, with additional indoor destinations introduced as the simulation needs them: cafés, workplaces, friends' homes, and selected social venues. A fully explorable outdoor world is not required for the initial experience. The neighbourhood can be represented through abstract locations, maps, schedules, and transitions between interiors.

### The home as character expression

A home is persistent character state, not a disposable scene. It can contain room layouts, furniture, appliances, decorations, photographs, souvenirs, and everyday possessions. The human may independently:
- rearrange or replace furniture;
- leave objects in plausible places as part of daily routines;
- acquire useful or personally meaningful possessions;
- display photographs and souvenirs from experiences;
- develop and express decorating preferences;
- alter a room as their circumstances, interests, or relationships change.

Player personalisation is an offer of influence. The human may appreciate a gift or change, ignore it, move it, or dislike it. The simulation should record meaningful environmental changes as events and, where appropriate, memories. A home should gradually communicate who lives there.

### Reusable interior locations

Interior locations should use reusable room, furniture, fixture, and prop systems. Reuse should reduce production cost without making every space feel identical. Important homes and venues need distinct layouts, lighting, objects, and signs of use. Location affordances should connect to simulation actions: a kitchen supports cooking, a living room supports relaxing or hosting, and a workplace supports occupation-specific activities.


## 14. Object affordances and state modifiers

Objects are active participants in the simulation rather than passive scenery or animation triggers. Each object exposes a set of **affordances**: actions that are possible in the current context. Characters discover and evaluate those affordances through the normal decision system.

Examples include sitting on a chair, relaxing on a sofa, preparing or drinking something, using an appliance, picking up an object, offering it to another person, or joining an activity already taking place. An affordance is an opportunity, not an instruction; the character's needs, preferences, personality, memories, relationships, current state, and social context determine whether they pursue it.

### Interaction modifiers

An interaction can apply contextual effects to character state. Sitting might reduce fatigue and increase comfort or relaxation. Drinking might reduce thirst and change enjoyment or energy depending on the drink and the character's preferences. The effects can vary by character and circumstances; avoid universal fixed outcomes where context matters.

Modifiers may affect:
- needs and physical condition;
- mood, stress, comfort, and motivation;
- short-term desires and action utility;
- social opportunities and relationship context;
- preferences, habits, and longer-term behaviour where an experience is significant.

Effects should have appropriate magnitude, duration, and stacking rules. Temporary effects should decay or end when their cause ends. Persistent changes should be recorded only when meaningful, rather than turning every minor interaction into permanent state.

### Object state

Objects have their own persistent and contextual state. Depending on the object, this may include:
- stable object ID and object type;
- current location and transform/placement;
- occupancy or availability;
- condition, cleanliness, and temperature;
- contents, quantity, or preparation state;
- owner, user, or personal association;
- affordances currently enabled or disabled.

For example, a chair can become occupied; a mug can contain a particular drink, cool over time, be picked up, offered, emptied, or left behind. Object state constrains which actions are currently possible and must remain consistent when the simulation is saved or reloaded.

### Observation and social propagation

Characters can respond to objects and to what other characters do with them. Seeing someone drink may create interest or a desire for a drink; watching someone use an unfamiliar object may create curiosity; seeing a personal possession used without permission may cause discomfort or resentment. These are contextual interpretations, not automatic reactions.

The simulation should distinguish:
- **direct effects:** the character interacts with an object;
- **observed effects:** the character notices another person's interaction;
- **environmental effects:** room conditions or nearby objects influence state;
- **social effects:** an object or interaction creates an opportunity to approach, offer, share, or cooperate;
- **memory effects:** a meaningful object or use-event becomes associated with a person or experience.

### Decision-making integration

Objects contribute candidate actions and context to the existing decision engine. The object system should not independently command characters or bypass utility scoring. It supplies available affordances, constraints, and possible effects; the character decides whether an action is desirable.

When an interaction occurs, emit a structured event containing the actor, object, affordance, participants, context, and outcome. Relevant observers can interpret that event, and memory and relationship systems can process it. This lets a simple chain emerge—for example, one character sits down and makes coffee, another notices the drink and approaches, the first offers it, and both remember the exchange—without scripting the sequence.

### Design guardrails

- Objects should create possibilities, not force behaviour.
- Character-specific preferences and context should shape modifier strength and interpretation.
- Object occupancy, contents, and availability must be authoritative to prevent contradictory interactions.
- Avoid combinatorial hard-coding: define reusable affordances and effect rules that can be applied to many objects.
- Presentation animations should reflect resolved simulation interactions; an animation alone must not silently mutate authoritative state.

## Social ecosystem, messages, and social media

The social layer is a presentation and interaction surface over the underlying character simulation. It must not become a separate source of truth. Messages, posts, comments, and gossip are generated from actual events, character knowledge, relationships, and motivations.

### Communication channels

- **Direct messages:** private conversations between characters who have exchanged contact details or otherwise have a communication channel. Messages can contain plans, questions, disagreements, jokes, emotional disclosures, and follow-ups to shared experiences.
- **Social-media posts:** public or audience-limited updates, photos, comments, reactions, and replies. Characters differ in how frequently they post, what they share, and how they present themselves.
- **In-person observation:** encounters, body language, social group behaviour, and environmental clues that the player can witness.
- **Human-to-player sharing:** the human may choose to tell the player about a conversation, event, or relationship. Their account reflects their perspective and may omit details.

### Information visibility and perspective

Every communication or social event needs visibility rules. A character should know only what they witnessed, were told, or could reasonably infer. The player should only see private messages when their human is a participant or has chosen to share them. Public posts may still be audience-limited, and the player should not receive a universal feed of every character's activity.

Information can be incomplete or contradictory. A post may show someone appearing happy while private messages reveal a disagreement. Gossip can be mistaken, exaggerated, or based on partial knowledge. The player can connect clues but should not be guaranteed the full truth.

### Social behaviour

Characters decide whether to message, reply, post, comment, invite someone, accept a plan, or ignore a communication. Decisions use the same utility system as physical activities and are influenced by personality, preferences, emotional state, memories, relationship state, social context, and opportunity.

A character's communication style should be individual. Some people post frequently; others rarely share anything. Some reply immediately; others procrastinate or avoid difficult conversations. A character may read a message and not respond, misunderstand a tone, or change plans.

### Emergent social stories

A single social event can produce a chain across multiple systems: two characters meet, exchange contact details, message later, arrange another meeting, become closer, and eventually refer to the original encounter in a memory or conversation. A disagreement can similarly lead to delayed replies, indirect posts, gossip, avoidance, or reconciliation.

Social content must be causally grounded. Do not fabricate posts or messages solely to create engagement. Characters can be quiet, unavailable, private, or socially inactive for believable reasons.

### Online shared-world consistency

When characters from different player accounts interact, the encounter and resulting relationship changes must be authoritative and consistent for all participants. Owners can influence their own human but cannot command another player's character. Both clients should receive the same resolved event history, while each player's information view is filtered by their character's knowledge and communication permissions.

### Design guardrails

- Do not turn the social feed into an infinite engagement treadmill.
- Do not make characters post constantly to generate content.
- Do not expose private messages or personal information without a character-appropriate reason and permission.
- Do not make harmless observation equivalent to intrusive intervention.
- Do not punish a character for not posting, replying, or checking in with the player.
- Do not allow player purchases to buy relationships, private information, or control over another character.

## Popularity and reputation system

Popularity should emerge from the existing social, relationship, career, event, and communication systems. It is an additional long-term player ambition, not a standalone follower counter or a resource that can be directly purchased.

### Separate dimensions

At minimum, keep these concepts distinct:
- recognition: how many people know of the human, segmented by relevant community or audience;
- reputation: the opinions people hold, which can differ between individuals and groups;
- influence: the human's ability to affect opinions, decisions, or activity;
- social reach: audience size, composition, and engagement across communication channels;
- notoriety: awareness of controversial or negative events.

Avoid collapsing these into one score. Popularity should be contextual: a person can be well known in a music scene but unknown elsewhere, respected but not famous, or highly visible with a poor reputation.

### Sources and consequences

Recognition may grow through genuine social relationships, creative output, professional achievements, community participation, public events, and social-media activity. Other characters decide independently whether to follow, share, recommend, criticise, invite, or ignore the human. Their responses must reflect their own knowledge, interests, relationships, and motivations.

Attention can create opportunities—messages, invitations, collaborations, career progression, and new encounters—as well as costs such as pressure, gossip, jealousy, unwanted attention, privacy loss, and strain on existing relationships. A human's personality determines whether they seek, enjoy, tolerate, or avoid attention. Popularity is not an automatic happiness modifier.

### UEA anti-exploitation boundary

The UEA should distinguish genuine social success from artificial popularity farming. Repeatedly forcing encounters, coercing endorsements, manipulating characters into praise, or exploiting engagement loops may be treated as intrusive attempts to override autonomy. A pattern of such behaviour can contribute to awareness and UEA intervention.

Do not flag ordinary posting, legitimate promotion, high follower counts, public recognition, or purchases as abuse. Money must not directly buy popularity, followers, favourable opinions, or protection from consequences. The system should assess patterns and context rather than punish one isolated action without cause.

### Visibility and privacy

Popularity information must respect the existing knowledge and audience model. Characters should not know about a post or event unless they could have seen it, been told about it, or reasonably inferred it. Public figures and celebrity players must be able to opt into any real-world identity linkage; the game must not reveal private account identity by default.

## UEA access, governance and enforcement boundaries

UEA operational jobs and administrative interfaces are reserved for authenticated developer accounts. Ordinary players encounter the UEA through the game's fiction and consequences, not through privileged enforcement controls. Separate permissions should cover simulation inspection, awareness investigation, popularity-abuse review, account enforcement, and UEA configuration. No single ordinary developer role should automatically imply every administrative capability.

UEA review should be evidence-based and contextual. It can identify patterns such as repeatedly forcing encounters, coercing endorsements, manipulating other characters into praise, or creating artificial engagement loops. It must not treat fame, high engagement, frequent legitimate posting, ordinary promotion, or spending as abuse by themselves. Player-facing consequences should remain consistent with the established awareness and autonomy systems; internal moderation actions should be separately recorded and reviewable.


## Contextual emotional state and causal tracking

Emotions are contextual responses to events and interpretations, not isolated global meters. A character may simultaneously experience relief about avoiding an unpleasant shift, guilt about missing work, and anxiety about how their manager might respond. Each emotional response should retain its context and causal origin.

### Emotional records

A significant emotional change should be represented as a structured record containing, as appropriate:

- emotion type and intensity;
- originating event and timestamp;
- context or topic, such as employment, family, friendship, or finances;
- related people, places, objects, or institutions;
- the character's interpretation or belief about the cause;
- confidence in that belief and the information available to the character;
- duration, decay behaviour, and any resolution condition;
- links to memories or earlier emotional causes.

The character's actual circumstances and their perceived circumstances must remain distinct. A manager may not be angry, but a character who believes they are in trouble can still experience anxiety and act on that belief. The simulation must not grant characters knowledge they have not acquired.

### Event-to-emotion example

If a character skips work, the event does not automatically increase generic stress. Immediate effects may include relief, free time, or reduced pressure. Depending on their reasons and circumstances, it may also create guilt, financial worry, fear of disciplinary action, or concern about letting colleagues down. Later events—such as a manager contacting them, losing pay, receiving a warning, or discovering that no consequence follows—update the relevant emotional records.

Emotional responses may conflict and should not be collapsed into one mood value. Mood can be derived partly from active emotions, but the underlying contextual records remain available to decision-making and memory.

### Influence on behaviour

The decision system should consider relevant emotional records when scoring actions. Anxiety about work may make checking messages less attractive; guilt may motivate an apology; financial worry may increase the value of attending future shifts or seeking another job. These are tendencies, not scripted outcomes. Personality, needs, relationships, beliefs, opportunities, and competing priorities still matter.

Actions and outcomes then create new events, which may reinforce, reduce, resolve, or change the meaning of existing emotions. This creates a feedback loop between experience, interpretation, emotional state, memory, and autonomous action.

### Emotional attribution

Characters should form associations between emotional experiences and their perceived causes, including specific people, places, objects, activities, and institutions. Repeated positive experiences around a person may build an association with comfort or safety; repeated unpleasant experiences at a workplace may create an increasingly negative association with that place.

Associations should be evidence-based, character-specific, and revisable. A single event should not automatically establish a permanent judgement. New experiences can strengthen, weaken, or contradict an existing association.

### Player-facing expression

The player should usually infer emotional context through behaviour, conversation, messages, and voluntary disclosure rather than being shown an omniscient diagnostic panel. The human may explain a feeling inaccurately, incompletely, or only when comfortable. The underlying simulation nevertheless retains enough causal information to make their behaviour coherent and debuggable.


## Developer simulation observability

The simulation needs a dedicated observability layer so developers can understand why autonomous humans behave as they do. This is not a player-facing control panel and must not turn character behaviour into a set of manually managed meters.

Decision traces should record the relevant context at the moment a human chooses an action: candidate actions, utility contributions, needs, preferences, memories, relationships, contextual emotions, beliefs, available affordances, random state, and the selected outcome. This allows a developer to distinguish a coherent but unexpected decision from a genuine simulation defect.

A character inspector should expose the human's current state and recent causal history. A replay tool should reproduce decisions from a checkpoint using the same simulation version and random state. Counterfactual experiments should allow developers to change a controlled variable—such as removing a particular emotional cause—and compare the resulting behaviour with the original run. Experimental branches must never rewrite canonical character history.

A causal graph should connect events, interpretations, emotions, decisions, actions, and memories. Multi-character timelines should reveal how different humans interpreted the same event based on their own knowledge and relationships. Automated diagnostics can flag repetitive routines, decision loops, contradictory beliefs, impossible object states, and runaway values for review.

The purpose is to improve believable autonomy, not to force every character into predictable behaviour. Unusual decisions may be valid expressions of personality; tools should expose evidence and causal reasoning rather than automatically correcting behaviour.

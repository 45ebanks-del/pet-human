# Pet Human / Alt-Ego — Vision and Intent

> **Naming status:** Pet Human is the current working title. Alt-Ego is an alternative being considered; no final public title has been selected.

## 1. The premise

Pet Human is a life simulation built around an unusual relationship: the player cares for a human, but does not own their decisions.

A character is generated with an individual appearance, personality, preferences, needs, habits, and potential. The player can observe their life, offer suggestions, influence circumstances, and build a relationship with them. The character remains an autonomous individual.

The working title, Pet Human, is deliberately playful and slightly uncomfortable. It reverses the familiar pet-care relationship: the player may think they are looking after a human, but the human is not a passive object and may not share that interpretation. Alt-Ego is an alternative title under consideration, bringing a more psychological emphasis to the human's separate identity and independent life. The title decision remains open.

## 2. What the player is trying to do

The player's broad goal is to build a positive, lasting relationship with their human and help them live a fulfilling life.

That goal is not achieved by maximising a single happiness bar. A character can be happy but distrust the player, affectionate but independent, or temporarily unhappy while still having a strong relationship. The player must learn who this particular person is and respond accordingly.

The player should gradually discover:
- what the human enjoys and avoids;
- how they react to suggestions and interference;
- what they remember;
- who matters to them;
- where they like to spend time;
- how their personality changes through experience.

There should be no universally correct routine. Different characters should respond differently to the same situation.

## 3. The human has agency

The human is the main actor in the simulation. They choose activities, form opinions, maintain relationships, make plans, and respond to events.

Player suggestions are inputs to the character's decision process, not direct commands. A suggestion may be accepted, postponed, interpreted differently, or rejected. Repeated pressure can damage trust or increase resentment.

Agency must be real at the simulation level, not merely expressed through dialogue. A character should be able to make a decision the player did not request, and the underlying state must reflect that decision.

## 4. A life beyond the app

The character's life continues while the player is away. The game does not need to simulate every second. It can advance time through scheduled and event-driven simulation.

When the player returns, the game resolves what happened during the absence and presents a coherent account. The character may have gone to work, met a friend, changed plans, visited a favourite place, or spent time alone.

The player should not be guaranteed a complete account of everything. A human has a private life. They may be vague, forget details, or simply not feel like explaining themselves.

This creates curiosity without requiring constant notifications or continuous real-time computation.

## 5. Relationship, independence, and trust

The relationship is multi-dimensional. It should include concepts such as trust, affection, familiarity, respect, resentment, and perceived pressure rather than collapsing everything into one score.

Independence is a separate dimension. As a character becomes more independent, they may make more decisions without considering the player's suggestions, spend more time away, or establish routines that do not revolve around the player.

Independence is not automatically bad. A healthy relationship may involve a character who is confident and capable of living their own life.

If the relationship deteriorates, a character may avoid the player or leave their usual home for a while. The player may need to find them through their fictional social network or familiar locations rather than being given an exact answer immediately.

## 6. Awareness: the boundary of the world

A defining mechanic is the possibility that a human becomes aware of the player as an outside presence.

Awareness is not the same as intelligence, curiosity, or independence. It is a separate hidden system concerning whether the character notices patterns that suggest an observer or influence beyond their world.

Possible triggers include:
- noticing unusual camera behaviour;
- repeatedly seeing objects move without an understandable cause;
- recognising patterns in the player's interventions;
- finding that important possessions repeatedly disappear or reappear;
- receiving direct or unexplained acknowledgement from the player.

Personality and context should influence how characters interpret these events. One person may dismiss an odd occurrence; another may become suspicious.

Awareness should develop gradually and have meaningful consequences. At its most severe stage, the Men in Black may arrive and contain the character, ending that character's story. Their nature and purpose can remain mysterious.

The intended play pattern is not to deliberately maximise awareness. It is to build a relationship and interact in ways that do not make the human question the reality of their world.

## 7. Social life and emergent stories

Characters should have relationships with other simulated people. They can become friends, dislike one another, exchange contact details, arrange meetings, and develop romantic relationships.

In a later online version, characters belonging to different players may meet through privacy-preserving, opt-in proximity features or other shared-world systems. The characters—not their owners—should decide whether they get along.

Players may observe interactions and receive activity summaries, but should not directly dictate the outcome of another character's relationship.

The social system should create stories naturally: an unexpected friendship, a cancelled plan, a rumour, a disagreement, or two characters arranging to meet again.

## 8. Visual identity and presentation

Visual fidelity is a core design pillar because the player's connection to the human depends partly on believing they are present and expressive. The visual target should prioritise human presence over technical spectacle:

- expressive faces, subtle micro-expressions, natural blinking, and convincing eye movement;
- readable gaze and eye contact, including moments when the human appears to look towards the player;
- distinctive posture, gestures, fidgeting, gait, and animation transitions;
- individualisable faces, hair, clothing, proportions, and personal style;
- believable interiors, lighting, materials, personal belongings, and signs of everyday use.

The first visual proof should be a single convincing human in a small, lived-in apartment. The game should scale visual quality to supported devices rather than assume every player has the newest hardware.

## 9. Platform and engine direction

The current product direction is iPhone-first, with Android compatibility considered in architecture and later validation. Unreal Engine 5 is the leading engine candidate because high-quality human rendering and animation are important to the experience. This is a direction to validate, not an irreversible engine commitment: a focused iPhone rendering and performance prototype should test character quality, thermal behaviour, memory use, battery impact, and device coverage before production.

The simulation must remain independent of the game engine. The client presents and animates the human; it does not own their decisions, memories, relationships, or emotional state.

## 10. Tone

The tone should balance warmth, humour, curiosity, and occasional unease.

Most of the experience should be about getting to know an individual and following the small events of their life. Fourth-wall moments and the Men in Black provide a stranger layer, but should not overwhelm the everyday simulation.

The game should avoid making characters feel like disposable random-event generators. Even funny or unsettling events should emerge from understandable character state and history.

## 11. What the game is not

- It is not a conventional life simulator in which the player directly controls every action.
- It is not a pet game where the character exists only to satisfy the owner.
- It is not a collection of dialogue prompts with no persistent underlying simulation.
- It is not intended to require continuous play or constant attention.
- It is not intended to use an LLM as the authority for character state or decisions.

## 12. Product principle

The player should feel that the human has a life which exists independently of the player.

If the player closes the app, the human should continue living. If the player makes a suggestion, the human should consider it rather than obey automatically. If the player builds trust, that trust should be reflected in behaviour and memory—not just a number on a screen.

**Pet Human is about the relationship that forms when you care about someone you cannot control.**
\n## 13. Gameplay loops\n\nThe macro loop is: **observe the human's life → interact or offer influence → the human makes their own decisions → life progresses → discover what happened → adapt to the developing relationship.** The player returns to this loop over many in-game days, not to complete a fixed sequence of tasks.\n\nSix smaller loops support it:\n\n1. **Daily interaction:** check in, read the human's state through behaviour and presentation, talk or make a suggestion, then see how they respond.\n2. **Needs and lifestyle:** a need or desire motivates the human to choose an activity, pursue an opportunity, and experience an outcome that changes their state or preferences.\n3. **Relationship:** an interaction is interpreted, remembered, and reflected in trust, affection, resentment, respect, or perceived pressure; that history shapes later interactions.\n4. **Discovery:** the human visits a place, meets someone, or encounters an opportunity; the player later discovers the event and any new possibilities it creates.\n5. **Personalisation:** the player learns the human's preferences and can shape their environment or offer relevant possessions; the human remains free to appreciate, ignore, or dislike them.\n6. **Awareness and consequences:** unusual or intrusive interventions may be interpreted as evidence of an outside observer, building suspicion and potentially triggering the Men in Black containment outcome.\n\nThese loops must be connected through shared simulation state, events, and memories. For example, a gift belongs to the personalisation loop, but the human's interpretation of it can affect the relationship loop; repeated unexplained object changes can also contribute to awareness.\n\n### Different timescales\n\nThe loops should not all demand attention at the same rate:\n- Daily interaction can happen over minutes.\n- Needs and lifestyle unfold over hours.\n- Relationships develop over days and weeks.\n- Discovery is irregular and driven by opportunities and events.\n- Personalisation is gradual and preference-led.\n- Awareness accumulates from evidence over time, with potentially sudden consequences at critical thresholds.\n\nThis variation in pacing should make the simulation feel like a life rather than a sequence of repetitive tasks. The player should have meaningful things to notice and respond to, but should not be required to supervise every activity.\n\n### Design guardrails\n\n- No loop should turn the human into a task list or a resource to optimise.\n- The human's needs and activities continue without player intervention.\n- Player suggestions compete with the human's own priorities; they are never guaranteed commands.\n- Personalisation purchases must not buy affection, trust, obedience, or protection from consequences.\n- Spending money is not itself an awareness trigger. Awareness should respond to the nature and pattern of intrusive or inexplicable interventions, not ordinary purchases such as clothing or furniture.\n- The loops should produce emergent stories through their interactions, rather than rely on disconnected random events.\n

## 14. Time-sensitive story events

A significant event may create a limited opportunity for the player to become involved before the human reaches or acts on a decision. This adds a narrative loop alongside passive discovery: **discover → intervene → influence → witness the outcome → remember**. If the player arrives too late, the alternate path is **discover → learn what happened**.

Examples include a human considering leaving a job, deciding how to handle a disagreement, weighing a move, or responding to a change in a friendship. The player might ask questions, listen, offer advice, or make a suggestion. The human evaluates that input against their own intentions, personality, memories, relationships, and circumstances. They may accept it, partly consider it, reject it, or reach a different conclusion.

The event should have a believable timeline. Some situations remain open for a while; others resolve quickly or are private and never offer direct intervention. The player is not entitled to intervene in every part of the human's life.

### Notifications and missed events

Notifications should be reserved for significant developments where an update is useful. They should create a genuine narrative question without exaggerating danger or implying that the human is waiting for the player. The player can control notification categories and frequency.

If the player does not respond before the event resolves, the simulation proceeds normally. On return, the player receives a retrospective report based on what the human experienced and is willing or able to share. The report need not reveal every detail. Missing an event should not automatically cause resentment, relationship loss, or a worse outcome; any such consequence must arise naturally from the event and the human's interpretation, not from an engagement timer.

### Event categories

- **Personal decisions:** the player may talk through options or offer advice.
- **Social situations:** the player may influence how the human approaches a disagreement or relationship, without deciding another person's response.
- **Major life changes:** the player may offer perspective during consequential choices, while the human remains responsible for the decision.

### Design rules

- Player intervention is influence, never a guaranteed command.
- The human can proceed, change their mind, delay, or reject advice for understandable reasons.
- The event must resolve consistently whether the app is open or closed.
- A notification must reflect a real simulation event and its actual state; never invent an emergency to pull the player back.
- No event should require the player to be constantly available. Windows should be paced around the fictional situation, not designed as punitive real-world deadlines.
- Outcomes and conversations can create episodic memories and affect relationships, confidence, plans, and future decisions.
- The human may later refer to the player's involvement—or lack of involvement—according to their own interpretation, but absence alone is not a reason to punish the player.


## 15. Interior-first world and visual scope

The initial world is built around interiors rather than a seamless explorable outdoor environment. This keeps the visual scope focused and allows more of the rendering, art, animation, and performance budget to be spent on the human and the spaces where important interactions happen.

Potential spaces include:
- the human's home, with living room, bedroom, kitchen, and bathroom;
- cafés and restaurants;
- workplaces suited to the character's occupation;
- friends' and family members' homes;
- selected social venues such as a gym, arcade, or studio.

The home is especially important. It should persist and gradually become recognisably theirs. The human can independently rearrange furniture, leave everyday belongings around, acquire possessions, display photographs and souvenirs, and develop decorating preferences. The player may also personalise the space, but the human remains free to appreciate, ignore, move, or dislike changes. Their home should reflect their habits, experiences, tastes, and changing circumstances—not function as a static showroom.

A location can be represented as a set of connected or separately loaded interior spaces. The wider neighbourhood can remain an abstract map, activity selector, or social network in the initial product; it does not require fully explorable outdoor streets. Transitions between locations can be handled through loading, short travel presentation, or narrative summaries as appropriate.

### Visual benchmark and priorities

Realistic life-simulation presentation such as inZOI is a useful reference for character detail and interior quality, but Pet Human should develop its own visual identity and more intimate observational framing. Priorities are expressive human presence, believable materials, natural interior lighting, lived-in clutter, personal objects, and animation that makes ordinary moments feel authentic. Photorealism is not an end in itself; consistency, performance, and emotional believability matter more.

### Scope guardrails

- Do not make a seamless open world a prerequisite for a convincing life simulation.
- Reuse modular furniture, fixtures, materials, and prop sets where appropriate, while giving important locations distinct identities.
- Keep spaces persistent where changes matter to the human's history and routines.
- Treat environmental changes as simulation events when they reveal preferences, memories, relationships, or personal growth.
- Validate the visual target on the intended iPhone range; do not assume desktop-quality rendering features will be available or performant on every mobile device.

## 15. A connected social world

The human's life should exist within a wider social ecosystem. Other characters have their own routines, relationships, plans, private conversations, social identities, and memories. They should not exist solely to provide content for the player's human.

Characters can exchange messages, arrange meetings, share experiences, post on social media, respond to other people's posts, and develop friendships, rivalries, or romantic relationships. Social events emerge from character motivations and circumstances rather than being inserted solely to create notifications.

### Multiple perspectives and imperfect information

The player discovers the world through distinct channels:

- **Messages:** personal conversations and plans, visible only when the character is a participant or chooses to share them with the player.
- **Social media:** public or audience-limited posts, photos, comments, reactions, and indirect clues about what characters are doing.
- **Observation:** visible behaviour, body language, encounters, and interactions in shared spaces.
- **Personal accounts:** things the human tells the player, including their own interpretation of events.

These channels should not form a complete surveillance feed. A public post may conceal private conflict; a character may tell the player only part of a story; gossip may be inaccurate or missing context. The player can piece together events, but should not automatically know everything.

### Player-to-player character relationships

In an online version, characters associated with different player accounts may encounter one another and form relationships. Their owners do not need to be friends or even know one another. Character-to-character interactions must be resolved by the shared authoritative simulation so that both players see a consistent history.

Owners may observe, discuss, and sometimes influence their own human's response, but they cannot dictate another player's character. A friendship, disagreement, crush, or falling-out should be the result of the characters' own decisions and shared experiences.

### Social discovery and gossip

The player experience should include the pleasure of noticing connections: who has started spending time together, why someone has gone quiet, what an unusual post might mean, or whether a planned meeting actually happened. Social information can create curiosity and stories without requiring the player to intervene.

The design must distinguish observation from interference. Looking at public activity or witnessing an ordinary encounter is not inherently an awareness trigger. Repeatedly manipulating people or their surroundings, forcing interactions, or attempting to override autonomy may be interpreted as intrusive and contribute to awareness.

The social network must be grounded in simulation events. Messages, posts, comments, and gossip should reflect real character experiences, knowledge, motivations, and relationships—not fabricate events merely to keep the feed busy. Characters should also be free not to post or explain themselves.

The social ecosystem is intended to make the world feel inhabited: the player follows one human, but gradually discovers that everyone around them has a life of their own.

## Popularity, reputation and public attention

Popularity is a possible long-term outcome of a human's life and social activity. It gives players another ambition—helping their human become recognised—without turning the human into a controllable influencer or an engagement-generation machine.

Popularity is not a single universal score. The simulation should distinguish:
- **Recognition:** how widely the human is known.
- **Reputation:** what different people think of them, including positive, negative, and mixed opinions.
- **Influence:** how much their views or actions affect other people.
- **Social reach:** the size, activity, and composition of their social audience and network.
- **Notoriety:** how widely controversial or negative events are known.

These dimensions can vary by community, location, profession, interest, and audience. Someone may be respected but not widely recognised, famous but disliked, or influential within a small specialist community. Popularity should emerge through genuine relationships, creative work, professional achievements, community involvement, and social activity—not through a single repetitive optimisation loop.

### Attention creates opportunities and costs

Recognition can lead to invitations, collaborations, career opportunities, new relationships, messages, and people recognising the human in public. It can also create pressure, unwanted attention, gossip, jealousy, privacy loss, and uncertainty about whether new acquaintances are sincere. Existing relationships may change if the human becomes busier or feels that others are treating them differently.

The human's personality and preferences shape their response. One person may enjoy public attention; another may find it exhausting, protect their privacy, or deliberately step away. Popularity must not automatically increase happiness or be treated as universally desirable.

### Celebrity and shared-world effects

The shared social ecosystem can produce in-game celebrities: humans whose work, relationships, posts, or public actions become widely known among other characters and players. Real-world public figures who play the game could also attract attention to their own human, but identity disclosure and public visibility must be opt-in and privacy-preserving. A player's real-world fame must not grant control over other characters or bypass normal simulation rules.

### UEA and artificial popularity

The User Enforcement Agency (UEA) is an anti-abuse boundary, not an anti-success system. It should distinguish legitimate popularity-building from exploitative attempts to manufacture it.

Potential warning signals include repeatedly forcing social encounters, coercing characters into promotion, manipulating people into praise or engagement, or exploiting repetitive loops to inflate reach or reputation. These behaviours may contribute to awareness and UEA scrutiny when they form a pattern of intrusive manipulation.

The following are not violations by themselves: posting frequently, promoting genuine work, receiving many followers, becoming famous, buying ordinary cosmetic or home items, or spending money in the game. The UEA must respond to abusive conduct and attempts to override character autonomy—not popularity, ambition, or purchases.

Popularity must not be purchasable as a direct stat boost, nor should payment buy followers, affection, trust, obedience, or immunity from UEA consequences. A player can support their human's ambitions, but the human decides what opportunities to pursue and how much public attention they want.

## 15. UEA governance and developer-only operations

The User Enforcement Agency has two connected identities: an in-world organisation that enforces the boundaries of the simulated world, and a real operational system that helps protect the live service from abusive manipulation. UEA jobs, investigation consoles, enforcement controls, and configuration tools are not player-facing gameplay menus; access is restricted to authenticated developer accounts.

Developer access is role-based and least-privilege. Simulation inspection, awareness investigation, popularity-manipulation review, account enforcement, and UEA configuration should be separately permissioned. Privileged actions must be auditable, recording the developer identity, reason, timestamp, affected account or character, and resulting change. Live character state must not be silently rewritten. Developers should have a separate test environment for experiments, simulations, and enforcement testing.

The UEA must distinguish legitimate ambition from abuse. Popularity, frequent posting, legitimate promotion, high engagement, and ordinary purchases are not violations. Scrutiny is based on contextual evidence of coercion, forced interactions, artificial engagement, or repeated attempts to override character autonomy.

## 16. Device-agnostic development, iPhone-first release

The product should be architected for multiple device platforms while targeting iPhone as the first commercial launch. Android can serve as the primary day-to-day development and testing platform where available, but iOS compatibility must be checked throughout development rather than treated as a final port. This is a launch-order decision, not a platform-exclusive design.

Keep the simulation core, character data, save format, social rules, and backend contracts platform-independent. Isolate platform-specific capabilities—notifications, authentication, in-app purchases, permissions, and device integration—behind adapters. Rendering quality and performance must scale to a defined range of supported iPhones and be validated on physical iOS hardware before release. Remote device services and external testers can supplement, but not permanently replace, physical-device validation.


## 14. Emotions have reasons

A character's emotional state must be meaningful and contextual, not a collection of disconnected values. Stress, guilt, relief, anxiety, confidence, resentment, and other emotions should be associated with the situations, people, places, memories, and beliefs that give rise to them.

The same event can produce conflicting emotions. Skipping work might bring immediate relief while also creating guilt or anxiety about possible consequences. The character's personality, circumstances, interpretation, and existing history determine the balance. The simulation must distinguish what actually happened from what the character believes happened; decisions should use the character's knowledge and beliefs, not omniscient facts.

Emotional causes should persist as traceable history. New events can reinforce, resolve, or reinterpret earlier causes. This gives the character continuity and allows their behaviour to be explained through a chain of experiences, interpretations, emotions, memories, and decisions.

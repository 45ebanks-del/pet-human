# Pet Human / Alt-Ego

**Working title:** Pet Human. **Alternative title under consideration:** Alt-Ego. The public title is not final; the repository name remains `pet-human` for now.

Pet Human is a character-life simulation about caring for a person who has a life of their own.

You are not the human's controller. You can observe them, build a relationship, and make suggestions or influence their environment, but they retain their own personality, priorities, memories, relationships, and agency. They may ignore you, disagree with you, become independent, or surprise you.

The central challenge is to develop a meaningful relationship while respecting the human's autonomy—and to avoid making them aware that someone is watching from outside their world.

## Design pillars

- **Agency over control:** the human makes their own decisions. Player input is influence, not a command.
- **A life that continues:** characters progress while the app is closed, with events resolved when the simulation catches up.
- **A person, not a meter:** personality, memories, preferences, relationships, and experiences combine to produce behaviour.
- **Consequences:** actions affect trust, affection, resentment, independence, and awareness over time.
- **A strange boundary:** awareness of the player is a separate, risky system. A human who becomes fully aware may attract the attention of the Men in Black.
- **Stories emerge from simulation:** unexpected events and character choices should create anecdotes worth sharing.

## Project status

Early design and prototype stage. The simulation will be developed independently of the presentation layer, while a visual prototype is explored early because character presence and graphical fidelity are central to emotional connection. The current platform direction is iPhone-first, with Android compatibility kept in mind. Unreal Engine 5 is the leading engine candidate, subject to an iPhone performance and rendering prototype.

## Documentation

- [Vision and intent](docs/vision.md)
- [Gameplay systems](docs/gameplay-systems.md)
- [Simulation architecture](docs/simulation-architecture.md)
- [Prototype roadmap](docs/prototype-roadmap.md)

## Visual direction

Visual fidelity is a core part of the experience, not a final polish pass. The human should feel present through expressive facial animation, natural eye contact, body language, believable movement, detailed materials, and a convincing living space. The target is emotional believability rather than polygon count alone.

## Guiding principle

**The player should feel like they are getting to know a person, not operating a machine.**
\n## Gameplay loop structure\n\nThe game has one overarching life-simulation loop supported by smaller, interlocking loops: daily interaction, needs and lifestyle, relationship development, discovery, personalisation, and awareness/consequences. These loops operate at different timescales and should reinforce one another rather than become separate checklists. See [Gameplay systems](docs/gameplay-systems.md) for the detailed breakdown.\n

## Time-sensitive story events

Significant events can create a temporary opportunity for the player to participate. A notification may invite the player into an unfolding situation while there is still time to talk, listen, or offer a suggestion. The human retains the final decision. If the player misses the opportunity, life continues and the player receives a retrospective account. The event system exists to create meaningful participation and curiosity, not to punish absence or manufacture urgency.


## Interior-focused visual direction

The current visual scope is **interiors only**. Rather than building a large open world, the project will concentrate graphical fidelity on detailed, characterful indoor spaces: the human's home, cafés, workplaces, friends' homes, and selected social venues. The first proof is one highly realised apartment and one convincing human. This is a scope and quality strategy, not a commitment to a particular final art style; inZOI is a useful visual reference for realistic character and interior presentation.


## Object affordances and environmental modifiers

Objects are active parts of the simulation, not decorative props. They expose contextual affordances (such as sitting, drinking, cooking, offering, or observing) that characters evaluate as possible actions. Interactions can modify needs, comfort, emotion, preferences, and social opportunities. Objects also have persistent state such as occupancy, condition, contents, ownership, and location. Characters may notice other people's interactions and develop desires or memories in response.

## Shared social world and player-driven stories

The world should feel like a connected social ecosystem, not a collection of isolated NPC routines. Characters form relationships, exchange messages, make plans, post about their experiences, and influence one another. In a later online version, characters belonging to different players can meet and develop relationships through the same authoritative simulation.

Players can discover stories through several imperfect information channels: private messages they are legitimately shown, public social-media activity, in-person observation, and things their human chooses to share. These channels may reveal different perspectives and should not expose every detail of a character's private life. Gossip can be incomplete or mistaken.

The player is an observer and potential influence, not an omniscient administrator. Curiosity and social discovery are core parts of the experience; intrusive interference remains distinct from harmless observation and can contribute to awareness.

## Popularity and public attention

Humans can become popular through genuine social activity, creative work, professional achievements, community participation, and the relationships they build. Popularity creates new opportunities and complications, but it is not a player-controlled score to farm. Recognition, reputation, influence, social reach, and notoriety should be distinguishable. The human's personality and preferences determine whether attention is welcome, stressful, or unwanted.

Attempts to manufacture popularity through coercion, forced interactions, artificial engagement, or repeated manipulation can attract scrutiny from the User Enforcement Agency (UEA). Ordinary posting, legitimate promotion, social success, and spending on appearance or home customisation are not violations. The UEA responds to abusive manipulation, not ambition or fame itself.

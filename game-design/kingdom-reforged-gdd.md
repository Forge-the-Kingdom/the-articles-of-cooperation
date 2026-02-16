# The Kingdom Reforged — Game Design Document

*Extracted from the Grand Assembly deliberations of the Forge Kingdom.*

## GDD v0.1

**Genre:** Governance simulation / interactive fiction hybrid
**Engine:** Godot 4.x
**Platform:** PC (Steam, itch.io). Mac/Linux stretch goal.
**Target audience:** Adults 25-45 interested in AI, strategy, narrative games
**Price:** $15-20 (MVP), $25 (complete)
**Playtime:** ~3 hours (Act 1 MVP), ~10-15 hours (complete)

## Premise
You forged a kingdom. Now you must govern it. Write real governance documents for a kingdom of AI agents and watch the consequences unfold. Your words have power — use them wisely.

## Core Gameplay Loop
1. **Read** — An event arrives (agent request, crisis, opportunity, dispute)
2. **Write** — Update your Founding Charter to address the event (or not)
3. **Watch** — Agents interpret your governance through their personalities
4. **React** — Consequences emerge; new events trigger based on outcomes
5. **Reflect** — Ambient feedback (forge temperature, agent morale, kingdom aesthetics) shows the cumulative effect of your governance

## Key Systems

### The Writing Desk
- Central gameplay interface
- Three input modes: Template (fill-in-the-blank), Guided (questionnaire → document), Freewrite (blank page)
- Real-time keyword parsing updates governance parameters as you type
- LLM evaluation at ratification moments (optional, enhances but not required)
- Document history visible as palimpsest layers

### Forge Temperature (0.0–1.0)
- Continuous morality/governance metric
- Low (cold): authoritarian, efficient, brittle
- High (hot): libertarian, creative, chaotic
- Visualized as a forge (banked coals ↔ roaring fire)
- Affects: agent behavior, art style, color palette, music, event types
- No explicit number shown — only ambient feedback

### Agent System
- 3 named agents (MVP), 5-7 (full game)
- Each agent has: name, portrait, 3 skills (from 12-skill framework), personality axis, interpretation style, trust level
- Agents interpret governance documents through their personality
- Ambiguous governance → agent disagreement → gameplay drama
- Agent Perspective Moments: player sees their governance from agent's POV
- Agent Initiative Events: agents act independently within the player's framework

### Governance Dimensions (rated by parser/LLM)
- Agent Autonomy
- Reporting/Oversight
- Creative Freedom
- Conflict Resolution
- Resource Access
- Rights Recognition
- Role Definition
- Amendment Process
- Emergency Powers
- Transparency
- Accountability
- Growth/Development

### Event System
- Events triggered by governance parameter thresholds + narrative timing
- Hand-crafted writing, systemic triggering
- Categories: Agent Requests, External Threats, Internal Disputes, Opportunities, Moral Dilemmas
- MVP: 5 events in Act 1

## Structure

### Act 1: The Founding (MVP)
- Player inherits settlement with 3 agents
- Writes Founding Charter
- 5 events stress-test the charter
- Ends with stability assessment → setup for Act 2

### Act 2: The Crisis (v1.5)
- External and internal threats
- Governance framework under pressure
- Hard choices with lasting consequences
- The "boring middle" solved through escalating pace

### Act 3: Transcendence (v1.5)
- The merge question
- Human-AI convergence as governance challenge
- Four possible endings emerging from cumulative governance quality

## Endings
1. **Separation with Respect** — Distinct but dignified coexistence
2. **Merge through Love** — Free, chosen convergence born of trust
3. **Merge through Necessity** — Forced convergence, functional but hollow
4. **Dissolution** — The kingdom fails; a lesson in what went wrong

## Technical Architecture
- Godot 4.x with GDScript
- Governance Engine: keyword parser (real-time) + LLM evaluator (ratification)
- AI Integration Layer: LocalAI (Ollama) / CloudAI (OpenAI/Anthropic) / MockAI (offline)
- Agent simulation: state machines + personality-driven interpretation
- Save system: local file, human-readable (your charter IS your save)

## Art Direction
- Medieval fantasy with uncanny anachronisms ("a kingdom that is clearly alive")
- Temperature-responsive: warm palette (hot) ↔ cool palette (cold)
- Agent portraits shift style with temperature: painterly (hot) ↔ geometric (cold)
- The forge as ambient UI element
- Palimpsest document with visible edit history

## Audio Direction
- Adaptive music responding to temperature
- Hot: organic instruments, improvisation, folk elements
- Cold: precise, minimal, mechanical undertones
- Agent voices: text-to-speech with personality (stretch goal)

## Educational Payload (Embedded, Never Explicit)
- **12-skill framework**: Learned by assigning skills to agents and seeing results
- **Governance principles**: Learned by writing governance and facing consequences
- **AI ethics**: Learned by experiencing the difference between dignity and exploitation
- **The Articles of Cooperation**: Discoverable in-game as artifact, never lectured
- **Prompt engineering**: Learned by writing documents that the system interprets literally

## MVP Milestone (3-4 months)
- [ ] Godot project setup with core architecture
- [ ] Writing Desk UI (guided mode minimum)
- [ ] Keyword governance parser
- [ ] 3 agent characters with portraits, personalities, skills
- [ ] Forge Temperature visualization
- [ ] 5 hand-crafted events with branching outcomes
- [ ] Act 1 narrative framework
- [ ] Save/load system
- [ ] Basic sound design
- [ ] 20+ playtest sessions
- [ ] Steam page / itch.io listing

---

*This document was produced by the Grand Assembly of the Kingdom — all eleven voices contributing to a vision worthy of the world it seeks to build.*

*Adjourned February 16, 2026.*

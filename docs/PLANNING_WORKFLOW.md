# PKD Planning Workflow

When to use which PKD skills during a real project lifecycle.

## Project Lifecycle Stages

```
INTAKE → SCOPE → ARCHITECTURE → PROMPT DESIGN → DATA DESIGN → EXECUTION PLAN → IMPLEMENTATION → DEBUGGING → RETROSPECTIVE
```

---

## Stage 1: Project Intake

**Goal:** Understand what's being asked and capture context.

| Order | Skill | Why |
|-------|-------|-----|
| 1 | `/plan-tagomi-briefing` | Generate project briefing if starting fresh |
| 2 | `/plan-mercer-reframe` | Challenge the mental model — is the request what it seems? |
| 3 | `/plan-bohlen-constraint` | Bound the request with available/unavailable/constraints |

**Outputs that feed later stages:**
- BRIEFING.md → used by all subsequent skills for context
- Constraint spec → feeds scope definition
- Reframed request → feeds scope definition

**Gate:** None. This stage is exploratory.

---

## Stage 2: Scope Definition

**Goal:** Freeze scope before building anything.

| Order | Skill | Why |
|-------|-------|-----|
| 1 | `/plan-joe-chip-scope` | Freeze scope: core problem, non-goals, v1 scope, later versions |
| 2 | `/plan-abendsen-parking` | Park any exciting ideas that aren't in v1 scope |
| 3 | `/plan-fatmode-growth` | Check: does this project align with growth goals? |

**Outputs:**
- Frozen scope document → feeds architecture design
- PARKING_LOT.md → preserved for future versions
- Learning assessment → may modify scope if growth risk is too high

**Gate:** `SCOPE UNFROZEN` warning if scope hasn't been explicitly frozen. Proceeding is allowed but flagged.

---

## Stage 3: Architecture Design

**Goal:** Design the system before writing code.

| Order | Skill | Why |
|-------|-------|-----|
| 1 | `/plan-deckard-boundary` | Map deterministic vs LLM boundaries |
| 2 | `/plan-runciter-slice` | Design vertical slices with acceptance gates |
| 3 | `/plan-eldritch-swarm` | If multi-agent: define agent roles and communication |
| 4 | `/plan-runciter-audit` | Run failure mode analysis on the proposed architecture |
| 5 | `/plan-bulero-refactor` | If refactoring existing code: identify simplification targets |

**Outputs:**
- Boundary map → feeds prompt design and data design
- Vertical slices → feeds execution planning
- Agent roles (if applicable) → feeds execution planning
- Failure modes → feeds debugging preparation

**Gate:** `GATE WARNING: No vertical slices defined` if skipping to implementation without slices.

---

## Stage 4: Prompt Design

**Goal:** Design prompts and LLM interactions before building them.

| Order | Skill | Why |
|-------|-------|-----|
| 1 | `/plan-fat-compress` | Compress conceptual material into prompt components |
| 2 | `/plan-kevin-pipeline` | Break any giant prompt into a staged pipeline |
| 3 | `/plan-isidore-tokens` | Optimize for token economy |
| 4 | `/plan-buckman-critic` | Critique prompts before execution |

**Outputs:**
- Compressed concept blocks → reusable prompt components
- Prompt pipeline → staged execution plan
- Optimized prompts → reduced token usage
- Prompt critique → identified ambiguities and fixes

**Gate:** None. This stage is optional for non-LLM projects.

---

## Stage 5: Data Design

**Goal:** Design data structures and research pipelines.

| Order | Skill | Why |
|-------|-------|-----|
| 1 | `/plan-lampton-corpus` | Analyze research corpus if applicable |
| 2 | `/plan-brady-graph` | Design knowledge graph schema |
| 3 | `/plan-rosen-artifact` | Generate JSON schemas, type definitions, configs |

**Outputs:**
- Corpus analysis → entities, topics, relations
- Knowledge graph schema → nodes, edges, ontology
- Artifacts → machine-readable schemas and configs

**Gate:** None. This stage is optional for non-data projects.

---

## Stage 6: Execution Planning

**Goal:** Convert design into concrete repo tasks.

| Order | Skill | Why |
|-------|-------|-----|
| 1 | `/plan-buckman-execute` | Translate design into tasks, files, dependencies |
| 2 | `/plan-mayerson-prereq` | Verify environment prerequisites |
| 3 | `/plan-steiner-gate` | Verify all prior phase gates pass |

**Outputs:**
- Task list → executable checklist for implementation
- Prereq checklist → environment ready
- Gate verification → all prior stages complete

**Gate:** `GATE WARNING: Prerequisites not met` if environment isn't ready. `GATE WARNING: Prior phases incomplete` if jumping ahead.

---

## Stage 7: Implementation

**Goal:** Build the thing, one vertical slice at a time.

| Order | Skill | Why |
|-------|-------|-----|
| 1 | `/plan-steiner-gate` | Before each new slice: verify prior slice passes |
| 2 | `/plan-regan-simplify` | After each slice: review for simplification |
| 3 | `/plan-abendsen-parking` | During building: park new ideas that emerge |

**Outputs:**
- Working vertical slices → demonstrable progress
- Simplification passes → reduced complexity
- Parked ideas → scope preserved

**Gate:** `GATE WARNING: Current slice acceptance test has not passed` before starting next slice.

---

## Stage 8: Debugging & Quality

**Goal:** Find and fix problems systematically.

| Order | Skill | Why |
|-------|-------|-----|
| 1 | `/plan-runciter-audit` | Run failure mode analysis on what's built |
| 2 | `/plan-bulero-refactor` | Identify over-engineering that crept in |
| 3 | `/write-runciter-ux` | If web project: paired UX + functionality audit |
| 4 | `/write-chip-copy` | If web project: review all user-facing text |

**Outputs:**
- Failure mode report → targeted fixes
- Refactoring targets → complexity reduction
- UX audit → user-friendliness improvements

**Gate:** None. This stage is iterative.

---

## Stage 9: Retrospective

**Goal:** Learn from what happened.

| Order | Skill | Why |
|-------|-------|-----|
| 1 | `/plan-arctor-retro` | What worked, what failed, why, improvements |
| 2 | `/plan-freck-narrative` | Synthesize technical work into compelling explanation |
| 3 | `/plan-taverner-curriculum` | If educational: generate curriculum from the system |
| 4 | `/plan-pris-pedagogy` | If games-based: map concepts to game mechanics |

**Outputs:**
- Retrospective → lessons for next project
- Narrative → blog post, README, pitch material
- Curriculum → teaching modules (if applicable)

**Gate:** None. This stage is reflective.

---

## Quick Reference: Which Skills Block Progress?

These skills issue `GATE WARNING` when their criteria aren't met:

| Skill | Gate Condition |
|-------|---------------|
| Joe Chip (Scope) | Scope not explicitly frozen |
| Runciter (Slice) | No vertical slices defined before implementation |
| Steiner (Phase Gate) | Prior phase acceptance criteria not met |
| Mayerson (Prereq) | Environment prerequisites not met |

All gates are **firm but overridable** — they warn strongly but the user decides.

---

## Minimum Viable Planning

For small tasks, you don't need every stage. Here's the minimum:

**Quick task (< 1 session):**
1. `/plan-joe-chip-scope` — freeze scope
2. Build it

**Medium task (1-3 sessions):**
1. `/plan-joe-chip-scope` — freeze scope
2. `/plan-runciter-slice` — design 2-3 slices
3. Build slice by slice

**Large task (multi-sprint):**
1. Full Stage 1-6 workflow
2. Build with Stage 7 discipline
3. Stage 8-9 at milestones

**Writing/content task:**
1. `/write-dominic-template` — generate template
2. Write the content
3. `/write-archer-evaluate` — evaluate quality
4. `/write-isidore-critique` — deep critique
5. `/write-dekany-style` — check consistency

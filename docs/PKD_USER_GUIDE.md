# PKD Skill System — User Guide

## What This Is

A system of 33 Claude Code slash commands organized into two namespaces:
- **PLAN** (26 skills) — Planning, architecture, scope control, and project management
- **WRITE** (7 skills) — Writing evaluation, critique, and website UX/design auditing

Each skill is named after a Philip K. Dick character whose situation in the novel mirrors the skill's function.

## Quick Start

Type `/plan-` or `/write-` in Claude Code and tab-complete to see all available skills.

## When to Use Each Skill

### The 5 Skills You Should Use Every Time

These are the habits that will most improve your engineering workflow:

1. **`/plan-joe-chip-scope`** — Run this FIRST on every new project or feature. It forces you to define what you're building and what you're NOT building. This single skill prevents your most common failure mode: scope explosion.

2. **`/plan-runciter-slice`** — Run this SECOND. It forces a vertical slice architecture where Slice 1 proves the boring foundation works before you touch the exciting parts.

3. **`/plan-deckard-boundary`** — Run this when designing any system that uses AI. It prevents you from using an LLM where a regex would do, and from hardcoding where judgment is needed.

4. **`/plan-abendsen-parking`** — Run this DURING building, every time you think "oh, I should also add..." Park the idea. Keep building what you committed to.

5. **`/plan-steiner-gate`** — Run this BETWEEN phases. It verifies the current slice passes before you start the next one.

### Skills for Specific Situations

**"I have a big idea but don't know where to start"**
1. `/plan-joe-chip-scope` — freeze scope
2. `/plan-bohlen-constraint` — articulate what's available and what isn't
3. `/plan-runciter-slice` — design vertical slices
4. `/plan-buckman-execute` — turn design into task list

**"My prompt is too long / not working"**
1. `/plan-buckman-critic` — score the prompt on 8 dimensions
2. `/plan-kevin-pipeline` — break it into stages
3. `/plan-isidore-tokens` — optimize token economy

**"I have research material to process"**
1. `/plan-lampton-corpus` — analyze the document collection
2. `/plan-brady-graph` — structure into knowledge graph
3. `/plan-fat-compress` — compress concepts into prompt components

**"I need to teach this to someone"**
1. `/plan-taverner-curriculum` — generate learning modules
2. `/plan-pris-pedagogy` — map to game-based teaching
3. `/plan-freck-narrative` — write compelling explanation

**"My project feels too complex"**
1. `/plan-bulero-refactor` — find over-engineering
2. `/plan-regan-simplify` — review code for simplification
3. `/plan-runciter-audit` — identify failure modes

**"I'm building a website"**
1. `/write-runciter-ux` — paired functionality + design audit
2. `/write-chip-copy` — review all user-facing text
3. `/write-rachael-aesthetic` — audit visual design logic

**"I need to write something"**
1. `/write-dominic-template` — generate a template
2. Write the content
3. `/write-archer-evaluate` — score the writing
4. `/write-isidore-critique` — deep critique
5. `/write-dekany-style` — check style consistency

**"The project is done (or stuck)"**
1. `/plan-arctor-retro` — honest retrospective
2. `/plan-fatmode-growth` — what did you learn?
3. `/plan-tagomi-briefing` — generate briefing for future sessions

### Building Better Habits: Trigger Phrases

Train yourself to recognize these moments:

| When you think... | Run this skill |
|-------------------|---------------|
| "Let me also add..." | `/plan-abendsen-parking` |
| "This prompt should handle everything" | `/plan-kevin-pipeline` |
| "I'll just start coding" | `/plan-joe-chip-scope` first |
| "I'll clean this up later" | `/plan-runciter-slice` — build clean from Slice 1 |
| "The AI should be able to figure this out" | `/plan-deckard-boundary` |
| "I'll skip to the fun part" | `/plan-steiner-gate` |
| "This is getting complicated" | `/plan-bulero-refactor` |
| "Why isn't this working?" | `/plan-runciter-audit` |
| "I need to explain this to someone" | `/plan-freck-narrative` |

## The Optimal AI Engineering Workflow

```
PHASE 1: INTAKE (5 min)
  /plan-tagomi-briefing     → generate project context
  /plan-mercer-reframe      → verify mental model
  /plan-bohlen-constraint   → articulate constraints

PHASE 2: SCOPE (10 min)
  /plan-joe-chip-scope      → FREEZE scope ← MOST IMPORTANT
  /plan-abendsen-parking    → park non-v1 ideas
  /plan-fatmode-growth      → check learning alignment

PHASE 3: ARCHITECTURE (15 min)
  /plan-deckard-boundary    → map deterministic vs LLM
  /plan-runciter-slice      → design vertical slices
  /plan-runciter-audit      → failure mode analysis

PHASE 4: PROMPT DESIGN (if applicable)
  /plan-fat-compress        → compress concepts
  /plan-kevin-pipeline      → stage the pipeline
  /plan-isidore-tokens      → optimize tokens
  /plan-buckman-critic      → critique prompts

PHASE 5: EXECUTION
  /plan-buckman-execute     → generate task list
  /plan-mayerson-prereq     → check environment
  Build Slice 1...
  /plan-steiner-gate        → verify before Slice 2
  Build Slice 2...

PHASE 6: QUALITY
  /plan-regan-simplify      → review code
  /write-runciter-ux        → audit UX (web projects)
  /write-chip-copy          → audit microcopy

PHASE 7: RETROSPECTIVE
  /plan-arctor-retro        → what worked, what didn't
  /plan-freck-narrative     → explain what you built
```

## How to Build This Into Your System Prompt

Add the following to your project's `CLAUDE.md` file (or create one). This makes Claude aware of the workflow at the start of every session:

```markdown
## Planning Discipline

Before building anything, follow the PKD Planning Protocol:

1. SCOPE FIRST: Run /plan-joe-chip-scope before writing code. Do not skip this.
2. SLICE SECOND: Run /plan-runciter-slice to define vertical slices.
3. BOUNDARIES: Run /plan-deckard-boundary for any system using AI.
4. PARK IDEAS: When new ideas emerge during building, run /plan-abendsen-parking.
5. GATE CHECK: Run /plan-steiner-gate before starting each new phase.

If the user starts building without scoping, remind them:
"SCOPE WARNING: No scope has been frozen. Run /plan-joe-chip-scope first?"

If the user tries to skip to an exciting later slice, remind them:
"GATE WARNING: Current slice acceptance test hasn't passed yet."

Available PKD planning skills: /plan-joe-chip-scope, /plan-runciter-slice,
/plan-deckard-boundary, /plan-abendsen-parking, /plan-steiner-gate,
/plan-buckman-execute, /plan-runciter-audit, /plan-buckman-critic,
/plan-kevin-pipeline, /plan-isidore-tokens, /plan-fat-compress,
/plan-mercer-reframe, /plan-bohlen-constraint, /plan-tagomi-briefing,
/plan-arctor-retro, /plan-fatmode-growth, /plan-bulero-refactor,
/plan-regan-simplify, /plan-rosen-artifact, /plan-eldritch-swarm,
/plan-lampton-corpus, /plan-brady-graph, /plan-taverner-curriculum,
/plan-pris-pedagogy, /plan-freck-narrative, /plan-mayerson-prereq

Available WRITE skills: /write-dominic-template, /write-archer-evaluate,
/write-isidore-critique, /write-dekany-style, /write-runciter-ux,
/write-chip-copy, /write-rachael-aesthetic

Full documentation: C:\Dev\docs\PKD_SKILL_REGISTRY.md
```

## Tips for Getting the Most From the System

1. **Joe Chip is your most important skill.** If you only use one, use this one. Scope freezing prevents the majority of project failures.

2. **Abendsen is your safety valve.** Ideas aren't rejected — they're parked. This lets you be creative without derailing the current build.

3. **Runciter (slice) prevents horizontal building.** Your projects fail when you build all of layer 1 before any of layer 2. Vertical slices force end-to-end proof at every step.

4. **Steiner is your conscience.** He asks: "Did the current thing actually work before you moved on?" Most of the time, the answer is "I didn't check."

5. **Deckard saves you from LLM misuse.** Not everything needs AI. Deckard tells you what should be a regex and what should be a prompt.

6. **The WRITE skills work best in pairs.** Run `/write-runciter-ux` for the big picture, then `/write-chip-copy` for the details.

7. **Arctor retrospectives are most valuable when you're frustrated.** That's when the real patterns emerge.

# UbikTrainings

A Philip K. Dick-themed planning and workflow skill system for [Claude Code](https://claude.ai/claude-code). 33 slash commands that enforce engineering discipline while preserving creative ambition.

**[Vanilla Guide (HTML)](https://t3dy.github.io/UbikTrainings/docs/pkd-user-guide.html)** | [Full Registry](docs/PKD_SKILL_REGISTRY.md) | [Workflow Map](docs/PLANNING_WORKFLOW.md) | [User Guide (Markdown)](docs/PKD_USER_GUIDE.md)

---

## What This Is

A reusable skill system for Claude Code that maps 33 planning, writing, and auditing disciplines to Philip K. Dick character codenames. Each character's situation in the novel mirrors the skill's function:

- **Joe Chip** (Ubik) keeps the door from opening until you pay with a scope definition
- **Rick Deckard** (Do Androids Dream) distinguishes deterministic tasks from probabilistic ones
- **Hawthorne Abendsen** (Man in the High Castle) safely parks speculative ideas without disrupting the current project
- **Bob Arctor** (A Scanner Darkly) investigates his own past project decisions

## Skills

### PLAN (26 skills)

| Command | PKD Character | Function |
|---------|--------------|----------|
| `/plan-joe-chip-scope` | Joe Chip | Freeze project scope before building |
| `/plan-runciter-slice` | Glen Runciter | Design vertical slices with acceptance gates |
| `/plan-deckard-boundary` | Rick Deckard | Map deterministic vs LLM boundaries |
| `/plan-isidore-tokens` | John Isidore | Optimize token economy |
| `/plan-fat-compress` | Horselover Fat | Compress concepts into prompt components |
| `/plan-kevin-pipeline` | Kevin | Break giant prompts into staged pipelines |
| `/plan-eldritch-swarm` | Palmer Eldritch | Define multi-agent system roles |
| `/plan-buckman-execute` | Felix Buckman | Translate ideas into repo actions |
| `/plan-lampton-corpus` | Eric Lampton | Analyze research document collections |
| `/plan-brady-graph` | Nicholas Brady | Build knowledge graphs |
| `/plan-taverner-curriculum` | Jason Taverner | Generate curriculum from research |
| `/plan-pris-pedagogy` | Pris Stratton | Map concepts to game-based teaching |
| `/plan-runciter-audit` | Runciter (Audit) | Analyze failure modes and anti-patterns |
| `/plan-buckman-critic` | Inspector Buckman | Evaluate and improve prompts |
| `/plan-rosen-artifact` | Rachel Rosen | Generate structured artifacts |
| `/plan-bulero-refactor` | Leo Bulero | Simplify sprawling architectures |
| `/plan-freck-narrative` | Charley Freck | Synthesize technical work into narrative |
| `/plan-arctor-retro` | Bob Arctor | Run project retrospectives |
| `/plan-abendsen-parking` | Hawthorne Abendsen | Park ideas without expanding scope |
| `/plan-fatmode-growth` | PKD (Fat Mode) | Align projects with growth goals |
| `/plan-bohlen-constraint` | Jack Bohlen | Articulate constraints on vague requests |
| `/plan-mercer-reframe` | Wilbur Mercer | Challenge mental models |
| `/plan-tagomi-briefing` | Mr. Tagomi | Generate project briefings |
| `/plan-steiner-gate` | Manfred Steiner | Verify phase gates before proceeding |
| `/plan-mayerson-prereq` | Barney Mayerson | Check environment prerequisites |
| `/plan-regan-simplify` | Sam Regan | Review code for simplification |

### WRITE (7 skills)

| Command | PKD Character | Function |
|---------|--------------|----------|
| `/write-dominic-template` | Mary Anne Dominic | Generate writing templates |
| `/write-archer-evaluate` | Fred/Bob Arctor | Evaluate writing quality |
| `/write-isidore-critique` | Jack Isidore | Deep writing critique |
| `/write-dekany-style` | Leo Dekany | Check style consistency |
| `/write-runciter-ux` | Runciter (UX) | Paired website functionality + design audit |
| `/write-chip-copy` | Joe Chip (UX) | Review microcopy and UI text |
| `/write-rachael-aesthetic` | Rachael Rosen | Audit visual design logic |

## Installation

### Global install (all projects)

Copy the skill files into your Claude Code commands directory:

```bash
# PLAN skills
cp skills/plan/*.md ~/.claude/commands/

# WRITE skills
cp skills/write/*.md ~/.claude/commands/
```

### Per-project install

Copy only the skills you need into a specific project:

```bash
cp skills/plan/plan-joe-chip-scope.md /path/to/project/.claude/commands/
```

### System prompt integration

Add the planning protocol to your project's `CLAUDE.md`:

```markdown
## Planning Discipline

Before building anything, follow the PKD Planning Protocol:

1. SCOPE FIRST: Run /plan-joe-chip-scope before writing code.
2. SLICE SECOND: Run /plan-runciter-slice to define vertical slices.
3. BOUNDARIES: Run /plan-deckard-boundary for any system using AI.
4. PARK IDEAS: When new ideas emerge, run /plan-abendsen-parking.
5. GATE CHECK: Run /plan-steiner-gate before starting each new phase.
```

## Documentation

| Document | Purpose |
|----------|---------|
| [PKD Skill Registry](docs/PKD_SKILL_REGISTRY.md) | Canonical list of all 33 skills with character index |
| [Planning Workflow](docs/PLANNING_WORKFLOW.md) | 9-stage lifecycle showing which skills run when |
| [Project Start Checklist](docs/PROJECT_START_PLANNING.md) | Startup checklist for new projects |
| [User Guide](docs/PKD_USER_GUIDE.md) | Tips, trigger phrases, system prompt integration |
| [User Context](docs/CLAUDE_PROJECT_CONTEXT.md) | User profile and calibration notes |
| [Infographic Specs](docs/PKD_INFOGRAPHIC_SPECS.md) | 20 xkcd/Tufte-style panel specifications |

## Repo Structure

```
UbikTrainings/
  README.md
  docs/
    PKD_SKILL_REGISTRY.md       # master skill list
    PLANNING_WORKFLOW.md         # lifecycle stages
    PROJECT_START_PLANNING.md    # startup checklist
    CLAUDE_PROJECT_CONTEXT.md    # user profile
    PKD_USER_GUIDE.md            # tips and workflow
    PKD_INFOGRAPHIC_SPECS.md     # comic panel specs
    pkd-user-guide.html          # vanilla HTML guide
  skills/
    plan/                        # 26 PLAN skill files
      plan-joe-chip-scope.md
      plan-runciter-slice.md
      ...
    write/                       # 7 WRITE skill files
      write-dominic-template.md
      write-runciter-ux.md
      ...
```

---

## How This Project Was Created

This skill system was built in a single Claude Code session using the following process:

### Phase 1: Source Material & Audit

The project began with a strategic document called `GlobalPlanningPKDnameskills.txt` that defined 20 Claude "skills" tailored to a specific working style: heavy conceptual thinking, big systems, lots of documents, multi-project pipelines. Each skill was mapped to a Philip K. Dick character whose novel situation mirrors the skill's function (e.g., Rick Deckard distinguishes humans from androids, so he maps to the skill that distinguishes deterministic tasks from LLM tasks).

Claude Code audited the existing `C:\Dev` workspace and found:
- 11 existing planning commands already installed (`scope-check`, `vertical-slice`, `constraint-first`, etc.)
- 2 PKD-specific skills (`pkdbiostyle`, `pkdquerypataudit`)
- No unified registry or workflow linking them together
- ~14 of 20 PKD skills were unbuilt

### Phase 2: Calibration Questions

4 targeted questions were asked to determine:
1. **Naming pattern** &rarr; `/plan-joe-chip-scope` (PKD name + short descriptor)
2. **Migration strategy** &rarr; Keep existing commands, create new plan-prefixed ones alongside
3. **Gate strictness** &rarr; Firm but overridable (strong warnings, user decides)
4. **Orphan commands** &rarr; Absorb 6 existing commands into PKD system with new character assignments (Jack Bohlen, Wilbur Mercer, Mr. Tagomi, Manfred Steiner, Barney Mayerson, Sam Regan)

### Phase 3: Skill Design & Creation

All 33 skills were designed with consistent structure:
- PKD codename and novel reference
- Purpose statement
- Numbered steps with specific outputs
- Structured output format (tables, code blocks)
- Flag conditions (when to warn the user)
- Whether the skill is diagnostic-only or can modify files

The 20 original PKD skills were enhanced with:
- Detailed step-by-step procedures
- Specific output formats for each skill
- Gate behavior (firm but overridable warnings)
- Integration points with other skills

6 "orphan" existing commands were absorbed:
- `constraint-first` &rarr; Jack Bohlen (Martian Time-Slip)
- `reframe` &rarr; Wilbur Mercer (Do Androids Dream)
- `briefing` &rarr; Mr. Tagomi (Man in the High Castle)
- `phase-gate` &rarr; Manfred Steiner (Martian Time-Slip)
- `prereq-check` &rarr; Barney Mayerson (Three Stigmata)
- `simplify` &rarr; Sam Regan (Three Stigmata)

7 WRITE skills were designed for writing evaluation and website UX auditing, with PKD characters chosen for their literary resonance with each function.

### Phase 4: Documentation

6 documentation files were created:
- **PKD Skill Registry** &mdash; canonical skill list with 29-character index
- **Planning Workflow** &mdash; 9-stage project lifecycle with skill-to-stage mapping
- **Project Start Checklist** &mdash; startup procedure with common trap table
- **User Context** &mdash; working style profile for Claude calibration
- **User Guide** &mdash; tips, trigger phrases, system prompt integration block
- **Infographic Specs** &mdash; 20 panel descriptions for xkcd/Tufte-style visual guide

A `CLAUDE.md` was created at the workspace root so every future Claude Code session automatically loads the PKD planning protocol.

### Phase 5: HTML Guide

A standalone HTML page was created with the full user guide content, styled with a parchment/gold aesthetic (Georgia serif, dark gold accents, card layouts for situation guides, highlighted top-5 skills, green tip callouts, responsive design).

### Tools Used

- **Claude Code** (Claude Opus 4.6) for all design, writing, and file creation
- **Philip K. Dick's novels** for the character-to-function mapping
- **GlobalPlanningPKDnameskills.txt** as the source of truth for skill definitions

### Design Principles

1. **Skills shaped to actual working style** &mdash; compensate for scope explosion and premature building without killing creativity
2. **Firm but overridable gates** &mdash; the system warns strongly but never blocks the user
3. **PKD characters as mnemonics** &mdash; each character's situation makes the skill memorable
4. **Reusable infrastructure** &mdash; skills work globally across all projects
5. **Existing commands preserved** &mdash; old commands untouched, new system layered on top

---

*33 skills. 29 Philip K. Dick characters. 0 scope explosions.*

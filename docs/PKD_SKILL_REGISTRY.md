# PKD Skill Registry

A unified registry of Philip K. Dick-themed Claude Code skills for planning, building, writing, and auditing.

## How to Use

Invoke any skill as a slash command in Claude Code:
```
/plan-joe-chip-scope
/write-archer-evaluate
```

Skills are organized into three namespaces:
- **PLAN-** — Planning, architecture, scope control, and project management
- **WRITE-** — Writing evaluation, critique, templating, and UX/design auditing
- **PKD project-specific** — pkdbiostyle, pkdquerypataudit (existing, unchanged)

## Skill Strictness

All PLAN skills use **firm but overridable** gates:
- They flag issues with strong language ("GATE WARNING", "SCOPE UNFROZEN")
- They do not literally block progress
- The user decides whether to proceed despite warnings

---

## PLAN Skills (26)

### Core Infrastructure & Scope Control

| # | Command | PKD Codename | Purpose | Type |
|---|---------|-------------|---------|------|
| 1 | `/plan-joe-chip-scope` | Joe Chip (Ubik) | Project Scope Freezer — prevent runaway expansion | Planning-only, gate |
| 2 | `/plan-runciter-slice` | Glen Runciter (Ubik) | Vertical Slice Designer — force MVP-first architecture | Planning-only, gate |
| 3 | `/plan-deckard-boundary` | Rick Deckard (Do Androids Dream) | Deterministic vs LLM Boundary Mapper | Planning-only |
| 4 | `/plan-steiner-gate` | Manfred Steiner (Martian Time-Slip) | Phase Gate Verifier — enforce phase discipline | Planning-only, gate |
| 5 | `/plan-mayerson-prereq` | Barney Mayerson (Three Stigmata) | Environment Prerequisites Checker | Planning-only |

### Prompt & Token Engineering

| # | Command | PKD Codename | Purpose | Type |
|---|---------|-------------|---------|------|
| 6 | `/plan-isidore-tokens` | John Isidore (Do Androids Dream) | Token Economy Optimizer — reduce waste | Planning-only |
| 7 | `/plan-fat-compress` | Horselover Fat (VALIS) | Concept Compression Engine — distill ideas into prompts | Planning-only |
| 8 | `/plan-kevin-pipeline` | Kevin (VALIS) | Prompt Pipeline Builder — break giant prompts into stages | Planning-only |
| 9 | `/plan-buckman-critic` | Inspector Buckman (Flow My Tears) | Prompt Critic — evaluate prompts before execution | Planning-only |

### Architecture & Execution

| # | Command | PKD Codename | Purpose | Type |
|---|---------|-------------|---------|------|
| 10 | `/plan-eldritch-swarm` | Palmer Eldritch (Three Stigmata) | Agent Swarm Architect — define multi-agent roles | Planning-only |
| 11 | `/plan-buckman-execute` | Felix Buckman (Flow My Tears) | Execution Planner — translate ideas into repo actions | Planning + build |
| 12 | `/plan-rosen-artifact` | Rachel Rosen (Do Androids Dream) | Artifact Generator — force structured outputs | Planning + build |
| 13 | `/plan-bulero-refactor` | Leo Bulero (Three Stigmata) | Architecture Refactorer — simplify sprawling systems | Planning + build |
| 14 | `/plan-regan-simplify` | Sam Regan (Three Stigmata) | Code Simplification Reviewer | Planning + build |

### Research & Knowledge Systems

| # | Command | PKD Codename | Purpose | Type |
|---|---------|-------------|---------|------|
| 15 | `/plan-lampton-corpus` | Eric Lampton (Radio Free Albemuth) | Research Corpus Analyzer — process document collections | Planning-only |
| 16 | `/plan-brady-graph` | Nicholas Brady | Knowledge Graph Builder — structure scholarly material | Planning + build |
| 17 | `/plan-taverner-curriculum` | Jason Taverner (Flow My Tears) | Curriculum Generator — convert research into teaching | Planning + build |
| 18 | `/plan-pris-pedagogy` | Pris Stratton (Do Androids Dream) | Difficult Games Pedagogy Mapper | Planning-only |

### Analysis & Reflection

| # | Command | PKD Codename | Purpose | Type |
|---|---------|-------------|---------|------|
| 19 | `/plan-runciter-audit` | Glen Runciter (Audit Mode) | Failure Mode Analyzer — anticipate breakdowns | Planning-only |
| 20 | `/plan-arctor-retro` | Bob Arctor (A Scanner Darkly) | Project Retrospective — learn from past mistakes | Planning-only |
| 21 | `/plan-fatmode-growth` | PKD in Fat Mode | Personal Learning Curve Advisor | Planning-only |
| 22 | `/plan-abendsen-parking` | Hawthorne Abendsen (Man in the High Castle) | Idea Parking Lot — store ideas without scope creep | Planning + build |

### Context & Framing

| # | Command | PKD Codename | Purpose | Type |
|---|---------|-------------|---------|------|
| 23 | `/plan-bohlen-constraint` | Jack Bohlen (Martian Time-Slip) | Constraint Articulator — bound vague requests | Planning-only |
| 24 | `/plan-mercer-reframe` | Wilbur Mercer (Do Androids Dream) | Mental Model Challenger | Planning-only |
| 25 | `/plan-tagomi-briefing` | Mr. Tagomi (Man in the High Castle) | Project Briefing Generator | Planning + build |
| 26 | `/plan-freck-narrative` | Charley Freck (A Scanner Darkly) | Narrative Synthesizer — technical → compelling explanation | Planning-only |

---

## WRITE Skills (7)

| # | Command | PKD Codename | Purpose | Type |
|---|---------|-------------|---------|------|
| 1 | `/write-dominic-template` | Mary Anne Dominic (Confessions of a Crap Artist) | Writing Template Builder | Planning + build |
| 2 | `/write-archer-evaluate` | Fred/Bob Arctor (A Scanner Darkly) | Writing Performance Evaluator | Planning-only |
| 3 | `/write-isidore-critique` | Jack Isidore (Confessions of a Crap Artist) | Writing Critique Engine | Planning-only |
| 4 | `/write-dekany-style` | Leo Dekany | Style Consistency Checker | Planning-only |
| 5 | `/write-runciter-ux` | Glen Runciter (UX Mode) | Website UX & Design Auditor — paired functional + aesthetic audit | Planning-only |
| 6 | `/write-chip-copy` | Joe Chip (UX Mode) | Microcopy & UI Text Reviewer | Planning-only |
| 7 | `/write-rachael-aesthetic` | Rachael Rosen (Do Androids Dream) | Visual Design Logic Auditor | Planning-only |

---

## PKD Character Index

Quick reference: which character maps to which skill function.

| Character | Novel | Skill Function | Why This Character |
|-----------|-------|---------------|-------------------|
| Joe Chip | Ubik | Scope Freezer | The repairman keeping systems from collapsing |
| Glen Runciter | Ubik | Vertical Slice / Failure Audit | Authority figure holding reality together |
| Rick Deckard | Do Androids Dream | Boundary Mapper | Distinguishes humans from androids |
| John Isidore | Do Androids Dream | Token Economy | Survives chaos with limited resources |
| Horselover Fat | VALIS | Concept Compression | Making sense of overwhelming insights |
| Kevin | VALIS | Prompt Pipeline | Fat's more grounded counterpart |
| Palmer Eldritch | Three Stigmata | Swarm Architect | Orchestrator manipulating entire realities |
| Felix Buckman | Flow My Tears | Execution Planner | The investigator turning theory into action |
| Inspector Buckman | Flow My Tears | Prompt Critic | The investigator inspecting for flaws |
| Eric Lampton | Radio Free Albemuth | Corpus Analyzer | Enigmatic authority over hidden knowledge |
| Nicholas Brady | — | Knowledge Graph | Navigating complex hidden systems |
| Jason Taverner | Flow My Tears | Curriculum Generator | Reconstructing identity through knowledge |
| Pris Stratton | Do Androids Dream | Games Pedagogy | Disruptive energy and adaptation |
| Rachel Rosen | Do Androids Dream | Artifact Generator | Structured design, controlled environments |
| Leo Bulero | Three Stigmata | Architecture Refactorer | Manager reorganizing corporate reality |
| Charley Freck | A Scanner Darkly | Narrative Synthesizer | Struggling to understand his own situation |
| Bob Arctor | A Scanner Darkly | Retrospective Engine | The man investigating himself |
| Hawthorne Abendsen | Man in the High Castle | Idea Parking Lot | Author of speculative alternatives |
| Philip K. Dick (Fat Mode) | VALIS | Learning Curve Advisor | The meta-level thinker |
| Jack Bohlen | Martian Time-Slip | Constraint Articulator | Repairman who sees through time to reality |
| Wilbur Mercer | Do Androids Dream | Mental Model Challenger | Shared experience that reframes perception |
| Mr. Tagomi | Man in the High Castle | Briefing Generator | Sees across parallel realities |
| Manfred Steiner | Martian Time-Slip | Phase Gate Verifier | The boy who sees the future |
| Barney Mayerson | Three Stigmata | Prerequisites Checker | Precognitive who checks before acting |
| Sam Regan | Three Stigmata | Code Simplification | Colonist focused on practical survival |
| Mary Anne Dominic | Confessions of a Crap Artist | Writing Templates | The writer character |
| Jack Isidore | Confessions of a Crap Artist | Writing Critique | Unreliable narrator forcing scrutiny |
| Leo Dekany | — | Style Consistency | Voice behind multiple identities |
| Rachael Rosen | Do Androids Dream | Visual Design Logic | The perfectly designed being |

---

## Invocation Examples

```
"Run Joe Chip on this project idea."        → /plan-joe-chip-scope
"Run Deckard on the architecture."          → /plan-deckard-boundary
"Run Kevin to break this into stages."      → /plan-kevin-pipeline
"Run Buckman to convert plan to tasks."     → /plan-buckman-execute
"Park this idea with Abendsen."             → /plan-abendsen-parking
"Get Runciter to audit for failure modes."  → /plan-runciter-audit
"Have Arctor run a retrospective."          → /plan-arctor-retro
"Evaluate this writing with Archer."        → /write-archer-evaluate
"Audit the UX with Runciter."              → /write-runciter-ux
```

# Project Start Checklist

Run this checklist at the beginning of every new project or major feature.

## Before Writing Any Code

### 1. Context (5 min)
- [ ] Run `/plan-tagomi-briefing` to generate BRIEFING.md
- [ ] Run `/plan-mercer-reframe` if the request seems ambiguous
- [ ] Run `/plan-bohlen-constraint` to articulate what's available and what isn't

### 2. Scope Lock (10 min)
- [ ] Run `/plan-joe-chip-scope` to freeze scope
- [ ] Confirm: core_problem is ONE sentence
- [ ] Confirm: non_goals list exists and is non-empty
- [ ] Confirm: version_1_scope is small enough to build in 1-3 sessions
- [ ] Run `/plan-abendsen-parking` for any exciting ideas that aren't v1
- [ ] Run `/plan-fatmode-growth` to check learning alignment

### 3. Architecture (15 min)
- [ ] Run `/plan-deckard-boundary` to separate deterministic from LLM tasks
- [ ] Run `/plan-runciter-slice` to design vertical slices
- [ ] Slice 1 acceptance test is defined
- [ ] Run `/plan-runciter-audit` for failure mode analysis

### 4. Prerequisites (5 min)
- [ ] Run `/plan-mayerson-prereq` to verify environment
- [ ] All FAIL items resolved before proceeding

## Ready to Build

- [ ] Run `/plan-buckman-execute` to generate task list
- [ ] Start Slice 1
- [ ] After Slice 1 passes: run `/plan-steiner-gate` before Slice 2

## During Building

- New idea? → `/plan-abendsen-parking`
- Getting complex? → `/plan-bulero-refactor` or `/plan-regan-simplify`
- Prompt too big? → `/plan-kevin-pipeline` then `/plan-isidore-tokens`
- Stuck? → `/plan-mercer-reframe` to check your mental model

## After Building

- [ ] Run `/plan-arctor-retro` for retrospective
- [ ] Run `/write-runciter-ux` if it's a web project
- [ ] Run `/plan-freck-narrative` to generate explanation/README

## Common Traps (and which skill prevents them)

| Trap | Symptom | Antidote |
|------|---------|----------|
| Scope explosion | "Let me also add..." | `/plan-joe-chip-scope` |
| Building before architecture | Coding immediately | `/plan-runciter-slice` |
| LLM where regex would do | Using AI for parsing | `/plan-deckard-boundary` |
| Giant prompt syndrome | One prompt doing everything | `/plan-kevin-pipeline` |
| Excitement-driven development | Skipping to the fun parts | `/plan-steiner-gate` |
| Idea hoarding | Every idea must be in v1 | `/plan-abendsen-parking` |
| Over-engineering | Config system for one value | `/plan-bulero-refactor` |
| Mental model mismatch | Feature can't work as imagined | `/plan-mercer-reframe` |

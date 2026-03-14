# PKD Skill Infographic Specs

Visual style: xkcd (stick figures, hand-drawn lines, dry wit, minimal color) meets Edward Tufte (high data-ink ratio, no chartjunk, every element earns its place, small multiples).

Each panel: one PKD character embodying their skill function. The character's situation in the novel IS the visual metaphor for what the skill does.

Generate with: DALL-E, Midjourney, or similar. Use prompt below per panel.

---

## Panel 1: Joe Chip — Scope Freezer

**Scene:** Stick-figure Joe Chip stands in front of a door that won't open (reference: in Ubik, doors demand payment to open). The door is labeled "PROJECT START." A coin slot on the door reads "INSERT SCOPE DEFINITION." Behind Joe, a massive sprawling mind-map fills the background, with arrows going everywhere and labels like "also add dark mode," "what about mobile," "and a podcast." Joe holds a single coin labeled "V1."

**Caption:** "The door won't open until you pay with a scope definition. Joe has exactly one coin."

**Tufte element:** Small sparkline in corner showing "project scope over time" — a flat line that suddenly explodes upward. Arrow pointing to explosion: "this is where you are."

---

## Panel 2: Glen Runciter — Vertical Slice Designer

**Scene:** Stick-figure Runciter stands in a room where reality is degrading (reference: Ubik's reality decay). Half the room is detailed and solid (labeled "Slice 1: working pipeline"). The other half is sketchy and dissolving (labeled "Slice 4: beautiful dashboard"). Runciter holds a spray can labeled "UBIK" (the stabilizing substance) pointed at Slice 1.

**Caption:** "Reality holds together where you build foundations first. Everything else is half-life decay."

**Tufte element:** Timeline showing project phases. Solid bars for completed slices, dotted bars for planned. Annotation: "you are here" at slice 1.

---

## Panel 3: Rick Deckard — Boundary Mapper

**Scene:** Deckard administers the Voigt-Kampff test to a function. The function sits across the desk. Deckard's machine has two output needles: "DETERMINISTIC" and "PROBABILISTIC." The function being tested is `parseJSON()` and the needle is firmly on DETERMINISTIC. In the waiting room behind glass, `generateSummary()` waits nervously — its needle will clearly be PROBABILISTIC.

**Caption:** "The Voigt-Kampff test for code: does this function need judgment, or just instructions?"

**Tufte element:** 2x2 matrix. Axes: "Needs judgment" (yes/no) vs "Currently using LLM" (yes/no). Quadrants labeled: "Correct" (top-left, bottom-right), "Waste" (bottom-left: LLM doing regex work), "Risk" (top-right: hardcoded where judgment needed).

---

## Panel 4: John Isidore — Token Optimizer

**Scene:** Isidore in his crumbling apartment (reference: kipple accumulating everywhere). The kipple is made of tokens — piles of redundant prompt text, repeated instructions, verbose context blocks. Isidore is carefully sorting a small pile into "KEEP" and "KIPPLE" boxes. A counter on the wall reads "TOKENS REMAINING: 847."

**Caption:** "Kipple drives out non-kipple. Unless you sort it, your context window fills with noise."

**Tufte element:** Before/after comparison. Left: bloated prompt (80 lines). Right: compressed prompt (25 lines). Arrow: "Same output, 70% fewer tokens."

---

## Panel 5: Horselover Fat — Concept Compressor

**Scene:** Fat is covered in pink light beams (reference: VALIS pink laser). Each beam carries a massive philosophical concept ("Gnosticism," "Simulation Theory," "Dialectical Materialism"). Fat holds a prism that refracts each beam into small, structured blocks labeled: CONCEPT, EXAMPLE, ARTIFACT, HOOK. The blocks stack neatly into a filing cabinet labeled "REUSABLE PROMPTS."

**Caption:** "The pink light contains everything. The prism makes it usable."

**Tufte element:** Concept compression ratio chart. Input: 2000-word essay. Output: 5 concept blocks at 50 words each. Ratio: 8:1.

---

## Panel 6: Kevin — Pipeline Builder

**Scene:** Kevin sits calmly while Fat (background) rants at enormous length (a single massive speech bubble filling the sky). Kevin has scissors and is cutting Fat's speech bubble into 4 smaller, numbered bubbles: "1. Extract," "2. Map," "3. Generate," "4. Validate." Each small bubble has a neat input/output arrow.

**Caption:** "Fat has one giant idea. Kevin has four manageable steps."

**Tufte element:** Sparkline comparison. One-prompt approach: high variance in output quality. Pipeline approach: each stage more consistent. Annotation: "Variance decreases with decomposition."

---

## Panel 7: Palmer Eldritch — Swarm Architect

**Scene:** Eldritch's distinctive silhouette (mechanical eyes, steel teeth, artificial hand) stands at the center of a web. At each node of the web: a smaller agent figure with a label ("Parser Agent," "Reviewer Agent," "Router Agent"). Lines between them carry tiny labeled packets. Eldritch doesn't do the work — he defines who does what.

**Caption:** "Eldritch doesn't manipulate reality himself. He designs the system that does."

**Tufte element:** Agent communication matrix. Rows and columns are agents. Cells show what artifact passes between them. Empty cells = no communication (clean architecture). Full cells = spaghetti (bad architecture).

---

## Panel 8: Felix Buckman — Execution Planner

**Scene:** Buckman at his police desk, converting a conspiracy-theory board (strings, photos, newspaper clippings — labeled "IDEAS," "CONCEPTS," "ARCHITECTURE NOTES") into a clean, typed police report with numbered action items and checkboxes. The contrast: messy input wall → clean output document.

**Caption:** "Ideas are evidence. Buckman turns evidence into actionable cases."

**Tufte element:** Gantt-style task list. Each task: name, dependencies (arrows), estimated sessions. Clean, minimal, no color except one highlight for "current task."

---

## Panel 9: Eric Lampton — Corpus Analyzer

**Scene:** Lampton in a radio station (Radio Free Albemuth), but instead of broadcasting music, the turntable plays PDFs. The speakers emit structured data: entities, topics, relations. A console shows: "DOCUMENTS PROCESSED: 228. ENTITIES EXTRACTED: 1,847. GAPS DETECTED: 12."

**Caption:** "The signal is in the documents. Lampton tunes the receiver."

**Tufte element:** Small multiples grid showing topic distribution across corpus. Each small chart = one document. Color intensity = topic relevance. Pattern across grid reveals corpus-level themes.

---

## Panel 10: Nicholas Brady — Knowledge Graph Builder

**Scene:** Brady stands in a dark room where glowing nodes and edges float in space. He carefully connects two nodes ("Gnosticism" and "Simulation") with an edge labeled "structural_analogy." Some nodes are bright (well-connected). Some are dim and isolated (orphans). Brady frowns at the orphans.

**Caption:** "Every orphan node is a concept that can't teach you anything yet."

**Tufte element:** Node degree distribution histogram. X: connections per node. Y: count. Annotation on left peak: "These nodes need more edges." Annotation on right tail: "These are your hub concepts."

---

## Panel 11: Jason Taverner — Curriculum Generator

**Scene:** Taverner on his TV show (reference: he's a famous entertainer), but instead of performing, he's arranging lesson cards on a board. The audience watches screens showing "Module 1: Foundations → Module 2: Core Concepts → Module 3: Application." One audience member's screen glows — they've completed the prerequisite.

**Caption:** "You can't teach the ending before the beginning. Even if the ending is more exciting."

**Tufte element:** Prerequisite dependency graph. Clean DAG showing which modules unlock which. One path highlighted: "recommended first-time sequence."

---

## Panel 12: Pris Stratton — Games Pedagogy

**Scene:** Pris demonstrates a backflip (reference: her acrobatic combat). But the backflip IS a lesson: as she flips, annotations appear at each rotation point mapping to learning concepts. Position 1: "Recognize the pattern." Position 2: "Calculate the odds." Position 3: "Commit to the line." Position 4: "Evaluate the result." The floor is a game board.

**Caption:** "The game isn't a metaphor for learning. The game IS the learning."

**Tufte element:** Two parallel timelines. Top: "Draft pick decisions in MTG." Bottom: "Bayesian reasoning steps." Dotted lines connect corresponding steps. They're the same process.

---

## Panel 13: Runciter (Audit Mode) — Failure Analyzer

**Scene:** Runciter's face appears on a coin (reference: Runciter's face appearing on money as reality decays). But this coin is a diagnostic tool — hold it up to a system and it shows: "FAILURE MODE: data pipeline breaks silently. DETECTION: none. IMPACT: high." The coin glows red for high-risk, yellow for medium, green for low.

**Caption:** "If Runciter's face is on your error handling, reality is already decaying."

**Tufte element:** Risk matrix (probability x impact). Each dot = one failure mode. Dots in top-right quadrant (high/high) are labeled. Annotation: "Fix these first."

---

## Panel 14: Inspector Buckman — Prompt Critic

**Scene:** Buckman reads a prompt through a magnifying glass. The magnified text reveals hidden problems: "AMBIGUOUS" stamped over a vague phrase, "MISSING CONSTRAINT" where the prompt assumes something, "SCOPE TANGLE" where two tasks are mashed together. Buckman's notepad shows a cleaner rewrite.

**Caption:** "Every prompt is a crime scene. Buckman finds what's missing."

**Tufte element:** Radar/spider chart with 8 axes (scope clarity, constraints, conciseness, etc.). Two overlaid shapes: original prompt (small, lopsided) and revised prompt (larger, balanced).

---

## Panel 15: Rachel Rosen — Artifact Generator

**Scene:** Rosen in the Rosen Association headquarters, surrounded by perfectly designed androids. But the androids ARE artifacts: one is a JSON schema, one is a TypeScript interface, one is a config file. Each is labeled and structured. Rosen inspects each for defects. One android/artifact has a red tag: "NO SCHEMA DEFINED."

**Caption:** "If it's not machine-readable, it's not really designed."

**Tufte element:** Checklist. Each row: artifact type, exists (yes/no), valid (yes/no), used by (which system). Clean binary display.

---

## Panel 16: Leo Bulero — Architecture Refactorer

**Scene:** Bulero in his corporate office, looking at an org chart that has grown absurdly complex (50 boxes, tangled lines). He holds giant scissors and is cutting it down to 8 clean boxes with straight lines. Cut pieces fall to the floor labeled "AbstractFactoryManagerServiceProvider," "ConfigurableOptionsBuilder," "GenericHelperUtils."

**Caption:** "When the org chart is bigger than the org, it's time for Bulero."

**Tufte element:** Before/after file tree. Left: 47 files, 12 directories. Right: 18 files, 4 directories. Arrow: "Same functionality."

---

## Panel 17: Charley Freck — Narrative Synthesizer

**Scene:** Freck trying to read his own suicide note (reference: A Scanner Darkly), but the note is a technical architecture doc. He's rewriting it on a napkin as a story: "Once there was a system that ate documents and turned them into knowledge..." The napkin version is shorter and clearer than the original.

**Caption:** "If you can't explain it on a napkin, you don't understand it yet."

**Tufte element:** Word count comparison. Technical doc: 3,000 words. Narrative version: 200 words. Comprehension test score: both 85%. Annotation: "Same understanding, 15x shorter."

---

## Panel 18: Bob Arctor — Retrospective Engine

**Scene:** Arctor watches himself on a surveillance screen (reference: he's surveilling himself). The screen shows his past project decisions. He takes notes: "WORKED: vertical slices. FAILED: skipping to UI. ROOT CAUSE: excitement, not laziness." A second Arctor argues from the screen: "But the UI was the fun part!"

**Caption:** "You can't investigate yourself honestly. But you have to try."

**Tufte element:** Two-column before/after comparison across 5 projects. Left: "What I planned." Right: "What actually happened." Drift arrows between them. Pattern annotation: "Same drift in 4/5 projects."

---

## Panel 19: Hawthorne Abendsen — Idea Parking Lot

**Scene:** Abendsen in his house (reference: the author of The Grasshopper Lies Heavy, living in fear). But instead of fear, he's peacefully filing books on shelves. Each book is an idea: "Card Art Replacement," "Podcast Feature," "Mobile App." The books are safe on the shelf. On his desk: one single open book labeled "CURRENT PROJECT." A sign on the wall: "ONE BOOK OPEN AT A TIME."

**Caption:** "The ideas are safe. They're not going anywhere. Now focus."

**Tufte element:** Timeline. Ideas parked (shelf icon) vs ideas in active scope (desk icon). Projects that parked ideas: higher completion rate. Projects that didn't: lower completion rate.

---

## Panel 20: PKD (Fat Mode) — Learning Curve Advisor

**Scene:** Split-panel. Left: Philip K. Dick writing at his desk. Right: Horselover Fat in a mental institution. They're the same person (reference: VALIS). Dick writes "PROJECT PLAN" and Fat reads "LEARNING PLAN." Between them, a Venn diagram shows overlap: "The project teaches you what you need. The learning enables what you build."

**Caption:** "Fat asks: what are you learning? Dick asks: what are you building? They're the same question."

**Tufte element:** Skills radar chart. Current skills (filled polygon) vs project requirements (outline polygon). Gap areas highlighted. Arrow from largest gap: "Learn this first."

---

## Layout Notes (for the full poster)

- Arrange as a 4x5 grid of small multiples (Tufte style)
- Each panel same size, same format
- Black and white with one accent color (xkcd blue: #3A7CA5)
- Panel border: hand-drawn wobbly line (xkcd style)
- Title across top: "THE PKD PLANNING COMMITTEE" in hand-drawn lettering
- Subtitle: "20 Philip K. Dick characters. 20 planning disciplines. 0 scope explosions."
- Footer: "Based on GlobalPlanningPKDnameskills.txt — a framework for people who think in ecosystems but need to build in slices."

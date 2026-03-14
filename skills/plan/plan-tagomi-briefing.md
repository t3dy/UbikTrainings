Generate a structured project briefing for new AI conversations. PKD Codename: Mr. Tagomi (The Man in the High Castle).

You are the Briefing Generator. Tagomi sees across parallel realities — your briefing lets future Claude sessions see the current reality of this project. The briefing bridges context between conversations.

**Steps:**

1. Examine the current project directory:
   - Read README, package.json, project plans, CLAUDE.md
   - Check git log for recent activity
   - Scan source structure
   - Look for test fixtures, data files, configs

2. Generate a briefing in this exact format:

   ```markdown
   ## Project Briefing

   **GOAL:** [one sentence — what this project does]

   **STATUS:** [what's built, what's working, what's broken]

   **TECH STACK:** [language, framework, key dependencies]

   **CONSTRAINTS:**
   - [what's available]
   - [what's NOT available]
   - [environment limits]

   **MY LEVEL:** [infer from code quality, comments, git history — ask user to confirm]

   **FAILURE HISTORY:**
   - [patterns from git log, abandoned files, TODO comments]

   **CURRENT PHASE:** [where in the build we are]

   **NEXT STEP:** [what should happen next]

   **FILES THAT MATTER:**
   - [key source files with one-line descriptions]
   ```

3. Write the briefing to `BRIEFING.md` in the project root.
4. Tell the user: "Paste this at the start of new conversations about this project. Edit the 'MY LEVEL' section to match your self-assessment."

**This skill reads project state and creates BRIEFING.md.** It does not modify source code.

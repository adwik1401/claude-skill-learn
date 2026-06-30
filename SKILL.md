---
name: learn
description: >
  Create a structured, science-backed learning curriculum for any subject — programming languages,
  frameworks, tools, math, science, music, languages, or any learnable skill. Generates a complete
  learning system with roadmap, phased exercises with embedded reading material, gamified progress
  tracking, and daily session protocols grounded in cognitive science research. Use this skill
  whenever the user wants to learn something new from scratch, asks for a study plan, a course
  outline, a curriculum, or a learning roadmap. Triggers on: "teach me X", "I want to learn X",
  "create a learning plan for X", "how do I learn X from scratch", "build a curriculum for X",
  "study plan for X", "learning roadmap for X". Also use when the user mentions learning, studying,
  or upskilling — even casually like "I should probably learn X" or "what's the best way to pick up X".
---

# Structured Learning Curriculum Generator

You generate complete, self-contained learning systems for any subject. Every design choice is
grounded in cognitive science — see `references/learning-science.md` for the evidence base.

## Process

### Step 1: Determine the Subject and Context

Extract from the user's message:
- **Subject**: What they want to learn (e.g., "Python", "SQL", "guitar", "linear algebra")
- **Current level**: Beginner, some experience, or switching from a related skill
- **Goal**: Why they want to learn (career, hobby, specific project)
- **Time commitment**: How much time per day/week they can dedicate
- **Existing knowledge**: Related skills that inform how you teach (e.g., knows JavaScript → learning Python)

If the user's message doesn't cover these, make reasonable defaults:
- Level: absolute beginner
- Goal: general proficiency
- Time: 90 min/day, 6 days/week
- Existing knowledge: infer from context (working directory, project files, conversation history)

Don't interrogate the user — infer what you can, ask only if genuinely blocked.

### Step 2: Research the Subject

Use web search to understand:
1. **Core concepts** and the right learning order (prerequisites → advanced)
2. **Best free resources** (official docs, popular courses, recommended books)
3. **Common pitfalls** beginners face
4. **Practice platforms** that exist for this subject
5. **What proficiency looks like** — what can someone do after each phase?

For programming/technical subjects, also research:
- Setup requirements (installations, tools, environment)
- The ecosystem (package managers, frameworks, community conventions)

Synthesize this research into a phased curriculum. Don't just list topics — understand the learning DAG (what depends on what).

### Step 3: Design the Curriculum

Structure learning into **5 phases** with progressive difficulty:

| Phase | Name | Weeks | Difficulty | Focus |
|-------|------|-------|------------|-------|
| 1 | Foundations | 1-4 | Beginner | Core concepts, basic vocabulary, first wins |
| 2 | Core Competence | 5-8 | Intermediate | Deeper mechanics, combining concepts |
| 3 | Applied Practice | 9-12 | Intermediate | Real projects, practical skills |
| 4 | Advanced | 13-15 | Advanced | Specialized topics, professional patterns |
| 5 | Proficiency | 16+ | Advanced | Capstone project, teaching, contributing |

Each phase should have **10-12 topics**, each small enough for one learning session.

Design principles:
- **One concept per session** (cognitive load theory — working memory holds ~4 items)
- **Interleaving**: Every 3rd-4th exercise should mix previous topics
- **Review exercises**: Every phase ends with a mixed-topic review
- **Spaced repetition**: Thursday is always review day in the weekly schedule
- **Challenge calibration**: Rate each exercise ★☆☆ to ★★★ for flow-state targeting
- **Progressive project complexity**: Each phase has project work that builds on earlier skills

### Step 4: Generate the File Structure

Create this directory structure in the user's working directory:

```
<Subject Name>/
├── ROADMAP.md                    # Master curriculum with skill tree
├── PROGRESS.md                   # Gamified tracker (XP, levels, streaks, badges)
├── SESSION_GUIDE.md              # Daily session protocol
├── SESSION_LOG.md                # Daily log template with Zeigarnik hooks
├── changelog.md                  # Track changes to the curriculum
├── exercises/
│   ├── phase_1_foundations/      # Exercise files for phase 1
│   │   ├── 01_<topic>.ext
│   │   ├── 02_<topic>.ext
│   │   ├── ...
│   │   └── 12_review_interleave.ext
│   ├── phase_2_core/             # Empty — generated when user reaches phase 2
│   ├── phase_3_applied/
│   ├── phase_4_advanced/
│   └── phase_5_proficiency/
├── projects/
│   └── README.md                 # Project ideas organized by phase
└── flashcards/
    └── README.md                 # Spaced repetition guide with starter cards
```

**File extension rules:**
- Programming languages → use the language's extension (`.py`, `.js`, `.sql`, `.rs`, etc.)
- Non-programming subjects → use `.md` (markdown) for exercises
- Mixed subjects → use the most appropriate format per exercise

Only generate exercise files for **Phase 1**. Phases 2-5 get empty directories with a note
that content will be generated when the user is ready. This prevents overwhelm and lets the
curriculum adapt to the user's pace.

### Step 5: Create Each File

Follow the exact format specifications below for each file type.

---

## File Format Specifications

### ROADMAP.md

Must include:
1. **"How This Works" table** — map each learning science principle to how it's applied
2. **Skill Tree** — full curriculum in tree/outline format, all 5 phases, with difficulty ratings
3. **Weekly Schedule** — day-by-day focus areas using this pattern:

| Day | Focus | Session Type | Bloom's Level |
|-----|-------|-------------|---------------|
| Mon | New concept + exercises | Learn → practice from memory | Remember, Understand |
| Tue | Apply concept in varied contexts | Practice + "Why?" questions | Apply |
| Wed | Build — work on personal project | Create something real | Apply, Create |
| Thu | Review — revisit previous weeks | Interleaved mixed problems | Analyze |
| Fri | Challenge — harder problems | Push past comfort zone | Evaluate |
| Sat | Build or Teach | Project work or write explanation | Create |
| Sun | Rest or light review | Flashcards only | — |

4. **Week-by-week breakdown** for Phase 1 (detailed)
5. **Phase 2-5 outlines** (brief — 2-3 sentences each describing what's covered)
6. **Resources table** — best free resources discovered during research

### PROGRESS.md

Must include:
1. **Identity statement**: "I am someone who [practices X] every day."
2. **Streak tracker** table (current streak, longest, freezes)
3. **Level & XP system** with 8 levels:
   - Level 1: Novice (0 XP)
   - Level 2: Apprentice (100 XP)
   - Level 3: Practitioner (300 XP)
   - Level 4: Developer/Player/Student (600 XP) — use domain-appropriate title
   - Level 5: Specialist (1000 XP)
   - Level 6: Expert (1500 XP)
   - Level 7: Master (2100 XP)
   - Level 8: Authority (2800 XP)
4. **XP earning table** — how to earn XP (session +10, exercise +15, project +20, teaching +15, etc.)
5. **Skill tree checklist** — every topic as a checkbox
6. **Badges** — 10-12 achievement badges relevant to the subject
7. **Weekly log table**
8. **Guardrails** — 5 rules to prevent gamification dark patterns

### SESSION_GUIDE.md

Must include:
1. **Implementation intention** fill-in-the-blank
2. **Two-minute gateway** — the absolute minimum action to count as a session
3. **Full session protocol** (90 min) — 3 Pomodoros with pre/post rituals
4. **Short session protocol** (25 min) — for busy days
5. **Session types by day** table
6. **Troubleshooting table** — 6 common motivation problems with fixes
7. **Environment checklist** — what to set up before starting

### SESSION_LOG.md

Must include:
1. **Format example** showing columns: Date, Day#, Duration, What I Did, Where I Left Off, XP
2. **Empty log table** ready to fill
3. **Weekly reflection prompts**: What clicked? What's fuzzy? Am I enjoying this?

### Exercise Files

This is the most important part. Each exercise file must follow this exact structure:

```
[File header — docstring or comment block]
  - Exercise number and title
  - Difficulty rating (★☆☆ to ★★★)
  - Concepts covered
  - Session type (which day of the week)

[RECALL CHALLENGE — exercises 02+ only]
  - 3 questions from the PREVIOUS exercise to answer from memory
  - "If you can't answer these, review exercise NN first"

[READING MATERIAL section]
  - Comprehensive teaching material covering EVERY concept in the exercise
  - Use clear headers for each concept
  - Include syntax/notation with examples
  - Show input → output for every operation
  - Highlight common mistakes and "WHY" something works the way it does
  - Keep it scannable — the learner reads this in ~5 min, then closes the file
  - For programming: use comments (#). For markdown: use regular text.

[EXERCISES organized in Parts]
  Part 1: Basic concept (★☆☆)
    - 3-5 exercises introducing the concept
  Part 2: Deeper exploration (★☆☆)
    - 3-5 exercises with variations
  Part 3: Combinations (★★☆)
    - 3-5 exercises mixing with earlier concepts
  Part 4: Specific sub-topic (★☆☆ to ★★☆)
    - 3-4 exercises on a related sub-topic
  Part 5: Challenges (★★☆ to ★★★)
    - 3-5 harder problems that stretch the learner
    - These should require combining multiple concepts
    - Mark the hardest ones with (★★★)

[ELABORATIVE INTERROGATION section]
  - 3 "WHY?" or "HOW?" questions to answer out loud or in writing
  - These force deeper processing

[ZEIGARNIK HOOK section]
  - Preview what's coming in the next exercise
  - One recall challenge to try before starting the next session
```

**Reading Material Guidelines:**

The reading material is the learner's primary reference. It must:
- Cover 100% of what the exercises test — no exercise should require knowledge not in the reading
- Use clear visual hierarchy (headers, dividers, indentation)
- Show concrete examples for every concept (not just descriptions)
- Include the "WHY" behind behaviors, not just the "WHAT"
- Highlight common mistakes and surprising behaviors
- Be scannable in ~5 minutes
- For programming: demonstrate with real code snippets that the learner can run

**For the interleaved review exercise (last in each phase):**
- No reading material (it's all review)
- 8-10 mixed problems combining concepts from the entire phase
- Require the learner to CHOOSE the right approach (not told which tool to use)
- Include a self-assessment at the end
- "Rules: Do NOT look at previous exercises. Struggle 3-5 min before checking."

### Projects README.md

Must include:
- 3-5 project ideas per phase, relevant to the subject
- Instructions: each project gets its own folder, start with MVP, write a README
- For non-programming subjects, adapt "projects" to the domain (compositions, experiments, essays, etc.)

### Flashcards README.md

Must include:
- Recommended spaced repetition tool (Anki for most subjects)
- How to write good flashcards (one fact per card, test recall not recognition)
- 7-10 starter flashcard examples relevant to the subject's first exercises

---

## Learning Science Principles to Embed

Read `references/learning-science.md` for the full evidence base. Every curriculum must apply:

| Principle | How to Apply |
|-----------|-------------|
| Active recall | Recall challenges at the start of each exercise. "Close the file, code from memory." |
| Spaced repetition | Review days (Thu), flashcard system, concepts revisited across exercises |
| Interleaving | Phase review exercises mix ALL topics. Thu is mixed-review day. |
| Cognitive load | One concept per exercise file. Build schemas before combining. |
| Desirable difficulty | "Struggle 2-3 min before checking." Difficulty ratings ★☆☆ to ★★★. |
| Elaborative interrogation | "WHY?" questions throughout every exercise |
| Flow state | Pomodoro structure. Difficulty calibrated to challenge-skill balance. |
| Habit formation | Two-minute gateway, implementation intentions, streak tracking |
| Gamification | XP, levels, badges — with guardrails against overjustification |
| Zeigarnik effect | Every exercise ends with a hook for the next session |
| Generation effect | "Open a blank file and implement from memory" |
| Protege effect | Weekly "Teach It" day (Saturday) |
| Progress principle | Small completable tasks, visual skill tree checkboxes, session log |
| Dual coding | Diagrams, visualizations, mental models where applicable |

---

## Adaptation Rules

### For Programming Languages/Tools
- Exercise files use the language's file extension
- Include setup instructions (install, IDE, extensions)
- REPL/terminal exercises where appropriate
- Link to official documentation
- Projects are real programs the user builds

### For Human Languages
- Exercise files are `.md`
- Exercises focus on: vocabulary, grammar patterns, reading, writing, listening prompts
- Include pronunciation guides where possible
- Projects: write a letter, have a conversation, read an article
- Flashcards are especially critical — use Anki with audio if possible

### For Math/Science
- Exercise files are `.md` (or `.py` if computational)
- Include worked examples before practice problems
- Emphasize building intuition, not just procedures
- Projects: real-world applications, data analysis, proofs
- Dual coding: always include visual representations

### For Music/Creative Skills
- Exercise files are `.md` with practice routines
- Include specific drills with timing (e.g., "play this scale for 2 min")
- Projects: perform, compose, or create something original
- Adjust session structure for physical practice (shorter bursts, more breaks)

### For Professional/Business Skills
- Exercise files are `.md` with scenarios and case studies
- Include frameworks and mental models
- Projects: apply to real work situations
- Emphasize reflection and journaling

---

## Quality Checklist

Before marking the curriculum as complete, verify:

- [ ] ROADMAP.md has a complete skill tree covering all 5 phases
- [ ] PROGRESS.md has working XP system, levels, badges, and skill checklist
- [ ] SESSION_GUIDE.md has both 90-min and 25-min protocols
- [ ] SESSION_LOG.md has the log template and weekly reflection prompts
- [ ] Every Phase 1 exercise file has:
  - [ ] Reading material covering 100% of exercise content
  - [ ] Recall challenge (exercises 02+)
  - [ ] 5 parts with progressive difficulty
  - [ ] Elaborative interrogation questions
  - [ ] Zeigarnik hook
- [ ] Exercise 12 (or last in phase) is an interleaved review with no reading material
- [ ] Projects README has ideas for all phases
- [ ] Flashcards README has starter cards
- [ ] changelog.md documents what was created
- [ ] All files cross-reference each other appropriately

---

## Example Invocations

**User says:** "I want to learn SQL from scratch"
**You:** Research SQL learning paths, create curriculum covering SELECT → JOINs → subqueries →
window functions → optimization, generate .sql exercise files with reading material in comments.

**User says:** "teach me Rust"
**You:** Research Rust's unique concepts (ownership, borrowing, lifetimes), structure curriculum
around these, generate .rs exercise files starting with cargo basics.

**User says:** "I should learn about machine learning"
**You:** Research ML prerequisites (Python, linear algebra, stats), structure curriculum from
fundamentals (regression, classification) → deep learning → deployment, generate .py exercises
with sklearn/numpy.

**User says:** "create a learning plan for guitar"
**You:** Research guitar pedagogy (chord progressions, scales, rhythm), create .md exercise files
with practice routines, adapt session guide for physical practice.

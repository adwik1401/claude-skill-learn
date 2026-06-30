# Learning Science Reference

Condensed evidence base for the `/learn` skill. Every principle here is backed by peer-reviewed
research — citations are in the project wiki at `Learn Python/.claude/wiki/`.

---

## High-Utility Strategies (Dunlosky et al., 2013)

### Active Recall / Testing Effect
**Evidence:** Retrieval practice produces 80% retention after 1 week vs 36% for re-reading
(Roediger & Karpicke, 2006). Meta-analysis of 272 studies confirmed effect size d = 0.50.

**Application:** Every exercise starts with a recall challenge from the previous session.
Learners close the reference material and attempt problems from memory. Only check when stuck.

### Spaced Repetition
**Evidence:** Memory decays exponentially after initial learning (Ebbinghaus, 1885). Reviewing at
expanding intervals (1 day → 3 days → 7 days → 14 days → 30 days) dramatically improves retention.
SM-2 algorithm (Wozniak, 1987) computes optimal intervals.

**Application:** Thursday is always review day. Flashcard system uses spaced intervals. Concepts
from earlier phases reappear naturally in later exercises through interleaving.

---

## Moderate-Utility Strategies

### Elaborative Interrogation
**Evidence:** Asking "why?" and "how?" generates deeper processing and stronger memory connections
(Pressley et al., 1987). Students who explained each step learned more (Chi et al., 1989).

**Application:** Every exercise includes "WHY?" questions. Learners explain concepts aloud or in
writing. "Why does this work this way?" forces deeper encoding.

### Interleaving
**Evidence:** Mixing problem types during practice produces 43% higher scores on delayed tests than
practicing one type at a time (Rohrer & Taylor, 2007). Feels harder but works better.

**Application:** Every phase ends with a mixed-topic review exercise. Thursday sessions mix topics
from multiple weeks. Challenge problems require choosing the right approach, not just applying one.

### Concrete Examples
**Evidence:** Abstract concepts are learned faster when paired with multiple concrete examples
(Rawson et al., 2014). The power comes from seeing the same principle in different contexts.

**Application:** Reading material shows 3-5 concrete examples per concept. Every operation is
demonstrated with input → output, not just described abstractly.

### Dual Coding
**Evidence:** Information encoded in both verbal AND visual formats creates two independent memory
traces (Paivio, 1986). Combining words with visuals improves learning by 89% (Mayer, 2009).

**Application:** Include diagrams, mental models, and visualizations. "Picture a list as a row of
boxes." Use tools like Python Tutor for step-by-step execution visualization.

---

## Attention & Session Design

### Cognitive Load Theory (Sweller, 1988)
Working memory holds ~4 items (Cowan, 2001). Learning fails when cognitive load exceeds capacity.

**Application:** One concept per exercise. Break complex ideas into small chunks. Use worked
examples first, then transition to independent problems. Reduce split attention.

### Pomodoro + Ultradian Rhythms
25-min focused blocks with 5-min breaks maintain attention quality. The brain cycles through
90-min alertness periods (Kleitman, 1960s). Optimal session = 3 Pomodoros (90 min total).

**Application:** Session guide structures learning into 3 × 25-min blocks with breaks. Substantial
15-20 min break between 90-min blocks.

### Flow State (Csikszentmihalyi, 1990)
Flow requires: challenge slightly exceeding skill (~4% beyond comfort), clear goals, immediate
feedback, no interruptions. Takes 10-15 min to enter, 23 min to recover from interruption.

**Application:** Exercises rated ★☆☆ to ★★★ for difficulty calibration. Clear goal per session.
REPL/test runner for immediate feedback. Phone away, notifications off.

### Zeigarnik Effect (Zeigarnik, 1927)
Incomplete tasks stay active in working memory, demanding attention. Making a plan for an unfinished
task eliminates this tension (Masicampo & Baumeister, 2011).

**Application:** Every exercise ends with a "Zeigarnik hook" — what's coming next + a recall
challenge to try before the next session. SESSION_LOG captures "where I left off" each day.

### Deep Work (Newport, 2016)
Distraction-free concentration pushes cognitive limits. "Rhythmic" philosophy: same time daily.
Attention residue from task switching degrades performance (Leroy, 2009).

**Application:** Session guide ritualizes the start. Same time, same place, same first action.
Single-task only. Phone in another room.

---

## Habit Formation

### The Habit Loop (Duhigg, 2012)
Cue → Routine → Reward. Habits are neurological (basal ganglia), distinct from conscious decisions.

### Atomic Habits (Clear, 2018)
Four laws: make it Obvious, Attractive, Easy, Satisfying.
- Identity-based: "I am someone who codes/practices every day" > "I want to learn X"
- Two-minute rule: start with the smallest possible action
- Never miss twice: one missed day is fine, two starts a new pattern
- Habit stacking: "After [existing habit], I will [new habit]"

### Tiny Habits (Fogg, 2019)
Behavior = Motivation × Ability × Prompt. Decrease required ability (make it tiny) rather than
relying on motivation (unreliable). Celebrate immediately — emotions create habits, not repetition.

### Timeline
Habits take 18-254 days, median 66 days (Lally et al., 2010). Not "21 days." Commit to 90 days.
The first 2-3 weeks are hardest. The formation curve is asymptotic — early days matter most.

### Implementation Intentions (Gollwitzer, 1999)
"At [TIME], at [PLACE], I will [ACTION]" → 2-3x more likely to follow through. Pre-deciding
removes in-the-moment deliberation.

**Application:** SESSION_GUIDE has an implementation intention fill-in. Two-minute gateway is the
habit anchor. Streak tracking makes the habit visible. Never-miss-twice rule prevents collapse.

---

## Gamification (Applied Carefully)

### What Works
- **Streaks**: Loss aversion (Kahneman & Tversky, 1979) makes losing a streak hurt 2x more than
  gaining one. Users with 7+ day streaks retain at 2.4x the rate. Keep minimum bar low.
- **XP/Points**: Secondary reinforcement (Skinner). Variable rewards create strongest engagement.
  Make progress visible and quantifiable.
- **Levels & Progression**: Goal gradient effect (Hull, 1932) — people accelerate as they approach
  a goal. Skill trees provide clear path + constrained autonomy.
- **Badges**: Competence feedback (SDT). Mark milestones. Collection instinct.

### What Backfires
- **Overjustification effect** (Lepper et al., 1973): Extrinsic rewards for intrinsically
  enjoyable tasks can REDUCE intrinsic motivation. When rewards stop, behavior drops below baseline.
- **Pointsification**: Slapping badges on boring content doesn't make it good.
- **Anxiety**: Streaks can cause stress. Always offer streak freezes and weekly-goal alternatives.
- **Gaming the system**: Learners optimize for metrics, not learning (Goodhart's Law).

**Application:** Gamification is the garnish, not the meal. Include 5 guardrail rules in PROGRESS.md.
Never sacrifice understanding for streak maintenance. Regularly check: "Am I learning, or
collecting points?"

---

## Depth of Processing & Teaching

### Bloom's Taxonomy (Anderson & Krathwohl, 2001)
Remember → Understand → Apply → Analyze → Evaluate → Create

**Application:** Weekly schedule progresses through Bloom's levels (Mon: Remember, Tue: Apply,
Wed: Create, Thu: Analyze, Fri: Evaluate, Sat: Create).

### Generation Effect (Slamecka & Graf, 1978)
Information you generate yourself is remembered better than information you passively receive.

**Application:** "Close the file and implement from memory." Never copy-paste.

### Protege Effect (Fiorella & Mayer, 2013)
Teaching others forces the deepest processing. Effect size d = 0.55. Even EXPECTING to teach
improves learning (Nestojko et al., 2014).

**Application:** Saturday is "Teach It" day. Write explanations, blog posts, or teach a friend.

### Progress Principle (Amabile & Kramer, 2011)
Small wins are the #1 driver of motivation. Any forward movement counts. Analyzed 12,000+ diary
entries — progress in meaningful work was the top factor.

**Application:** Break learning into tiny completable tasks. Visual progress tracking (checkboxes,
streak calendar). End each session noting what you accomplished.

---

## Self-Determination Theory (Deci & Ryan, 2000)

Three needs for sustainable motivation:
1. **Autonomy**: Choose what to build. Personal projects beat forced exercises.
2. **Competence**: Calibrate difficulty for the flow zone. Track progress to see growth.
3. **Relatedness**: Community, study partner, sharing what you build.

Extrinsic rewards undermine intrinsic motivation (Deci, Koestner & Ryan, 1999).

**Application:** Wednesday and Saturday are project days — learner chooses what to build.
Difficulty ratings help calibrate challenge. Community suggestions in resources.

---

## Anti-Patterns (What NOT to Do)

| Bad Practice | Why It Fails | Alternative |
|-------------|-------------|-------------|
| Binge-watching tutorials | Passive, no retrieval, illusion of competence | Read 5 min, then practice from memory |
| Cramming | Violates spacing | Distribute over days/weeks |
| Copy-pasting examples | No generation effect | Type everything, then modify |
| Multitasking | 40% productivity loss, no flow | Single-task, phone away |
| "I'll practice when motivated" | Motivation is unreliable | Implementation intentions + tiny habits |
| Marathon sessions | Diminishing returns past 90 min | 90-min blocks with real breaks |
| Only easy problems | No desirable difficulty, no flow | Target ★★ difficulty |
| Learning in isolation | Undermines relatedness (SDT) | Find community or study partner |
| Fixed mindset ("I'm not an X person") | Blocks persistence | "I can't do this YET" |
| Outcome-only goals | No system, no identity | "I am someone who practices daily" |

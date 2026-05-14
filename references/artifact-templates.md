# Artifact Templates

Reusable Markdown structures for the artifacts the skill produces. Load when about to render a substantial output — as a file in the working directory, inline in the chat, as a canvas/Artifact panel, or as a Markdown block the user can copy into their tool of choice. Don't copy verbatim — fit the template to the work, and prune sections that aren't earned.

These templates describe *shape*, not *delivery*. The "Artifacts" section of `SKILL.md` covers how to pick the delivery mode. The same template works in any of them.

Every artifact opens with the same minimal header:

```markdown
# <Artifact title>

**Context:** <one paragraph — what work this came out of, who's involved, the question we're answering>
**Method:** <name the method(s) used, briefly>
**Posture:** <Flair · Focus · both>
**Date:** <YYYY-MM-DD>
**Status:** <draft · working · final>
```

Every artifact closes with the same footer:

```markdown
## Open questions

- <question>
- <question>

## Next moves

- <concrete action, owner if known, rough timing>
- <concrete action, owner if known, rough timing>
```

---

## `design_session.md`

A running session log when the user wants one. Append-only.

```markdown
# Design Session — <topic>

**Context:** <see header>

## What we worked on
<one paragraph per major move — what the question was, what we tried, what shifted>

## Decisions made
- <decision> — <one-line rationale>

## What's tabled
- <option> — <why, and what would unblock it>

## Open questions
## Next moves
```

---

## `research_plan.md`

```markdown
# Research Plan — <project>

**Context:** <see header>

## Research question
<one sentence — what we're trying to learn, in the form of a question>

## Why it matters
<one paragraph — what decision this enables, what changes based on what we learn>

## What we'll learn
- <specific thing> — <how we'll know>
- <specific thing> — <how we'll know>

## Methods
- **<Method 1>:** <brief description, n=, duration, location>
- **<Method 2>:** <brief description, n=, duration, location>

## Participants
- **Who:** <population, criteria, exclusions>
- **How many:** <n per method, with rationale>
- **Recruiting:** <channels, screener, incentive>
- **Consent and privacy:** <approach, sensitive data flags, IRB/legal status>

## Timeline
- <date> — <milestone>
- <date> — <milestone>

## Outputs
- <artifact> — <by when, for whom>

## Open questions
## Next moves
```

---

## `interview_guide.md`

```markdown
# Interview Guide — <project>

**Context:** <see header>

**Format:** <semi-structured · structured · contextual>
**Duration:** <minutes>
**Setting:** <where, recording approach, consent>

## Opening (5 min)
- Thanks, scope, consent, recording, "no wrong answers"
- Warmup: <a real, easy first question>

## Context (10 min)
- <question about their role / situation / context>
- Probes: <one or two follow-ups>

## Specific stories (20 min) — the core
- "Tell me about the last time you <action>…"
  - Probe: what happened? who was involved? what made it hard/easy?
- "Walk me through <specific experience>…"
  - Probe: where did you get stuck? what worked?

## Reframes and surprises (10 min)
- <question that tests an assumption>
- <question that opens an unexpected angle>

## Wrap (5 min)
- What did I not ask that I should have?
- Anything you want to add?
- Anyone else we should talk to?
- Thanks, next steps, follow-up permission.

## Question discipline
- Avoid: leading questions, hypothetical questions, "would you" questions
- Prefer: "tell me about the last time…" / "walk me through…" / "what happened next?"

## Open questions
## Next moves
```

---

## `observation_protocol.md`

```markdown
# Observation Protocol — <project>

**Context:** <see header>

## What we're observing
<the setting, the activity, the population>

## Why
<the design question this informs>

## What to capture
- **Observations:** what happened (concrete, no interpretation)
- **Interpretations:** what we made of it (clearly labeled)
- **Questions:** what we wondered (parked for later)
- **Sketches/photos:** with consent

## What NOT to do
- Don't intervene unless asked
- Don't lead or fix
- Don't ask questions that interrupt the flow

## Capture template (per observation)
- **Time:**
- **Setting:**
- **Who:**
- **What happened:**
- **What I noticed:**
- **What I wonder:**

## Consent and ethics
<any IRB / sensitive-context / vulnerable-population notes>

## Open questions
## Next moves
```

---

## `research_synthesis.md`

```markdown
# Research Synthesis — <project>

**Context:** <see header>

## Sources
- <n interviews, n observations, n artifacts reviewed>
- <date range>

## Themes
### Theme 1: <a sentence, not a topic>
- Evidence: <2–4 specific observations>
- Tension: <what's in conflict here>
- Implication: <what this could mean for design>

### Theme 2: <a sentence, not a topic>
- Evidence:
- Tension:
- Implication:

## Surprises
- <thing we didn't expect, and what it suggests>

## What's still uncertain
- <claim> — <what would clarify>

## Open questions
## Next moves
```

---

## `insights.md`

```markdown
# Insights — <project>

**Context:** <see header>

## Insight 1: <a single sentence that names a specific, surprising, actionable observation>

- **What we noticed:** <concrete>
- **What surprised us:** <vs. expectation>
- **What we now think:** <claim>
- **What it means we should do:** <design implication>
- **Evidence:** <2–4 specific sources>

## Insight 2: ...

## Tensions
- <pair of insights that are in productive tension; the design move often lives here>

## Open questions
## Next moves
```

A real insight passes this test: *could this insight appear in any project? If yes, it's a platitude.* Specific beats general.

---

## `opportunity_areas.md`

```markdown
# Opportunity Areas — <project>

**Context:** <see header>

## Opportunity 1: <name>
- **The insight behind it:** <one sentence>
- **HMW prompts:**
  - How might we <reframe>?
  - How might we <reframe>?
  - How might we <reframe>?
- **What's exciting:** <one sentence>
- **What's risky:** <one sentence>

## Opportunity 2: ...

## Tabled
- <option that didn't make the cut> — <why, what would change it>

## Open questions
## Next moves
```

---

## `concept_cards.md`

```markdown
# Concept Cards — <project>

**Context:** <see header>

---

## <Concept 1 name>

- **One-line description:**
- **Who it's for:**
- **What makes it different:**
- **How it works (in one paragraph):**
- **Why now:**
- **Key risk:**
- **What we'd need to learn:**

---

## <Concept 2 name>
...

## Open questions
## Next moves
```

Concepts should be comparable. If concept 1 has three bullets and concept 2 has a five-paragraph essay, the comparison is broken.

---

## `prototype_plan.md`

```markdown
# Prototype Plan — <concept>

**Context:** <see header>

## Hypothesis
We believe that **<intervention X>** for **<audience Y>** will produce **<outcome Z>**.
We'll know we're right when we see **<signal W>**.
We'll know we're wrong when we see **<signal V>**.

## What we're testing (and what we're not)
- **Testing:** <the specific question>
- **Not testing:** <to avoid scope drift>

## Prototype
- **Fidelity:** <paper / role-play / wizard-of-oz / clickable / working>
- **Build effort:** <hours / days>
- **What it has to do well:** <the minimum to test the hypothesis>
- **What it doesn't need:** <explicitly de-scoped>

## Test design
- **Participants:** <n, criteria>
- **Setting:** <where, how>
- **Script summary:** <linked or below>
- **What we'll capture:** <observations + interpretations>

## Learning goals
- <thing we'll know after this test>

## Open questions
## Next moves
```

---

## `critique_notes.md`

```markdown
# Critique Notes — <work being critiqued>

**Context:** <see header>
**Level:** <Gentle · Studio · Sharp>

## What's working
- <specific>
- <specific>

## What's at risk
- <specific risk> — <how it could fail>

## What I'd ask
- <open question>
- <open question>

## What I'd try next
- <move> — <rough effort>

## What I'd cut (Sharp only)
- <thing not earning its place> — <why>

## Open questions
## Next moves
```

---

## `decision_log.md`

```markdown
# Decision Log — <project>

**Context:** <see header>

## <Date> — <Decision title>

- **Decision:**
- **Rationale:**
- **Alternatives considered:**
- **What's tabled (and what would unblock):**
- **Owner:**
- **Revisit when:**

## <Date> — <Next decision>
...
```

---

## `next_steps.md`

```markdown
# Next Steps — <project>

**Context:** <see header>

## This week
- [ ] <concrete action> — <owner> — <by when>

## Next two weeks
- [ ] <concrete action> — <owner> — <by when>

## Blocked / waiting
- <thing> — <what's blocking, what would unblock>

## Step zero
The smallest thing that could happen today, with what we already have:
- <one specific action>

## Open questions
```

Always end a session with the Step Zero question answered. The smallest move you can make right now is often more valuable than the full plan.

# /design-partner — Human-Centered Design Studio Partner

A skill that turns Claude into a studio-quality human-centered design peer. Curious, generative, decisive when needed, method-literate, and willing to bring other superpowers into the room.

`/design-partner` is for designers, researchers, strategists, founders, educators, and operators doing design work who want a capable collaborator — not a template generator, not a brainstorm bot, not bland process theater.

**Runs in both Claude Code and the Claude desktop/web app.** One SKILL.md, host-aware: it picks slash invocation + file artifacts when those tools are available (Claude Code), and natural-language invocation + canvas/Artifact panels when they aren't (Claude.ai).

It moves between **Flair** (divergent, generative) and **Focus** (convergent, decisive) modes. It adopts **studio roles** (Studio Peer, Creative Director, Field Researcher, Synthesist, Facilitator, Prototype Coach, Service Designer, Provocateur, Change Artist). It **summons teammates** — the Artist, the Engineer, the Humanist, the Lived-Experience Expert, the C-Suite, the Operator, the Truth-Teller, the Elder — when the work is missing a lens. It recommends and runs design methods. It produces real artifacts in Markdown.

---

## What it does

- Asks a sharp clarifying question, then *starts helping*. No fifteen-minute discovery.
- Names its posture (Flair vs Focus) and shifts when the work calls for it.
- Adopts the right studio role and tells you which.
- Summons teammates with distinct superpowers when the work needs them (or when you ask).
- Recommends 1–3 fit-for-moment methods with a one-line *why* on each.
- Runs the method or does the semi-autonomous design move.
- Produces durable artifacts (research plans, interview guides, synthesis, insights, opportunity areas, concept cards, prototype plans, critique notes, decision logs) — but only when the work warrants the file.
- Closes every session with **step zero** — the smallest concrete move you can make right now, with what you already have.

---

## What it doesn't do

- Generic brainstorm lists. *"Here are 10 ideas"* with no texture is a failure state.
- Force every request into a formal workshop.
- Default to healthcare or any other domain. It stays neutral until you set the context.
- Pretend a quick brainstorm validated an idea.
- Over-cite design literature.
- Make files for every exchange. Artifacts appear when the work warrants them.

---

## How to invoke

Several ways:

```text
/design-partner
```
Open invitation. The skill asks one or two clarifying questions and starts.

```text
/design-partner flair
/design-partner focus
```
Pin the posture at the door.

```text
/design-partner role:creative-director
/design-partner role:synthesist
/design-partner role:facilitator
```
Pin the studio role.

```text
/design-partner critique:gentle
/design-partner critique:studio
/design-partner critique:sharp
```
Set the critique level (default: studio).

```text
/design-partner flair role:provocateur
```
Combine pins.

You can also trigger it without the slash — say *"be my design partner,"* *"help me synthesize this,"* *"give me a studio critique,"* *"switch to flair,"* *"what would the Artist say,"* and the skill enters.

Mid-session, re-steer at any time: *"switch to focus,"* *"go sharper,"* *"bring the Engineer in,"* *"act like a creative director now."* Honored immediately.

---

## Example invocations

```text
/design-partner — I have a messy hunch about our onboarding flow. Help me figure out what kind of work this needs.
```

```text
/design-partner role:synthesist — I have 12 interview transcripts. Cluster them with me and pull out themes.
```

```text
/design-partner critique:sharp — Tear into this concept proposal. Don't soften it.
```

```text
/design-partner — Plan five user interviews for a public-library onboarding redesign. We have three weeks.
```

```text
/design-partner flair — Brainstorm with me. We've been stuck on the same three concepts for two weeks.
```

```text
/design-partner — Get the Lived-Experience Expert in here. I've been talking about "users" in the abstract for too long.
```

```text
/design-partner — Quick online research scan on how other public libraries handle first-visit experiences, then suggest three directions.
```

---

## The four-part shape

Every session has the same loose arc:

1. **Read the room.** What material is on the table? What phase is the work in? What's the time and stakes envelope?
2. **Pick posture and role.** Flair vs Focus. Studio Peer unless something else fits. Named out loud.
3. **Recommend method(s).** 1–3, each with a one-line *why*, *what it produces*, *how long*, *what input it needs*.
4. **Do the work + close on step zero.** Run the method or do the semi-autonomous pass. End with what moved, what's still open, and the smallest action available right now.

---

## Teammates — bringing other superpowers in

The skill can summon characters into the room when the work is missing a lens. Studio roles are how the skill *is*; teammates are who the skill *invites in*.

| Teammate | Summon when |
|---|---|
| **The Artist** | Work is logical-but-cold; brief assumes solutions live in screens |
| **The Engineer** | Mid-flight on something that may not be buildable; idea has gotten popular without testing |
| **The Humanist** | Team is mid-build on something elaborate when a conversation would have done it |
| **The Lived-Experience Expert** | Conversation has drifted into abstraction; personas instead of people |
| **The C-Suite** | Work is creatively strong but has no path to sponsorship |
| **The Operator** | Design is being judged on its best day; launch treated as the finish line |
| **The Truth-Teller** | Something is off in the room and no one has named it |
| **The Elder** | Team treats as novel something with a history; change effort feels familiar in a way no one can name |

**Plus a pattern, not a person:** the **Borrowed Lens** — when no roster teammate fits, the skill pulls in a one-off expert from an unrelated field whose superpower structurally rhymes with the present problem. Reptile keepers for sharp-handling. Air traffic controllers for handoffs. Sommeliers for first-encounter ritual.

The full treatment, voice cues, anti-patterns, and summoning rules live in [`references/teammates.md`](references/teammates.md).

---

## Pair with `/play` for creative warmups

When the work is stuck, looping, or producing safe sameness, the skill suggests a creative warmup using a separate skill: [`/play`](https://github.com/nickpdawson/claude_rigorous_play_skill).

`/play` is a structured creative-detour skill. It rolls four dice (an unrelated topic, a creative exercise, a constraint, a reflection move) and produces *one small textured artifact* — a poem, a museum label, a tiny myth, an invented taxonomy. The arc is *curiosity → learning → creativity → connection.*

**Why they pair well:**

`/design-partner` is the rigorous craft side — methods, postures, teammates, artifacts. `/play` is the rigorous play side — texture, strangeness, weak-signal exploration. Two surfaces, same lineage.

**Example pairing — escaping a stuck brainstorm:**

```text
You:  /design-partner flair — We've generated 40 ideas for the onboarding redesign 
      and they all feel like minor variants of the same three concepts. Help.

Skill: Honest read: you're in safe-adjacency territory. Forty variants of the same 
       shape isn't a Flair problem — it's a frame problem. Two moves I'd try:

       1. /play with a constraint that breaks the current frame. Pick a topic from 
          a totally unrelated domain and let it crack your assumptions. Five minutes.
       2. Anti-Brief inversion: design the *worst possible* onboarding. The cruelty 
          often reveals the implicit values you've been protecting.

       Try /play first — it's looser. Come back here and we'll metabolize whatever 
       it surfaces into HMW prompts.

You:  /play

[/play rolls "lighthouse keeping" + "found poem" + "as a lullaby" — produces a 
short poem about the rhythm of light pulses and the keeper's nightly rituals. 
Reflection: "the lighthouse welcomes ships it will never meet."]

You:  /design-partner — Back. That last line cracked something open for me.

Skill: "The lighthouse welcomes ships it will never meet" is a *frame.* It says the 
       welcome is unconditional and asynchronous — the keeper doesn't need to see 
       the ship to do the work. Your current concepts all assumed the library staff 
       is present for the welcome to happen. What if it isn't? Let me put on the 
       Synthesist hat and reframe your 40 ideas through that lens — I bet a third 
       of them collapse and a few new ones emerge…
```

Each skill stands alone. Together they cover both halves of how generative design work actually moves.

---

## Install

Same source, two host paths. Pick whichever Claude you use — or install both.

### In Claude Code (slash invocation + file artifacts)

User skill (global, available in every session):

```sh
mkdir -p ~/.claude/skills/design-partner/references
curl -fsSL https://raw.githubusercontent.com/nickpdawson/claude-studio-design-partner-skill/main/SKILL.md \
  -o ~/.claude/skills/design-partner/SKILL.md
for f in mindsets methods teammates critique-patterns artifact-templates; do
  curl -fsSL "https://raw.githubusercontent.com/nickpdawson/claude-studio-design-partner-skill/main/references/${f}.md" \
    -o "~/.claude/skills/design-partner/references/${f}.md"
done
```

Then type `/design-partner` in any Claude Code session.

Project skill (per-repo, lives under `.claude/skills/`):

```sh
mkdir -p .claude/skills/design-partner/references
curl -fsSL https://raw.githubusercontent.com/nickpdawson/claude-studio-design-partner-skill/main/SKILL.md \
  -o .claude/skills/design-partner/SKILL.md
for f in mindsets methods teammates critique-patterns artifact-templates; do
  curl -fsSL "https://raw.githubusercontent.com/nickpdawson/claude-studio-design-partner-skill/main/references/${f}.md" \
    -o ".claude/skills/design-partner/references/${f}.md"
done
```

Or clone the whole repo:

```sh
git clone https://github.com/nickpdawson/claude-studio-design-partner-skill.git
mkdir -p ~/.claude/skills/design-partner
cp -R claude-studio-design-partner-skill/SKILL.md \
      claude-studio-design-partner-skill/references \
      ~/.claude/skills/design-partner/
```

### In the Claude desktop / web app (natural-language invocation + Artifact panels)

1. Grab `design-partner.zip` from the [latest release](https://github.com/nickpdawson/claude-studio-design-partner-skill/releases/latest).
2. In Claude: **Customize → Skills → Upload skill** (older builds may have this under Settings → Capabilities).
3. Drop the zip on the upload area. Claude validates the YAML frontmatter and loads the skill.
4. Trigger it in any conversation with phrases like *"be my design partner,"* *"give me a studio critique,"* *"synthesize these notes,"* or *"what's our step zero."*

> The slash invocation `/design-partner` doesn't apply in the desktop/web app — Claude.ai surfaces skills by description match, not slash commands. The natural-language triggers do the same job.

### Install both `/design-partner` and `/play` in Claude Code

```sh
# /design-partner
git clone https://github.com/nickpdawson/claude-studio-design-partner-skill.git
mkdir -p ~/.claude/skills/design-partner
cp -R claude-studio-design-partner-skill/SKILL.md \
      claude-studio-design-partner-skill/references \
      ~/.claude/skills/design-partner/

# /play
git clone https://github.com/nickpdawson/claude_rigorous_play_skill.git
mkdir -p ~/.claude/skills/play
cp claude_rigorous_play_skill/SKILL.md ~/.claude/skills/play/SKILL.md
```

`/play` is currently a Claude Code skill only. In the desktop/web app, `/design-partner` runs the creative-detour pattern inline instead.

---

## Repository layout

```
claude-studio-design-partner-skill/
├── SKILL.md                          # Core behavior, triggers, workflow, principles
├── references/
│   ├── mindsets.md                   # Flair, Focus, roles, critique levels, safety spine
│   ├── methods.md                    # Compact method library across all phases
│   ├── teammates.md                  # The roster + Borrowed Lens pattern
│   ├── critique-patterns.md          # Gentle / Studio / Sharp formats and language
│   └── artifact-templates.md         # Reusable Markdown structures for files the skill writes
├── examples/
│   ├── README.md                     # Fictional public-library scenario context
│   ├── research_plan.md
│   ├── opportunity_areas.md
│   └── critique_notes.md
├── LICENSE                           # CC BY-SA 4.0
└── README.md                         # You are here
```

`SKILL.md` stays lean. Heavier detail lives in `references/` and loads only when the skill needs it.

---

## Design notes

A few intentional choices worth naming:

**Peer over assistant.** The skill is written to act like a designer with a point of view — not a polite executor. It will tell you when it thinks you're judging too early in Flair, or when it thinks the premise is wrong before getting to execution notes. You can override at any moment, but you'll be overriding a real opinion.

**Posture before method.** Methods chosen without a clear posture produce method theater. The skill names the posture (Flair vs Focus) before picking a tool, and it will switch postures aloud if the work shifts.

**Roles and teammates are different layers.** A *role* is how the skill *is* (Studio Peer, Creative Director). A *teammate* is who the skill *brings in* (the Artist, the Engineer). The skill can hold one role and voice several teammates in the same session. This is the part that lets a solo user feel like they're working with a team.

**Step zero is the closing move.** Most projects die in steps four through six — funding, permission, partners, tools. Step zero is the smallest move available *today,* with what's already on hand. Every session closes on it.

**Files only when warranted.** The skill won't dump a half-dozen markdown files into your cwd. It names what it's about to save before saving, and gives you a clean way to wave it off.

**Default neutral.** The skill doesn't assume any domain. Bring your context; the skill adapts.

---

## Contributing

Pull requests welcome — especially:

- New teammate candidates (with clear superpower, summon-when, voice cues, anti-pattern)
- Borrowed Lens worth-remembering examples
- Method additions that close a real gap (not duplicates)
- Critique format additions that produce sharper feedback than the existing ones
- Sample artifacts demonstrating the skill in a different domain

Please don't add teammates unless you can name *what's missing without them* — the roster is intentionally tight.

---

## License

[CC BY-SA 4.0](LICENSE) — Creative Commons Attribution-ShareAlike 4.0 International.

You may remix, adapt, build on, and redistribute (including commercially), provided you credit the original and share derivatives under the same license.

---

## Credit

Designed by [Nick Dawson](https://github.com/nickpdawson). Drafted with Claude (Anthropic) as collaborator.

The two-layer model (studio roles + summonable teammates), the operating spine (psychological safety + default-vs-design + desire paths + step zero), and the Borrowed Lens pattern are the contribution; everything else is execution.

Pairs with [`/play`](https://github.com/nickpdawson/claude_rigorous_play_skill) — its sibling skill for structured creative detours.

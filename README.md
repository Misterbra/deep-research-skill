# deep-research

```
                    ┌─────────────┐
                    │   SURVEY    │
                    └──────┬──────┘
                           │
                    ┌──────▼──────┐
                    │  AUTO-Q:    │
                    │  Am I sure? ├──── nope ───┐
                    └──────┬──────┘             │
                           │ yes                │
                    ┌──────▼──────┐             │
                    │ FIND GAPS   │             │
                    └──────┬──────┘             │
                           │                    │
                    ┌──────▼──────┐             │
                    │  AUTO-Q:    │             │
                    │  Gap real?  ├──── taken ──┤
                    └──────┬──────┘             │
                           │ open               │
                    ┌──────▼──────┐             │
                    │  PROPOSE    │◄────────────┘
                    └──────┬──────┘
                           │
              ┌────────────▼────────────┐
              │      STRESS TEST        │
              │                         │
              │  THESIS: "This is good" │
              │           │             │
              │           ▼             │
              │  ANTITHESIS: "Kill it"  │
              │           │             │
              │           ▼             │
              │  CRITIQUE THE CRITIQUE  │
              │           │             │
              │           ▼             │
              │  SYNTHESIS: what lives  │
              └────────────┬────────────┘
                           │
                    ┌──────▼──────┐
                    │   DECIDE    │
                    │  or abandon │
                    └─────────────┘
```

**Stop trusting your first answer.**

I kept watching Claude do the same thing over and over: one pass of research, a confident recommendation, and move on. The problem? Half the time, someone had already built it. Or the approach didn't actually work. Or the "gap" was filled two months ago and nobody noticed yet.

So I started pushing back. "Are you sure?" "Check again." "What if you're wrong?" And every single time, the answer changed. Sometimes completely.

This skill is that pushing back, automated. Claude argues with itself so you don't have to.

---

## What actually happens

You give Claude a research topic. Instead of the usual straight line (search → recommend → done), it enters a loop:

**Research** something. Then immediately ask: *"Wait — did I miss something? Is this actually the state of the art?"* Search again. Find a blind spot. Research more.

**Find a gap.** Then ask: *"Has someone filled this gap last month?"* Search with specific terms. Half the time: yes, someone did. Find a different gap.

**Propose an angle.** Then switch sides completely — become an expert whose entire career depends on proving this angle is wrong. Not politely. Genuinely try to kill it. Search for contradicting evidence. Question the assumptions everyone takes for granted.

**Then critique the critique.** Was the attack valid or just contrarian noise? Some attacks reveal real flaws. Others crumble — and that *strengthens* the original idea.

What comes out the other end is battle-tested. Or dead. Both are good outcomes.

---

## In action

I was brainstorming project ideas. Claude was excited about one of them — it looked original, technically cool, good pitch potential. Then the skill kicked in.

```
AUTO-Q correction: I need to correct my initial enthusiasm.

[Idea] is KILLED. Two fatal reasons:
1. Common idea — [competitor] already built the same concept.
   People have probably seen variants of this before.
2. The model can NOT do this reliably —
   ~50-60% accuracy at best. The core of the project rests on sand.
```

It killed my idea. Not gently — with two precise, verified reasons. Then it confirmed a different idea's gap was real ("no direct competitor"), and launched parallel stress tests on the two survivors:

```
Running 2 agents...
  Stress test [Idea A] feasibility · Done
  Stress test [Idea B] feasibility · 18 tool uses
    Web Search: "[competing product] shut down..."
```

18 tool uses just to try to destroy one idea. It searched for competing products, checked if they'd shut down and why, looked for technical blockers. The idea that survived this? I actually trust it.

That's the difference. Without the skill, I would have gone with the first idea — the one that got killed in 10 seconds.

---

## The thing that surprised me

During testing, baseline Claude and v1 (with basic self-questioning) both proposed *descriptive* approaches — "build an atlas of X", "map Y across Z". Fine work. Useful. Incremental.

But when the adversarial dialectic kicked in (v2), Claude questioned something deeper: *"Is describing things even the right approach here?"* That one question flipped the entire recommendation from descriptive to causal. From "let's see what's there" to "let's prove what causes what."

That's not a small difference. That's a completely different direction.

---

## Benchmark

Same topic, three runs. We picked a biomedical question to stress-test it, but the skill works on any domain where you need to find a solid angle in occupied territory.

| | Baseline | + Self-questioning | + Adversarial dialectic |
|---|---|---|---|
| Web searches | 9 | 20 | 19 |
| Angles killed | 0 | 4 | 3 (documented why) |
| Self-corrections | none | yes | yes + dialectic |
| Foundational assumptions challenged | no | no | **yes** |
| Data actually verified | no | named datasets | named + sample sizes (n=66, n=39) |
| Final angle type | descriptive | descriptive | **causal** |

The biggest column isn't the numbers. It's the last row.

---

## What's inside

The skill has four moving parts:

**Auto-questions** — not a checklist. Generated from what was just discovered. Four flavors: contradiction, novelty, feasibility, honesty.

**Adversarial dialectic** — thesis, antithesis, critique of the critique, synthesis. Including challenging 1-2 foundational assumptions per cycle. This is where the real discoveries happen.

**Autonomous execution** — Claude runs the full loop without stopping to ask "should I continue?" every 30 seconds. Status updates between phases, full report at the end.

**Checkpoint & reset** — saves research state to memory. Start a fresh conversation, load the checkpoint, reattack with: *"Given everything we know, what makes this 100x more impactful?"* Fresh eyes on accumulated knowledge.

---

## Install

Personal (all projects):
```
~/.claude/skills/deep-research/SKILL.md
```

Single project:
```
.claude/skills/deep-research/SKILL.md
```

Copy `SKILL.md` into the right folder. It shows up automatically.

---

## When it triggers

Anytime you're digging deep into something — a technical problem, a research question, an engineering challenge, figuring out what's been done and what hasn't. The skill picks up on keywords like: research, gap analysis, feasibility, state of the art, competitive analysis.

Or just tell Claude to use it.

---

## The one rule

```
Never recommend without at least two rounds of self-challenge.
```

If Claude hasn't corrected itself at least once, it hasn't looked hard enough. Real research always has surprises. No surprises = not thorough enough.

---

## License

MIT

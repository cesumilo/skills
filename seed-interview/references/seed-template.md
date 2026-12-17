# Seed Template

Use this structure for the deliverable at the end of a `seed-interview` session. Keep the entire seed under 250 words so a peer can read it in one minute and react to the direction.

## At a Glance Document

```markdown
# [Seed] <Short Title>

## Problem
<2-3 sentences: what breaks today, which downstream consumers or people feel the pain, and why the status quo falls short.>

## At a glance
<1 short paragraph: what we propose to build and how it works on the happy path, without edge cases or infrastructure detail.>

1. <Happy-path step 1: trigger or user action>
2. <Happy-path step 2: system behavior>
3. <Happy-path step 3: result for the user and downstream consumer>

## Shapes considered
- **<Chosen shape> (Recommended):** <one line on how it works and why it wins on friction or simplicity.>
- **<Alternative shape B>:** <one line on the alternative (for example, gating vs. automating, or improving vs. replacing the process) and its trade-off.>
- **<Alternative shape C>:** <one line on the minimal or status-quo option and why it falls short.>

## Feedback wanted
- Are we solving the right problem, or should we change the underlying process instead?
- <1-2 specific questions on the core bet or happy-path experience.>

## Deferred to `design-interview`
- <Bullet list of edge cases, failure modes, or technical questions parked during the session.>
```

## Ready-to-Post Message

Provide a short message the user can copy into Slack or an issue thread:

```markdown
Hey team! Before I flesh out a full RFC for **<topic>**, I'd love a quick gut-check on the seed idea (<link or attached At a glance>):

- **Problem:** <one sentence>
- **At a glance:** <one to two sentences on the happy path>
- **Other shapes considered:** <one sentence comparing the main alternative>

Are we attacking the right problem, and does this direction feel right before I dive into details?
```

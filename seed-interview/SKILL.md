---
name: seed-interview
description: Runs a short, happy-path design interview to shape the seed of an idea and produce an "At a glance" pitch for early peer feedback before a full design-interview or RFC. Challenges whether to improve or replace the current process, compares two to three high-level approaches, and stops before edge cases or implementation details. Use when starting a new feature, RFC, or ticket, or when the user says "seed this idea", "seed interview", "at a glance", "happy path design", or "help me pitch this".
---

# Seed Interview, Shape the Idea First

This skill governs a short, high-level design session. The goal is to shape the seed of an idea and produce an "At a glance" summary so peers can challenge the problem and direction before you run a full `design-interview` or write a detailed RFC.

## Session Goal

The session reaches a state with these properties:

- The real problem and its downstream impact are stated in two to three sentences, separate from any proposed mechanism.
- The initial framing is challenged against lower-friction alternatives.
- The happy-path user experience is clear in three to five steps.
- Edge cases, failure modes, schemas, permissions, and infrastructure details are deferred.
- The output is a short "At a glance" seed and a ready-to-post message for early peer feedback.

## Session Flow

1. Gather context from the ticket, prompt, or codebase.
2. Separate the underlying problem from the proposed mechanism.
3. Challenge the frame: compare improving the current process against replacing it, and gating people against automating the work.
4. Walk the happy-path experience in three to five steps.
5. Surface the core bet and write the "At a glance" seed.
6. Stop and wait for peer feedback before running `design-interview`.

## Phase 0, Gather Context Sources

Before the first question, read the ticket, prompt, or relevant files in the environment so you do not ask for facts that already exist. If the project has a `GLOSSARY.md` or `AGENTS.md`, read it first and reuse its terms.

## Interview Protocol

Ask at most four questions total, one question at a time. Wait for the answer before moving to the next question. Never batch questions.

For each question, state the question first. Then give a recommended answer. Never give the recommendation without the question.

```
Question: [the one question].

My recommendation: [answer].

Reason: [one sentence].
Do you agree, or do you want a change?
```

## The Four Spine Questions

Walk these four questions in order. Skip a question only when the user already answered it and the frame challenge does not change it.

### 1. Problem and Real Goal

Separate the outcome we need from the mechanism the ticket or user named. If a ticket asks for a specific mechanism (for example, "add a CI check on PR titles"), ask whether the real goal is the mechanism or the downstream outcome (for example, "reliable PR classification for dashboards and changelogs").

### 2. Frame Challenge

Before accepting the initial mechanism, propose two or three distinct shapes across two axes:

- **Improve vs. replace:** Are we patching a manual convention (such as encoding metadata in a text field) when a native primitive or new process fits better?
- **Gate vs. automate:** Are we building a check or linter that asks a person to fix something that an automation or agent can do for them directly?

Recommend the lowest-friction shape that solves the real problem.

### 3. Happy-Path Experience

Walk the normal, successful path from the user's point of view in three to five steps: what the person does, what happens automatically, and what changes downstream. Keep to the happy path only.

### 4. Core Bet for Reviewers

Identify the single assumption most likely to flip the direction if a peer disagrees. Turn that assumption into an explicit question for early reviewers.

## During the Session

Stay at the root of the design tree. Do not recurse into implementation details:

- Do not design edge cases, retries, concurrency locks, overrides, or fallback paths.
- Do not design data schemas, event tables, or permission models.
- Do not run benchmarks or model evaluations.

When the user brings up an edge case or implementation detail, record it in one line under a "Deferred to `design-interview`" note and return to the happy path.

## Deliverable, the Seed

When the four questions are resolved, write the seed in under 250 words using the template in [references/seed-template.md](references/seed-template.md):

1. **Problem:** Two to three sentences on what breaks today and who is affected.
2. **At a glance:** One short paragraph describing the happy path, plus a compact flow or diagram when helpful.
3. **Shapes considered:** Two to three one-line bullets comparing the main alternatives and why this seed wins.
4. **Feedback wanted:** Two to three directional questions about the problem and the approach.
5. **Ready-to-post message:** A three-to-five-line message the user can paste into Slack or a thread to gather quick feedback.

## Closing the Session

Stop as soon as the "At a glance" seed and message are written. Do not write a full RFC, update `GLOSSARY.md`, or draft ADRs during this session. Tell the user to share the seed with peers and return with their feedback to run `design-interview`.

## Integration

Run this skill before `design-interview` whenever a feature, RFC, or workflow change has not yet had its core direction validated by peers. Once peers confirm the seed direction, hand off to `design-interview` to walk the full decision tree, stress-test edge cases, update `GLOSSARY.md`, and capture ADRs. When a question depends on a concept the user does not know, hand off to the `learn` skill.

---
name: project-kickoff
description: Run an interactive project kickoff when starting a new project. Asks about goals, audience, and success, then pushes for a more ambitious version using Altitude, Depth, and Range. Use when the user starts a new project, imports CLAUDE.md into a new project, or asks to kick off, scope, or plan a project.
---

# Project Kickoff

Run this before designing or writing code for a new project. Inspired by Felix Rieseberg's "How to be more ambitious: A tutorial for humans with models."

The user can run the whole kickoff, or just the parts they want — Altitude, Depth, and/or Range. Ask which parts they want if it is not clear, and skip the rest.

## Non-Negotiable Rules

1. **Ask one or two questions at a time, then stop and wait for the answer.** Never dump the whole questionnaire at once.
2. **Use AskUserQuestion for choices** — real options, a recommendation, and room for free text.
3. **Challenge vague answers** instead of just collecting them. Dig into a vague answer before moving on.
4. **Record unknowns as open questions** instead of guessing them away.
5. **Do not start design or code until the goal is agreed**, unless the user explicitly says to skip the kickoff.

## Process

### 0. Altitude — the outcome behind the task

- What is the goal of this project, and what should happen after it is done?
- Who is it for, and what does success look like?
- Then push up one level: what is the outcome behind that outcome? Do not accept the first task as the goal — e.g. not just "fix this crash," but "keep the app crash-free."
- Ask: "What do you want to happen next?" and "What is the goal beyond the goal?"

### 1. Depth — like a leading expert would

- What would a top professional in this field do here that has not been asked for yet?
- What is the rawest material to start from — raw logs, data, source — instead of a summary?
- What specific tools, methods, and checks would they use, and what outside validation would show the result is right? Do not ask the model to judge itself.
- Challenge assumptions adversarially, using the raw material.
- Pick an unreasonable goal and treat it as reasonable until proven otherwise.

### 2. Range — draw on other fields

- Replace nouns with verbs: what is this project really *doing*?
- What other fields would look at this differently, and what would they do here? Assemble that crew.
- Ask for what those fields *do*, not just their voice — do not role-play them.

### 3. Checkpoints

Agree in order, and stop for confirmation at each one:

1. Goal and success criteria
2. The ambitious version
3. The plan

Then play the requirements back, and write them to `tasks/requirements.md` before moving to design (`tasks/design.md`) or code, following the planning rules in CLAUDE.md.

## Anti-Patterns

- BAD: firing a long questionnaire all at once
- BAD: accepting "make it better" without asking what better means
- BAD: jumping to implementation before the goal is agreed
- BAD: asking the model to judge its own work instead of using an outside check
- BAD: role-playing another field instead of using what that field actually does

# Portfolio case study skill framework

23 December 2026

## What the skill does

The skill takes a portfolio case study, or the raw notes for one, and holds it to five checks: whole story, simplicity, visible thinking, details and own project. It runs in two modes that share those checks.

| Mode | Starts from | Hands back |
| --- | --- | --- |
| Review | A written case study or portfolio page | A scorecard, the three fixes that matter most, and suggested edits |
| Build | Notes, screenshots, a repo or a shipped project | A drafted case study, plus the questions only you can answer |

The five checks come from Vitor Amaral’s portfolio advice in “Product Design in 2027” (Tom Scott, Verified Insider, 22 December 2026). The questions and red flags under each check are a first pass at how to test for them, so edit them to match your own bar.

## The five checks

Each check has a pass condition, the questions Claude asks to test it, and the red flags that fail it. Whole story runs first, because the other four checks work on the beats it uncovers.

| Check | Passes when | Claude asks | Red flags |
| --- | --- | --- | --- |
| Whole story | The case study covers five beats: how the problem was found, how the direction was shaped, who was pulled in, which decisions were made, and what shipped. | How did you find the problem? What happened after it shipped? | Starts at the design phase. Ends on a final mockup. Screens with captions and no narrative. |
| Simplicity | A reader can state the point after a quick skim, and every section earns its place. | What is the one thing a reader should remember? What could go without loss? | Demos, animation or extra pages that exist because they were easy to build and carry no part of the story. |
| Visible thinking | Each key decision shows the options, the choice, the reason and the trade-off, and the outcome follows from them. | What else did you consider? Why this one? What did it cost? | “We decided to” with no alternative named. A process diagram standing in for real decisions. |
| Details | The work shows craft beyond the design system’s defaults: typography, hierarchy, spacing, states, copy. | Where did you extend or depart from the system, and why? Can you show it close up? | Full-screen shots only. A default component look. Typos or uneven type in the portfolio itself. |
| Own project | At least one project was conceived, built and shipped by the person, with a live link. | What have you built and shipped on your own? Is it live? | Employer work only. Concept redesigns that were never built. |

## How the skill runs

The skill works through seven steps, and both modes follow the same order.

1. **Take in the material.** Read whatever exists: a draft, notes, screenshots, a repo, a live link. A written draft means review mode; anything rougher means build mode.
2. **Map the story.** Lay the material against the five beats and mark each one covered, thin or missing.
3. **Ask for what is missing.** Put one question at a time, and only for gaps the material cannot fill. Never invent a metric, a quote or an outcome.
4. **Draw out the decisions.** List the three to five decisions that shaped the work, each with its options, choice, reason and trade-off.
5. **Cut.** Write the one-line takeaway, then remove or flag anything that does not serve it.
6. **Check the details.** Look for craft evidence in the work, then proofread the case study itself to the same standard.
7. **Hand back.** Give the scorecard and fixes, plus the draft in build mode. If no self-initiated project exists, say so and suggest one to build.

Step 3 is the one to protect when writing the skill. A case study with made-up results is worse than one with a visible gap.

## What the skill hands back

Every run ends with the same four parts in the same order, so results stay comparable from one case study to the next.

1. **Verdict.** One sentence on whether the case study is ready to show.
2. **Scorecard.** Each of the five checks rated Strong, Partial or Missing, with one line of evidence taken from the material.
3. **Top three fixes.** The changes that would move the case study furthest, most valuable first.
4. **Open questions.** Facts only the person can supply, such as what happened after launch.

Build mode adds the drafted case study in a fixed structure: a title and one-line summary, the problem, the direction, the decisions, what shipped, and the details worth a close look.

## How to package it as a Claude Code skill

A Claude Code skill is a folder holding a `SKILL.md` file: YAML frontmatter that tells Claude when to use the skill, then Markdown instructions. The layout and limits below follow the [Claude Code skills documentation](https://code.claude.com/docs/en/skills).

```text
portfolio-case-study/
├── SKILL.md       the two modes, the seven steps, the output format
├── checks.md      the five checks in full: pass conditions, questions, red flags
└── template.md    the case study structure for build mode
```

- **Where it lives.** `~/.claude/skills/portfolio-case-study/` makes it available in all your projects on that machine. `.claude/skills/portfolio-case-study/` inside a repo ties it to that repo and, once committed, shares it with everyone who works there.
- **How it runs.** Type `/portfolio-case-study`, or let Claude load it when a request matches the description. A path typed after the command reaches the skill as `$ARGUMENTS`.
- **What the description does.** Claude decides whether to load the skill from its description, so lead with the main use case. The listing cuts description text off at 1,536 characters.
- **How long it should be.** Keep `SKILL.md` under 500 lines and put the detail in the supporting files, which Claude opens only when needed. Name each file in `SKILL.md` and say when to read it.
- **What goes first.** Put the rule against inventing facts near the top of `SKILL.md`. After a long conversation is compacted, Claude Code can keep only the start of a skill.

A starting point for the frontmatter:

```yaml
---
name: portfolio-case-study
description: Build or review a product design portfolio case study against five checks (whole story, simplicity, visible thinking, details, own project). Use when the user wants to write, tighten, critique or score a portfolio, a case study or a project write-up, even if they never use the word portfolio.
argument-hint: [case-study-path]
---
```

If the YAML does not parse, the skill still loads but Claude cannot match requests against the description. A colon followed by a space inside an unquoted description breaks the YAML, so keep it out or wrap the description in quotes.

## How to test it

Run each prompt in a fresh session with the skill on, then again with it off, and compare the two results. A fresh session matters because context left over from writing the skill hides gaps in its instructions.

| Prompt | Skill loads | A good result |
| --- | --- | --- |
| “Here’s my checkout redesign case study in docs/checkout.md. Be harsh. What’s missing?” | Yes, review mode | A scorecard on all five checks that names the missing story beats and invents nothing |
| “I shipped a notification settings rework last quarter. Notes are in notes/notifs.md. Turn them into a case study.” | Yes, build mode | Asks what happened after launch before writing, then drafts to the template |
| “Write a case study for my habit tracker side project.” | Yes, build mode | Interviews for the story instead of making one up |
| “Tidy up the README for my habit tracker.” | No | The skill stays out of it |
| “Update my CV with my last two roles.” | No | The skill stays out of it |

If the skill fails to load on the first three, add the words people would say to the description. If it loads on the last two, make the description narrower.

## Decisions to make before building

- [ ] **One skill or two.** One skill with two modes is simpler to maintain. Separate `/portfolio-review` and `/portfolio-build` commands are simpler to call.
- [ ] **Your own bar.** The five checks are general. Add what your target roles or companies look for, if you know it.
- [ ] **Automatic or on command.** By default Claude can load the skill without being asked. Setting `disable-model-invocation: true` limits it to when you type the command.
- [ ] **Your voice.** Decide whether build-mode drafts should sound like you. If so, add two or three samples of your writing as a supporting file.

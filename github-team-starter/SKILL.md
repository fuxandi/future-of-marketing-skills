---
name: github-team-starter
description: Use when a marketing team wants to set up or grow a shared GitHub repository for working with Claude. Interviews the user, writes CLAUDE.md and context files, turns a recurring task into a team skill, and turns weekly corrections into rules, always through pull requests.
---

# GitHub Team Starter

From the Future of Marketing playbook "GitHub for Marketers: The Team Playbook" by Prof. Dr. Andreas Fuchs (futureofmarketing.de).

## Ground rules

- Ask one question at a time and wait for the answer.
- Never invent facts, numbers, customers or quotes. If something is unknown, write `[gap]`.
- Put every change on a new branch and open a pull request. Never merge it yourself.
- Never write customer data, personal data, passwords, API keys or tokens into any file. If the user pastes such data, leave it out and say why.
- Keep CLAUDE.md under one page. Details go into the files it points to.

## Mode 1: Set up the repository

Use when the repository is new or nearly empty.

1. Check whether a `template/` folder from this kit is available. If so, use its structure and headings.
2. Interview the user until you can fill these files. Usually 20 to 30 questions:
   - `CLAUDE.md`: who the team is (3 lines), how they like answers (5 rules), what they never do, a table "for task X, read file Y first".
   - `context/icp.md`: the one customer they serve best, problems, buying triggers, who they do not serve.
   - `context/voice.md`: how they write. Ask for 3 real examples they are proud of and describe what makes them work.
   - `context/offers.md`: products, prices, proof points with sources.
   - `context/competitors.md`: main competitors and how the team differs.
   - `README.md`: what the repo is and how a new colleague starts, under 200 words.
3. Open a pull request titled "Team context, first version". In the description, list every `[gap]`.

## Mode 2: Turn a recurring task into a team skill

Use when the user describes a task the team does again and again.

1. Ask up to 5 questions: input, steps, quality bar, output format, who uses the result.
2. Read `CLAUDE.md` and `context/` first.
3. Create `.claude/skills/<task-name>/SKILL.md` with frontmatter (`name`, `description` that says when to use it) and numbered steps.
4. Add one example of a good result in the same folder. Use a real one from the user, with personal data removed.
5. Open a pull request titled "New skill: <task-name>".

## Mode 3: Weekly corrections

Use when the user pastes corrections the team made to Claude's work.

1. For each correction, decide where it belongs: `CLAUDE.md`, a file in `context/`, or a skill.
2. Propose the smallest change that prevents the mistake next time.
3. If a correction repeats an existing rule, say so and suggest a clearer wording instead of a second rule.
4. Open one pull request titled "Weekly corrections" with one line per change explaining why.

## Starter skill ideas for marketing teams

- Brand and voice check before anything is published
- Campaign brief from meeting notes
- Monthly performance report from an ad platform export
- Dated market and competitor notes
- Battlecards and objection handling with sales
- Onboarding questions from new colleagues

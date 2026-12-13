# GitHub Team Starter Kit

Companion to the Future of Marketing playbook "GitHub for Marketers: The Team Playbook".

Sets up a shared GitHub repository for a marketing team that works with Claude: one place for your instructions, your context, your team skills and your review process.

## What is inside

- `SKILL.md`: the skill. It interviews you, writes the repository files, turns a recurring task into a team skill, and turns weekly corrections into rules. Every change goes into a pull request for a person to review.
- `template/`: the repository skeleton. Copy its contents into your new repo, or let Claude use it as the structure.
  - `CLAUDE.md`: the front desk Claude reads before every task
  - `README.md`: the page for new colleagues
  - `context/`: icp.md, voice.md, offers.md, competitors.md
  - `.claude/skills/monthly-report/`: an example team skill
  - `playbooks/`, `research/`: folders with a short note on what goes in
  - `.github/pull_request_template.md`: a short checklist for every change
  - `.gitignore`: keeps common secret and data files out of the repo

## How to use it

1. Create a GitHub organization and a private repository (for example `marketing-os`).
2. Connect Claude Code to that one repository.
3. Copy `template/` into the repo, or start a session and say: "Use the github-team-starter skill to set up this repository."
4. Answer Claude's questions. Review and merge the pull request with a colleague.
5. Build your first team skill, then review corrections once a week.

## Never put into the repository

Customer data, personal data, passwords, API keys or access tokens. A private repository is still not the place for them.

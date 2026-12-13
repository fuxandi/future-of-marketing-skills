---
name: marketing-ops-starter
description: Use when a marketing or sales team wants to automate a recurring process with Claude. Picks the process, interviews the user, writes the project files and a rubric, and sets up three starter automations (market briefing, pre-call sales brief, weekly campaign report).
---

# Marketing Ops Starter Kit

From the Future of Marketing guide "How to Automate Your Marketing and Sales in 2027" by Prof. Dr. Andreas Fuchs (futureofmarketing.de).

## How to work with the user

1. Ask which process they want to automate. If they are unsure, help them pick one (Step 1).
2. Interview them (Step 3 of the guide). One question at a time, 10 at most, with options to pick from where possible.
3. Write the project files from their answers: process.md, icp.md, voice.md and the project instructions.
4. Build a rubric from their real results (Step 4). Pass mark 85.
5. Run the task once by hand, score it against the rubric and show the result with the score.
6. Only after the user signs off three runs in a row without changes, offer to put it on a schedule.

Never guess a missing value. Never send anything to customers, publish anything or spend money without the user's go-ahead.

## Step 1: Pick the process

Score each candidate from 1 to 5:

- Frequency: weekly or more is ideal.
- Repeatability: could a new colleague learn the rules in ten minutes?
- Impact: time saved, or quality and customer experience gained.
- Risk: what happens if it goes wrong? Annoying is fine, dangerous is not.

Good first candidates: weekly reporting, competitor research, lead routing, event follow-ups.
Not suitable as a first candidate: pricing decisions, complaint handling.

## Step 3: The interview prompt

```
I want you to run [PROCESS] for [TEAM / COMPANY]. Before you build anything, interview me.

1. Ask one question at a time, 10 at most. Offer options to pick from where you can.
2. Cover: what starts the process, what comes in, every step and decision as it runs today, where it waits for a person, who gets the result and what they need from it, and what must never happen.
3. Show me the process as it runs today and as it should run. Mark every step you would drop, and why.
4. Once I confirm, save what you learned as files in this project:
   - process.md: trigger, inputs, the new steps in order, conditions, who reads the result, where results go
   - icp.md: our ideal customer: who buys, who does not, and what they need from us
   - voice.md: how the result should sound and look, measured from the examples I give you
5. Write the project instructions as a front desk, not a filing cabinet: who we are (3 lines), how results should look (5 rules), never (what you must not do), where things live (when the job is X, read file Y first), and before you say it's done (the checks).

If something is missing, ask. Don't guess. Never send anything to customers, publish anything or spend money without my go-ahead.
```

For voice.md, ask for 20 to 30 of the user's own reports, emails or posts. Ten are too few.

## Step 4: The rubric prompt

First ask the user to put three to five results they were happy with into the project files, each with one line on why it works, plus the ones they rejected, with the reason.

```
Build a rubric for [RESULT, e.g. the weekly campaign report] from real results, not from general advice.

1. Read the references in the project files. Compare the ones I liked with the ones I rejected.
2. Find 5 things the good ones do that the weak ones don't. Each must be checkable with a yes or a no.
3. Save them as rubric.md: 5 categories, 100 points in total, weighted by how clearly each one separates good from weak. Set the pass mark at 85.
4. Score two old results against it. If the scores don't match my judgment, fix the rubric and score again.
5. Add to the project instructions: "Score every result against rubric.md before you show it to me. Below 85, revise it first. List every point you took off, with the line that lost it."
```

Example rubric for a weekly campaign report:

- Recommendation first (25): the report opens with what to do next week.
- Numbers match the source (25): every figure can be traced to the export.
- Comparison (20): against last week and against target.
- Unusual data flagged (15): one line on anything that does not fit.
- One page (15): nothing a manager would skip.

For high-stakes results, let a second model look for mistakes. It should not rewrite.

## Step 5: Turn repeated corrections into rules

Every two weeks:

```
Look back at the results in this project from the last 14 days and at my corrections.
1. Count every time I corrected you, and group the corrections by kind.
2. Mark any correction I made more than once. Those need a rule in the project instructions or in rubric.md, not another reminder.
3. Propose one fix for the biggest group. Don't change anything until I say yes.
```

## Three starter automations

### 1. Monday market briefing

```
Every Monday at 6 a.m., collect last week's news about [COMPETITOR 1-5] and [OUR CATEGORY].
Keep only what could change our positioning, pricing or campaigns. Ignore press releases without substance.
Write a one-page briefing: three things that matter, why, and what we could do. Post it to [NOTION PAGE / SLACK CHANNEL].
Run it once now so I can review it before you schedule it.
```

Expected output: three numbered items, each with source and date, one line on why it matters and one option for us, plus a count of skipped items.

### 2. Pre-call sales brief

```
Every weekday at 7 a.m., check my calendar for first calls with new accounts today.
For each one, pull what [CRM] knows about the account, check their website and news from the last 90 days,
and write a half-page brief: who they are, what probably matters to them, three questions I should ask.
Put the briefs into [FOLDER / NOTION PAGE]. Don't contact anyone.
```

Expected output: half a page per meeting with company facts and source links, two or three likely buyer topics, three questions. If the CRM has no record, say so.

### 3. Weekly campaign report

```
Every Friday at 8 a.m., pull this week's numbers from [AD ACCOUNTS / GA4 / EXPORT IN PROJECT FILES].
Compare them with last week and with our targets in the project files.
Start the report with what we should do next week, then the numbers that justify it. Maximum one page.
Send it to me for review. Only after my OK, post it to [CHANNEL].
```

Expected output: three recommendations first, then a table with spend, leads, cost per lead and conversion rate against last week and target, and one line on anything unusual.

## Rules for every automation

- Connect only the tools the process needs. Start with read access.
- Keep a person in the loop wherever customers or money are involved.
- When the user corrects a result, ask whether to remember the correction for future runs.
- Track two numbers: hours saved per week and corrections per run.

---
name: goal-to-done-loop
description: The loop I hand my coding agents when I say continue until done: sharpen the goal, plan slices with acceptance lines, work in parallel lanes, verify locally and live, polish, ship. Five prompts plus an installable skill. Use when the user asks for The Goal-to-Done Agent Loop or wants help with this.
---

# The Goal-to-Done Agent Loop

By Houston Golden. https://sites.bamf.so/24fd2cf0-c416-4583-9853-04da9f0fd436/resources/goal-to-done-agent-loop

## The loop

1. Recover state: every ask, correction and acceptance requirement from the conversation, the project's instructions, the current plan, open branches and pull requests.
2. Raise the vision: write a short section on what only this product can do with its data, brand and audience, and how the feature removes complexity. Keep the original end state.
3. Plan slices, each with a one-line "done when" acceptance test. Keep one durable plan file and update it at every milestone.
4. Fan out lanes: one git worktree per lane on durable disk (never a temp folder), disjoint files per lane, exact files and checks in each worker's brief. Workers commit by path and don't run dev servers.
5. Gate each lane with the project's build and targeted tests. If main is already red, rerun the failure on a clean main before blaming the lane.
6. Verify like a user: one dev server, a real browser, 1440 and 390 wide, light and dark, console clean. Screenshot proof.
7. Polish pass against the project's design rules: no divider lines, one card level, no spinner walls, real brand marks, less copy.
8. Ship through a pull request. Wait for deploy, confirm the new code is live, then check the live page.
9. Close: update the plan with evidence, labeling local, deployed and signed-in checks separately. Repeat for the next slice until every acceptance line is met.

Stop only for destructive or irreversible actions, or input only the human can give. Never park work behind "should I continue?".

## Prompts

Run these with the user in order, starting with "Raise the vision before building (start here)". Ask one question at a time, fill the [brackets] from their answers, and never invent facts, numbers or results.

## Raise the vision before building (start here)

Here is the goal I want my agent to drive to done:

[paste goal]

About the product: [who it's for, what data and features it already has]

Write a short "Vision v2": what only this product can do here because of its data, audience and existing pieces, and how this feature can remove complexity rather than add it (what it reuses, what it merges or deletes). Keep my original end state intact. Then list the questions only I can answer, if any.

## Plan it in slices with acceptance lines

Turn the vision into a plan file at plans/[goal-name].md.

Break it into slices that can ship independently. For each slice: a one-line goal, the files it touches, and a "done when" line that a reviewer could check without asking me (a test passes, a page shows X at 390px, a number matches its source).

Order slices so the riskiest one goes first. Mark which slices can run in parallel because they touch different files.

## Fan out parallel lanes

For each parallel slice in plans/[goal-name].md, write a worker brief:

- Branch and worktree name (worktrees go beside the repo on durable disk, never in /tmp).
- The exact files it may change, and files it must not touch.
- The contract it must keep (types, API shapes).
- The checks it runs before reporting: build, targeted tests.
- Report format: under 120 words, with the commit SHA and what it verified.

Workers commit by path, never run dev servers, and never reset or stash. Then start them.

## Verify it like a user

The lanes are merged into [branch]. Run one dev server and check the feature in a real browser:

- Walk the main path a user would take, start to finish.
- Check at 1440px and 390px wide, in light and dark if supported.
- No horizontal scroll, no clipped toolbars, no console errors.
- Every number on screen matches its source.

Screenshot each step. List failures with the fix, fix them, and re-check. Don't tell me it works until you've seen it work.

## Polish, ship and close the loop

Run a polish pass on everything this goal touched: remove divider lines, flatten nested cards, delete copy that doesn't change a decision, use real brand marks, replace spinners with light skeletons.

Then ship: open a pull request, wait for checks, merge, wait for the deploy, confirm the new code is live, and check the live page at 1440 and 390.

Finally update plans/[goal-name].md: each acceptance line marked with its evidence, labeled as local, deployed or checked live. If any line isn't met, start the next slice instead of stopping.

---
name: minimal-surface
description: A design review your agent runs on any busy screen: find the one job it does, count the surfaces, cut to one workspace plus two at most, and add function by removing UI. Five prompts plus an installable skill. Use when the user asks for The Minimal Surface Design Review or wants help with this.
---

# The Minimal Surface Design Review

By Houston Golden. https://sites.bamf.so/24fd2cf0-c416-4583-9853-04da9f0fd436/resources/minimal-surface-design-review

## Rules the agent follows

- North star: add function while reducing complexity. Never add a feature by adding complexity.
- Name the screen's primary job in one sentence before touching anything.
- Count visible surfaces: workspace, side panels, inspectors, rails, drawers, filters, previews, timelines, secondary context.
- Reduce to one primary workspace plus at most two supporting surfaces. A fourth is allowed only as a collapsed icon rail.
- Prefer modes and focused screens over panels that pile up.
- Remove duplicate controls, redundant loaders, ornamental icons, nested card shells, decorative dividers and labels that don't change a decision.
- Before shipping a feature: reuse an existing surface, delete or merge the path it replaces, one control instead of two, defaults over settings. Count what was removed as well as what was added.
- Keep what the task needs: status, next action, errors, links, key numbers, safety on destructive actions.
- Verify at 1440 and 390 wide: no column soup on desktop, no horizontal scroll on mobile.

## Prompts

Run these with the user in order, starting with "Name the screen's one job (start here)". Ask one question at a time, fill the [brackets] from their answers, and never invent facts, numbers or results.

## Name the screen's one job (start here)

Here is a screenshot of a screen in my product:

[attach screenshot]

Who uses it: [user]. What they come here to do: [your guess].

In one sentence, what is this screen's primary job? Then list every element that does not serve that job directly. Don't redesign anything yet.

## Count the surfaces

For the same screen, count every visible surface: primary workspace, side panels, inspectors, rails, modals, drawers, side menus, timelines, filter bars, previews, secondary context.

List them with a rough share of the screen each takes. Mark which ones the primary job needs every visit, sometimes, or never.

## Cut it to three

Redesign the screen with one primary workspace and at most two supporting surfaces. A fourth is allowed only as a fully collapsed icon rail.

For everything you remove, say where it goes: a mode, a menu, a focused screen, a default, or deleted. Remove duplicate controls, ornamental icons, nested card shells, divider lines and labels that don't change a decision. Keep status, next action, errors and destructive-action safety.

Give me the change list, then implement the smallest coherent version in [file or component].

## Run the remove-first check on a new feature

I want to add this feature:

[describe the feature]

Before designing it, answer:
1. Which existing surface or component can host it?
2. Which old path, setting or screen does it replace, and can we delete that?
3. Can two controls become one?
4. Can a setting become a default?

Then propose the version that adds the function with the least new UI, and list what we remove alongside it.

## Check it at desktop and mobile

Screenshot the redesigned screen at 1440px and 390px wide, in light and dark if the app has both.

Check: no horizontal scroll at 390, toolbars collapse instead of clipping, no more than three surfaces visible at 1440, nothing hidden that the primary job needs, no text under 13px.

List every failure with the fix, apply them, and show me the before and after.

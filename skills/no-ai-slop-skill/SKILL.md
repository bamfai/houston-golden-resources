---
name: no-ai-slop
description: The ban list I give every coding agent so the apps and pages it builds stop looking AI-made: no pill tags, no gradient chrome, no boxes in boxes, no hairline text, no placeholder copy. Five prompts plus an installable skill. Use when the user asks for The No AI Slop Skill or wants help with this.
---

# The No AI Slop Skill

By Houston Golden. https://sites.bamf.so/24fd2cf0-c416-4583-9853-04da9f0fd436/resources/no-ai-slop-skill

## Never

1. Tags: no pill chips, badges, kicker labels, "New"/"Beta" stickers or eyebrow tags above headings.
2. Italic accent words in headlines, or italic emphasis in body copy.
3. Editorial serif display faces or negative letter-spacing. Use the project's sans at default tracking.
4. Over-detailed UI: dense micro-stats, icon rows, glows, rings, gradients, decorative chrome. Fewer elements, larger and calmer.
5. Divider lines: no border-top/bottom rules, divide utilities, hr or separators. Separate with space.
6. Many shades and opacities. One text colour, one muted colour, one surface, one accent.
7. Bordered containers and boxes within boxes. Use tonal fills and spacing. Only real tools (code blocks, editors, modals) keep structure.
8. Diagrams, especially detailed ones. Use a sentence or a simple list.
9. Code breadcrumbs as decoration: path/to/file, // section, terminal prompts, A / B / C trails.
10. Section numbering: "01 / 02 / 03", "Step 1", numbered section labels.
11. Hairline text: anything under 13px, or muted grey under 14px, including fine print under forms.
12. Placeholder copy: "TBD", "coming soon", "lorem", "to be confirmed". Write the best real content instead.

## Audit loop

1. Grep the touched code for the patterns above.
2. Screenshot each screen and list every violation as file:line, then the fix.
3. Fix, re-screenshot, and report what was removed. Count deletions as wins.

## Prompts

Run these with the user in order, starting with "Install the ban list in my agent (start here)". Ask one question at a time, fill the [brackets] from their answers, and never invent facts, numbers or results.

## Install the ban list in my agent (start here)

Create a skill for this project at .claude/skills/no-ai-slop/SKILL.md (or add it to AGENTS.md if my agent doesn't use skills).

Frontmatter: name no-ai-slop, description "Ban list for AI-looking UI, UX and copy. Use whenever building, designing, restyling or reviewing any screen or page."

Body: the 12 rules below, then an audit loop (grep, screenshot, fix, report deletions).

[paste the 12 rules from the skill]

Then tell me which of my existing screens most likely break the most rules.

## Audit one screen

Here is a screenshot of a screen I built and its code:

[attach screenshot] [paste or point to the component]

List every violation of the no-ai-slop rules: tags and badges, italic accent words, negative tracking, decorative chrome, divider lines, opacity ladders, bordered boxes inside boxes, diagrams, code breadcrumbs, section numbering, text under 13px, placeholder copy.

Format each as: file:line, the rule, the fix. Order by how much each fix calms the screen down.

## Grep the whole codebase

Search this codebase for AI-slop patterns and give me a count per pattern and the top 10 worst files:

uppercase, tracking-, <em, italic, border-t, border-b, divide-, <hr, opacity ladders like /32 /42 /48 /58, ring-, gradient, Badge, "01", text-xs, text-[10px], text-[11px], text-[12px], TBD, coming soon, lorem.

Ignore code blocks, editors, modals and tables, which keep their structure. Don't change anything yet.

## Fix it and count what you removed

Fix every violation in [file or screen] from the audit:

[paste audit list]

Rules for the fix: replace borders with spacing or a single tonal fill, flatten nested cards to one level, delete tags and badges rather than restyling them, raise small text to body size or delete it, replace placeholder copy with real content (ask me if you don't know it).

Then screenshot before and after and report: elements removed, borders removed, colours removed, lines of code removed.

## Check my copy for slop

Audit the copy on this page:

[paste the page text]

Flag: placeholder text, hype words (revolutionary, seamless, cutting-edge, unlock, supercharge, game-changer, leverage, delve), "It's not X, it's Y" lines, em dashes, triplets of adjectives, fine print nobody reads, and any claim I can't back up.

Rewrite each flagged line in plain words. Cut lines that don't change what the reader does next.

---
name: reference-matched-infographic
description: Stop designing infographics from a blank page. Pick one proven top-performing graphic, match its format exactly, and fill it with your own copy, your real photo and official logos. Five prompts plus an installable skill. Use when the user asks for The Reference-Matched Infographic Skill or wants help with this.
---

# The Reference-Matched Infographic Skill

By Houston Golden. https://sites.bamf.so/24fd2cf0-c416-4583-9853-04da9f0fd436/resources/reference-matched-infographic-skill

## Rules the agent follows

- One design = one exact proven reference image (real pixels, not a description) + the creator's own copy + their real photo + official logos. Never "inspired by" from scratch.
- Pick a reference whose structure fits the content: same number of items, same shape (grid, columns, steps, compare, list, chart). Never leave slots empty and never pad with invented numbers or names.
- Write all the copy first, slot by slot, in the reference's structure. Copy comes from the creator's own post or notes.
- Match the format, never the expression. Change at least three levers: wording, palette, type pairing, illustration, icon set, section order, the person slot. Replace the source creator's brand colours with the creator's own.
- Hand-code text-exact layouts (cards, charts with real numbers) in HTML at 1080x1350. Use an image model only for illustrated layouts, passing the reference, portrait and logo files as images.
- Logos come from official files, never drawn by a model. The face is the creator's real photo.
- Proofread at full size: every line present once and spelled right, the face is the creator, every logo matches its file, rows filled evenly, nothing left of the reference's wording.
- The footer CTA is large and one line: Comment KEYWORD below. Only when the resource exists.

## Prompts

Run these with the user in order, starting with "Pick the reference and post pair (start here)". Ask one question at a time, fill the [brackets] from their answers, and never invent facts, numbers or results.

## Pick the reference and post pair (start here)

Here is the post I want a graphic for:

[paste post]

Here are 3 to 5 top-performing infographics from creators in my space (attach the images, with their likes and comments):

[attach references]

Count the distinct points in my post. Then pick the one reference whose structure fits that count and shape. Explain the match: slots in the reference vs points in my post. If none fits without padding, say so and tell me what kind of reference to look for.

## Write the copy slot by slot

Reference: [attach the chosen image]
My post: [paste post]

List every text slot in the reference from top to bottom (title, subtitle, each card's label and lines, footer). Then fill each slot with copy from my post, at about the same length as the original slot.

Rules: no invented numbers, names or claims. Where my post is thin for a slot, write how-to detail that follows from it and mark it [ADDED]. The footer is one line: Comment "[KEYWORD]" below.

## Originality check

Compare my planned design with the reference:

Reference: [attach]
My copy and plan: [paste]

Confirm I am matching the format, not copying the expression. List which of these levers I'm changing: wording, palette, type pairing, illustration style, icon set, section order or proportions, background texture, person slot. I need at least three. Flag any of the reference creator's distinctive phrases, brand colours, mascots or illustrations that are still in my plan.

## Build it in HTML

Build a 1080x1350 HTML page that reproduces the reference's layout and proportions with my copy:

Reference: [attach]
Copy: [paste slot-by-slot copy]
Brand: font [font], background [hex], text [hex], accent [hex]
Files: my photo [photo.jpg], logos [logo files]

Measure the reference: where each block starts as a fraction of the canvas, card sizes, type sizes. Match them. My photo goes where the reference has its person slot, cropped head and shoulders. Logos at header size next to the tool names. No text under 18px. Then give me the command to screenshot it at 2x with headless Chrome.

## Proofread at full size

Here is my rendered graphic, the reference and my copy:

[attach output] [attach reference] [paste copy]

Check in this order and list every problem:
1. Every line of my copy appears exactly once, spelled right.
2. Headings are correct.
3. The face is me.
4. Each logo matches the official file.
5. Rows and columns are filled evenly.
6. No words left over from the reference.
7. Nothing is too small to read on a phone.

Then tell me what to fix in the HTML.

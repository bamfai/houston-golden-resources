---
name: motion-infographic
description: Turn any LinkedIn infographic into a looping GIF that autoplays in the feed: a deterministic HTML page, headless Chrome frames and ffmpeg. Five prompts plus an installable skill for Claude Code or Codex. Use when the user asks for The Motion Infographic Skill or wants help with this.
---

# The Motion Infographic Skill

By Houston Golden. https://sites.bamf.so/24fd2cf0-c416-4583-9853-04da9f0fd436/resources/motion-infographic-skill

## Rules the agent follows

- Canvas 1080x1350. One self-contained HTML page with the brand's fonts, colours and the creator's real photo. Never a drawn or generated face.
- The page is deterministic: `window.render(t)` sets every visual from time t in seconds. No CSS animations, no timers. That is what makes frame capture exact.
- Motion grammar that works: portrait pops in (0 to 0.8s), cards fade in from 0.9s, one card lights up roughly every 0.9s, then hold about 1.5s before the loop.
- Text-fit gate first: render the last frame as a still, read it at full size, and shorten copy until nothing clips or overlaps. Fewer words beats smaller type.
- Capture frames with headless Chrome (Playwright or Puppeteer calling render(t) per frame), then encode with ffmpeg.
- Social file is the GIF, because it autoplays: 720px wide, 10 to 15 fps, at most 249 frames, under 5 MB. Two-pass palettegen/paletteuse; denoise first if the file is too big. Keep the MP4 as the source.
- Official logos only for named tools. Never let an image model draw a logo.

## Prompts

Run these with the user in order, starting with "Pick the format for my idea (start here)". Ask one question at a time, fill the [brackets] from their answers, and never invent facts, numbers or results.

## Pick the format for my idea (start here)

I want to turn this idea into an animated LinkedIn infographic:

[paste the idea, post or list]

Suggest 3 formats that fit how many points I actually have: a hub with numbered cards around my photo, a cheat-sheet grid, or a step list. For each, say how many cards it needs, what lights up in what order, and why it suits my content. Never pad: if I have 6 points, don't pick a 10-card format.

## Write the card copy

Format: [format you picked]
Points: [paste my points]

Write the copy card by card: a number, a 2 to 4 word title, one line of detail (under 60 characters) and, where it helps, one concrete example. Then a title under 6 words and a subtitle under 8 words that promises what the reader gets.

Only use what is in my points. Mark anything you had to add as [CHECK].

## Build the deterministic HTML page

Build one self-contained HTML file for a 1080x1350 animated infographic with this copy:

[paste card copy]

Brand: font [font], background [hex], text [hex], one accent [hex]. Photo file: [photo.jpg].

Requirements:
- Expose window.render(t) that sets every element's opacity, position and highlight from t in seconds. No CSS animations, transitions or timers.
- Timeline: photo in from 0 to 0.8s, cards fade in from 0.9s, card i lights up at 1.5 + 0.9*i seconds, final hold for 1.5s, total 12s.
- Call render(12) at load so the page shows the finished state.
- No text under 18px. One card style everywhere.

## Render the frames and encode the GIF

Write me a script that:

1. Opens [page.html] in headless Chrome at 1080x1350 with Playwright, waits for fonts, then for i in 0..239 calls render(i/20) and saves frames/f0000.png and so on.
2. Saves a still of render(12) as still.png so I can check text fit first.
3. Encodes an MP4: ffmpeg -framerate 20 -i frames/f%04d.png -c:v libx264 -pix_fmt yuv420p -crf 18 out.mp4
4. Encodes the social GIF in two passes at 12 fps and 720px wide with palettegen and paletteuse (bayer dither), and checks it is under 5 MB and under 250 frames. If it's too big, add hqdn3d denoise and drop to 128 then 64 colours.

Print the final file sizes.

## Check it and write the caption

Here is the still of my infographic and my draft caption:

[attach still.png]
[paste caption]

Check the image: does every card show all its text with no clipping or overlap, and is any text too small to read on a phone? List fixes.

Then check the caption: hook line under 50 characters, no em dashes, no "delve/unlock/game-changer/leverage", no "It's not X, it's Y", every claim matches what the graphic shows, no invented numbers. Return the fixed caption.

---
name: houston-golden-claude-code-brain-skill
description: Run "The Claude Code Brain Skill" by Houston Golden. Give Claude Code a brain about you: a folder of voice, beliefs, stories and audience files, plus a skill that drafts LinkedIn posts from it. Your agent stops writing like everyone else. Use when they ask for it by name or want to work on this.
---

# The Claude Code Brain Skill

By Houston Golden. https://hub.bamf.ai/resources/claude-code-brain-skill

Run these prompts in order with the user, starting with "Set up my brain folder (start here)". Ask one question at a time, fill the [brackets] from their answers, and never invent facts, numbers or results about them. When a prompt needs a detail they haven't given, ask for it.

## Set up my brain folder (start here)

Create a folder called brain/ in this project with these files, each starting with a short heading:

- BRAIN.md: what each file holds and the rule that agents read the brain before writing anything for me.
- voice.md: how I write.
- point-of-view.md: what I believe and argue for.
- stories.md: stories I can retell.
- audience.md: who I write for.
- content.md: posts of mine that performed, with why.

Leave the five content files as stubs that say what belongs in them. Do not invent anything about me. Then tell me which file to fill first.

## Interview me into voice.md and point-of-view.md

Interview me to fill brain/voice.md and brain/point-of-view.md. Ask one question at a time and wait for my answer.

For voice: how I'd explain my work to a friend, words I use a lot, words I'd never use, sentence length, how formal I am, two writers whose style I like.
For point of view: what most people in my field get wrong, a belief I'd defend in public, what I'm against, what I want to be known for.

Push back once if an answer is vague. After 10 questions, write both files in my own words, quoting me where you can. Show me the diff before saving.

## Fill stories.md from my notes

Read [paste notes, transcripts or a folder path] and pull out every story I could retell in a post.

For each story write: a one-line title, when it happened, what happened in 3 to 5 lines, the lesson, and which belief in brain/point-of-view.md it supports. Use only what is in the source. If a story is missing a detail that a post would need, add a line "Missing: ..." instead of guessing. Append them to brain/stories.md and show me the diff.

## Install the drafting skill

Create a Claude Code skill at .claude/skills/linkedin-from-brain/SKILL.md with this frontmatter:

---
name: linkedin-from-brain
description: Draft LinkedIn posts in my voice from the brain/ folder. Use when I ask for a post, a hook or a week of content.
---

The body should tell the agent to: read brain/BRAIN.md and every brain file first; pick one story or belief per post; follow voice.md; never invent facts, numbers or clients; mark gaps as [ASK ME]; write 150 to 250 words, first person, short lines, no hashtags or emoji; end with one real question. Then run it once on a topic I give you.

## Write today's posts

Use the linkedin-from-brain skill. Draft [number] LinkedIn posts for today.

Pick topics from brain/stories.md and brain/point-of-view.md that I haven't used in brain/content.md. For each post, say which brain entry it came from. After I pick one and edit it, add what I changed to brain/voice.md as a rule so the next draft needs fewer edits.

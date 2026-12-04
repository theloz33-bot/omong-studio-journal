---
title: "From Script to Shot List: Breaking a 30-Second Script into Generatable AI Video Shots"
slug: "ai-video-script-to-shot-list"
date: "2026-12-04"
category: "Short-Form Production"
excerpt: "A script is not something an AI video model can generate. Turning each line into shots with one action, one framing and a planned length is the step that decides how many generations a job needs and whether the cut will fit the voiceover."
description: "How to turn a short script into an AI video shot list: time the voiceover first, split lines into single-action shots, set framing and length per shot, and plan cover shots before generating."
summary: "Before generating anything, read the script aloud and time it, split every line into shots that each hold one action and one framing, give each shot a target length and a source line, and only then write prompts, so the generations fit the voiceover instead of the other way round."
tags: ["shot list", "script", "storyboard", "AI video", "pre-production", "voiceover", "workflow"]
tools: ["elevenlabs"]
featured: false
---

The brief is signed off and the client has sent a script. It is thirty seconds long, reads well, and has a lovely line in the middle about "the moment the city wakes up". You open your video tool, paste that line into a prompt, and get a beautiful clip that is far too long, shows three things at once, and does not match anything before or after it.

The problem is not the model. A script is written for a listener. A shot list is written for whoever has to make the pictures. This post is about the translation step in between, done once, on paper, before any credits are spent.

## Why not prompt straight from the script?

A script line usually carries more than one picture. "She grabs her coffee, checks her phone and runs for the bus" is one sentence and at least three shots. Prompting it as one clip tends to give you a long take where the actions blur together, the timing is the model's choice rather than yours, and nothing lines up with the voiceover.

A shot list fixes three things before generation: what each shot shows, how long it needs to be, and which line of the script it sits under. Once those are written down, each prompt has a single job and a length to hit.

## Step 1: Time the script before you split it

Start with sound, not pictures. Read the script aloud at the pace it will be delivered, or better, generate a scratch voiceover and use that. A scratch read made with [[tool:elevenlabs|ElevenLabs]] in the voice you expect to use gives you real line lengths instead of guesses, and per-line exports make the next step easy.

Write the start and end time of every line in a simple table. Gaps between lines matter too: a pause is a place for a shot with no voice over it, and those are often the shots that carry the mood.

| Line | Text | Start | End |
| --- | --- | --- | --- |
| 1 | Opening line | 0:00 | 0:03 |
| 2 | Second line | 0:03 | 0:07 |
| — | Pause | 0:07 | 0:08 |

If the timed read runs long, cut words now. Trimming a script costs nothing; trimming generated shots to fit a script that was always too long costs regenerations.

## Step 2: One action per shot

Go through each line and split it wherever the picture changes. A useful test is to ask what the viewer is looking at. If the answer contains "and then", that is two shots.

- **One subject doing one thing.** "Hand lifts the cup" is a shot. "She makes breakfast" is a sequence.
- **One camera idea.** A slow push-in or a static frame, not a push-in that turns into a pan.
- **One location.** A change of place is always a new shot.

Single-action shots are easier to describe in a prompt, easier to judge when they come back, and easier to regenerate on their own when one fails.

## Step 3: Give each shot a framing and a length

For each shot, write the framing (wide, medium, close-up, insert) and a target length taken from the timing table. Lengths should add up to the line they sit under, plus any pause.

Vary the framing on purpose. Three medium shots in a row read as one shot that keeps jumping. A wide to set the place, a medium for the action and a close-up or insert for the detail is a pattern most viewers follow without effort.

Keep target lengths a little shorter than the generation length your tool produces. It is easier to trim a few frames from the head and tail of a clip than to stretch one that came back short.

## What should each row of the shot list contain?

Each row needs a shot number, the script line it belongs to, what the viewer sees, framing, camera movement, target length, and a column for notes such as the character, the product or the sound. That is enough for anyone to write a prompt from it, and enough to check a generation against it.

| # | Line | What we see | Framing | Move | Length | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | 1 | Street at dawn, empty | Wide | Static | 1.5s | Location bed |
| 2 | 1 | Hand switches off alarm | Insert | Static | 1.5s | Character hand |
| 3 | 2 | Character pulls on coat | Medium | Slow push | 2s | Same coat as sheet |

The numbers in the table are an example layout, not a rule. Your own lengths come from your own timed read.

## Step 4: Plan cover shots

Every edit has moments where a planned shot fails, runs short or simply does not work next to its neighbours. Add a few cover shots to the list: neutral inserts, a detail of the location, a reaction. They can sit under almost any line and save you from regenerating a hero shot at the last minute.

Mark them clearly as cover so they are generated after the main shots, not instead of them.

## Step 5: Write prompts from the rows, not from the script

Only now open the generation tool. Each prompt comes from one row: subject, action, framing, movement, location, and the look you have already agreed for the job. Because every row describes one picture, the prompts stay short and specific.

Prompt libraries organised by shot type help here. The shot libraries by camera move in the [Cinematic AI MV & Suno v6 Prompt Vault](https://lozzy36.gumroad.com/l/ai-mv-suno-prompt-vault) are arranged so you can pick a framing and movement per row, and its voiceover timing sheet is another place to keep the line times from Step 1.

For series work with a recurring character, put the character reference in the notes column for every row they appear in. The three-view sheet prompts and episode storyboard sheet in the [AI Short-Form Character & Motion Transfer Kit](https://lozzy36.gumroad.com/l/ai-shortform-character-kit) are built for that kind of episodic planning.

## How do I know the shot list is ready?

It is ready when the lengths add up to the timed voiceover, every row shows a single action, framing varies from shot to shot, and someone else could write a prompt from any row without reading the script. If any of those fail, fix the list rather than starting to generate.

## Shot list checklist

- [ ] Script read aloud or scratch voiceover timed per line
- [ ] Script trimmed if the read runs long
- [ ] Every line split wherever the picture changes
- [ ] One action, one camera idea, one location per shot
- [ ] Framing and target length on every row
- [ ] Lengths add up to the line and pause timings
- [ ] Cover shots added and marked
- [ ] Prompts written from rows, not from the script

## What the list saves

A shot list takes an hour on a short job, and it is the hour that decides how the rest goes. Generations come back with a clear job to be judged against, failed shots can be redone alone, and the cut fits the voice because the voice was timed first.

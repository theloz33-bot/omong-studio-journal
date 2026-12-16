---
title: "Record the Voiceover First: Timing an AI Video Edit to the Narration Track"
slug: "ai-video-voiceover-first-timing"
date: "2026-12-16"
category: "Short-Form Production"
excerpt: "When a short AI video is carried by narration, lock the voiceover before generating most of the footage. The finished read tells you how long each shot needs to be, where the cuts fall and which lines need a visual, so you generate to fit instead of stretching clips afterwards."
description: "A practical workflow for narrated AI shorts and product videos: record or generate the voiceover first, mark the line timings, build a timed shot list from them, and generate clips to fit the read."
summary: "For narrated AI videos, lock the voiceover first, mark where each line starts and ends, turn those timings into a shot list, and generate clips to fit the read instead of stretching footage to match narration later."
tags: ["AI video", "voiceover", "narration", "editing", "shot list", "short-form"]
tools: ["elevenlabs", "gamma"]
featured: false
---

A narrated product short comes back from the generator looking good, shot by shot. Then you lay the voiceover on top and nothing lines up. The product reveal lands two lines early, a key sentence plays over a slow establishing shot, and the last clip runs out before the call to action finishes. You end up stretching clips and regenerating shots to fill gaps.

Most of that rework comes from doing things in the wrong order. When the words carry the video, the voiceover is the timeline. Lock it first and the footage has something to fit.

## Why should the voiceover come before the footage?

Because narration has a natural length and footage does not. A sentence takes as long as it takes to say clearly; a generated clip can be trimmed, extended or replaced. If you generate first, you are guessing how long every shot needs to be. If you record first, the read tells you exactly where each idea starts and stops, and every generation can be planned against a known duration.

## When this order does not apply

Music videos are cut to the song, so the [music video pipeline](/omong-studio-journal/posts/cinematic-ai-music-video-pipeline/) starts from the track instead. Voiceover-first is for explainers, product spots, faceless channels and any short where a narrator does most of the talking.

## Step 1: Finish the script before recording

Changing a line after the footage exists is expensive, so settle the words while they are still cheap. Read the script aloud, cut anything you stumble over and get approval on the text before any generation starts. If the client is likely to rewrite, a script approval round written into the brief saves a full re-edit later. The [revision rounds post](/omong-studio-journal/posts/ai-video-revision-rounds-feedback/) covers how to set that up.

## Step 2: Record or generate the read

Record a person or use a text-to-speech voice, but aim for a read you would ship. Timings from a scratch track rarely survive the real one.

With a saved voice in [[tool:elevenlabs|ElevenLabs]], exporting one file per line makes the next steps easier: each line arrives with its own length, and a single line can be regenerated later without re-recording the whole script. Keep the export settings and the voice name in your [generation log](/omong-studio-journal/posts/ai-generation-log-regenerate-shots/) so a fix months later matches the original.

Give the read room to breathe. Leave short pauses where a visual needs a moment to land, such as a product reveal or a before-and-after. Those pauses become shots.

## Step 3: Mark the timings

Lay the voiceover on an empty timeline and place a marker at the start of every line, and at any word the picture must hit exactly: a product name, a number on screen, the call to action. Then write the timings into a table:

| Line | Starts | Ends | Must hit | Visual idea |
| --- | --- | --- | --- | --- |
| Hook | 0:00 | first pause | "this" | Product in hand, close |
| Problem | after pause | end of line 2 | — | Messy desk, wide |
| Reveal | line 3 | line 3 end | product name | Product on table, push in |
| Call to action | last line | end | "link" | Logo card made in the edit |

Use the times you actually measured on your timeline; do not estimate them from word counts.

## How do you turn the timings into a shot list?

Each row becomes at least one shot, and its length is the line's length plus a little trim room at each end. Long lines may need two shots so the picture does not sit still for too long; short lines may share a shot with the next one. The [script to shot list post](/omong-studio-journal/posts/ai-video-script-to-shot-list/) explains the general method; the difference here is that every shot now has a target duration taken from the read.

Add handles when you generate. A clip that is a little longer than its slot gives you frames to slide the cut onto the right word. [Head and tail handles](/omong-studio-journal/posts/ai-video-shot-handles-trim-room/) shows how much to plan for and why.

When the timed shot list has to be shown to a client, a short deck in [[tool:gamma|Gamma]] with one slide per line, the timing and a reference frame is quicker to review than a spreadsheet.

## Step 4: Generate to fit

Now generate against the list. Because each shot has a known length, you can choose a clip duration that covers it rather than generating long and hoping. A few habits help:

- **Generate the shots that must hit a word first.** The reveal and the call to action matter most; get those right before filling in the rest.
- **Keep motion inside the slot.** A camera move that needs more time than the line allows will be cut off mid-move. Pick a move that completes within the shot.
- **Plan cover for long lines.** If one sentence runs long, an insert or cutaway breaks it up. [Cutaways and insert shots](/omong-studio-journal/posts/ai-video-cutaways-insert-shots/) covers how to plan them.
- **Leave text for the edit.** On-screen words that must match the narration are easier to place and time in the editor than inside a generated frame.

## Step 5: Cut on the voice

Drop the clips onto the timeline under the voiceover and cut to the markers. Picture changes that land on the start of a line, or on a stressed word, feel deliberate. If a cut feels late, slide it a few frames earlier rather than moving the voice.

Then build the soundtrack around the read. The [sound layer post](/omong-studio-journal/posts/ai-video-sound-layer-ambience-sfx/) walks through the layers, and the [audio mastering post](/omong-studio-journal/posts/faceless-podcast-audio-mastering-lufs/) covers getting the voice to a consistent level.

## What if the script changes after the footage exists?

Re-record only the changed lines, drop them in and check the new lengths against the markers. If a line got shorter, trim the shot under it. If it got longer, extend with the handle, add a cutaway or regenerate that single shot. Because each line and each shot is its own piece, a script change stays a local fix instead of a full rebuild. Translated versions follow the same idea; the [localisation post](/omong-studio-journal/posts/localise-vertical-ad-captions-voiceover/) covers what changes when the read is in another language.

## Where kits fit

For product spots, the [AI Product Commercial & 3D Asset Prompt Studio](https://lozzy36.gumroad.com/l/product-commercial-3d-studio) includes a shot-list builder you can fill with the timings from your read. For faceless channels where narration carries every episode, the [Podcast & Faceless YouTube Audio Production Kit](https://lozzy36.gumroad.com/l/podcast-faceless-audio-kit) has a loudness planner and voice prompts for getting the read itself in shape.

## A quick checklist

- [ ] Script read aloud and approved before recording
- [ ] Final-quality voiceover, one file per line
- [ ] Markers on every line start and every must-hit word
- [ ] Timings written into a table from the timeline, not estimated
- [ ] Shot list with a target length per shot, plus handles
- [ ] Must-hit shots generated first
- [ ] Cuts placed on line starts and stressed words
- [ ] Voice settings and line files recorded in the generation log

## Let the voice set the clock

In a narrated video, the read is the one element with a fixed length. Record it first, measure it, and let those measurements decide how long every shot should be. Generating to fit takes a little more planning at the start and saves the slow work of stretching footage at the end.

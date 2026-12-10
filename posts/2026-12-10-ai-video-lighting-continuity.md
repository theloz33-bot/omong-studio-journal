---
title: "Light from the Same Side: Keeping Lighting and Time of Day Consistent Across AI Video Shots"
slug: "ai-video-lighting-continuity"
date: "2026-12-10"
category: "Short-Form Production"
excerpt: "Lighting continuity in AI video is easier to plan than to fix: decide the light direction, quality and time of day for each scene before prompting, write it into every shot, and approve a lit reference still first. Grading can match colour later, but it cannot move a shadow."
description: "How to keep lighting consistent across AI video shots: write a lighting line for each scene, keep the key light on one side, fix time of day, reuse an approved lit still and check shadows before the batch."
summary: "Decide each scene's light direction, quality and time of day before prompting, repeat that lighting line in every shot of the scene, start from an approved lit still, and check shadows and highlights shot by shot before generating the batch."
tags: ["lighting", "AI video", "continuity", "prompting", "cinematography"]
tools: ["elevenlabs", "gamma"]
featured: false
---

Shot three has warm sunlight coming from the left. Shot four, same character, same kitchen, has soft daylight from the right and a blue cast on the walls. Each shot looks fine on its own. Cut together, it feels as if the scene jumped to a different afternoon, and no amount of colour grading makes the shadows swap sides.

Lighting is one of the things AI video models will happily choose for you if you do not choose first. This post covers a simple way to decide the lighting for a scene once, write it down, and carry it through every shot so the sequence holds together.

## Why does lighting change between AI shots?

Because each generation is a fresh decision. If the prompt says "a cosy kitchen", the model picks a light source, a direction and a time of day that fit "cosy", and it may pick differently on the next shot. Small wording changes between prompts, such as adding "close-up" or a new action, can also shift the lighting the model reaches for.

The fix is not a cleverer word. It is giving every shot in the scene the same lighting description, and giving the model a lit reference to start from.

## Lighting is not the same as colour

It helps to separate two jobs. Colour, meaning white balance, contrast and the overall look, can be adjusted after generation, as covered in [the colour-matching post](/omong-studio-journal/posts/ai-shot-color-match-look/). Lighting, meaning where the light comes from, how hard it is and where the shadows fall, is baked into the picture. A grade can warm up a cool shot, but it cannot move a window from the right side of the frame to the left.

So plan lighting before you prompt, and leave colour for the grade.

## Step 1: Write a lighting line for each scene

On the shot list, add a lighting line at the top of each scene rather than inventing lighting per shot. Keep it to four parts:

| Part | What to decide | Example |
| --- | --- | --- |
| Source | What is lighting the scene | Large window, desk lamp, overcast sky |
| Direction | Which side of the frame it comes from | From frame left |
| Quality | Hard or soft light | Soft, diffused |
| Time of day | When the scene happens | Late afternoon |

A full line might read: "Soft late-afternoon window light from frame left, gentle shadows falling to the right." That sentence then goes into every prompt in the scene, word for word. If you already keep a style sheet for a repeat client, as in [the style sheet post](/omong-studio-journal/posts/ai-video-repeat-client-style-sheet/), add the default lighting line there too.

## Step 2: Keep the key light on one side

The key light is the main light on the subject. The single most noticeable lighting jump between cuts is the key light switching sides, because the bright side of a face or product flips. Pick a side for the scene and keep it.

This connects to screen direction. If you have planned where characters face and move, as in [the shot continuity post](/omong-studio-journal/posts/ai-video-shot-continuity-cuts/), describe the light relative to the frame ("from frame left") rather than relative to the character ("from her left"). When a character turns, light described relative to the frame stays where the room says it should be.

## Step 3: Fix the time of day

Time of day changes more than brightness. It changes the colour of the light, the length of shadows and what is visible through windows. Write the time of day into the lighting line and avoid words that imply a different one. A prompt that says "late afternoon" in one shot and "golden glow" in the next can drift from day into sunset.

If the scene does need time to pass, make it a planned change on the shot list, with its own lighting line, rather than something that happens by accident between two generations.

## Step 4: Start from an approved lit still

As with characters and products, lighting holds better when the first frame is already right. Generate a reference still for the scene, check the light direction and shadows, and approve it before animating. Use that still, or stills generated from it, as the starting frame for the shots in the scene.

For product work, this matters even more. A product reference pack, as in [the reference pack post](/omong-studio-journal/posts/ai-product-video-reference-pack/), shows what the product looks like; the lit still shows how it should look in this scene. Reflections on glossy packaging are often the first thing to give away a lighting change.

## Step 5: Watch for light that the camera move changes

Camera movement can change lighting even when the prompt does not. An orbit around a subject naturally swings the light from one side of the face to the other. A push-in can change how much of the bright window is in frame. Plan moves with the light in mind, and if a move keeps breaking the lighting, try the shot locked off, as suggested in [the camera movement post](/omong-studio-journal/posts/ai-video-camera-movement-one-move/).

## How do I check lighting before the batch?

Line up the approved stills for the scene in order and look only at the light. Ask four questions of each frame: which side is bright, where do the shadows fall, how hard are the shadow edges, and does the time of day match the shot before it. Anything that fails gets regenerated as a still before it becomes a video, which is cheaper than finding the problem in the edit. Note the lighting line and settings in your generation log so the shot can be repeated later.

If the lighting plan has to be approved by a client, [[tool:gamma|Gamma]] can turn the shot list and the reference stills into a short deck, which is easier to sign off than a spreadsheet of prompts.

## What about sound and lighting together?

They should agree. A night scene with daytime traffic ambience, or a quiet morning with a busy café bed, undercuts the lighting you planned. When you write the scratch voiceover, for example with a saved voice in [[tool:elevenlabs|ElevenLabs]], read the lighting line next to each scene so the delivery and the ambience fit the time of day on screen.

## A lighting continuity checklist

- [ ] Every scene has one lighting line: source, direction, quality, time of day
- [ ] The lighting line is repeated word for word in each prompt
- [ ] Light direction is described relative to the frame
- [ ] The key light stays on one side within the scene
- [ ] Time-of-day changes are planned, not accidental
- [ ] An approved lit still exists for each scene
- [ ] Camera moves have been checked against the light
- [ ] Lighting lines are recorded in the generation log

## Where kits fit

The [AI Product Commercial & 3D Asset Prompt Studio](https://lozzy36.gumroad.com/l/product-commercial-3d-studio) includes lighting prompts for product commercials, which can serve as starting points for a scene's lighting line. For character series, the [AI Short-Form Character & Motion Transfer Kit](https://lozzy36.gumroad.com/l/ai-shortform-character-kit) has three-view character prompts that pair well with a fixed lighting line, so the character and the light stay the same from episode to episode.

## Decide the light once

Lighting continuity is mostly a planning habit. Write one lighting line per scene, keep the bright side on the same side, approve a lit still, and check the shadows before you spend credits on video. The grade can then do what it is good at, matching colour, instead of trying to fix light that was never consistent to begin with.

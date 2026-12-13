---
title: "The Same Room in Every Shot: Building a Location Reference Sheet for AI Video"
slug: "ai-video-location-reference-sheet"
date: "2026-12-13"
category: "Short-Form Production"
excerpt: "When every shot is generated separately, the room changes too: the window moves, the sofa swaps colour, the shelf disappears. A location reference sheet, with fixed anchor objects, a frozen description block and a few angle images, keeps the place recognisable from shot to shot."
description: "How to keep locations consistent in AI video: build a location reference sheet with anchor objects, a frozen description block and angle references, then check each shot against it."
summary: "Treat each location like a character: pick a few anchor objects, write one frozen description block that goes into every prompt for that place, prepare a reference image for each main angle, and check every generated shot against the sheet before it goes into the edit."
tags: ["AI video", "location consistency", "reference images", "prompting", "pre-production"]
tools: ["elevenlabs", "gamma"]
featured: false
---

The character holds up. The product is the same bottle in every frame. And yet the sequence still feels like it was shot in four different flats. In the wide, the window is behind the sofa. In the medium, it has moved to the left. The bookshelf is there in one shot and gone in the next, and the sofa has quietly changed from grey to green.

A generator has no memory of the room it drew a minute ago, so anything the prompt does not pin down is free to change. Characters and products usually get a reference sheet. Locations need one just as much.

## What is a location reference sheet?

It is a single page, or a single folder, that defines one place in the story: what it contains, where things sit, what the light is like, and what it looks like from the angles you plan to use. It does for a room what a three-view sheet does for a character. Every prompt and every reference image for that location comes from the sheet, so the place stops being reinvented shot by shot.

A useful sheet has four parts:

| Part | What goes in it | Why it helps |
| --- | --- | --- |
| Anchor objects | The few items that make the place recognisable | Viewers track these, not the whole room |
| Frozen description | One fixed paragraph used in every prompt for this place | Same words, fewer surprises |
| Angle references | One image per main camera direction | The generator starts from the same room |
| Light and time notes | Where the light comes from and what time it is | Keeps the mood matching across cuts |

## Why does the background keep changing between AI shots?

Because the prompt describes the subject and the action in detail and the place in a few loose words. "In a cosy living room" can be rendered a thousand ways, and the model picks a new one each time. Reference images help, but only if the same images are reused. A new starting frame for every shot is, in effect, a new location for every shot.

## Step 1: Choose three to five anchor objects

You do not need every cushion to match. Pick a small number of objects that define the place and that will appear in most framings: a large window, a distinctive lamp, a coloured sofa, a shelf with plants, a poster on the wall. Give each one a fixed colour and a fixed position relative to the others.

Write these down as a short list on the sheet. When you review shots later, this list is what you check. If the anchors are right, small differences in the background clutter tend to go unnoticed.

## Step 2: Write one frozen description block

Turn the anchors and the general look into a single paragraph, and then stop editing it. For example: "A small living room with white walls, a large window on the left wall, a grey fabric sofa against the back wall, a tall brass floor lamp to the right of the sofa, a wooden shelf with green plants above it, soft late-afternoon light from the window."

Paste the same block into every prompt for that location, word for word. Describe the subject and action separately, before or after it, so you can change what happens in the room without touching how the room is described. If the block needs to change, change it on the sheet first and note the date, the way [the generation log post](/omong-studio-journal/posts/ai-generation-log-regenerate-shots/) suggests for prompts in general.

## Step 3: Make one reference image per main angle

Most scenes are covered from only a few directions: towards the window, towards the sofa, maybe a reverse angle towards the door. Generate or prepare one clean reference image for each, empty of characters if possible, using the frozen block. Choose the ones where the anchors are clearest and put them on the sheet with a label such as "Angle A: facing sofa".

When you generate a shot, start from the reference that matches the camera direction on the shot list. A close-up can be cropped or regenerated from the same reference so the background detail still matches. Shot sizes need planning on their own, as covered in [the shot sizes post](/omong-studio-journal/posts/ai-video-shot-sizes-coverage/), but the location should not change just because the framing does.

## How is this different from a character or product reference?

The method is the same, but the priority is different. With a character, the face matters most. With a product, the label and shape matter most. With a location, it is layout: which object is on which side, and where the light comes from. That is why the sheet stores positions and directions, not just appearance. [The product reference pack post](/omong-studio-journal/posts/ai-product-video-reference-pack/) and [the consistent characters post](/omong-studio-journal/posts/consistent-ai-characters-9-16-short-form/) cover the other two kinds of sheet.

## Step 4: Write the light into the sheet

A room lit from the left in one shot and from the right in the next feels like a different room even if every object is in place. Record which side the main light comes from, whether it is day, dusk or night, and the general colour of the light. Put that into the frozen block as well. [The lighting continuity post](/omong-studio-journal/posts/ai-video-lighting-continuity/) goes further into keeping light direction steady across cuts.

## Step 5: Check every shot against the sheet

Before a shot goes into the edit, compare it with the sheet:

- [ ] All anchor objects that should be visible are visible
- [ ] Anchor colours match the sheet
- [ ] Anchors sit on the correct side for this camera direction
- [ ] Light comes from the side noted on the sheet
- [ ] Time of day matches the scene
- [ ] Nothing large has appeared that is not on the sheet

A shot that fails on an anchor is usually worth regenerating; small background differences can often stay. If the issue only shows briefly, a cutaway can cover it, as in [the cutaways post](/omong-studio-journal/posts/ai-video-cutaways-insert-shots/).

## What if the story moves between several locations?

Make one sheet per location, and keep them in the project folder next to the character sheets. Name them plainly, such as "LOC-kitchen" or "LOC-street-night", and use the same names on the shot list so every line points to the sheet it depends on. [The project folder post](/omong-studio-journal/posts/ai-video-project-folder-backup-archive/) covers a folder layout that makes this easy to find months later.

## Sound and client review

The same room tone under every shot of a scene glues the place together across small visual differences, and one saved narrator voice in [[tool:elevenlabs|ElevenLabs]] stays as steady as the room. For client approval before generation, [[tool:gamma|Gamma]] can turn the sheet into a short deck that is easier to sign off than a folder of images.

## Where kits fit

The [Cinematic AI MV & Suno v6 Prompt Vault](https://lozzy36.gumroad.com/l/ai-mv-suno-prompt-vault) organises music-video prompts by shot type and song section, a useful base for writing the subject and action part that sits alongside a frozen location block. For product spots, the [AI Product Commercial & 3D Asset Prompt Studio](https://lozzy36.gumroad.com/l/product-commercial-3d-studio) includes lighting prompts and a shot-list builder, where adding a location column for each beat keeps the set as consistent as the product.

## Build the room once

Pick the anchors, freeze the description, prepare a reference for each angle and check every shot against the sheet. It is a small amount of work, and it stops a well-cast, well-lit sequence from feeling stitched together.

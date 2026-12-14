---
title: "Keep Text Out of the Generated Frame: Adding Titles, Labels and Logos in the Edit"
slug: "ai-video-on-screen-text-in-edit"
date: "2026-12-14"
category: "Short-Form Production"
excerpt: "AI video generators are unreliable at drawing words: letters warp, logos drift and signs change between shots. The safer workflow is to ask for clean frames with space reserved for text, then add every title, label, price and logo in the edit where it stays sharp and editable."
description: "Why AI-generated on-screen text breaks, and a practical workflow for keeping words out of the generated frame, reserving space for them, and adding titles, labels and logos in the edit instead."
summary: "Ask the generator for clean frames with empty space where text will go, then add titles, captions, prices and logos as editable layers in the edit, so the words stay sharp, correct and easy to change for every version."
tags: ["AI video", "on-screen text", "titles", "logos", "editing", "short-form"]
tools: ["elevenlabs", "gamma"]
featured: false
---

The shot looks right until you read it. The shop sign says something close to the brand name but not quite. The price on the box has an extra letter. The logo on the mug is sharp in the first second and melts into a smudge by the third. In the next shot, the sign says something else again.

Generators have improved, but words are still one of the weakest parts of a generated frame. A viewer forgives a slightly different cushion; they do not forgive a misspelt product name. The fix is not a better prompt for text. It is a workflow where the generator never has to draw the words at all.

## Why does text in AI-generated video come out wrong?

A video model draws shapes that look like the training images, frame by frame. Letters are shapes with very strict rules, and a small drift that would be invisible on a face turns "SALE" into something unreadable. Because each shot is generated separately, any text that does come out right is unlikely to match the same text in the next shot. Motion makes it worse: as the camera moves, the model has to redraw the letters at a new angle every frame.

So even when one take gets the words right, you have no guarantee the next take, the next shot or the next aspect ratio will.

## The rule: generate clean, add text later

Treat every word on screen as a layer that belongs to the edit, not to the generation. That covers:

| Text type | Where it goes | Why |
| --- | --- | --- |
| Titles and hooks | Edit layer | Needs to be exact and easy to rewrite |
| Captions and subtitles | Edit layer | Changes per language and per version |
| Prices, dates, offers | Edit layer | Must be correct and may change before launch |
| Logos and brand marks | Edit layer from the real file | Brand files must not be redrawn |
| Signs and screens in the scene | Blank in generation, replaced or covered | Keeps the scene readable and consistent |

The generator's job is to deliver a good picture with room for the words. The edit's job is to put the right words in that room.

## Step 1: Ask for blank surfaces

Write prompts that describe the surface without the text: "a plain white product box with no printing", "a shop front with a blank sign board", "a phone screen showing a plain bright interface with no readable text". Many tools also accept a negative instruction such as "no text, no letters, no logos", and it is worth adding.

Blank surfaces are easier to fix than wrong ones. A clean box can take the real label in the edit. A box covered in invented letters has to be masked, patched or regenerated.

## Step 2: Reserve space for the words

Decide where the text will sit before you generate. For a 9:16 short, that usually means keeping the upper area and the lower-middle area calm, because platform interface elements and captions crowd the very bottom and the edges. Add framing language such as "subject in the lower half, plain sky above" or "product on the right, empty wall on the left".

If you deliver several aspect ratios, check the space works in each one. [The multi-aspect deliverables post](/omong-studio-journal/posts/ai-video-multi-aspect-ratio-deliverables/) covers planning the safe area across formats so a title does not end up cropped in the square version.

## Step 3: Add logos from the real file

Never ask a generator to draw a logo. Place the brand's own file as a layer and, if it needs to sit on a surface in the scene, use the editor's tracking or corner-pin tools so it follows the movement. A short, slow camera move makes this much easier, which is one more reason to keep each shot to one move, as described in [the camera movement post](/omong-studio-journal/posts/ai-video-camera-movement-one-move/).

If tracking is not working on a shot, a static logo in a corner of the frame is usually better than a wobbly one on the product.

## Step 4: Build a text style once

Choose a typeface, sizes, colours and positions for hooks, captions, prices and end cards, and save them as presets in your editor. For a repeat client, put the same details on their style sheet so every new video starts from the same look; [the repeat-client style sheet post](/omong-studio-journal/posts/ai-video-repeat-client-style-sheet/) shows what to record. Consistent type does a lot of the work of making separately generated shots feel like one piece.

## Step 5: Check the words before delivery

Add a text pass to your final QC:

- [ ] Every word is spelt correctly, including the brand and product names
- [ ] Prices, dates and offers match the client's brief
- [ ] No leftover generated letters or fake logos remain in the background
- [ ] Titles sit inside the safe area in every aspect ratio
- [ ] Captions match the voiceover
- [ ] Text stays on screen long enough to read

[The pre-delivery QC post](/omong-studio-journal/posts/ai-video-pre-delivery-qc-pass/) has the rest of the checklist this slots into.

## What about text the scene genuinely needs, like a street sign?

If the words matter to the story, generate the sign blank and add the text in the edit, tracked to the surface. If they do not matter, keep them blurred, out of focus or out of frame. Background gibberish is one of the quickest giveaways that a shot was generated, and shallow focus hides it cheaply.

## Does this also apply to translated versions?

Yes, and it is where the workflow pays off most. When every word is an edit layer, a new language means swapping text and voiceover rather than regenerating footage. [The localisation post](/omong-studio-journal/posts/localise-vertical-ad-captions-voiceover/) walks through that process, and a saved voice in [[tool:elevenlabs|ElevenLabs]] keeps the narration consistent across versions. For client sign-off on titles and offers before the edit, [[tool:gamma|Gamma]] can turn the planned text into a short review deck.

## Where kits fit

For product spots, the [AI Product Commercial & 3D Asset Prompt Studio](https://lozzy36.gumroad.com/l/product-commercial-3d-studio) includes a shot-list builder where a column for on-screen text per beat makes it clear which frames need reserved space. For episodic shorts, the [AI Short-Form Character & Motion Transfer Kit](https://lozzy36.gumroad.com/l/ai-shortform-character-kit) includes an episode storyboard sheet that can carry the hook and caption plan next to each shot.

## Let the edit own the words

Ask for clean surfaces, leave room, place logos from real files, keep one text style and check every word before delivery. The generator handles the picture; the edit handles anything that has to be read. That split keeps the text sharp, correct and cheap to change.

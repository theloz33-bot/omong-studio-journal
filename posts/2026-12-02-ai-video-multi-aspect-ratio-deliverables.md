---
title: "One Job, Three Shapes: Planning AI Video Shots for 9:16, 1:1 and 16:9 Deliverables"
slug: "ai-video-multi-aspect-ratio-deliverables"
date: "2026-12-02"
category: "Short-Form Production"
excerpt: "When a client wants the same AI video as a vertical short, a square post and a widescreen version, the shape of every shot is decided at generation. Deciding the formats before the first prompt, and framing for the tightest crop, saves regenerating half the job at the end."
description: "How to plan an AI video job that has to ship in 9:16, 1:1 and 16:9: choosing a master format, framing for crops, when to regenerate instead of crop, captions per format and a delivery checklist."
summary: "If an AI video has to ship in more than one aspect ratio, agree the list of formats before generating, pick one master shape per shot, keep the subject inside the area every crop will keep, and regenerate the shots that cannot survive a crop instead of forcing them."
tags: ["aspect ratio", "9:16", "16:9", "square video", "AI video", "deliverables", "workflow"]
tools: ["gamma"]
featured: false
---

The vertical cut is approved. Then the client adds a line: "Can we also get a square one for the feed, and a widescreen version for the website?" You open the 9:16 master, put a 16:9 frame over it, and realise the only way to fill it is to crop the character down to a forehead.

With filmed footage, an editor can sometimes shoot wide and crop later. With generated footage, the shape of each shot is decided the moment you press generate. This post is about planning for several shapes before that moment.

## Why formats have to be decided early

A generated shot has the aspect ratio you asked for, and nothing outside it. There is no extra image beyond the edge of a 9:16 take to reveal when you need a wider frame. Cropping can make a wide shot taller or a tall shot narrower, but it always throws picture away, and it can lower the effective resolution of what is left.

That is why the [client brief intake](/omong-studio-journal/posts/ai-video-client-brief-intake/) asks for formats up front. A format added after approval is not a quick export; it can mean regenerating shots, re-timing captions and checking everything again.

So the first question on any job is simple: which shapes, for which platforms, and which one matters most?

## Pick a master shape per shot

You do not need to generate every shot three times. Usually one format is the main one, the one the client is paying for, and the others are versions of it. Make that the master and design the rest around it.

| Main format | Typical use | What converts well | What converts badly |
| --- | --- | --- | --- |
| 9:16 | Short-form feeds | 1:1 by trimming top and bottom | 16:9, which needs a much wider image |
| 1:1 | Feed posts | 9:16 with added space or a background | 16:9, for the same reason |
| 16:9 | Website, presentations | 1:1 from the centre, if the subject is centred | 9:16, which keeps only a narrow slice |

The pattern is that going to a narrower or squarer shape is a crop, and going to a wider shape needs picture that does not exist. Plan the master around the widest shape you have to deliver if the wide version matters, and around the vertical if the short is the real product.

For some shots the honest answer is to generate twice: once vertical, once wide, from the same prompt, seed notes and reference images. Record both in your [generation log](/omong-studio-journal/posts/ai-generation-log-regenerate-shots/) so they can be matched later.

## Frame for the tightest crop

When one take will be cropped into other shapes, compose it for the smallest area every version will keep. Before generating, imagine the outlines of each delivery shape over the frame and keep the important things inside where they overlap.

- **Keep the subject near the centre.** A face or product at the edge of a 16:9 frame falls out of the square and vertical versions.
- **Leave headroom.** Square and vertical crops of a wide shot keep the middle, so a character framed tight at the top may lose the top of the head.
- **Watch the hands and the product.** A hand gesture or a product held at arm's length is often the first thing a crop cuts.
- **Avoid action at the edges.** Movement that enters from the side may not be visible at all in the narrower version.

For character series, consistent framing makes this easier. The three-view sheet prompts in the [AI Short-Form Character & Motion Transfer Kit](https://lozzy36.gumroad.com/l/ai-shortform-character-kit) help keep the same character recognisable whether the shot is a wide two-shot or a tight vertical close-up. For product work, the 15/30/45s shot-list builder in the [AI Product Commercial & 3D Asset Prompt Studio](https://lozzy36.gumroad.com/l/product-commercial-3d-studio) is a convenient place to add a column for the shape each shot is generated in.

## Crop, extend or regenerate?

For each shot that has to change shape, there are three options. Decide per shot, not per job.

- **Crop** when the subject sits well inside the area the new shape keeps and the remaining resolution is acceptable for the platform.
- **Extend** with a plain background, a blurred copy of the frame or a design panel when the brand style allows it. This works for text-led spots more than for character drama.
- **Regenerate** when a crop would lose the subject or the motion that makes the shot work. It costs credits and time, which is exactly why formats belong in the quote, as the [cost quote sheet](/omong-studio-journal/posts/15-second-ad-cost-quote-sheet/) suggests.

Some tools offer to generate the missing picture around a shot. The results vary, and generated edges can show the same problems as any generated image, so check them as closely as any other take.

## Captions, titles and safe areas per format

Even when the picture crops cleanly, text usually does not. A caption placed for the bottom of a 9:16 screen sits in the wrong place in a square or wide frame, and burned-in text cannot be moved after export.

- **Keep text in the edit, not in the generated shot,** so each format can have its own layout.
- **Lay out captions separately for each shape.** The [localisation post](/omong-studio-journal/posts/localise-vertical-ad-captions-voiceover/) explains why a caption file per version is easier than one burned-in master.
- **Check each platform's interface.** Buttons and account names cover different parts of the screen on different platforms, so the safe area for one shape is not the safe area for another.

If there is narration, the audio usually carries across all shapes unchanged. Keep one approved voice track and reuse it, rather than re-recording per format.

## How do I know if a 9:16 shot can become a 16:9 version?

Usually it cannot without regenerating or adding picture. A 16:9 frame is much wider than a vertical one, so a crop from a 9:16 shot keeps only a small band of the image. If a widescreen version is needed, plan or generate those shots in a wide shape from the start.

## Should I generate every shot in every aspect ratio?

No. Choose a master shape per shot, crop where the subject survives, and regenerate only the shots that a crop would break. Agreeing the formats before generating is what keeps that list short.

## Showing the plan before generating

Clients rarely think in aspect ratios until they see them. A one-page mock-up of key frames with each shape's outline drawn over it makes the decision visible. [[tool:gamma|Gamma]] can turn those frames and a short note into a simple deck to share, so the client confirms the formats before credits are spent.

Write the agreed formats into the client's [style sheet](/omong-studio-journal/posts/ai-video-repeat-client-style-sheet/), so the next job starts with the same list instead of a late request.

## Multi-format delivery checklist

- [ ] Formats and platforms agreed in the brief, with the main one named
- [ ] Master shape chosen per shot; double-generated shots noted in the log
- [ ] Subject, hands and product inside the area every crop keeps
- [ ] Crop, extend or regenerate decided per shot
- [ ] Captions and titles laid out separately for each shape
- [ ] Each version checked at full screen and against the platform interface
- [ ] Files named with the format, so versions cannot be mixed up
- [ ] Every version included in the [pre-delivery QC pass](/omong-studio-journal/posts/ai-video-pre-delivery-qc-pass/)

Formats are cheap to agree on at the start and expensive to discover at the end. One question in the brief, and one outline drawn over each key frame, is usually enough to keep a three-shape job from becoming two jobs.

---
title: "Before You Hit Send: A Pre-Delivery QC Pass for AI Video Cuts"
slug: "ai-video-pre-delivery-qc-pass"
date: "2026-11-30"
category: "Short-Form Production"
excerpt: "Most notes a client sends back on an AI video are things you could have caught yourself: a hand that melts for six frames, a mispronounced product name, a caption hidden under the app's buttons. A fixed quality-control pass, run in the same order on every cut before it leaves your machine, catches them while they are still cheap to fix."
description: "A repeatable pre-delivery QC pass for AI video: what to check in picture, sound, captions and the export file before a client sees the cut, and how to log it."
summary: "Before any AI video cut goes to a client, watch it through several times with one job per pass (picture, sound, captions and text, then the export file itself), compare it against the brief and the client's style sheet, and log what you checked, so the client's notes are about taste rather than mistakes."
tags: ["quality control", "AI video", "delivery", "client work", "checklist", "workflow"]
tools: ["elevenlabs", "gamma"]
featured: false
---

You render the cut, watch it once, and send it. An hour later the client replies: "The woman's hand looks strange at 0:07. The voice says the product name wrong. And on my phone the subtitles are behind the like button." None of these are matters of taste. They are mistakes, and every one of them was visible before you pressed send.

Generated footage makes this worse than a normal edit, because a shot can look right at full speed and still contain a few broken frames. A single viewing on a large monitor is not enough. What helps is a short, fixed quality-control pass that you run the same way on every cut.

## Why one viewing misses things

When you watch your own edit, you watch the story, not the corner where a background figure briefly grows a second arm. You also tend to watch on the screen you edited on, at the volume you mixed at, which is rarely how the client or their audience will see it.

The fix is to split the review into separate passes, each looking for one kind of problem. The [revision rounds post](/omong-studio-journal/posts/ai-video-revision-rounds-feedback/) explains why rounds are the expensive part of a job; a QC pass is how you stop spending them on errors.

## Pass 1: picture

Watch with the sound off. Without the voice and music pulling you along, odd frames are much easier to see.

- **Hands, faces and teeth.** These are where generated shots most often break. Scrub slowly through any shot where hands move or a face turns.
- **Objects that change.** A cup that becomes a bowl, a logo that loses a letter, a sleeve that changes colour between cuts.
- **Character match.** Compare each character against the approved reference, not against your memory of it. The [character consistency post](/omong-studio-journal/posts/consistent-ai-characters-9-16-short-form/) covers why references drift.
- **Colour jumps between shots.** If two neighbouring shots look like different days, see the [colour matching post](/omong-studio-journal/posts/ai-shot-color-match-look/).
- **The first and last frames.** The first frame is often the thumbnail; the last frame may loop back to the first on short-form platforms.

When you find a bad shot, write down the timecode and the shot name, then check your [generation log](/omong-studio-journal/posts/ai-generation-log-regenerate-shots/) to see whether you can regenerate it with the same settings or need to cut around it.

## Pass 2: sound

Now close your eyes, or look away from the screen, and listen.

- **Names and numbers.** Every brand name, product name, price and date the voice says. Generated voices are confident even when they are wrong.
- **Clicks, breaths and cut-offs** at the start and end of each voice line.
- **Music against voice.** Can you understand every word over the music on small speakers?
- **Loudness.** Check the mix against the target you agreed for the platform. The [audio mastering post](/omong-studio-journal/posts/faceless-podcast-audio-mastering-lufs/) explains loudness targets and the chain order.

If a line is wrong, fix it at the source. With [[tool:elevenlabs|ElevenLabs]] you can regenerate a single line with the saved voice and drop it into the timeline, rather than re-rendering the whole voiceover. Keep the corrected spelling or phonetic trick that made the name come out right, and add it to the client's [style sheet](/omong-studio-journal/posts/ai-video-repeat-client-style-sheet/) so you do not have to rediscover it next time.

## Pass 3: captions and on-screen text

Read every word, slowly, against the script. Then check where the text sits.

- **Spelling and line breaks.** A wrong word is easy to miss when it flashes past.
- **Timing.** Each caption should appear with its line and not linger into the next one.
- **Safe areas.** On vertical platforms, the bottom and right edges are covered by buttons, captions and the account name. Check on a phone, in the real app if you can, or with a safe-area overlay.
- **Generated text in the picture.** Signs, labels and screens inside generated shots often contain nonsense letters. Either replace them, blur them, or cut the shot.

## Pass 4: the file itself

The last pass is not about the video at all, but about what you are sending.

| Check | What to confirm |
| --- | --- |
| Format | Aspect ratio and resolution match the brief |
| Length | Duration matches the agreed length, including any end card |
| Versions | Every requested version is present: with and without captions, each language, each length |
| File name | Client, project, version number and date, following your naming rule |
| Playback | The exported file plays from start to finish on a second device |
| Brief | Every item in the [intake brief](/omong-studio-journal/posts/ai-video-client-brief-intake/) is either in the cut or explained in your message |

Playing the exported file, not the timeline, matters. Export settings, a missing font or a dropped audio track only show up in the file the client will actually open.

## Watch it the way the client will

After the four passes, watch the finished file once more, on a phone, at a normal volume, from start to finish without stopping. This is the closest you will get to the first viewing your client has. If something bothers you now, it will bother them too.

For product spots, also check the product itself: is it shown long enough, is the label readable, does the logo appear where the client expects it? The [AI Product Commercial & 3D Asset Prompt Studio](https://lozzy36.gumroad.com/l/product-commercial-3d-studio) includes a shot-list builder for 15, 30 and 45 second spots, which is a useful thing to check the final cut against. For episodic character work, the [AI Short-Form Character & Motion Transfer Kit](https://lozzy36.gumroad.com/l/ai-shortform-character-kit) has the three-view sheet prompts that make the character comparison in pass 1 quicker.

## Log what you checked

Keep a short QC note with each delivery: the version number, the date, which passes you ran, what you found and what you fixed. Store it in the job folder, next to the export, as described in the [project folder post](/omong-studio-journal/posts/ai-video-project-folder-backup-archive/).

The note pays off when a client says "this was already wrong in the last version": you can check. Over several jobs it also shows which problems keep coming back.

If the client prefers a summary of what changed between versions, [[tool:gamma|Gamma]] can turn the QC note and a few before-and-after frames into a short deck to send with the cut.

## How many times should you watch an AI video before delivering it?

Several times, with one job per pass: picture with the sound off, sound without watching, captions and text against the script, and the exported file itself. Then once more on a phone, from start to finish.

## What do clients most often catch that the editor missed?

The problems this pass is built around: broken hands or faces for a few frames, a mispronounced name, captions hidden under the platform's buttons, and generated text that does not read as real words.

## Pre-delivery checklist

- [ ] Picture pass with sound off: hands, faces, objects, character match, colour, first and last frames
- [ ] Sound pass: names and numbers, clicks, music against voice, loudness
- [ ] Caption pass: spelling, timing, safe areas, generated text in shots
- [ ] File pass: format, length, versions, file name, playback on a second device
- [ ] Compare against the brief and the client's style sheet
- [ ] One full viewing on a phone
- [ ] QC note saved in the job folder

A client's notes should be about whether the video works, not about things you could have found yourself. A fixed pass before every delivery is how you keep the conversation there.

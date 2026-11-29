---
title: "A Style Sheet for Repeat Clients: Keeping Every AI Video Job in the Same Look"
slug: "ai-video-repeat-client-style-sheet"
date: "2026-11-29"
category: "Short-Form Production"
excerpt: "The second job for a client is where AI video drifts: a slightly different character, a new voice, captions in another font. A short style sheet kept per client, with locked references, prompt fragments, voice settings and caption rules, makes the tenth video look like it came from the same studio as the first."
description: "How to build a per-client style sheet for AI video work: what to lock after the first approved job, how to store reference files and prompt fragments, and how to keep it current."
summary: "After the first approved job for a client, write down what the client signed off on (reference images, prompt fragments, voice, music direction, caption style and format) in one style sheet stored with their jobs, and start every later job from that sheet instead of from memory."
tags: ["style guide", "repeat clients", "AI video", "brand consistency", "freelance", "workflow"]
tools: ["elevenlabs", "gamma"]
featured: false
---

The first video for a new client takes a week of back-and-forth, and at the end everyone is happy. A month later the same client asks for another one. You open a new project, write fresh prompts from memory, pick a voice that sounds about right, and send the cut. The reply: "Is this the same character? The voice is different. And the captions used to be yellow."

The second video was fine on its own. It just did not match the first, and for a client building a channel, matching is most of the point. The fix is a short document, written once and updated after each job: a style sheet for that client.

## Why repeat work drifts with AI footage

On a traditional shoot, the same presenter, the same set and the same camera settings carry over between jobs almost by default. With generated footage, every one of those things is recreated each time from a prompt and a reference, so small differences pile up:

- **Prompts get rewritten.** A character described in slightly different words comes back with slightly different features.
- **References get lost.** The image that anchored the character on job one is buried in an old download folder.
- **Settings are not recorded.** Aspect ratio, resolution, the voice model and its settings, the music mood: each one is a choice that was made once and then forgotten.
- **Approval lives in someone's inbox.** The client approved a specific look, but nobody wrote down which version.

The [generation log](/omong-studio-journal/posts/ai-generation-log-regenerate-shots/) solves this for a single shot you need to remake. A style sheet does the same job one level up, for everything a client expects to stay the same across jobs.

## When to write it

Write the style sheet at the end of the first job, right after the client approves the final cut. That is the one moment when you know exactly what they accepted, and the files are still at hand.

Do not write it from the brief. The [one-page intake](/omong-studio-journal/posts/ai-video-client-brief-intake/) records what the client asked for; the style sheet records what they approved, which is often different after a revision round or two.

## What goes on the sheet

Keep it to one or two pages, or nobody will read it before the next job.

| Section | What to record |
| --- | --- |
| Format | Aspect ratio, resolution, typical length, platforms it runs on |
| Characters | Name used internally, approved reference images, the prompt fragment that describes them |
| Products and logos | Approved product shots, logo files, where the logo appears and for how long |
| Look | Two or three approved frames, lighting and colour notes, anything the client rejected |
| Voice | Voice name and provider, settings used, language, pronunciation of brand and product names |
| Music | Mood and tempo of approved tracks, anything the client asked to avoid |
| Captions | Font, size, colour, position, burned in or separate, how many words per line |
| Sign-off | Who approves, how they prefer to receive cuts, how many revision rounds the quote covers |

The "anything the client rejected" notes are worth as much as the approved ones. A colour or a camera move that was turned down once will be turned down again.

### Prompt fragments, not full prompts

Store the parts of the prompt that must stay fixed as separate, reusable fragments: one for each character, one for the overall look, one for the product. A new job then starts by combining fixed fragments with the new scene description, instead of rewriting everything.

If the client has a recurring character, a three-view reference sheet is the most useful thing you can store. The [AI Short-Form Character & Motion Transfer Kit](https://lozzy36.gumroad.com/l/ai-shortform-character-kit) includes three-view sheet prompts and an episode storyboard sheet built for exactly this kind of series work, and the [character consistency post](/omong-studio-journal/posts/consistent-ai-characters-9-16-short-form/) explains how those sheets are used across episodes.

## Where to keep the files

The sheet itself is only useful if the files it points to still exist. Give each client a folder that sits above their individual jobs:

- `client-style/style-sheet` for the document
- `client-style/refs` for approved character, product and look references
- `client-style/voice` for a short approved voice sample and the settings
- `client-style/captions` for a caption template or a screenshot of the approved style

Each job folder, set up as in the [project folder post](/omong-studio-journal/posts/ai-video-project-folder-backup-archive/), then starts by copying or linking from this folder rather than hunting through old jobs. Back it up with the same routine as the jobs themselves.

## Voice and captions: the easiest things to lose

Clients notice a changed voice faster than almost anything else. If you use [[tool:elevenlabs|ElevenLabs]], save the voice in your account under a name that includes the client, write the settings on the sheet, and keep a short approved sample. Before rendering a new script, play the sample next to one new line and listen for a mismatch.

Write down how brand and product names are pronounced, and how you got the voice to say them correctly. That fix is easy to forget and tedious to rediscover.

Captions drift in quieter ways: a slightly different size, a line break in a new place. A screenshot of one approved caption frame, stored with the sheet, settles most questions. If the client may want other languages later, note that captions stay off the master, as in the [localisation post](/omong-studio-journal/posts/localise-vertical-ad-captions-voiceover/).

## Sharing the sheet with the client

Some clients never ask to see it. Others appreciate a copy, because it shows what you will keep consistent and gives them one place to request a change. If you send it, a tidy deck reads better than a raw table; [[tool:gamma|Gamma]] can turn the sheet and the approved frames into a short presentation without building slides by hand.

Either way, agree on one rule: when the client wants something on the sheet to change, the change is written onto the sheet, with the date, before the next job starts.

## What should an AI video style sheet for a client include?

Format, characters with their approved references and prompt fragments, products and logos, the approved look and what was rejected, voice and pronunciation, music direction, caption style and who signs off.

## When should you write the style sheet?

At the end of the first job, right after the client approves the final cut, while the approved files are still at hand.

## Keeping it current

A style sheet that is never updated becomes a record of an old campaign. After every job, spend a few minutes on three questions:

1. Did the client approve anything new that should now be fixed, like a new character or a new caption colour?
2. Did they reject anything that should be added to the "avoid" notes?
3. Did any setting change because a tool changed, and is the new setting written down?

Date each change. When a client says "go back to how it looked in spring", the dated notes and the stored references are what let you do it.

## Checklist for the next job from a repeat client

- [ ] Open the style sheet before writing any prompt
- [ ] Copy references, voice sample and caption template into the new job folder
- [ ] Build prompts from the stored fragments plus the new scene
- [ ] Compare one new voice line with the approved sample
- [ ] Check the first frames against the approved look frames
- [ ] Update the sheet with anything newly approved or rejected

The first job for a client is where you find their look. The style sheet is how you keep finding it, without starting the search again every time they come back.

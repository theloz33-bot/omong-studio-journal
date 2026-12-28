---
title: "Directing Performance in AI Video: Prompting Expressions and Gestures That Read on a Phone Screen"
slug: "ai-video-character-performance-expressions"
date: "2026-12-28"
category: "Short-Form Production"
excerpt: "AI characters often look right but act wrong: a blank stare on an emotional line, a grin that arrives too early, or hands that wave for no reason. Directing one clear emotion and one readable action per shot, in plain prompt language, makes generated performances easier to read on a small vertical screen."
description: "How to direct character performance in AI video prompts: one emotion and one action per shot, describing visible behaviour instead of abstract feelings, timing expression changes, and reviewing takes for acting rather than just artifacts."
summary: "To get readable performances from AI video characters, give each shot one emotion and one visible action, describe what the face and body physically do instead of naming abstract feelings, keep expression changes slow and late in the shot, and review takes for acting as well as for visual errors."
tags: ["AI video", "character performance", "facial expression", "prompting", "short-form", "directing"]
tools: ["elevenlabs", "gamma"]
featured: false
---

A generated character can have a perfect face, consistent clothing and clean hands, and still ruin the scene. The line is meant to be a quiet apology, but the character smiles brightly. The punchline lands, but the reaction arrives a second too early. Or the character talks with hands moving constantly, as if every sentence needs a gesture. None of these are technical artifacts. They are acting problems, and in AI video the prompt is where acting is directed.

Short-form makes this harder, not easier. On a phone screen the face is small, the shot is short, and the viewer decides quickly whether the moment feels real. A performance that is muddy or overloaded reads as "AI" even when the image itself is clean.

## Why AI performances drift toward blank or overacted

Most generation models respond to the words in a prompt, not to the intention behind them. If a prompt only says "a sad woman", the model has to guess what sadness looks like, and it may pick a neutral face with a slight frown, or an exaggerated, theatrical cry. If a prompt stacks several emotions, such as "surprised, then happy, then thoughtful", the model may try to show all of them at once or rush through them in a few seconds.

The result is usually one of two extremes: a blank, mannequin-like face, or an overacted face that changes too often. Both come from the same cause, which is a prompt that names feelings without describing behaviour.

## How do you prompt a specific facial expression in AI video?

Describe what the face and body physically do rather than naming the emotion alone. Instead of "she is nervous", write something like "she glances down, presses her lips together, and slowly looks back up at the camera". Visible actions give the model something concrete to animate, and they read more clearly on a small screen than an abstract label.

A practical way to write it is a short performance line inside the shot prompt:

- **One emotion:** the single feeling the viewer should take from this shot.
- **One visible action:** the physical behaviour that shows it, such as a small nod, a held breath, a slow turn of the head, or eyes moving to an object.
- **Intensity:** subtle, moderate or strong, written in words, so neighbouring shots stay at a similar level.

Keep the performance line consistent with the rest of the prompt. If a character sheet defines the character as calm and reserved, a sudden wide-mouthed laugh will feel off-model even if the face is technically consistent. The same discipline you use for [keeping AI characters consistent](../consistent-ai-characters-9-16-short-form/) applies to personality and body language, not just to faces and outfits.

## One emotion and one action per shot

The simplest rule for short-form AI video is one emotion and one action per shot. If the story needs a change, such as confusion turning into relief, split it across two shots and let the cut do the work. A cut between a confused close-up and a relieved close-up usually reads better than one generated clip trying to morph between them.

This also makes regeneration cheaper in time and effort. When a shot only has one job, it is easy to see whether the take did that job, and easy to regenerate only the shot that failed. It fits naturally with [planning shot sizes and coverage](../ai-video-shot-sizes-coverage/): close-ups carry expressions, medium shots carry gestures, and wide shots carry posture and movement through space.

## Timing expressions against the voiceover

Performance is partly timing. A reaction that lands before the line it reacts to breaks the moment, and a reaction that lands too late feels slow. When you [record the voiceover first](../ai-video-voiceover-first-timing/), each line already has a fixed length, so you can write the performance around it: "listens with a neutral face, then a small smile in the last second".

Generating narration and character lines with a saved voice in [ElevenLabs](https://try.elevenlabs.io/j3vxlnhpi2d3) keeps the delivery and timing consistent across takes, which makes it easier to judge whether the visual performance matches. For talking shots, the same timing discipline helps the mouth and the face agree; the notes on [AI talking heads and lip sync](../ai-talking-head-lip-sync/) cover that side of the problem.

As a general habit, place expression changes late in a shot rather than at the start. A character who holds a neutral or listening face and then reacts gives you a clean head to trim, and it lets the edit decide exactly where the reaction lands.

## Hands and gestures: less is more

Hands are where AI performances most often overact. Models tend to add gestures to fill time, and constant hand movement draws the eye away from the face and increases the chance of visual errors. Unless the gesture is the point of the shot, ask for still or resting hands: "hands resting on the table", "arms relaxed at her sides", "holding the cup with both hands".

When a gesture matters, name exactly one and say where it happens: "he points at the screen once", "she lifts the product toward the camera". A single deliberate gesture reads as direction; three vague ones read as noise.

## How do you review AI takes for acting, not just artifacts?

Watch each take once with the sound off and ask whether the face alone tells you the intended emotion, then watch it with the voiceover and ask whether the reaction lands at the right moment. A take can be free of glitches and still fail this test, and a take with a small fixable flaw can pass it and be the better keeper.

Add three acting questions to your usual pass when [reviewing takes and picking keepers](../ai-video-reviewing-takes-picking-keepers/):

1. **Readability:** Can you name the emotion without hearing the line?
2. **Intensity match:** Is the performance at the same level as the shots before and after it?
3. **Timing:** Does the reaction happen where the script needs it, or can a trim fix it?

If a performance is close but slightly early or late, trimming the head or tail often fixes it. If the emotion itself is wrong, regenerate with a clearer performance line rather than trying to rescue it in the edit. A neutral [cutaway or insert shot](../ai-video-cutaways-insert-shots/) can also cover a moment where no take carries the reaction convincingly.

## Sharing the performance plan before generating

When a client or collaborator is involved, agree on the performance before spending generations. A short visual page that lists each shot with its emotion, action and intensity, built in [Gamma](https://gamma.app/), lets someone approve the tone in a few minutes, and it avoids late notes like "make her look happier" after most shots are done.

## Quick wrap-up checklist

- [ ] Give every shot one emotion and one visible action
- [ ] Describe physical behaviour, not just emotion labels, in the prompt
- [ ] Write intensity in words and keep it consistent across a scene
- [ ] Place expression changes late in the shot and time them to the voiceover
- [ ] Ask for still hands unless a single named gesture is the point of the shot
- [ ] Review takes with the sound off for readability, then with audio for timing

If you produce recurring characters for vertical series, the [AI Short-Form Character & Motion Transfer Kit](https://lozzy36.gumroad.com/l/ai-shortform-character-kit) includes character sheet prompts and an episode storyboard sheet that pair with this kind of shot-by-shot performance planning. For music-video work, the [Cinematic AI MV & Suno v6 Prompt Vault](https://lozzy36.gumroad.com/l/ai-mv-suno-prompt-vault) organises shot prompts by song section, which makes it easier to decide where an emotional beat belongs.

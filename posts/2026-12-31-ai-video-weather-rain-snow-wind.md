---
title: "Rain, Snow and Wind in AI Video: Directing Weather That Stays Consistent Across Shots"
slug: "ai-video-weather-rain-snow-wind"
date: "2026-12-31"
category: "Short-Form Production"
excerpt: "Weather in AI video reads as part of the scene when the prompt defines its direction, its intensity and its visible effect on the subject. Record those choices and repeat them in every shot of the same sequence."
description: "How to direct rain, snow and wind in AI video: choose a direction and intensity, prepare the first frame, keep weather consistent across cuts and review takes."
summary: "To direct weather in AI video, choose one dominant weather condition per shot, specify its intensity and direction, start from a frame that already shows its effects, and keep a weather note for the rest of the sequence."
tags: ["AI video", "weather", "rain", "snow", "prompting", "continuity"]
tools: ["elevenlabs", "gamma"]
featured: false
---

A singer stands in gentle snow in the opening shot. In the next angle, the flakes are blowing sideways and the street behind her is dry. When weather changes for no story reason, the cut feels like a jump to another day, even if the character and the location otherwise match.

Treat weather as a continuity element with its own notes. The workflow below is a planning method for composing and reviewing shots; the prompts are illustrative examples rather than records of a particular generation.

## Decide what the weather should do for the story

Start by writing why the scene has this weather. Light snow can make a quiet street feel still. Wind pulling at a coat can add urgency. Rain on a window lets an indoor scene suggest what is happening outside without hiding the performer.

If the weather carries no purpose, leave it out. Falling particles add motion across the whole frame, and too much of it can make a face or a product label harder to read. Choose one dominant condition for each shot instead of combining heavy rain, dense fog and strong wind in a single prompt. You can add a second element later if the first take is easy to read.

Use weather to mark a change only when the story itself changes. A cut from a winter street to a memory of summer is clear if the viewer can see that the time and place have shifted. Within one continuous sequence, keep the conditions steady.

## How do you write a weather prompt for AI video?

Describe the subject and its action first, then name one weather condition, its intensity, its direction and the visible effect it has on the scene. Keep the camera instructions separate so each part of the prompt does a clear job.

For example:

> A man in a dark green coat stands under a bus shelter and slowly turns his head toward the street. Light rain falls straight down beyond the roof. The pavement is wet. His coat stays dry under the shelter. The camera remains still.

This version says where the rain is and where it is not. Compare that with "a dramatic rainy scene", which leaves the intensity, the shelter and the character's reaction open.

Useful details to specify:

- **Intensity:** a few flakes, light rain, steady snowfall.
- **Direction:** falling straight down, or drifting from the left side of the frame to the right.
- **Placement:** outside a window, behind the character, across the whole street.
- **Effect:** wet pavement, snow settled on a bench, a scarf moving in the wind.

## Prepare the first frame for the weather

The weather should already have left traces when the shot begins. If a character walks through snow, the starting image should show snow on the ground. If rain has been falling, show wet surfaces and, where appropriate, damp clothing.

Decide early whether the environment is sheltered. An awning, a window or an umbrella gives you a boundary between exposed and protected areas. Draw or inspect that boundary before animating the image, and include it on your [location reference sheet](../ai-video-location-reference-sheet/).

Also consider contrast. Pale snow is easier to see against a darker wall or coat than against a white sky. Rain can stand out against a softly lit background. Keep the main subject distinguishable from the particles, using the same framing decisions you make for [depth of field and focus](../ai-video-depth-of-field-focus/). If you need a product to remain readable, place it where the weather does not cover its front.

## Keep a weather note for every angle

Write a short weather note beside your shot list and paste the relevant details into each prompt for that location.

| Detail | Example note | What to look for in the cut |
| --- | --- | --- |
| Condition | Light snowfall | No shot suddenly switches to rain |
| Direction | Drifting left to right on the main angle | Reverse angles still match a consistent environment |
| Ground | Thin layer of snow on the pavement | The ground does not become bare |
| Subject | A few flakes on the shoulders, dry face | Clothing does not change state between cuts |
| Shelter | Character stands beneath an awning | Particles do not fall through the roof |

Direction needs a little interpretation. If the camera moves to the opposite side of the scene, wind that looked left-to-right may appear right-to-left. Use a landmark from the location to decide which direction the wind travels through the space, and compare neighbouring shots with your [screen direction](../ai-video-screen-direction-eyelines/) notes.

When a character moves from outside to inside, decide how much of the weather follows them. A wet umbrella or snow on the shoulders can connect the two locations. Add these details to your [wardrobe and prop continuity](../ai-video-wardrobe-prop-continuity/) record.

## Review weather separately from the performance

After watching a take for the main action, watch it again while following only the weather.

- [ ] Particles keep a consistent direction during the usable part of the shot.
- [ ] Rain or snow does not pass through roofs, umbrellas or closed windows.
- [ ] Hair and clothing respond in the same direction as the wind.
- [ ] The face, hands or product remain readable.
- [ ] The ground and the character's clothing match the shots before and after.

If the problem appears only at the beginning or the end, trim that part away. If the weather overwhelms the whole shot, reduce its intensity or move the action under shelter before generating another take. Record which change you made in your [generation log](../ai-generation-log-regenerate-shots/), and change one detail at a time so you can tell what the revised prompt was asking for.

## When should weather be added during editing?

Add weather in the edit when the generated performance is good but the particles are distracting or inconsistent, or when several shots need the same light snowfall or rain over otherwise clean footage. Use an overlay that you have permission to use, and check how it looks over the subject.

An overlay usually sits on top of the picture, so it does not by itself make the ground wet or move the character's clothes. Prepare the underlying image with compatible surfaces, and mask the overlay where a roof or a foreground object should block the particles. You can use the same approach for other minor visual fixes described in [fixing AI video artifacts in post](../ai-video-fixing-artifacts-in-post/).

Sound helps connect the shots. A continuous rain or wind bed under several cuts suggests that the viewer is still in the same place. Lower that bed when a character speaks. If the video needs narration, [[tool:elevenlabs|ElevenLabs]] can generate the voice track, which you can place above the weather ambience. Some outbound links are affiliate links, and Omong Studio may earn a commission at no extra cost to you.

For music videos that move a performer through different outdoor scenes, the [Cinematic AI MV & Suno v6 Prompt Vault](https://lozzy36.gumroad.com/l/ai-mv-suno-prompt-vault) organises shot prompts by camera move and section of a song. For a recurring character in a vertical series, the [AI Short-Form Character & Motion Transfer Kit](https://lozzy36.gumroad.com/l/ai-shortform-character-kit) provides character prompts and an episode storyboard sheet.

Before your next outdoor scene, add a weather row to the shot list and fill it in before you write the prompts.

---
description: "Relight the open level to a mood such as sunset, night, overcast or eerie, with before and after screenshots."
argument-hint: "<mood>"
disable-model-invocation: true
---
If no mood is given, ask which one (suggest sunset, night, overcast or eerie) and stop.
Only change lighting and atmosphere; don't move or edit other actors.

## 1. Before
- Take a screenshot of the level as it is.
- Check which lighting actors exist: directional light, sky light, sky atmosphere, height fog, post process volume. Reuse them and add only what's missing.

## 2. Relight
- Set them to the mood: sun angle and color, sky and fog color and density, exposure and color grading.
- Keep the level playable. For night, use a dim cool moonlight instead of turning everything off.

## 3. After
- Take an after screenshot from the same view.
- Editor screenshots can look darker or brighter than the game because of auto exposure, so judge by your settings as well as the image, and adjust at most once.
- Show both screenshots and list what you changed so it can be tweaked or undone.

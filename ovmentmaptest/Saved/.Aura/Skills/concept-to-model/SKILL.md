---
description: "Turn an idea or a reference image into four matching views and then a 3D model, checking with you before spending credits."
argument-hint: "<what to make, or attach an image>"
disable-model-invocation: true
---
If there is no description and no attached image, ask what to make and stop.

## 1. Front view
- One image of the object: front view, straight on, orthographic look, whole object centered with a small margin.
- Flat even lighting with no shadows, plain white background (mid grey if the object is white).
- With an attached image: edit_images with it as input, keeping the design. Otherwise: generate_images, square, 1 variation.
- Don't stop here; go straight to the views.

## 2. Left, back and right views
- edit_images, one call per view, with the front image as input.
- Ask for the same object turned 90, 180 or 270 degrees: same scale, framing, height on the canvas, lighting and background, orthographic, nothing else changed.
- Name the sides the way generate_model_from_image defines left_image and right_image.
- If a view clearly doesn't match the front, redo it once, then move on and mention any remaining mismatch.
- Show all four and ask: "Generate the 3D model from these? It uses 3D generation credits." Then wait.

## 3. Model
- On yes: generate_model_from_image with the front as image_file plus left_image, back_image and right_image, default settings.
- If the user's plan doesn't include 3D generation, say the images are ready to use and stop.

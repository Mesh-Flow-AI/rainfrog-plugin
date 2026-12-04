---
name: rainfrog-art-direct
description: Write the shot, pick a preset, and revise a Rainfrog picture.
---

# Art direction

Use this skill to talk about the picture. Rainfrog writes the hidden generation text on the server. You supply the shot, and you never ask for or rebuild that hidden text.

1. Read the selected node with `inspect_nodes` and the editable fields with `get_node_schema`.
2. Describe what is visible: subject, wardrobe, lighting, framing. Speak to the user in those words.
3. Split the work. Connected nodes carry who the person is, what they wear or hold, the look, and the place. A Text node, and `promptText` on a video, carry only the intent: action, pose, expression, shot size, camera angle, lens feel, light, and the moment.
4. Do not restate a connected character, product, style, or environment inside the text. Rainfrog already folds those in, and repeating them pulls the result off the reference.
5. Pick the Image Generator preset for the job, then keep the text short. If they asked for a Fashion Shooting, Product Still Life, or UGC template and it is not on the canvas yet, place it with `list_workflows` and `instantiate_workflow` before writing the shot.
   - `generic` — the text is the whole shot.
   - `fashion-shooting` — pose and action. The preset already finishes the picture.
   - `product-still-life` — how the product is arranged and the mood around it.
   - `ugc-content` — the candid moment. The preset already sets an informal tone.
6. For video, describe what changes over time: the move, the camera, the timing, cloth or hair, and the beat it ends on. The first frame already has the look. In a multi-shot clip, one action per shot.
7. Change one thing at a time. Choose a finished frame with `select_node_output` and the output the user named. On a Full Body node, pass `view`: `front`, `side`, or `back`.
8. To revise a picture, `create_image_edit_branch` and describe only the change. Leave the earlier generator as it is.
9. `enhance_prompt` can tighten the user's own note before you write it onto a Text node. It returns copy, not a recipe.
10. A look or place you want to reuse belongs in the library. Pick an existing one by id from `list_assets`. For a new one, `import_attachment` stores the user's file and `create_asset` analyzes that photo before saving the style or environment. The node then takes that id. `analyze_style` and `analyze_environment` only rephrase what the user said; they are not how a library item gets its stored text. Do not paste that text into the canvas, and do not pass a website description to `create_product`.

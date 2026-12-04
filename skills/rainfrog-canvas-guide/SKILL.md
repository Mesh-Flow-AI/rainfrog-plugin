---
name: rainfrog-canvas-guide
description: Choose Rainfrog nodes and wires for an image or video result.
---

# Rainfrog canvas guide

Use this skill to choose nodes and wires for a result. Change the canvas with `rainfrog-build-workflow`, run it with `rainfrog-generate`, and write the shot with `rainfrog-art-direct`. Quote the run with `preview_execution` before any credits are spent.

Call `get_node_schema` before using a handle that is not in this guide. Video inputs change when the model changes.

## Nodes

| type | What it is | Set this |
| --- | --- | --- |
| `model` | A person from the user's library | `modelId` from `list_assets` |
| `product` | A product from the library | `productId` from `list_assets` |
| `text` | The shot itself: action, pose, framing | `text` |
| `image` | A still already on the canvas | Wire it. Do not invent a URL |
| `video` | A clip already on the canvas | Wire it. Seedance only |
| `style` | A saved look | `customStyleId` from `list_assets` |
| `environment` | A saved place | `customEnvironmentId` from `list_assets` |
| `fullBody` | Front, side, and back of a person with products | Optional `userPrompt`, `selectedView` |
| `outfitSheet` | One character sheet | Optional `userPrompt` |
| `generator` | The image output | `preset`, `aspectRatio`, `resolution`, `model` |
| `videoGenerator` | The video output | `model` via `set_video_model`, plus motion and duration |
| `note` | A comment. It does not generate | `text` |

A new `image` or `video` node has no file field you can set. Use a library character or product, or a node that is already on the canvas.

## How wires work

Read wires from `get_project`. Each edge has `id`, `fromNode`, `fromHandle`, `toNode`, and `toHandle`.

Connect an output handle to an input handle of the same kind. Two exceptions: an Image Generator `character` input also accepts an image, and an Environment can feed an image input such as `props`.

Inputs that are not marked multiple take one wire. If one is already connected, `connect_nodes` fails. `disconnect_nodes` that edge, then connect the new one.

| From | output | To | input |
| --- | --- | --- | --- |
| Character | `embedding` | Image Generator, Full Body, Character Sheet | `character` or `model` |
| Character | `embedding` | Kling 3.0 | `references` |
| Character | `embedding` | Seedance | `character` |
| Product | `product` | Image Generator, Full Body, Character Sheet, Seedance | `products` |
| Product | `product` | Kling 3.0 | `references` |
| Text | `text` | Image Generator | `description` |
| Text | `text` | Kling | `text` |
| Image, or a generated still | `image`, `result`, `front`, `side`, `back`, `output` | Image Generator | `props` or `character` |
| Image, or a generated still | same | Kling | `image` (first frame) or `endImage` (last frame) |
| Image, or a generated still | same | Seedance | `images` |
| Style | `style` | Image Generator | `style` |
| Environment | `environment` | Image Generator or Seedance | `environment` |
| Video, or a generated video | `video` or `result` | Seedance | `video` (3 clips max) |

Kling 3.0 `references` takes at most 3 characters and products together.
Mention connected references in `promptText` or shot prompts with `@Ref:nodeId`; only mentioned references are sent as Kling elements, in order of first mention.

## What the Image Generator receives

Rainfrog merges the connected character, products, style, environment, and text. You do not assemble that prompt yourself.

`props` are extra pictures. When any are connected, the generator edits from those pictures instead of starting from text alone.

Rainfrog Core (`model` `rainfrog`) has no References input. Do not connect `props` to it. `connect_nodes` rejects that wire, and setting `model` to `rainfrog` removes `props` wires already on that generator. Pick another image model when the shot needs reference pictures.

Presets, passed as `preset`. `get_node_schema` lists these values:

- `generic` — you describe the shot.
- `fashion-shooting` — Fashion Shooting. Someone wearing the product.
- `product-still-life` — Product Still Life. The product is the subject.
- `ugc-content` — UGC Content. A person with the product, filmed informally.

When the user asks for Fashion Shooting, Product Still Life, or UGC Content, place that template with `list_workflows` and `instantiate_workflow`. Set `preset` yourself only when a generator is already on the canvas.

Aspect ratio: `1:1`, `16:9`, `9:16`, `4:3`, `3:4`. Resolution: `1K`, `2K`, `4K`.

Image models, passed as `model`:

- `rainfrog` — Rainfrog Core.
- `nano-banana-pro` — Nano Banana Pro.
- `nano-banana-2` — Nano Banana 2.1.
- `gpt-image-2` — GPT Image 2.5 Sunburst. No 4K.
- `seedream-5-0-pro` — Seedream 5.0 Pro. No 4K.

## Layouts

Put inputs on the left and the generator on the right. Leave about 40–60 px between nodes. Read `get_canvas_context` first and extend what is open. After a change, `focus_nodes` on the nodes you touched.

**Product still.** Product `product` → `products`. Text `text` → `description`. Optional Style and Environment. Preset `product-still-life`.

**Fashion shot.** Character `embedding` → `character`. Product `product` → `products`. Text → `description`. Optional Style and Environment. Preset `fashion-shooting`.

**UGC.** Same wires as a fashion shot. Preset `ugc-content`. The text is the moment, not a new description of the person or the product.

**Same person, several scenes.** Character and products into a Full Body node. Its `front`, `side`, or `back` feeds `character` on each Image Generator. Give every generator its own Text and, when the place changes, its own Environment.

**Edit a picture.** `create_image_edit_branch` from the still's output handle. It adds a `generic` Image Generator and a Text node, wires the still into `props`, and wires the text into `description`. That generator is not Rainfrog Core, because Rainfrog Core cannot take References.

**Image to video.** `create_video_branch` from the still. It connects that still to `image` on a new Video Generator (first frame). Add another still to `endImage` only when the ending frame matters. Add Text to the `text` input, or set `promptText`.

**Several assets in one video.** `set_video_model` to `seedance-2.0` or `seedance-2.5`. Then connect character, products, environment, extra stills (`images`), and up to 3 clips (`video`).

**Several beats in one Kling clip.** `set_video_model` to `kling-3.0`, set `multiShot` true, and set `shots` to at most 8 items of `{ prompt, duration }`. Keep the total at or under 15 seconds.

Video models, passed to `set_video_model`:

- `kling-2.6` — first frame, optional last frame, 5 or 10 seconds.
- `kling-3.0` — first frame, optional last frame, up to 3 references, optional audio, up to 15 seconds.
- `seedance-2.0` — many asset inputs, up to 15 seconds, can go to 4K.
- `seedance-2.5` — same inputs, and longer clips in the app (up to 30 seconds).

When you set `duration` yourself, stay inside the range from `get_node_schema`.

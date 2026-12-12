---
name: rainfrog-generate
description: Quote and run image or video generation on a Rainfrog canvas.
---

# Generate in Rainfrog

Use this skill to spend credits. Build the graph first with `rainfrog-build-workflow`.

1. Choose the `run_workflow` mode first, then call `preview_execution` on that node with the same mode. Show the total credit quote, each planned step's cost, and any `missingInputs` before the user approves. Do not guess a price.
2. Pick the image model for the job, then pass `model` on `add_node` or `update_node`. Rainfrog Core is the default only when the user does not name a model, and only on an Image Generator. Use a dropdown id or the name they said: `rainfrog`, `nano-banana-pro`, `nano-banana-2`, `gpt-image-2` (GPT Image 2 / GPT Image 2.5 Sunburst), or `seedream-5-0-pro`. The named model wins. There is no pro/normal switch. Do not set `rainfrog` on any other node type.
   - Rainfrog Core has no References input. Do not connect `props` to it. For a shot that edits from reference pictures, patch another model first, or use `create_image_edit_branch`.
   - Start Image Generators at `1K`. Raise resolution only for the frame you are keeping. GPT Image 2.5 Sunburst and Seedream 5.0 Pro stop at `2K`. The others can go to `4K`.
   - Full Body is fixed to GPT Image 2.5 Sunburst, 3:4, 1K. Character Sheet is fixed to GPT Image 2.5 Sunburst, 16:9, 2K (45 credits). These nodes reject other model overrides.
   - Campaign `generate_image` uses legacy pro mode by default, not Rainfrog Core. Use an Image Generator node for Rainfrog Core or an explicit image model.
3. Pick the video model with `set_video_model`:
   - Kling 2.6 for a simple move from one still, 5 or 10 seconds.
   - Kling 3.0 for a first and last frame, up to 3 references, multi-shot, and optional audio, within 15 seconds.
   - Seedance 2.0 or 2.5 when the clip needs a character, products, a place, extra stills, or a reference video. 2.0 supports 4–15 seconds; 2.5 supports 4–30 seconds. Audio can be disabled; web pricing does not discount silent Seedance clips. Seedance 2.5 normalizes 4K to 1080p.
   - Kling inherits framing and resolution from the input image; aspectRatio and resolution overrides are rejected. Kling 2.6 is silent and accepts only 5 or 10 seconds. Kling 3.0 ignores stored shot drafts when multiShot is false. Read get_node_schema for per-model constraints before editing.
4. Generate the still before you depend on it. A video branch can sit on the canvas first; run the Image Generator, then the Video Generator. `missing_dependencies` runs upstream nodes that have no output yet, so one run can do both. It does not rerun a node that already has an output.
   - Connected Text overrides `promptText` for Kling; Seedance uses its saved Prompt Studio prompt first. Seedance reference clips are included in its quote.
   - Seedance sends input images to BytePlus. If BytePlus rejects an image under its content policy (for example a realistic human face), the step fails and its reserved credits are returned. Tell the user the image was rejected.
   - When using `start_campaign` or `generate_image`, reuse the optional `idempotency_key` for retries of the same request; use a new key for a new generation.
5. `run_workflow` modes: `selected_only` runs that node; `missing_dependencies` also runs upstream nodes that have no output. Pass the `planHash` returned by `preview_execution` for the same node and mode. If it returns APPROVAL_EXPIRED, quote again instead of retrying the old hash.
6. For campaigns, call `quote_campaign` with the same `preset_id`, `shot_count`, `aspect_ratio`, and `mode` before `start_campaign`. Before `regenerate_shot`, call `quote_regenerate_shot` for that run and shot. Show the exact `credit_cost`; do not rely on the preset estimate when settings differ.
7. Tell the user the credit cost before you run. Do not invent a confirmation flag.
8. Generation starts asynchronously. Poll `get_execution` with the returned `executionId` until it succeeds or fails; use `list_executions` to recover an execution id. Share the refreshed `videoUrls` download links for completed videos and `imageUrls` for images. Check `steps` for each node's status and error. For campaign images, share `download_url` links. Do not paste storage URLs into the chat.
9. To try a variation, change one setting and run `selected_only` again. Keep the best frame with `select_node_output` (see `rainfrog-art-direct`) before spending a higher resolution on it.
10. `cancel_execution` stops steps that have not been sent. Say that a job already at the provider may still be billed.

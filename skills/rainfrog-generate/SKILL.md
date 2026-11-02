---
name: rainfrog-generate
description: Quote and run image or video generation on a Rainfrog canvas.
---

# Generate in Rainfrog

Use this skill to spend credits. Build the graph first with `rainfrog-build-workflow`.

1. Call `preview_execution` on the node you will run. Show the credit quote and any `missingInputs` before the user approves. Do not guess a price.
2. Pick the image model for the job, then patch `model` on the generator:
   - Gemini 2.5 Flash (`gemini-25-flash-image`) is the cheap draft. Use it to try pose, framing, and layout.
   - Nano Banana Pro, Nano Banana 2, GPT Image 2, and Seedream 5.0 Pro cost more and hold detail better. Use one for the final.
   - Start at `1K`. Raise resolution only for the frame you are keeping. GPT Image 2 and Seedream 5.0 Pro stop at `2K`. The others can go to `4K`.
3. Pick the video model with `set_video_model`:
   - Kling 2.6 for a simple move from one still, 5 or 10 seconds.
   - Kling 3.0 for a first and last frame, up to 3 references, multi-shot, and optional audio, within 15 seconds.
   - Seedance 2.0 or 2.5 when the clip needs a character, products, a place, extra stills, or a reference video. 2.0 runs up to 15 seconds. 2.5 can run longer in the app.
4. Generate the still before you depend on it. A video branch can sit on the canvas first; run the Image Generator, then the Video Generator. `missing_dependencies` runs upstream nodes that have no output yet, so one run can do both. It does not rerun a node that already has an output.
5. `run_workflow` modes: `selected_only` runs that node; `missing_dependencies` also runs upstream nodes that have no output.
6. Tell the user the credit cost before you run. Do not invent a confirmation flag.
7. Poll `list_executions` or `get_execution`. Share `download_url` links. Do not paste storage URLs into the chat.
8. To try a variation, change one setting and run `selected_only` again. Keep the best frame with `select_node_output` (see `rainfrog-art-direct`) before spending a higher resolution on it.
9. `cancel_execution` stops steps that have not been sent. Say that a job already at the provider may still be billed.

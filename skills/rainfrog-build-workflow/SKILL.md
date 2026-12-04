---
name: rainfrog-build-workflow
description: Add, wire, and edit nodes on a Rainfrog canvas.
---

# Build a Rainfrog workflow

Use this skill to change the canvas. Node roles and wires are in `rainfrog-canvas-guide`.

1. Call `get_project` before editing. It returns the revision, the nodes, and the wires (`id`, `fromNode`, `fromHandle`, `toNode`, `toHandle`). Use `get_canvas_context` when you only need the nodes the user is talking about.
2. Call `inspect_nodes` on the nodes you will change, and `get_node_schema` before adding a type you have not used in this project.
3. Asset nodes take an id from `list_assets`. Patch `modelId`, `productId`, `customStyleId`, or `customEnvironmentId`. Do not invent image URLs or prompt recipes.
4. Add a node with `add_node`. The new id is in `touchedNodeIds`. Then connect it with `connect_nodes`, using `fromNodeId`, `fromHandle`, `toNodeId`, and `toHandle`. Pass the revision returned by the previous call. A new Image Generator is Rainfrog Core. Do not connect `props` to it. Set `model` to another image model first when the shot needs reference pictures.
5. Place inputs to the left of the node they feed, about 40–60 px away, and generators to the right. `move_node` repositions an existing node. `auto_place_input` drops a fitting input just left of a handle and connects it. It does not choose a library asset, so set the id afterward with `update_node`.
6. A single-value input that already has a wire rejects `connect_nodes`. `disconnect_nodes` that edge, then connect again.
7. Prefer a helper when it matches the job:
   - `create_video_branch` — a Video Generator whose first frame is an existing still.
   - `create_image_edit_branch` — a new Image Generator that edits an existing still, plus a Text node for the change.
   - `duplicate_subgraph` — a copy of nodes you already built. `externalInputs: "keep"` retains wires into the copy; `"drop"` (the default) leaves those inputs empty. Offset defaults to 48 px down and right.
   - `set_video_model` — switch a Video Generator to `kling-2.6`, `kling-3.0`, `seedance-2.0`, or `seedance-2.5`. It removes wires the new model does not accept.
   - `list_workflows`, then `instantiate_workflow` — place the studio template the user named, such as Fashion Shooting or Product Still Life. UGC Content is one of them too. Do this instead of building the same graph yourself. Pass `expectedRevision`. The template preset stays. Hidden recipe text stays on the server.
8. Remove nodes with `delete_nodes` and wires with `disconnect_nodes`. `add_node`, `update_node`, `move_node`, `resize_node`, and `connect_nodes` cannot delete.
9. Frame the nodes you touched with `focus_nodes`. That does not change the project.
10. Send `baseRevision` from the latest `get_project` and a new `idempotencyKey`.
11. If the revision conflicts, call `get_project` again and retry only the fields that did not conflict.

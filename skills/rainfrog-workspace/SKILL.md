---
name: rainfrog-workspace
description: Open and manage Rainfrog projects, workspaces, and library items.
---

# Rainfrog workspace

Use this skill to open and manage Rainfrog projects.

1. Call `list_workspaces`, then `list_projects` for the workspace the user named.
2. Call `get_project` or `open_studio` before describing a canvas, unless the sidebar app context already names the open project.
3. Create a project with `create_project` and an explicit `workspaceId` from `list_workspaces`.
4. Products and characters belong to a workspace. `create_product`, `create_character`, `create_asset`, and `clone_asset` take `workspaceId`.
   - If the user named a workspace, pass that id.
   - If Personal is the only workspace, pass `personal`.
   - If more than one workspace exists and they did not choose, ask which one. Do not assume Personal. The tool refuses to guess.
5. Rename with `rename_project` and the current revision.
6. Duplicate with `duplicate_project`.
7. Delete with `delete_project`. It hides the project for 30 days. Restore with `restore_project`.
8. If a tool says an action is turned off in Rainfrog settings, tell the user. Do not claim the action happened.
9. When the sidebar app context names an open project, edit that project. Do not call `open_studio` again.

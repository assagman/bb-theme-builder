Build, preview, save, and apply independent light and dark bb themes from bb's
sidebar with versioned undo/redo and one-step restore.

## What you get

- **Three ways to build:** Generate and refine themes conversationally in the
  **AI** tab, adjust every bb color token and local font with live contrast
  ratios in **Edit**, or roll full palettes from an accent in **Randomize**
  (with **Back** / **Forward** history and no model required).
- **Sandboxed live preview:** Inspect light and dark modes across a full bb
  window fixture (icon rail, sidebar, thread, composer, and side panel) without
  disturbing your active workspace theme.
- **Safe saving and recovery:** Overwrite your own themes (preserving existing
  custom CSS outside one marked edits block) or **Save as new**, step through
  five saved revisions with **Undo** / **Redo**, export JSON or CSS, and switch
  back at any time with **Restore previous theme**.

## How it works

Picking any built-in, plugin, or custom theme opens an editable draft copy that
persists across reloads until saved or discarded. Saving writes atomically via
a temporary file rename, rejects stale overwrites if a theme changed on disk,
and applies **Use theme** across open bb windows while preserving each window's
light/dark preference and favicon.

## Requirements

- bb `0.42` or later (`@get-bb/plugin-sdk` `0.4.47` or later).
- A configured bb provider and model only when using the **AI** tab (**Edit**
  and **Randomize** work completely offline).
- Full usage, recovery, and permission notes live at
  <https://github.com/sagmans/bb-theme-builder>.

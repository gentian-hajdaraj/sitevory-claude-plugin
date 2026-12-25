---
name: sitevory-builder-layouts
description: "This skill should be used when the user asks to work on page-builder layouts through Sitevory: \"add a section to this Avada page\", \"reorder the sections\", \"change the Elementor heading\", \"edit the button text\", \"create a landing page draft\", \"publish the Studio page\", \"aggiungi una sezione alla pagina\", \"riordina le sezioni\", \"modifica il titolo in Elementor\", \"crea una bozza di pagina\". Covers Avada and Gutenberg existing layouts, Elementor widgets and Studio drafts.\n"
metadata:
  version: "0.1.0"
---

# Page-builder layouts (Avada, Gutenberg, Elementor, Studio)

Builders store structure inside content. A wrong byte can break a page, so
Sitevory never lets raw builder markup be rewritten. It offers bounded
operations instead: insert, reorder or restore whole units on existing
pages; edit text inside specific Elementor widgets; build new pages as
Studio drafts.

## Always first

1. `sitevory_site_info` — check `existing_layout_editor`,
   `direct_existing_layout`, `elementor_text_editor`,
   `elementor_runtime_version`, `studio_layout_drafts`, `direct_studio_publish`,
   `direct_studio_layout`, the active theme and `editorial_profile`.
2. Read the target with both `sitevory_read_content` (for editorial context)
   and the builder-specific reader below.

## Existing Avada / Gutenberg pages

- Read: `sitevory_read_existing_layout` → layout units, hashes,
  `reorder_supported`, compatible image catalog.
- Prepare: `sitevory_prepare_existing_layout`, exactly one mode per call:
  - **Insert** generated Studio sections at a zero-based boundary
    (`0` = before first, `count` = after last).
  - **Reorder** with a complete permutation of all unit indices (only if
    `reorder_supported`).
  - **Restore** a confirmed layout backup (`backup_id`, other fields null).
- Apply: `sitevory_apply_direct_existing_layout` if `direct_existing_layout`;
  otherwise hand over the approval URL.
- Existing units stay byte-identical. Units cannot be deleted or edited
  internally here; for text inside a unit use `sitevory-safe-edit`.

## Elementor pages

- Read: `sitevory_read_elementor` → editable heading, button and text-editor
  widgets plus `elementor_hash`.
- Prepare: `sitevory_prepare_elementor`. Each change targets one widget ID with
  a unique literal search and replacement inside its text. No raw HTML or
  layout attributes.
- Apply: always via the administrator approval URL (native Elementor save).
  No direct application for widget edits.
- For structural Elementor drafts use `sitevory_prepare_elementor_layout` when
  `elementor_layout_editor` is true.

## New pages: Studio drafts

- Prepare with `sitevory_prepare_studio_draft`; apply with
  `sitevory_apply_direct_studio` when direct draft writing is enabled.
- Before designing, read a representative existing page to reuse the theme's
  components, spacing and table styles.
- Publishing or updating a live Studio page uses
  `sitevory_prepare_studio_release` / `sitevory_apply_direct_studio_release`
  and only on an explicit request to publish. Warn that publication may send
  notifications and trigger indexing.

## Verify

Reread with the same builder reader and `sitevory_read_content`. Confirm unit
count, order and widget values match the request, and report the `backup_id`.
Suggest the user checks the public page rendering for visual issues, because
Sitevory verifies stored content, not the rendered design.

Never promise layout changes beyond these tools (custom PHP templates,
theme options, global headers and footers are out of scope).

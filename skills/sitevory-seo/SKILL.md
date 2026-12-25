---
name: sitevory-seo
description: "This skill should be used when the user asks to review or change SEO metadata on a WordPress site through Sitevory: \"improve the meta description\", \"change the SEO title\", \"set the focus keyword\", \"fix the canonical\", \"optimize this article for SEO\", \"migliora la meta description\", \"cambia il title SEO\", \"imposta la focus keyword\", \"ottimizza la SEO di questa pagina\". Covers Rank Math, Yoast and Telescop providers.\n"
metadata:
  version: "0.1.0"
---

# SEO metadata (Rank Math, Yoast, Telescop)

Sitevory edits the SEO overrides stored by the single active SEO provider:
title, meta description, same-origin canonical URL and, with Rank Math, the
focus keyword. It does not touch robots settings, schema, sitemaps or plugin
settings.

## Workflow

1. `sitevory_site_info` — check `direct_seo_write` and whether focus keyword
   support is present.
2. `sitevory_read_seo` with the post ID. Note the provider, `seo_hash`,
   `write_supported` and any `field_diagnostics`. `null` means the field is
   inherited from the provider's template, not empty.
3. Read the body with `sitevory_read_content` so the metadata reflects what the
   page actually says.
4. Draft the new values (see guidelines). Show them to the user with the
   current values side by side before preparing.
5. `sitevory_prepare_seo` with `expected_hash` = `seo_hash` and only the fields
   that change. Pass `null` to remove an override and fall back to the
   template.
6. Apply with `sitevory_apply_direct_seo` if `direct_seo_write`; otherwise
   hand over the approval URL.
7. Reread with `sitevory_read_seo` and confirm each field.

## Writing guidelines

- Title: describe the page's real topic, primary term near the start, brand at
  the end if the site does so elsewhere. Aim for roughly 50–60 characters.
- Description: a specific, truthful summary that earns the click. Roughly
  140–160 characters. No unsupported claims or keyword stuffing.
- Focus keyword (Rank Math): the phrase the page actually targets; check with
  `sitevory_content_analysis` that another page does not already target it.
- Canonical: only same-origin URLs, only when the user asks or a duplicate is
  confirmed.
- Write in the page's language. Match the tone of existing metadata on the
  site.

## Special cases

- `write_supported: false` with `field_diagnostics` → metadata is duplicated or
  malformed. Explain it; do not overwrite. If identical Rank Math duplicates
  are reported and the user explicitly asks to clean them, use
  `deduplicate_identical: true` with `changes: {}`.
- `SEO_PROVIDER_UNAVAILABLE` → no single supported provider is active.
- `STALE_SEO` → reread and prepare again.
- To undo, list backups with `sitevory_history` and use
  `sitevory_prepare_seo_restore`.

The WordPress post title is not an SEO field. To change it, use
`sitevory_prepare_live_text_patch` with `field: "post_title"` (see
`sitevory-safe-edit`).

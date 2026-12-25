# Eligibility flags and prepare-time rejections

## Flags returned by `sitevory_read_content`

- `live_text_eligible` — the stored source can be parsed into literal text
  regions. Literal patches and batches are allowed. Applies to classic HTML and
  safely parsed Avada or Gutenberg text regions.
- `live_link_eligible` — `link_inventory` lists existing anchors that can be
  retargeted or removed individually (RC15.20+). Independent of text
  eligibility.
- `live_link_insert_eligible` — new links can be inserted on exact, unique
  plain text with `link_edits` items `{text, new_href}` (RC15.35+). True even
  when the article has no links yet. Static Gutenberg image blocks no longer
  exclude an article (RC15.36+).
- `live_section_eligible` — complete top-level, attribute-free paragraphs,
  headings, lists or quotes can be replaced as a unit, in classic content or in
  one verified Avada `fusion_text` region.
- `live_text_mode` — `protected_shortcode_literal` or
  `protected_audio_literal` means HTML with protected Avada FAQ, table,
  YouTube or audio shortcodes or a `[caption]` (RC15.39+): literal patches,
  link insertions and full rewrites that add new blocks are allowed, with the
  shortcodes kept byte-identical. `live_section_eligible` is false for these.
- `template_no_editorial_source` blocker — the page is rendered by a PHP
  template with no stored text; there is nothing to edit through Sitevory.
- Full-rewrite eligibility — classic posts, or Avada/Gutenberg content where
  every protected byte can be kept identical.

If a flag is false, do not try to work around it with another tool. Tell the
user which part of the page is protected and why (unsupported template,
protected component, unsafe markup, editor open).

## Common rejection codes

| Code | Meaning | Next step |
|---|---|---|
| `STALE_OR_UNSAFE_CONTENT` / hash mismatch | Content changed since it was read | Reread, then prepare again |
| `DRAFT_HTML_NOT_ALLOWED` | WordPress would remove part of the proposed HTML; `detail` names the `tag`, `attribute` or `css_property` | Replace only that part (for example `overflow:auto` instead of `overflow-x:auto`) and prepare again |
| `EDITOR_ACTIVE` | Item is open in the WordPress editor | Ask the user to close it, wait ≥150 s, reread |
| `PROTECTED_CONTENT_CHANGED` | Replacement touched images, code or comments | Rewrite keeping protected parts identical |
| `UNSAFE_OR_UNCHANGED_TEXT` (link insert) | Text not unique, inside a heading, link, attribute, comment, code or builder markup, or unsafe URL | Pick a longer unique plain-text span in ordinary text |
| `MATCH_COUNT_MISMATCH` | `expected_count` differs from the real count | Reread and count again |
| `UNSUPPORTED_FULL_REWRITE` | Content type or editor not eligible | Use literal patch or section tools |
| `TOO_LARGE` | Source exceeds the operation limit | Use smaller targeted edits |
| `NOT_PUBLIC_CONTENT` | Private, password-protected or out of scope | Do not proceed |
| `DIRECT_MODE_DISABLED` / `DIRECT_PERMISSION` | Owner has not enabled direct application | Use the approval URL |
| `INSUFFICIENT_SCOPE` | Connection lacks the scope | Owner must reconnect with that scope |

Apply-time answers (`SAVE_OUTCOME_UNKNOWN`, `APPLY_IN_PROGRESS`,
`APPLY_ALREADY_FAILED`, `NOT_PENDING`) are handled by `sitevory-save-recovery`.

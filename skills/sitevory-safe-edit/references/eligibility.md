# Eligibility flags and prepare-time rejections

## Flags returned by `sitevory_read_content`

- `live_text_eligible` — the stored source can be parsed into literal text
  regions. Literal patches and batches are allowed. Applies to classic HTML and
  safely parsed Avada or Gutenberg text regions.
- `live_link_eligible` — `link_inventory` lists existing anchors that can be
  retargeted or removed individually (RC15.20+). Independent of text
  eligibility.
- `live_section_eligible` — complete top-level, attribute-free paragraphs,
  headings, lists or quotes can be replaced as a unit, in classic content or in
  one verified Avada `fusion_text` region.
- Full-rewrite eligibility — classic posts, or Avada/Gutenberg content where
  every protected byte can be kept identical.

If a flag is false, do not try to work around it with another tool. Tell the
user which part of the page is protected and why (unsupported template,
protected component, unsafe markup, editor open).

## Common rejection codes

| Code | Meaning | Next step |
|---|---|---|
| `STALE_OR_UNSAFE_CONTENT` / hash mismatch | Content changed since it was read | Reread, then prepare again |
| `EDITOR_ACTIVE` | Item is open in the WordPress editor | Ask the user to close it, wait ≥150 s, reread |
| `PROTECTED_CONTENT_CHANGED` | Replacement touched images, code or comments | Rewrite keeping protected parts identical |
| `UNSUPPORTED_FULL_REWRITE` | Content type or editor not eligible | Use literal patch or section tools |
| `TOO_LARGE` | Source exceeds the operation limit | Use smaller targeted edits |
| `NOT_PUBLIC_CONTENT` | Private, password-protected or out of scope | Do not proceed |
| `DIRECT_MODE_DISABLED` / `DIRECT_PERMISSION` | Owner has not enabled direct application | Use the approval URL |
| `INSUFFICIENT_SCOPE` | Connection lacks the scope | Owner must reconnect with that scope |

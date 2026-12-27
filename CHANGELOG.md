# Changelog

## 0.3.1
- README: plain-language list of what the connector can read and change (publish, edit, upload) and what it never does.
- Link to the published Claude directory listing.

## 0.3.0
- Link insertion on exact plain text and the two-step "sentence with a link" flow (Sitevory RC15.35+).
- Slow or repeated confirmations (`SAVE_OUTCOME_UNKNOWN`, `APPLY_IN_PROGRESS`) routed to save recovery.
- Extending HTML articles that contain Avada FAQ, table, YouTube, audio or `[caption]` shortcodes with `sitevory_prepare_live_rewrite` (RC15.39).
- New drafts for enabled editorial types such as BetterDocs `docs`, and specific `DRAFT_HTML_NOT_ALLOWED` details (RC15.38+).

## 0.1.2
- Privacy policy URL and terms of use links.

## 0.1.1
- Connector moved to `https://sitevory.gentian.it/mcp`.

## 0.1.0
- First release: Sitevory connector plus five skills (safe edit, builder layouts, SEO, save recovery, content audit).

---
name: sitevory-save-recovery
description: "This skill should be used when a Sitevory write fails or its outcome is uncertain, or when the user asks to undo a change: \"the save failed\", \"NATIVE_SAVE_MANUAL_REVIEW\", \"SAVE_OUTCOME_UNKNOWN\", \"APPLY_IN_PROGRESS\", \"NOT_PENDING\", \"denied or not verified\", \"TEMPLATE_OR_METADATA_DRIFT\", \"HTTP 429\", \"EDITOR_ACTIVE\", \"did the change go through?\", \"undo the last change\", \"restore the previous version\", \"il salvataggio è fallito\", \"annulla la modifica\", \"ripristina la versione precedente\". Covers diagnosis, safe restore and what to report.\n"
metadata:
  version: "0.2.0"
---

# Failed saves, uncertainty and restore

Sitevory runs each live save inside a transaction and compares the stored
result byte for byte with what was expected. If anything differs, it rolls
back and records a content-free diagnostic. A failure therefore usually means
"nothing changed", but this must be confirmed, never assumed.

## Never

- Retry a write automatically, or prepare the same change again while the
  outcome of the first attempt is unknown.
- Re-apply a ticket for any reason other than fetching its receipt (see
  "Uncertain outcome" below).
- Prepare a new ticket for the same change before reading current state.
- Loosen the request (e.g. switch to a full rewrite) to get past a check.
- Promise the user the page is intact without reading it.

## Uncertain outcome (slow saves)

A save on a published article can take longer than the bridge waits
(Avada/Rank Math hooks, cache purges). WordPress may still complete it.

| Answer | Meaning | Next step |
|---|---|---|
| `SAVE_OUTCOME_UNKNOWN` | The bridge stopped waiting; the save may still complete | Wait about 30 s, then call the **same apply tool with the same ticket**. This is safe: it never applies twice |
| receipt with `replayed: true` | The first attempt succeeded; this is its stored receipt | Reread and verify as usual. Do not prepare the change again |
| `APPLY_IN_PROGRESS` | The first attempt is still running | Wait about 30 s and ask again with the same ticket, or read history and content |
| `APPLY_ALREADY_FAILED` | The ticket ran and failed; nothing more will run | Diagnose below; prepare a new request only if the change is still missing |
| `NOT_PENDING` | Ticket expired, rejected, or confirmed by another connection | Read history and content before anything else |
| "denied or not verified" | Generic refusal, or an older bridge that timed out | Treat as uncertain: read history and content first |

When a two-step edit (sentence, then link) hits one of these, check whether
step one is already in the content before preparing step two.

## Diagnose

1. Reread with `sitevory_read_content` (and `sitevory_read_seo` for SEO).
   Compare the hash with the one used to prepare.
2. `sitevory_check_draft_approval` with the ticket → final state and receipt.
3. `sitevory_history` from cursor 0 → recent backups, and for failed live saves
   a `failure_diagnostic`.
4. Report to the user: what was attempted, whether content changed, the
   diagnostic in plain words, and the ticket ID.

## Reading the diagnostic

| Signal | Meaning | Next step |
|---|---|---|
| `original_row_confirmed: true` | Rollback verified; original content intact | Safe to investigate and retry later on explicit request |
| `stage: native_verification`, `changed_fields: [post_content]` | WordPress filters altered the content during save | Report offsets and byte counts; a plugin or KSES rule is transforming markup |
| `kses_post_matches: true` | The difference is WordPress's own HTML sanitizer | Avoid the transformed markup in the replacement |
| `stage: template_or_metadata_drift`, `metadata_or_terms_changed: true` | A plugin hook changed metadata or terms during save | Report `changed_meta_keys`; keys shown as `other:<hash>` are unknown plugin keys |
| `template_changed: true` | Page template changed during save | Report; do not retry |
| `transaction_active: false` | Database could not guarantee atomicity | Stop; tell the user to check with the site owner |

Do not guess the cause from the hash of an unknown key. Report it so the site
owner or the Sitevory maintainer can identify the plugin responsible.

## Transient errors

- **HTTP 429**: wait for the delay in the error (`Retry-After` or the Sitevory
  site cooldown). For reads, retry once after the delay. For writes, check
  state first, as above.
- **EDITOR_ACTIVE**: the item is open in the WordPress editor. Ask the user to
  close every editor tab for it, wait at least 150 seconds, then reread.
- **TICKET_UNAVAILABLE**: the approval expired; check state, then prepare again
  only if the user still wants the change.

## Restore

Only on explicit request. Pick the `backup_id` from `sitevory_history`, reread
for the current hash, then use the matching restore tool:

- Live content: `sitevory_prepare_live_text_restore`
- SEO: `sitevory_prepare_seo_restore`
- Existing layout: `sitevory_prepare_existing_layout` (restore mode)
- Elementor: `sitevory_prepare_elementor` (restore mode)
- Drafts: `sitevory_prepare_text_restore` / `sitevory_prepare_draft_rewrite_restore`
- Studio: `sitevory_prepare_studio_restore`

A restore is refused if the content drifted since the backup; explain this
instead of forcing it. Apply and verify like any other change.

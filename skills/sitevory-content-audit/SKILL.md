---
name: sitevory-content-audit
description: "This skill should be used when the user asks for a read-only analysis of a WordPress site through Sitevory: \"audit my site content\", \"which pages mention X\", \"find keyword cannibalization\", \"check internal links\", \"which articles are missing a meta description\", \"analizza i contenuti del sito\", \"quali pagine parlano di\", \"trova cannibalizzazioni\", \"controlla i link interni\". Produces findings and a prioritized fix list without changing anything.\n"
metadata:
  version: "0.1.0"
---

# Read-only content audit

Use Sitevory's read tools to answer questions across many pages, then turn the
findings into a short prioritized list of fixes. Nothing is written during an
audit; any fix becomes a separate explicit request handled by the editing
skills.

## Tools

- `sitevory_content_analysis` (read-only, expensive — do not retry
  automatically):
  - `mode: "discover"` → authorized content types and taxonomies.
  - `mode: "analyze"` → up to 15 groups of literal terms counted over title,
    slug, body, excerpt and SEO fields. Counts are distinct posts per group,
    not semantic intent. Use `match: "word"` or `"phrase"` to avoid substring
    noise.
  - `mode: "inspect"` → up to 20 published IDs in detail.
  - Paginate with `after_id` keeping identical filters; `complete: false`
    means coverage is partial — say so.
- `sitevory_search_content` → find specific items, paginate with `page`.
- `sitevory_read_content` → exact source and `link_inventory` for a page.
- `sitevory_read_seo` → stored SEO overrides per page.
- `sitevory_read_native_ability` → plugin-provided read abilities the owner
  approved (e.g. Rank Math, BetterDocs). Describe before running; some call
  external services or have costs — ask first when that is possible.

## Typical audits

- **Topic coverage / cannibalization**: one group per intent with its
  synonyms; flag intents where several pages compete on title or focus
  keyword.
- **SEO gaps**: inspect pages and read SEO; list pages with inherited or
  missing descriptions, duplicated titles, focus keyword absent from the body.
- **Internal links**: read `link_inventory` on key pages; flag links to old
  URLs, missing links between related pages, and anchors with weak text.
- **Terminology consistency**: analyze variant spellings or outdated product
  names across the corpus.

## Output

1. One-paragraph verdict.
2. A table of findings: page (title + ID), issue, evidence, suggested fix,
   priority.
3. Coverage note: what was and was not analyzed (drafts, private content and
   unapproved types are excluded by design).
4. Offer to apply the top fixes, one explicit request at a time.

Keep evidence short; never paste whole pages back to the user.

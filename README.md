# Sitevory for Claude

Read, audit and safely edit self-hosted WordPress sites from Claude, including
pages built with Avada, Gutenberg and Elementor.

Sitevory is made of three parts:

1. The **Sitevory WordPress plugin**, installed on your site. You choose what
   each connection may do, and every change is backed up and checked against
   what is actually saved.
2. The **Sitevory connector** (remote MCP server), which links Claude to your
   site through an administrator-approved OAuth flow. Your WordPress password
   is never shared.
3. **This plugin**, which teaches Claude the safe workflows for using the
   connector.

## What the connector can do

What it can read: posts, pages and BetterDocs articles, SEO titles, meta
descriptions, canonical URLs and focus keywords (Rank Math or Yoast), internal
links and the change history of each item.

What it can change, in plain words:

- edit the text, links and SEO metadata of published posts and pages, and
  restore earlier versions;
- create new drafts, add sections to existing content and reorder the sections
  of supported page-builder layouts;
- publish a draft, a Studio page or a layout update, only when you ask and the
  site owner allows it; publishing can trigger the site's own notifications or
  search-engine updates;
- upload images to the Media Library and edit their alt text, captions and
  descriptions;
- change the categories, tags and featured image of a post, and rename or
  reorder existing menu items.

Sitevory does not delete posts, pages, media or users, does not send emails or
messages, does not take payments and does not change users, roles or access.
By default every change waits for an administrator click on an approval page
in WordPress; direct application is a separate opt-in per connection.

## Skills

| Skill | What it does |
|---|---|
| `sitevory-safe-edit` | Text changes on published pages, posts and docs: phrase fixes, link updates, section replacements, full rewrites, with readback |
| `sitevory-builder-layouts` | Insert or reorder sections on Avada/Gutenberg pages, edit Elementor widget text, build and publish Studio pages |
| `sitevory-seo` | Review and update SEO title, description, canonical and focus keyword (Rank Math, Yoast, Telescop) |
| `sitevory-save-recovery` | Diagnose failed or uncertain saves, handle rate limits and open editors, restore previous versions |
| `sitevory-content-audit` | Read-only audits: topic coverage, cannibalization, SEO gaps, internal links |

## Requirements

- WordPress single-site installation on an HTTPS root URL (no multisite or
  subdirectory installs).
- Sitevory WordPress plugin installed and enabled in **Settings > Sitevory**.
- A Claude plan that supports connectors.

## Setup

1. Install the Sitevory WordPress plugin on your site: download it from
   https://gentian.it/downloads/sitevory-latest.zip, upload it in
   **Plugins > Add New** and enable it in **Settings > Sitevory**.
2. Install this Claude plugin:

   ```
   /plugin marketplace add gentian-hajdaraj/sitevory-claude-plugin
   /plugin install sitevory@sitevory
   ```

   Or add the connector alone from the Claude directory:
   https://claude.ai/directory/sitevory
3. Connect. When Claude asks to connect Sitevory, enter the exact
   HTTPS address of your site.
4. Approve the connection in your WordPress admin and select only the
   permissions you need.
5. Optionally enable direct application for selected operations in
   **Settings > Sitevory > Connections**. Without it, each change is applied
   when an administrator approves it in WordPress.

## Data and privacy

The connector forwards authorized requests between Claude and your WordPress
REST endpoints. See the privacy notice and terms of use below for data
handling, retention (rollback backups expire after 30 days) and the
Article 28 processing terms.

- Claude directory: https://claude.ai/directory/sitevory
- Project page: https://gentian.it/en/sitevory-2/ (Italian: https://gentian.it/sitevory/)
- Support: https://gentian.it/en/sitevory-2/support/
- Privacy: https://gentian.it/en/sitevory-2/privacy/ (Italian: https://gentian.it/sitevory/privacy/)
- Terms of use: https://gentian.it/en/sitevory-2/terms/ (Italian: https://gentian.it/sitevory/terms/)
- Report an issue: open a GitHub issue in this repository.

Sitevory is an independent project and is not affiliated with WordPress,
Anthropic or OpenAI.

## License

GPL-2.0-or-later. See [LICENSE](LICENSE).

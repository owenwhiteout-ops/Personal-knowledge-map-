# Noosphere
A static personal knowledge database hosted on GitHub Pages.

## Setup
Enable GitHub Pages under Settings → Pages → Deploy from a branch → main / (root). GitHub Pages sites are public, even when the repository is private.

## Editing knowledge
Use **New entry** to create content. Entries are stored in your browser's local storage, not automatically committed to GitHub. Use **Data & backup → Export JSON** to download `entries.json` and commit that file to `data/entries.json` when you want to publish it. **Import JSON** replaces your local dataset after confirmation.

### Entry schema
`id` unique string, `title`, `type`, `category`, `summary`, `body`, `notes`, `tags` string array, `year` number or null, `status`, `sources` string array, `links` array of entry IDs, `favorite` boolean, `updated` ISO timestamp.

Do not publish private notes, credentials, or sensitive personal information. The website does not include authentication.

The graph currently displays up to 80 entries.
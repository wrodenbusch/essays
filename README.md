# willrodenbusch.com

A plain Jekyll site: a front page, a journal, and a few static files. GitHub Pages builds it on every push; there is no build step to run by hand.

## Writing an entry

    bin/new "Title of the entry"

That creates `_posts/YYYY-MM-DD-title-of-the-entry.md` with the header filled in. Write Markdown below the header, then commit and push. The entry appears on the front page and in the feed.

To write without the script, add a file to `_posts/` named `YYYY-MM-DD-some-title.md` starting with:

    ---
    layout: post
    title: Some title
    date: 2026-12-04 15:30:00 -0600
    ---

An entry dated in the future is not published until that time has passed and the site is rebuilt.

## Previewing

    bin/preview

Serves the site at http://localhost:4000 from a Docker image holding the same Jekyll version GitHub Pages uses. Edits reload on save.

## Layout

- `index.html` — front page: journal list and side projects
- `_posts/` — journal entries
- `_layouts/`, `assets/style.css` — page templates and styling
- `depth/` — static files served as-is at `/depth/`

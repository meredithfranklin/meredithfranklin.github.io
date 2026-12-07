# meredithfranklin.github.io

Personal website, published at <https://meredithfranklin.github.io> by GitHub Pages.

## How to update the site

Edit a file, commit, and push; GitHub rebuilds the site within a minute or two.
You can also edit files directly on github.com (pencil icon) and commit there.

- **Home page** (bio, research, projects, students): `index.md`
- **Teaching page**: `teaching.md`
- **Sidebar on every page** (photo, title and address lines, page links, other links): `_data/sidebar.yml`.
  Each address line starts with `- `. Each link has a `name:` and a `url:`.
- **Profile photo**: add the image file to the repository and change `photo:` in `_data/sidebar.yml`.

Page text is written in Markdown, below the second `---` line of each page:

```markdown
### A section heading

A paragraph. Leave a blank line between paragraphs.

- A bullet point with a [link](https://example.com)
- **Bold text** and *italic text*
```

Links to other websites open in a new tab automatically.

## Adding a new page

1. Copy `teaching.md` to a new file, e.g. `students.md`, and change its `title:` and text.
2. Add it under `pages:` in `_data/sidebar.yml`, e.g. `name: Students` and `url: /students.html`.

## Files

- `index.md`, `teaching.md`: page content
- `_data/sidebar.yml`: sidebar content shared by all pages
- `_layouts/default.html`: the page template (you normally don't need to edit this)
- `_config.yml`: site settings
- `stylesheets/`: colours and fonts

# meredithfranklin.github.io

Personal website, published at https://meredithfranklin.github.io by GitHub Pages.

## How to update the site

All the content is in **`index.md`**. Edit it, commit, and push; GitHub rebuilds the
site within a minute or two. You can also edit `index.md` directly on github.com
(pencil icon) and commit there.

- **Title, address and sidebar links**: the list between the `---` lines at the top of `index.md`.
  Each address line starts with `- `. Each link has a `name:` and a `url:`.
- **Profile photo**: add the image file to the repository and change `photo:` to its file name.
- **Page text**: everything below the second `---`, written in Markdown:

```markdown
### A section heading

A paragraph. Leave a blank line between paragraphs.

- A bullet point with a [link](https://example.com)
- **Bold text** and *italic text*
```

Links to other websites open in a new tab automatically.

## Files

- `index.md`: the page content (the only file you normally edit)
- `_layouts/default.html`: the page template (header, photo, stylesheets)
- `_config.yml`: site settings
- `stylesheets/`: colours and fonts

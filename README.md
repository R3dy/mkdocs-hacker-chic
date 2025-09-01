# Hacker-Chic MkDocs (Purple/Pink)

A minimal MkDocs starter that defines a sleek hacker-chic look in purples & pinks.
Use it as your **canonical reference** for future docs.

## Use this as a template

1. Click **Use this template** on GitHub.
2. Update `mkdocs.yml` (`site_name`, `repo_url`).
3. Edit `docs/index.md` to start writing.
4. `pip install -r requirements.txt`
5. `mkdocs serve` (local dev) → http://127.0.0.1:8000
6. Push to `main` to publish via GitHub Pages.

## Reusing the theme in other repos

Copy `docs/stylesheets/hacker.css` into another MkDocs project and add:

```yaml
theme:
  name: material
extra_css:
  - stylesheets/hacker.css
```

Optionally copy any partials from `overrides/` if you want the same header social button.

## Color tuning

Adjust the following in `docs/stylesheets/hacker.css`:

- `--hc-primary` (main purple), `--hc-accent` (pink)
- `--hc-topbar` for the darker top bar
- `--hc-bg` / `--hc-surface` for backgrounds

# specs

A multilingual (English / Japanese) Hugo site built with the [`hugo-book`](https://github.com/alex-shpak/hugo-book) theme for reading IETF RFCs and Internet-Drafts in a browser.

## Local Preview

```bash
mise install
mise exec -- hugo server -D
```

## Content Layout

- `content.en/docs/` — English specifications
- `content.ja/docs/` — Japanese translations

Matching relative file paths across `content.en/` and `content.ja/` automatically enables switching between English and Japanese via the language selector in the sidebar.

## GitHub Pages Deployment

The workflow in [`.github/workflows/pages.yml`](.github/workflows/pages.yml) builds and deploys the site on pushes to `master`.

To enable GitHub Pages on the repository:

1. Open **Settings > Pages** on GitHub.
2. Under **Build and deployment**, set **Source** to **GitHub Actions**.

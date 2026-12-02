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

## Licensing & Attribution

- **IETF Specifications (`content.en/`, `content.ja/`)**: IETF RFCs and Internet-Drafts in this repository are copyrighted by the IETF Trust and the persons identified as the document authors (`All rights reserved`). They are reproduced and translated under BCP 78 and the [IETF Trust Legal Provisions Relating to IETF Documents (TLP)](https://trustee.ietf.org/license-info). All required IETF legends, status notices, and copyright notices must be preserved on every document. Per TLP Section 7.e, the definitive versions are those published by, or under the auspices of, the IETF; translated or reformatted pages in this site are unofficial references.
- **Theme**: [`hugo-book`](https://github.com/alex-shpak/hugo-book) is licensed under the MIT License.

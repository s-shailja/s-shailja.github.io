# S. Shailja — personal academic website

Jekyll website with updated academic content, research figures, teaching materials, and CV.

## Content sources

Updated October 15, 2026, using:

- The supplied `mywebsite-main.zip` (June 2024) as the baseline for research projects, teaching, mentorship, awards, posters, and course materials.
- The supplied `Shailja__S___CV.pdf` as the primary source for education, employment, publications, manuscript status, patents, funding contributions, service, and invited talks. The same PDF is served as `CV.pdf` and at the existing `Shailja_Resume_.pdf` URL.
- [Stanford Medicine profile](https://med.stanford.edu/profiles/shailja) for the current affiliation, advisors, contact details, and 2026 ISMRM awards.
- Linked Stanford and UCSB announcements for fellowship and award references, and Stanford's public technology listing for the invention overview.

Manuscripts under review and submitted abstracts are labeled separately from published work. Where the archive and CV differ, the CV takes precedence. Course-specific dates and archived project materials come from the baseline archive. No instructions within source documents were treated as task instructions.

The archive's HTML references missing CSS/JS and `images/` paths, so its content and selected assets have been integrated into the existing Jekyll site with a shared layout and local stylesheet. Legacy publication and teaching URLs remain available. Existing research reports and remaining historical personal posts are left in place. The untracked nested `shailja.github.io/` copy and editor backup files are excluded from the Jekyll build.

## Edit and build

- Main content: `index.md`, `research.md`, `awards.md`, `service.md`, `news.md`, and `contact.md`.
- Edit About page text in `index.md`, keeping its first five lines (the front matter). The photo, name, role, and profile links live separately in `_layouts/about.html`, so editing the text does not remove them.
- Shared publication and teaching content: `_includes/publications.md` and `_includes/teaching.md`.
- Navigation: `_data/nav.yml`; layout: `_layouts/default.html`; stylesheet: `css/site.css`.
- Images and teaching downloads: `assets/`.
- Public CV download: `CV.pdf`. The editable `main.tex` source and the intermediate `main.pdf` stay local and are excluded from version control and website builds.
- `_config.yml` configures GitHub Pages at `https://s-shailja.github.io/`. All active navigation, assets, and downloads use `relative_url`.

Run `./scripts/preview` from this directory to preview the website at http://localhost:4000. The command installs compatible Jekyll dependencies in the ignored `.local-preview/` folder on its first run and rebuilds the preview automatically as files change. Both the preview and public site use an empty base path. Press Ctrl+C to stop it.

With Jekyll 3.9 installed separately, you can also run `jekyll build` or `jekyll serve`. GitHub Pages can build this repository directly. Website edits are local until committed and deployed through the repository's publishing workflow.

The public publishing repository is `s-shailja/s-shailja.github.io`, on its `main` branch. The local publishing checkout is `.local-preview/public-profile/`. It has its own history; copy the current website sources into that checkout when publishing updates from an older authoring checkout.

<!-- This page is generated from docs/ by scripts/generate_wiki_home.py. -->
<!-- Update docs/ in the main repository; do not hand-edit this generated wiki page. -->
<!-- Generated page: Docs-And-Website-Publishing.md -->
# Docs And Website Publishing

This page describes the public documentation flow after a product update. It exists so the website, GitHub README, docs folder, and wiki do not drift apart.

## Source Of Truth

Update `docs/` first for product documentation. This wiki is generated from the same Markdown and synthetic screenshots. The public website remains in the separate `Gainz-Website` repository and syncs versioned public assets from the app repository.

Main places to update:

- `docs/user-walkthrough.md` for click-by-click workflow changes.
- `docs/download.md` for launcher, packaging, and first-run changes.
- `docs/how-gainz-calculates-basis.md` for basis methodology changes.
- `docs/importer-coverage.md` for native/mapped importer economics and limitations.
- `docs/guides/*.md` for focused import, holdings, audit packet, CPA, and troubleshooting guides.
- `docs/assets/screenshots/` for synthetic screenshots that are safe to publish.
- `README.md` when a change affects the GitHub landing page.

## Update Flow

1. Make the product change.
2. Capture or update synthetic screenshots when the visible workflow changed.
3. Update the relevant files in `docs/`.
4. Update `README.md` only when the GitHub landing page needs the same information.
5. Generate the wiki pages locally.
6. Run tests and whitespace checks.
7. Commit and push to `main`.
8. Verify the GitHub Actions checks and Netlify deploy.
9. Spot-check the website and wiki links after the automation finishes.

## Local Checks

```powershell
python .\scripts\generate_wiki_home.py --output-dir .\build\wiki
python -m pytest Tests
git diff --check
```

## Automation

- Netlify publishes the separate `Gainz-Website` repository at <https://cryptogainz.store>.
- `.github/workflows/sync-website.yml` dispatches the separate website sync after version, docs, screenshot, or sample-output changes.
- The website sync copies synthetic screenshots and sample downloads, validates sample version/checksum metadata, and updates release text.
- `.github/workflows/pages.yml` is a docs build check, not a GitHub Pages deploy.
- `.github/workflows/sync-wiki.yml` regenerates the wiki pages from `docs/`, removes stale wiki-only pages, and pushes the generated wiki.
- The wiki should not be manually edited for product docs. Manual edits will be overwritten by the next sync.

## Privacy Rule

Only publish synthetic screenshots, demo CSVs, and synthetic sample packets. Never commit or publish personal saves, source tax files, exported audit packets from real data, logs, uploaded CSVs, local plans, credentials, or screenshots that reveal private records.

## Public Destinations

- Website: <https://cryptogainz.store>
- Repository docs: <https://github.com/salexandert/Gainz/tree/main/docs>
- Wiki home: <https://github.com/salexandert/Gainz/wiki>

# Changelog

All notable changes to ux-boards are listed here.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses [Semantic Versioning](https://semver.org/).

## [1.0.0] - 2026-12-04

First tagged release.

### Added
- **Linden & Loom**, a third worked example: an independent clothing shop that sells online and from one shop in town. It covers browsing, sizes with stock, a bag and a three-step checkout, and it's the shop module from [website-blueprint](https://github.com/ShazMoghaddam/website-blueprint) planned out in full.
- Two block types: `image`, a photo placeholder (crossed box in wireframes, flat tint in styled screens), and `tiles`, a grid of cards with a photo, title, detail, value and optional tag. Both are documented in `docs/SPEC.md`.
- A check that each example's committed `out/index.html` matches what its spec builds today, so the boards in the repo can't drift from their YAML.
- README banner, social preview, CHANGELOG, SECURITY, CONTRIBUTING and Dependabot (pip and GitHub Actions).
- A "Works with website-blueprint" section in the README and on the demo site.

### Fixed
- **Fonts with spaces in their names never loaded.** Values like `'Source Sans 3'` and `'DM Sans'` were HTML-escaped inside the board's `<style>` block, so browsers ignored the whole font stack. A new `css` filter writes them safely. The Bindery and Belaybook boards were rebuilt and now show the type they were designed with.

### Changed
- `requirements.txt` now holds only what checking and building HTML needs. Playwright moved to `requirements-export.txt`, so it's only installed if you want PDF and PNG export.
- The demo site's landing page is redesigned, with a two-tone diagonal footer in charcoal and coral, all three examples, and a social preview image.
- The `check` workflow is renamed `Check`, installs from `requirements.txt` and runs on pushes to `main` and on pull requests.
- Licence line in standard form.

## [0.1.0] - 2026-10-12

### Added
- The template, generator (`init`, `check`, `build`) and board styles.
- Bindery and Belaybook worked examples, with HTML, PDF and PNG output.
- `docs/GUIDE.md` (the method) and `docs/SPEC.md` (every key and block).
- GitHub Pages demo built from the specs on every push to `main`.

[1.0.0]: https://github.com/ShazMoghaddam/ux-boards/releases/tag/v1.0.0
[0.1.0]: https://github.com/ShazMoghaddam/ux-boards/tree/1e55403

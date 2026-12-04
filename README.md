<p align="center">
  <img src="assets/banner.jpg" alt="ux-boards: plan the whole UX before you build it. Three example boards fanned out on a charcoal and coral background" width="100%">
</p>

<p align="center">
  <a href="https://github.com/ShazMoghaddam/ux-boards/actions/workflows/check.yml"><img src="https://github.com/ShazMoghaddam/ux-boards/actions/workflows/check.yml/badge.svg" alt="Check"></a>
  <a href="https://shazmoghaddam.github.io/ux-boards/"><img src="https://img.shields.io/badge/demo-live-E4572E" alt="Live demo"></a>
  <img src="https://img.shields.io/badge/python-3.10%2B-1D1D1D?logo=python&logoColor=white" alt="Python 3.10 or newer">
  <a href="LICENSE"><img src="https://img.shields.io/badge/licence-MIT-555" alt="MIT licence"></a>
</p>

**ux-boards** documents a product's UX before you build it: the information architecture, navigation at every screen size, wireframes, a visual system and styled screens. You describe the product in one YAML file, and a small Python script renders print-ready boards as HTML, PDF and PNG.

**See it working:** [shazmoghaddam.github.io/ux-boards](https://shazmoghaddam.github.io/ux-boards/) has the boards for all three example products.

It started as the UX documentation for a product I was building. The structure turned out to be the useful part, so this repo keeps the structure and swaps every project detail for placeholders.

![Product page for Linden & Loom, the clothing shop example, in its visual system](examples/linden-and-loom/out/07-product-laptop.png)

## Works with website-blueprint

[website-blueprint](https://github.com/ShazMoghaddam/website-blueprint) is my guide to building websites for businesses of any size. It decides **what** a site needs and **why**: which modules (shop, bookings, enquiries, events), the owner dashboard, platform or custom, and how to pitch it to the client.

ux-boards picks up where that leaves off and plans **how** the site works, screen by screen, so whoever builds it isn't guessing.

| Step | Repo | You come away with |
| --- | --- | --- |
| 1. Decide | website-blueprint | The modules the business needs, the dashboard, the build route and the pitch |
| 2. Plan | ux-boards | Site map, navigation by screen size, wireframes, a checked colour and type system, and finished screens |
| 3. Build | Your stack | A site built from boards the client has already seen and agreed |

The [Linden & Loom](examples/linden-and-loom/spec.yaml) example is the blueprint's shop module planned out in full for a small clothing shop.

## What you get

Every spec produces the same set of boards, in this order:

| Board | What it fixes |
| --- | --- |
| Information architecture | Sections ordered by how often people need them, every page with its route and release, the main journeys, cross-links and open questions |
| Navigation by screen size | Breakpoints chosen around real devices, and one answer per size for actions, tables, filters, detail views, forms and multi-step tasks |
| Wireframes | Phone, tablet and laptop frames in greyscale, built from simple blocks |
| Visual system | Colour tokens with their WCAG contrast ratios worked out for you, type scale, the one signature element, components and spacing tokens |
| Styled screens | The same wireframe blocks, rendered in your visual system |

The method behind the boards is written up in [docs/GUIDE.md](docs/GUIDE.md). It's worth reading even if you never run the script.

## Quick start

```bash
git clone https://github.com/ShazMoghaddam/ux-boards.git
cd ux-boards
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt            # enough to check specs and build HTML
pip install -r requirements-export.txt     # optional, adds PDF and PNG export
playwright install chromium                # only after the line above

# start your own spec from the template
python generator/generate.py init projects/my-product

# fill in every TODO, then check and build
python generator/generate.py check projects/my-product/spec.yaml
python generator/generate.py build projects/my-product/spec.yaml -o projects/my-product/out --pdf --png
open projects/my-product/out/index.html
```

### Commands

| Command | What it does |
| --- | --- |
| `init <folder>` | Copies the starter spec into a new folder |
| `check <spec>` | Lists every `TODO` you haven't replaced and every text colour that fails WCAG AA (4.5:1). Prints `ok` when both lists are empty |
| `build <spec> -o <folder>` | Writes `index.html` with every board |
| `build ... --pdf --png` | Also writes `boards.pdf` and one PNG per board. Needs Playwright, and warns if a board is taller than one page |
| `build ... --strict` | Refuses to build until `check` is clean. Handy in CI |

Boards are 1400 × 990 px, landscape, one per PDF page. If a board warns that it's too tall, shorten its text or split its screens across two boards.

## Repo layout

```
ux-boards/
├── generator/
│   ├── generate.py            # init, check and build commands
│   └── templates/
│       ├── boards.html.j2     # board layouts and the block renderer
│       └── boards.css         # board chrome and frame styles
├── template/
│   └── spec.yaml              # the starter spec, every project detail is a TODO
├── examples/
│   ├── bindery/               # a fictional bookshop app, staff-facing
│   │   ├── spec.yaml
│   │   └── out/               # index.html, boards.pdf and one PNG per board
│   ├── belaybook/             # a fictional climbing gym booking app, member-facing
│   │   ├── spec.yaml
│   │   └── out/
│   └── linden-and-loom/       # a fictional clothing shop, online and in town
│       ├── spec.yaml
│       └── out/
├── site/
│   └── index.html             # the landing page for the GitHub Pages demo
├── assets/                    # README banner and social preview
└── docs/
    ├── GUIDE.md               # the method: why each board exists and how to fill it in
    └── SPEC.md                # every key and block type the spec understands
```

## The examples

Three fully filled-in specs, chosen to be as different as possible so you can see the template isn't tied to one kind of product. Every name, number and person in them is invented.

| Example | What it is | Boards |
| --- | --- | --- |
| [Linden & Loom](examples/linden-and-loom/spec.yaml) | An independent clothing shop that sells online and from one shop in town. Customer-facing: browsing, sizes with stock, a bag and checkout | [live](https://shazmoghaddam.github.io/ux-boards/linden-and-loom/) · [PDF](examples/linden-and-loom/out/boards.pdf) |
| [Belaybook](examples/belaybook/spec.yaml) | Class and session booking for climbing gym members. Customer-facing, used mostly on a phone | [live](https://shazmoghaddam.github.io/ux-boards/belaybook/) · [PDF](examples/belaybook/out/boards.pdf) |
| [Bindery](examples/bindery/spec.yaml) | Stock and customer orders for independent bookshops. Staff-facing, used at the counter and in the back office | [live](https://shazmoghaddam.github.io/ux-boards/bindery/) · [PDF](examples/bindery/out/boards.pdf) |

<p align="center">
  <img src="examples/linden-and-loom/out/05-product-and-checkout-phone.png" alt="Linden & Loom wireframes: product page with the size strip, then two checkout steps on a phone" width="49%">
  <img src="examples/bindery/out/01-information-architecture.png" alt="Bindery information architecture board" width="49%">
</p>

The demo site is rebuilt from the specs on every push to `main` by `.github/workflows/pages.yml`. Any folder you add under `examples/` appears there automatically. If you fork the repo and want your own demo, set **Settings → Pages → Source** to **GitHub Actions**.

## Adapting it

- **Content only:** copy `template/spec.yaml` and fill it in. Most people never need more.
- **Products, rooms or listings:** use the `tiles` block for a grid of cards with a photo placeholder, title, price and an optional tag, and `image` for a single photo. Both are in [docs/SPEC.md](docs/SPEC.md).
- **New block types:** add a branch to the `block` macro in `boards.html.j2` and a style in `boards.css`. Blocks are plain YAML (`- button: Save`, plus options), so new ones slot in without touching the Python.
- **Different board size:** change `BOARD_W` and `BOARD_H` in `generate.py`. Frames rescale to fit automatically.
- **Your own fonts:** set `visual.type.import_url` and the two font stacks. If the fonts cannot load, system fonts are used.

## Requirements

Python 3.10 or newer, with Jinja2 and PyYAML (`requirements.txt`). That's enough to check specs and build the HTML boards.

PDF and PNG export also needs Playwright with Chromium (`requirements-export.txt`, then `playwright install chromium`).

## Checks

The `Check` workflow runs on every push and pull request:

- every example passes `check` and builds with `--strict`
- each example's committed `out/index.html` matches what its spec builds today, so the boards in the repo never drift from their YAML
- the starter template still renders

If the second check fails after you edit an example, rebuild it with `--pdf --png` and commit the new `out/` folder.

## Licence

[MIT](LICENSE). Use it for client work, change it, ship it in your own tools. Attribution is appreciated but not required beyond keeping the licence file.

Fonts are not bundled. The examples load Literata, Source Sans 3, Fraunces, Inter, Playfair Display and DM Sans from Google Fonts at render time, all under the SIL Open Font License, which allows embedding them in the PDFs you produce.

## Contributing and security

Issues and pull requests are welcome, especially new block types, more example projects in different domains, and accessibility fixes. Please keep example content fictional. See [CONTRIBUTING.md](CONTRIBUTING.md) and [SECURITY.md](SECURITY.md), and the [CHANGELOG](CHANGELOG.md) for what's changed.

---

Created by **Shaz Moghaddam** · London
<br>
[Website](https://shazmoghaddam.github.io/) · [LinkedIn](https://www.linkedin.com/in/shazmoghaddam/)

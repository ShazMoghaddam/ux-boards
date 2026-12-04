# Contributing

Thanks for taking an interest. Issues and pull requests are welcome, especially:

- new block types
- more example projects in different domains
- accessibility fixes

## Reporting a bug

Open an issue with the spec (or the smallest part of it that shows the problem), the command you ran, and what you expected. For a visual problem, attach the PNG.

## Making a change

1. Fork the repo and create a branch from `main`.
2. Set up:
   ```bash
   python3 -m venv .venv && source .venv/bin/activate
   pip install -r requirements-export.txt
   playwright install chromium
   ```
3. Make your change:
   - **A new block:** add a branch to the `block` macro in `generator/templates/boards.html.j2`, a style in `boards.css`, and a row in `docs/SPEC.md`.
   - **A new example:** add `examples/<name>/spec.yaml`. It appears on the demo site automatically.
4. Rebuild every example you touched, and commit its `out/` folder:
   ```bash
   python generator/generate.py build examples/<name>/spec.yaml -o examples/<name>/out --strict --pdf --png
   ```
   CI checks that each committed `out/index.html` matches its spec, so skipping this step fails the build. The build should also finish without "taller than one page" warnings.
5. Add a line under a new `Unreleased` heading in [CHANGELOG.md](CHANGELOG.md).
6. Open a pull request that explains what changed and why.

## Style

- Keep example content fictional: no real businesses, people or numbers.
- Keep status and stock as words and shapes, never colour alone. `check` must pass with no contrast warnings.
- Match the existing code style, and comment anything that isn't obvious.

By contributing, you agree your work is released under the [MIT licence](LICENSE).

# Agent notes

This repository is static HTML on branch `main`. GitHub Pages publishes the root of `main`.

## Files

- `index.html` — landing page, with a support mailto
- `privacy.html` — privacy policy
- `CNAME` — comments only; Pages reports no custom domain
- `README.md` — how to view the pages and where Pages publishes them
- `docs/STATE.md` — file list and Pages settings checked against `main`

There is no package manager, application framework, test runner, linter config, database, or migration in this repository.

## Commands

No install, build, lint, or test command is defined. Open `index.html` in a browser to view the pages. `privacy.html` is linked with a relative path.

## Publishing

Pages source is branch `main`, folder `/`, legacy build, HTTPS enforced, custom domain unset.

- https://jordan-ryan.github.io/omr-hub-website/
- https://jordan-ryan.github.io/omr-hub-website/privacy.html

Markdown in this tree is part of that published root. Details and the commit used for the last comparison are in `docs/STATE.md`.

## Editing

The support address in `index.html` and `privacy.html` is `Jordan.Ryan50@gmail.com`. Change both files together when that address changes.

`privacy.html` contains the line "Last updated: November 2025".

`CNAME` does not configure a domain. Both lines are comments, and the commented hostname is `omrhub.com`.

Add a dependency manifest or lockfile only when a task asks for one.

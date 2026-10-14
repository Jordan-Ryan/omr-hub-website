# OMR Hub website

Static HTML for the OMR Hub landing page and privacy policy.

Repository: [Jordan-Ryan/omr-hub-website](https://github.com/Jordan-Ryan/omr-hub-website)

## Files

| File | What it is |
| --- | --- |
| `index.html` | Landing page. Support section mailto is `Jordan.Ryan50@gmail.com`. Links to `privacy.html`. |
| `privacy.html` | Privacy policy. Same mailto. The page text says "Last updated: November 2025". |
| `CNAME` | Two comment lines. The commented hostname is `omrhub.com`. GitHub Pages reports no custom domain. |
| `README.md` | This file. |
| `AGENTS.md` | Notes for coding agents working in this repo. |
| `docs/STATE.md` | File list and Pages settings checked against `main`. |

## GitHub Pages

Pages publishes this repository from the root of `main` (legacy build, HTTPS enforced). There is no custom domain on the Pages site.

- Landing page: https://jordan-ryan.github.io/omr-hub-website/
- Privacy policy: https://jordan-ryan.github.io/omr-hub-website/privacy.html

The Pages workflow is the GitHub-managed `pages-build-deployment` workflow. This repository does not contain a workflow file. A push to `main` is what that source publishes, including the Markdown files in the tree.

`docs/STATE.md` records the Pages API values and the commit those URLs were compared with.

## Setup and run

This repository has no dependency manifest, lockfile, build script, or test script.

Open `index.html` in a browser to view the landing page. The privacy policy link is the relative path `privacy.html`.

## Contact address

`index.html` and `privacy.html` both use `Jordan.Ryan50@gmail.com`.

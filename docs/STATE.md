# State of main

Checked against `main` at `4a68bd34890109c5060876e1982f93c78ea0d31b` (2025-11-18, "Update contact email in privacy policy") and the GitHub Pages API for `Jordan-Ryan/omr-hub-website`.

The HTML comparison below is from 2026-10-14.

## Tree

HTML pages:

- `index.html`
- `privacy.html`

Domain file from that commit (comments only; see below):

- `CNAME`

Documentation:

- `README.md`
- `AGENTS.md`
- `docs/STATE.md`

## Pages

| Setting | Value |
| --- | --- |
| `html_url` | https://jordan-ryan.github.io/omr-hub-website/ |
| Source branch | `main` |
| Source path | `/` |
| `build_type` | `legacy` |
| `https_enforced` | `true` |
| `cname` | `null` |
| `public` | `true` |
| Latest build | status `built` for commit `4a68bd3`, created `2025-11-18T10:31:28Z`, `error` null |

On 2026-10-14, GET requests for these URLs returned HTTP 200, and the bodies matched `index.html` and `privacy.html` at commit `4a68bd3`:

- https://jordan-ryan.github.io/omr-hub-website/
- https://jordan-ryan.github.io/omr-hub-website/privacy.html

Publishing uses the GitHub-managed workflow `pages-build-deployment`. No workflow file is stored in this repository.

## CNAME file

The file contents are:

```
# Replace with your custom domain (optional)
# omrhub.com
```

## HTML

- `index.html` title: `OMR Hub - Your Fitness Community Hub`
- Mailto in `index.html` and `privacy.html`: `Jordan.Ryan50@gmail.com`
- `privacy.html` includes the text `Last updated: November 2025`
- `privacy.html` names Supabase as an example of a service provider used for data storage

## Not in this repository

- Dependency manifests and lockfiles
- A workflow file under `.github/`
- Netlify or Vercel configuration
- Database schema or migrations
- Test or lint configuration
- The application described by the privacy policy text (this repository is the two HTML pages plus `CNAME` and these docs)

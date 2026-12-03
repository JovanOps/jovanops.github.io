# JovanOps V2 / Umami — review package

This is an overlay for the existing repository, not a deployed site. It preserves existing domain files and adds/replaces HTML pages, CSS, JS, optimized WebP photos, an Apexora favicon copied from its public repository, and sitemap. No backend, analytics, tokens or secret data. No original CV PDF is included because it has obsolete contact information.

## Preview
Run `python -m http.server 8080` inside this directory and open `http://localhost:8080`.

## Apply after review
In a local clone of JovanOps/jovanops.github.io, create `feature/jovanops-v2` from current main, copy the contents of this package over the clone (do not delete existing files), inspect `git diff`, then commit and push. Open a PR; do not merge until reviewed. Leave CNAME, existing favicon files, DNS and Cloudflare settings alone.

## Scope / limitations
35 public repo names retrieved; selected README files and all five previous website pages reviewed, not every repository file. External demos inherited from original site and not independently availability-tested. LinkedIn screenshots and supplied CV are the credential sources; no live profile import. Casa24 explicitly in development. Art archive, original cloud workstation and cosmic trash imagery, and extra certificate assets may be added later. Existing repo images referenced by source links rather than downloaded into this overlay.

# HearthPaws — moved to <https://hearthpaws.github.io/>

This repository (`chaeminleeandrew-blip/Hearthpaws`, branch `gh-pages`) no longer holds the
store. On **2026-12-13** the storefront moved to the organization repo
`Hearthpaws/Hearthpaws.GitHub.io`, served at **<https://hearthpaws.github.io/>**.

`index.html` here is only a redirect: it forwards every visit to
`https://hearthpaws.github.io/`, keeping the query string and hash, so old links (including
PayPal returns such as `?checkout=success`), pins and messages keep working. The folder also
keeps the previous build's `assets/` so any direct image link from that period still resolves.

- **Live store:** <https://hearthpaws.github.io/>
- **Source of truth for the page:** `work/hearthpaws-site-build/build_site.py` in the workspace
  (env vars `SITE_URL`, `OUT_DIR`) — it writes into the `hearthpaws-main-site` clone, not here.
- **Do not** rebuild the store into this folder; if you must republish the page, do it in
  `Hearthpaws/Hearthpaws.GitHub.io` and leave this redirect alone.

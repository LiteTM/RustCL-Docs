<div align="center">

# - RustCL Docs -

[![Docs](https://img.shields.io/badge/docs-GitHub%20Pages-ff8700)](https://litetm.github.io/RustCL-Docs/)
[![MkDocs](https://img.shields.io/badge/MkDocs-Material-ff8700)](https://squidfunk.github.io/mkdocs-material/)
[![RustCL](https://img.shields.io/badge/RustCL-1.0.6-3fb950)](https://github.com/LiteTM/RustCL)

</div>

The documentation site for **[RustCL](https://github.com/LiteTM/RustCL)**, the cloud system for PocketMine-MP and
WaterdogPE written in Rust. It is built with MkDocs Material and published to GitHub Pages on every push to `main`.

Read it at **https://litetm.github.io/RustCL-Docs/**.

## Edit locally

```
python -m venv .venv
.venv/bin/pip install -r requirements.txt      # Windows: .venv\Scripts\pip install -r requirements.txt
.venv/bin/mkdocs serve                         # Windows: .venv\Scripts\mkdocs serve
```

Open `http://127.0.0.1:8000` (stop RustCL's web panel first if it uses that port, or run
`mkdocs serve -a 127.0.0.1:8001`). Pages reload as you save.

Pages are Markdown files in `docs/`. The menu is the `nav:` list in `mkdocs.yml`; add a new page there too.

## Publish

1. On GitHub, open the repo's **Settings → Pages** and set **Source** to **GitHub Actions** (once).
2. Push to `main`. The **Deploy docs** workflow builds the site with `mkdocs build --strict` (a broken link fails
   the build) and publishes it.

## Writing style

- Write for a server owner who has never used a cloud. Say what to do, then why.
- Match RustCL's own words: template, server, proxy, lobby, static, web panel.
- Give the real command or file path in a code block. Check it against the RustCL version on the badge.
- One guide per goal ("add a minigame"), reference pages for lists (commands, config keys, API routes).

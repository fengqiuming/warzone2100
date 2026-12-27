# Fork notes (fengqiuming/warzone2100)

This fork deploys the Warzone 2100 Web Edition to GitHub Pages:
https://fengqiuming.github.io/warzone2100/

- Deployment workflow: `.github/workflows/deploy-pages.yml`
  (manual trigger from the Actions tab; builds the wasm32 Emscripten
  web build and publishes it to Pages with a COOP/COEP
  service-worker shim, since Pages cannot set those headers).
- Upstream workflows are disabled in this fork to avoid burning
  Actions minutes on desktop CIs.
- The Web Edition UI is English-only: upstream excludes CJK
  languages from the web build due to font size.
- Campaign videos stream on demand and need an internet connection.

Upstream: https://github.com/Warzone2100/warzone2100 (GPL)

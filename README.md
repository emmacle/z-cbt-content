# Z-CBT content

Signed question packs for the Z-CBT app, published as GitHub releases.

- Each release holds question packs (`*.zip`), `catalog.json` and
  `catalog.json.sig`.
- The app reads `releases/latest/download/catalog.json`, verifies its
  Ed25519 signature and installs only packs whose checksum and signature
  match. Files changed by anyone else are rejected.
- Packs are never replaced: every change is published as a new version.

Current releases contain **development sample questions only** (IDs start
with `SMP-`). They are original sample content and are rejected by
production builds of the app.

The app's source code is not in this repository.

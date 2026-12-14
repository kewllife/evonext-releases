# evonext-releases

EvoNext Android release distribution: APK release assets + `latest.json`
(the in-app updater feed).

- `latest.json` — version metadata the app checks once per session:
  `{"version", "versionCode", "apkUrl", "notes"}`.
- Releases carry the signed `evonext.apk` per version.
- `https://apk.evonext.app` fronts this repo while Cloudflare R2 is
  paused; R2 becomes the preferred backend again automatically once
  restored.

This repo holds **artifacts only** — no source code.

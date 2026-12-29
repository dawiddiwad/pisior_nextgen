# PiSior

Unity 2020.3.4f1 game. The WebGL build is hosted on Cloudflare as the `pisior` Worker (static assets only).

## Deploying

Every push or merge to `master` runs `.github/workflows/deploy.yml`, which publishes the contents of `web/`.

The workflow does **not** build the Unity project. To release a new version of the game:

1. In Unity, build for WebGL and name the output folder `unity-test`, so the file names match `web/index.html`.
2. Replace the contents of `web/` with the build output.
3. Commit and merge to `master`.

Cloudflare rejects any single file over 25 MiB.

The workflow needs two GitHub Actions secrets: `CLOUDFLARE_API_TOKEN` (the "Edit Cloudflare Workers" token template) and `CLOUDFLARE_ACCOUNT_ID`.

To preview locally: `npx wrangler@4.177.0 dev`

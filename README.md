# build-tooling

Reusable GitHub Actions workflows + static templates shared across
Mark's app projects. Versioned via tags (`v1`, `v2`, …); consuming
repos reference a specific tag in their `uses:` lines.

## Workflows

| File | Purpose |
|---|---|
| `.github/workflows/build-android.yml` | Build a signed Android APK and/or AAB on GitHub-hosted runners (no EAS). Pass `artifact-type: apk \| aab \| both`. Uploads each artifact and publishes a tagged GitHub Release with all selected outputs attached. |
| `.github/workflows/build-ios.yml` | iOS build. |
| `.github/workflows/smoke-build.yml` | Pre-merge smoke check that the Expo prebuild + native compile both succeed. |
| `.github/workflows/publish-build-pages.yml` | Publishes the `templates/build-pages/` dashboard to the caller repo's `gh-pages` branch. |

## Templates

### `templates/build-pages/`

Static HTML/CSS/JS dashboard that lists all GitHub Releases for the
consuming repo as cards, each with a profile chip, a QR code linking to
the APK asset, and a download button. Pulled live from the public
Releases API on every page load — delete a release on github.com and it
disappears from the dashboard on next refresh.

Consume it from another repo with a one-off workflow:

```yaml
# .github/workflows/build-pages.yml
name: Publish build pages
on: { workflow_dispatch: {} }
jobs:
  publish:
    uses: markmorcos/build-tooling/.github/workflows/publish-build-pages.yml@v1
    with:
      app-slug: my-app
```

Then in the consuming repo: **Settings → Pages → Source = `gh-pages` /
`(root)`**. The dashboard ends up at
`https://<owner>.github.io/<repo>/`.

The page itself is fully client-side, so the workflow only needs to
re-run when the template in this repo changes — not on every release.
Releases API access is unauthenticated, so the consuming repo must be
**public**; private repos return 404 to the browser.

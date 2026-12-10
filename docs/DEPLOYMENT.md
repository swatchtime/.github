# Swatchtime deployment runbook

Last checked: 2026-12-10. This is a deployment map and a release checklist. The public sites, package, recorded GitHub releases, and Cloudflare account settings were checked without deploying anything. The Worker’s current settings and its last actual release are called out separately.

## Where everything goes

| Component | Source | Production | Release path |
| --- | --- | --- | --- |
| Main clock | [swatch-preact](https://github.com/swatchtime/swatch-preact) | [swatchtime.online](https://swatchtime.online/) and [www](https://www.swatchtime.online/) | Cloudflare Pages project [`swatch-preact`](https://swatch-preact.pages.dev/). Git-connected: `main` auto-deploys via `npm run build` → `dist/`. [`experimental` preview](https://experimental.swatch-preact.pages.dev/). |
| Time API | Private Worker checkout (maintainer access) | [api.swatchtime.online/api/v1/current](https://api.swatchtime.online/api/v1/current) | Cloudflare Worker. Workers Builds is connected and enabled on `main`, with `npx wrangler deploy`. The active release was deployed manually with Wrangler. |
| API demo | [swatch-api-demo](https://github.com/swatchtime/swatch-api-demo) | [demo.swatchtime.online](https://demo.swatchtime.online/) | Cloudflare Pages project [`swatch-api-demo`](https://swatch-api-demo.pages.dev/). Git-connected: pushes to `main` auto-deploy the static repo root; no build command. |
| Embeddable clocks demo | [swatch-clocks-demo](https://github.com/swatchtime/swatch-clocks-demo) | [clocks.swatchtime.online](https://clocks.swatchtime.online/) | [GitHub Pages](https://github.com/swatchtime/swatch-clocks-demo/deployments), published from `gh-pages`. Cloudflare DNS points the custom hostname at `swatchtime.github.io`. |
| Embeddable clocks library | [swatch-clocks](https://github.com/swatchtime/swatch-clocks) | [`@swatchtime/clocks` on npm](https://www.npmjs.com/package/@swatchtime/clocks), also served by jsDelivr | A version tag starts the [npm trusted publishing workflow](https://github.com/swatchtime/swatch-clocks/blob/main/.github/workflows/publish-oidc.yml). The registry's [0.9.5 provenance](https://registry.npmjs.org/-/npm/v1/attestations/@swatchtime%2fclocks@0.9.5) identifies the exact workflow, tag, and Git commit. |
| OpenClaw Internet Time skill | [openclaw-time-skill](https://github.com/swatchtime/openclaw-time-skill) | [ClawHub: `@kens-agents/internet-time`](https://clawhub.ai/kens-agents/skills/internet-time) | Publish a versioned skill bundle to ClawHub. No Cloudflare or npm package deployment. |
| Cinnamon desklet | [cinnamon-desklet](https://github.com/swatchtime/cinnamon-desklet) | [Cinnamon Spices: Swatch Internet Time](https://cinnamon-spices.linuxmint.com/desklets/view/88) | Open a PR from a fork of Linux Mint’s desklet repository. The Spices distribution comes from the upstream merge, not a push to the Swatchtime repo. |
| Basic vanilla JavaScript clock | [swatch-vanillajs](https://github.com/swatchtime/swatch-vanillajs) | [kendawson.online/free/swatch/](https://kendawson.online/free/swatch/) | Static PWA on Hostinger; manually upload changed site files via the existing FTP setup. |
| Beat calculation examples | [sample-code](https://github.com/swatchtime/sample-code) | GitHub only | Reference code in several languages. Review and merge changes on GitHub; no hosted demo, package release, or external deployment. |

[Cloudflare is the domain registrar](https://rdap.cloudflare.com/rdap/v1/domain/swatchtime.online) and DNS provider for `swatchtime.online`. Renewals and DNS changes are separate from code deploys. The public Preact clock calculates beats locally. The API demo makes browser requests to the Worker. The clocks demo landing page loads a pinned npm version from jsDelivr. Its Preact example projects use checked-in copies instead. These are separate release paths: updating one does not necessarily update the others.

## 1. Main Preact clock

From a clean checkout at the intended commit, use a Node version supported by the repo's Vite dependency (e.g. Node 22.12+ on the 22.x line):

```sh
npm ci
npm run build
npm run preview
```

Vite writes `dist/`, including static assets from `public/`. Preview the clock, calculator, settings, and any changed reminder behavior. Do not publish the source directory or commit `dist/` to trigger a Git build. Production and the Pages hostname served byte-identical copies of the sampled Vite JS bundle.

In [Cloudflare](https://dash.cloudflare.com/) → **Workers & Pages** → **swatch-preact**, production is connected to the GitHub repo `swatchtime/swatch-preact`. **Merge or push the reviewed change to `main`**. Cloudflare Pages runs `npm run build` from the repo root and publishes `dist`. Production automatic deployments are enabled, the include path is `*`, the build system is Version 3, and there are no deploy hooks. Use a preview, such as the existing `experimental` branch, to verify changes before merging. The active production deployment showed [`9da76dc`](https://github.com/swatchtime/swatch-preact/commit/9da76dc943ab68102b114d71652e3e578f9a09e3). The project did not show a custom Node version pin.

Wrangler hand-upload is not needed for a routine release. If troubleshooting the Git connection, inspect the build and deployment logs before manually uploading a second deployment.

After a release, confirm **Deployments** shows success for the intended commit/artifact, open the production site in a fresh tab and check the feature that changed. For PWA or reminder changes, test the installed app or target browser too; a successful page load alone does not test notifications. If the site regresses, roll back from the existing project's **Deployments** tab to a known-good production build, then reconcile the source branch so the next build does not ship the same regression.

## 2. Time API Worker

Work in the private Worker checkout, not `swatch-preact`. The old [Worker action in Preact history](https://github.com/swatchtime/swatch-preact/commit/b10ced8211b294cd7cbd86463da5fd961d9bd9f7) is not the current release procedure. The [API implementation was split out](https://github.com/swatchtime/swatch-preact/commit/e527040fb53cc5df797c0c28f5eeb2e8a55a8312). The current Worker checkout contains a Wrangler config with the source entry and production route. Keep the account IDs, credentials, and full private config out of this public document.

1. **Workers Builds is already configured.** It watches the private repository's `main` branch from `/`, with include path `*`, no separate build command, and deploy command `npx wrangler deploy`. The **Disable builds** switch is off. For a Git release, merge/push the reviewed change to `main` and verify that Workers Builds produces a successful production deployment before considering a manual fallback. The active version at the time of this check was `d063f35a` (100% of traffic), shown as **Manually deployed / Wrangler**, on 2025-11-29 at 01:37 UTC. This confirms the manual path was used; it does not verify that a subsequent Git-triggered release has succeeded.
2. For a Wrangler-managed release, authenticate to the correct Cloudflare account, preview locally, and build without uploading:

   ```sh
   npx wrangler whoami
   npx wrangler dev
   # While dev is running, in another terminal:
   curl -fsS 'http://localhost:8787/api/v1/current?fields=swatch,timestamp'
   # From the Worker repo root, after stopping dev:
   npx wrangler deploy --dry-run
   ```

3. When ready to publish and after checking the route, run `npx wrangler deploy` in the Worker checkout. Use the existing Worker; do not create a new project or add a parallel route. Record the resulting version ID.

Smoke test the live endpoint and then the demo:

```sh
curl -fsS 'https://api.swatchtime.online/api/v1/current'
curl -fsS -H 'Origin: https://demo.swatchtime.online' -D - \
  'https://api.swatchtime.online/api/v1/current?fields=swatch,timestamp'
```

Expect JSON, a current UTC timestamp, and CORS that permits the demo. The live selective request returned HTTP 200, the two requested fields, and `Access-Control-Allow-Origin: *` when checked. Verify default fields and that selected fields match the query. Preserve the existing field names and string formats for clients. If needed, use [Workers rollback](https://developers.cloudflare.com/workers/configuration/versions-and-deployments/rollbacks/) on the existing Worker and repeat the smoke tests.

## 3. API demo

There is no npm build. From the [demo repo](https://github.com/swatchtime/swatch-api-demo), run `python3 -m http.server 8000` and open `http://localhost:8000/`. Select a few fields and click **Fetch API data**. The demo calls the live API even when served locally; use a local Worker explicitly if testing an unreleased API contract.

For a release, **merge or push to `main`** in `swatchtime/swatch-api-demo`. In Pages project **swatch-api-demo**, production automatic deployments are enabled. Build command, output, and root are blank, so Pages publishes the static repo root without a build. The watch include path is `*` and build system is Version 3. The active deployment showed [`555229f`](https://github.com/swatchtime/swatch-api-demo/commit/555229f506606f5fc0a0ead4612a16dd52074888) from `main`.

Check `demo.swatchtime.online` after publishing: fetch a few fields, check the rendered/JSON response, and try copying the sample code. The live demo JS matched both the Pages production host and the GitHub `main` file byte for byte, and the dashboard showed the production Git commit. Rollback is the same Pages procedure as the Preact clock.

## 4. Embeddable clocks demo

The landing page is static. Run `python3 -m http.server 8000` from the demo repo root; check a preset, customization, and generated embed code.

1. Merge the demo change to `main`. [`pages.yml`](https://github.com/swatchtime/swatch-clocks-demo/blob/main/.github/workflows/pages.yml) triggers for `index.html`, `clockdemo.js`, `clockdemo.css`, `vendor/**`, and the workflow itself. For images, example-only changes, or other paths outside the filter, run **Deploy GitHub Pages (gh-pages branch)** manually from **Actions**.
2. The workflow stages the static tree, carries forward `CNAME`, and writes `gh-pages`. Keep [`gh-pages/CNAME`](https://github.com/swatchtime/swatch-clocks-demo/blob/gh-pages/CNAME) set to `clocks.swatchtime.online`. The [recorded successful Pages deployment](https://api.github.com/repos/swatchtime/swatch-clocks-demo/deployments/3433362247/statuses) confirms GitHub published this branch to the custom domain.
3. Check both that the workflow updated `gh-pages` **and** that a separate Pages deployment succeeded. GitHub [documents a trigger caveat](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site) for branch pushes made with `GITHUB_TOKEN`. If the branch moves but the site does not, verify **Settings → Pages** and the deployment logs before rerunning or changing the workflow.
4. Verify the live demo and copy a generated embed snippet. For rollback, revert the source change on `main` and rerun the workflow if needed; verify the Pages deployment, not only the branch push.

## 5. Library and npm release

1. In `swatch-clocks`, run `npm ci`, `npm run build`, and `npm pack --dry-run`. Check for the expected `dist/clocks.css`, `clocks.js`, `clocks.esm.js`, and `clocks.min.js` in the package. `npm test` is currently a placeholder, so smoke test the package in the browser examples. Use a current Node/npm toolchain supported by [npm trusted publishing](https://docs.npmjs.com/trusted-publishers/); check the workflow's Node pin and npm upgrade step if the runner reports a compatibility problem.
2. Bump the package version and lockfile on the reviewed release commit, check that version is not already in npm, then create and push a matching `vX.Y.Z` tag **only when ready to publish**. Replace the example tag with the chosen version:

   ```sh
   git tag -a vX.Y.Z -m "Release vX.Y.Z"
   git push origin refs/tags/vX.Y.Z
   ```

3. Verify **Publish (OIDC Trusted Publishing)** succeeds in Actions and check `npm view @swatchtime/clocks version`. The npm package’s **Settings → Trusted Publisher** showed **Valid** on 2026-12-10 for GitHub repository `swatchtime/swatch-clocks` and workflow `publish-oidc.yml`, with both `npm publish` and `npm stage publish` permitted. This workflow publishes directly via OIDC and does not need a personal npm token. The workflow publishes on tag push; a routine push to `main` is not a package release. Existing package versions cannot be overwritten; roll forward with a new version or pin back to a known-good version in consuming sites.
4. Verify the versioned CSS and JS resolve on jsDelivr before updating the demo. In `swatch-clocks-demo`, update **both** CDN links in `index.html` and the `CLOCKS_CDN_VER` constant in `clockdemo.js`, so the landing page and generated snippets use the same version. Redeploy the demo separately. Published package and demo both used **0.9.5** when checked.
5. If the demo's Preact examples also need the new build, run `npm run demo:copy` after building, with `swatch-clocks-demo` checked out beside `swatch-clocks`. Review and commit the copied ESM/CSS files in the demo repo. The [optional copy workflow](https://github.com/swatchtime/swatch-clocks/blob/main/.github/workflows/copy-to-demo.yml) also does this on changes to two specified source paths or manual dispatch; it needs its existing cross-repo credential. That workflow only updates the example vendors, not the landing page's CDN pin, and those paths do not trigger the Pages action by themselves.

## 6. OpenClaw Internet Time skill

The [ClawHub listing](https://clawhub.ai/kens-agents/skills/internet-time) showed version **1.0.7**, matching the version in [`SKILL.md`](https://github.com/swatchtime/openclaw-time-skill/blob/main/SKILL.md). It calculates beats locally with Python; it does not call the Swatchtime API. GitHub is the source, and ClawHub distributes the versioned skill. The documented release path below is manual; a Git-triggered release for this repo was not verified.

1. From a clean checkout, review the contents of the skill bundle, bump the version in `SKILL.md` (including its embedded reference metadata), and test the Python script. At `2025-01-01T00:00:00Z`, expect `@041`; at `2025-01-01T23:00:00Z` (Biel midnight), expect `@000`.
2. Install the [ClawHub CLI](https://docs.openclaw.ai/clawhub/cli) from npm with `npm install -g clawhub`. Then run `clawhub login` with an account that can publish under `kens-agents`. npm only installs the publishing tool; the skill itself is published to ClawHub, not npm. From the checkout root, where `SKILL.md` is located, run the dry run with the intended version and changelog. Confirm the owner, slug, version, and bundled files. Repeat without `--dry-run` only when ready to release:

   ```sh
   clawhub skill publish . --owner kens-agents --slug internet-time \
     --version '<new-version>' --changelog '<release notes>' --dry-run
   ```

3. Verify the new version at the same scoped listing and with `clawhub inspect @kens-agents/internet-time`. If the version is not public yet, check its status as the owner with `clawhub skill publication @kens-agents/internet-time --version '<new-version>'`. In a test OpenClaw workspace, install with `openclaw skills install @kens-agents/internet-time` and ask for the beat time. That verifies the install and the user-facing result.
4. ClawHub displays **MIT-0** while the GitHub skill declares **MIT**. The [ClawHub publishing docs](https://docs.openclaw.ai/clawhub/cli#skill-publish-path) explain its MIT-0 release terms; review that distinction before uploading a new version.

## 7. Cinnamon desklet

The Swatchtime repository is the development source. Linux Mint distributes the installed desklet from [`linuxmint/cinnamon-spices-desklets`](https://github.com/linuxmint/cinnamon-spices-desklets), under [`swatchtime@kdawson`](https://github.com/linuxmint/cinnamon-spices-desklets/tree/master/swatchtime%40kdawson). The [Spices listing](https://cinnamon-spices.linuxmint.com/desklets/view/88) shows that UUID and version **1.0**. Its last-commit entry lists an upstream translation PR, so use current upstream as the starting point rather than replacing the whole folder from the Swatchtime repo.

1. Fork the **Linux Mint upstream** repo, sync the fork with upstream `master`, and create a release branch in the fork. Apply the reviewed Swatchtime changes under `swatchtime@kdawson/files/swatchtime@kdawson/`. Keep the UUID and existing upstream translations and metadata. If the version changes, keep the packaged `metadata.json` and release documentation consistent.
2. From the fork checkout root, run `./test-spice swatchtime@kdawson`. The upstream helper validates and installs a development copy. On Cinnamon, add that copy and check normal time, centibeats, and any changed settings. Check the [upstream submission guidance](https://github.com/linuxmint/cinnamon-spices-desklets) before opening the PR.
3. Push the branch to the fork and open a PR to `linuxmint/cinnamon-spices-desklets:master`. Keep the diff scoped to this desklet and include what changed and what you tested. Wait for review and merge; pushing to the fork or the Swatchtime development repo alone does not release the update.
4. After merge, confirm the [Spices listing](https://cinnamon-spices.linuxmint.com/desklets/view/88) shows the expected upstream commit and that a fresh install or update through **Cinnamon System Settings → Desklets** contains the change. If a release regresses, submit a targeted fix or revert PR upstream and verify the catalog again.

## 8. Basic vanilla JavaScript clock

This is the standalone, no-build PWA on Hostinger at [`kendawson.online/free/swatch/`](https://kendawson.online/free/swatch/), separate from the Preact site. Changes to the GitHub repo do not publish it through this workflow; the site is updated manually via FTP.

1. Update and commit the source in [`swatch-vanillajs`](https://github.com/swatchtime/swatch-vanillajs). Test the static files under the `/free/swatch/` URL path, including the clock, manifest, and service worker. The manifest start URL and the service worker's precache paths assume that location.
2. Connect to Hostinger using the existing FTP setup. In the directory serving `/free/swatch/`, keep a copy of the files you will replace. Upload the changed runtime files as-is, including any related assets, manifest, or service-worker changes. Preserve relative paths and case. Do not upload the Git metadata or overwrite unrelated parts of the site.
3. Verify the HTTPS page and changed assets in a clean browser profile, then check a returning browser or installed PWA. [`service-worker.js`](https://github.com/swatchtime/swatch-vanillajs/blob/main/service-worker.js) serves cached files first and does not delete old caches. If a clean browser shows the update but an installed copy does not, investigate the service-worker cache rather than assuming the upload failed. A cache-name bump alone is not a complete upgrade strategy for existing clients.
4. For rollback, re-upload the saved copies of the files this release replaced, then repeat both browser checks.

References: [Cloudflare Pages Git integration](https://developers.cloudflare.com/pages/get-started/git-integration/), [Pages Direct Upload and Wrangler](https://developers.cloudflare.com/pages/get-started/direct-upload/), [Pages rollbacks](https://developers.cloudflare.com/pages/configuration/rollbacks/), and [npm trusted publishing](https://docs.npmjs.com/trusted-publishers/).

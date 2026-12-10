# Swatchtime deployment runbook

Last checked: 2026-12-10. This is a deployment map and a release checklist. The public sites, package, and recorded GitHub releases were checked without deploying anything. The Cloudflare account-side triggers are marked where they still need confirmation.

## Where everything goes

| Component | Source | Production | Release path |
| --- | --- | --- | --- |
| Main clock | [swatch-preact](https://github.com/swatchtime/swatch-preact) | [swatchtime.online](https://swatchtime.online/) and [www](https://www.swatchtime.online/) | Cloudflare Pages project [`swatch-preact`](https://swatch-preact.pages.dev/). Vite builds `dist/`. A live [`experimental` preview](https://experimental.swatch-preact.pages.dev/) exists; confirm the production branch and auto-deploy setting. |
| Time API | Private Worker checkout (maintainer access) | [api.swatchtime.online/api/v1/current](https://api.swatchtime.online/api/v1/current) | Cloudflare Worker. The current Worker checkout has a Wrangler config for the API hostname; confirm whether its live deployment came from Wrangler or Workers Builds. |
| API demo | [swatch-api-demo](https://github.com/swatchtime/swatch-api-demo) | [demo.swatchtime.online](https://demo.swatchtime.online/) | Cloudflare Pages project [`swatch-api-demo`](https://swatch-api-demo.pages.dev/). Plain static files, no app build. Confirm Git integration vs. Direct Upload. |
| Embeddable clocks demo | [swatch-clocks-demo](https://github.com/swatchtime/swatch-clocks-demo) | [clocks.swatchtime.online](https://clocks.swatchtime.online/) | [GitHub Pages](https://github.com/swatchtime/swatch-clocks-demo/deployments), published from `gh-pages`. Cloudflare DNS points the custom hostname at `swatchtime.github.io`. |
| Embeddable clocks library | [swatch-clocks](https://github.com/swatchtime/swatch-clocks) | [`@swatchtime/clocks` on npm](https://www.npmjs.com/package/@swatchtime/clocks), also served by jsDelivr | A version tag starts the [npm trusted publishing workflow](https://github.com/swatchtime/swatch-clocks/blob/main/.github/workflows/publish-oidc.yml). The registry's [0.9.5 provenance](https://registry.npmjs.org/-/npm/v1/attestations/@swatchtime%2fclocks@0.9.5) identifies the exact workflow, tag, and Git commit. |

[Cloudflare is the domain registrar](https://rdap.cloudflare.com/rdap/v1/domain/swatchtime.online) and DNS provider for `swatchtime.online`. Renewals and DNS changes are separate from code deploys. The public Preact clock calculates beats locally. The API demo makes browser requests to the Worker. The clocks demo landing page loads a pinned npm version from jsDelivr. Its Preact example projects use checked-in copies instead. These are separate release paths: updating one does not necessarily update the others.

## 1. Main Preact clock

From a clean checkout at the intended commit, use a Node version supported by the repo's Vite dependency (e.g. Node 22.12+ on the 22.x line):

```sh
npm ci
npm run build
npm run preview
```

Vite writes `dist/`, including static assets from `public/`. Preview the clock, calculator, settings, and any changed reminder behavior. Do not publish the source directory or commit `dist/` to trigger a Git build. Production and the Pages hostname served byte-identical copies of the sampled Vite JS bundle.

In [Cloudflare](https://dash.cloudflare.com/) → **Workers & Pages** → **swatch-preact**:

- If Git-connected with production auto-deploy enabled, merge/push to the branch shown under **Settings → Builds & deployments** and check the production build. Expected settings from the repo: repository root, `npm run build`, output `dist`. Confirm the dashboard's install handling and Node version instead of changing them during a release. Use the preview deployment for non-production verification if that branch is enabled.
- If the project uses manual deployment, or the dashboard shows that a manual Wrangler deploy is appropriate, use the artifact from the verified build. Confirm the account, project, and exact production branch first. Replace `<production-branch>` with that value:

  ```sh
  npx wrangler whoami
  npx wrangler pages deploy dist --project-name=swatch-preact --branch='<production-branch>'
  ```

After a release, confirm **Deployments** shows success for the intended commit/artifact, open the production site in a fresh tab and check the feature that changed. For PWA or reminder changes, test the installed app or target browser too; a successful page load alone does not test notifications. If the site regresses, roll back from the existing project's **Deployments** tab to a known-good production build, then reconcile the source branch so the next build does not ship the same regression.

## 2. Time API Worker

Work in the private Worker checkout, not `swatch-preact`. The old [Worker action in Preact history](https://github.com/swatchtime/swatch-preact/commit/b10ced8211b294cd7cbd86463da5fd961d9bd9f7) is not the current release procedure. The [API implementation was split out](https://github.com/swatchtime/swatch-preact/commit/e527040fb53cc5df797c0c28f5eeb2e8a55a8312). The current Worker checkout contains a Wrangler config with the source entry and production route. Keep the account IDs, credentials, and full private config out of this public document.

1. In the existing Worker project, compare the deployed name and hostname route against the checked-out config and check **Settings → Builds** and **Deployments**. If Workers Builds is connected and enabled, use its configured production branch and verify the resulting deployment. Do not run a second deploy for the same change.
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

- In Cloudflare Pages project **swatch-api-demo**, check **Settings → Builds & deployments**. If Git-connected with auto-deploy enabled, merge/push to its configured production branch. The repository root contains the static site; no npm build command is required.
- If deploying manually, stage the runtime site files into a clean output directory. For the current tree that means `index.html`, `swatch-api-demo.js`, and `swiss-flag.svg`; include any newly added runtime assets. Do not upload a working tree containing `.git` or local config. From the repo root:

  ```sh
  output="$(mktemp -d)"
  cp index.html swatch-api-demo.js swiss-flag.svg "$output/"
  npx wrangler pages deploy "$output" --project-name=swatch-api-demo --branch='<production-branch>'
  ```

  Replace `<production-branch>` with the branch verified in the existing Cloudflare project, and confirm the account first.

Check `demo.swatchtime.online` after publishing: fetch a few fields, check the rendered/JSON response, and try copying the sample code. The live demo JS matched both the Pages production host and the GitHub `main` file byte for byte, but that match alone does not identify how it was uploaded. Rollback is the same Pages procedure as the Preact clock.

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

3. Verify **Publish (OIDC Trusted Publishing)** succeeds in Actions and check `npm view @swatchtime/clocks version`. npm package settings must trust owner `swatchtime`, repo `swatch-clocks`, workflow filename `publish-oidc.yml`. The workflow publishes on tag push; a routine push to `main` is not a package release. Existing package versions cannot be overwritten; roll forward with a new version or pin back to a known-good version in consuming sites.
4. Verify the versioned CSS and JS resolve on jsDelivr before updating the demo. In `swatch-clocks-demo`, update **both** CDN links in `index.html` and the `CLOCKS_CDN_VER` constant in `clockdemo.js`, so the landing page and generated snippets use the same version. Redeploy the demo separately. Published package and demo both used **0.9.5** when checked.
5. If the demo's Preact examples also need the new build, run `npm run demo:copy` after building, with `swatch-clocks-demo` checked out beside `swatch-clocks`. Review and commit the copied ESM/CSS files in the demo repo. The [optional copy workflow](https://github.com/swatchtime/swatch-clocks/blob/main/.github/workflows/copy-to-demo.yml) also does this on changes to two specified source paths or manual dispatch; it needs its existing cross-repo credential. That workflow only updates the example vendors, not the landing page's CDN pin, and those paths do not trigger the Pages action by themselves.

## Cloudflare settings still to record

Check the existing projects without changing any settings. For **swatch-preact** and **swatch-api-demo**, record **Git / Direct Upload**, connected repo (if any), production branch, auto-deploy toggle, and configured root/build/output/Node version. In each **Deployments** tab, record the source of the latest successful production release (commit, uploaded artifact, or other trigger). For the **API Worker**, record whether **Workers Builds** is connected, and the source and version of the active deployment. A live preview URL or code that matches GitHub does not prove that pushes currently auto-deploy. Do not turn on Git integration or push a test change just to find out.

References: [Cloudflare Pages Git integration](https://developers.cloudflare.com/pages/get-started/git-integration/), [Pages Direct Upload and Wrangler](https://developers.cloudflare.com/pages/get-started/direct-upload/), [Pages rollbacks](https://developers.cloudflare.com/pages/configuration/rollbacks/), and [npm trusted publishing](https://docs.npmjs.com/trusted-publishers/).

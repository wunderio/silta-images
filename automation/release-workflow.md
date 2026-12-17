# Releasing image updates end to end

A step-by-step runbook for getting an image update (a dependabot bump, a
security rebuild, a new image variant) from a PR all the way into project
builds. The individual pieces are documented elsewhere; this doc ties them
together in order and covers the last step that lives outside this repo:
the `docker-hash-prefix` bump in
[silta-circleci](https://github.com/wunderio/silta-circleci).

| Step | Where | Details |
|---|---|---|
| 1. Make the release-ready change | silta-images | [`dependabot-image-bumps.md`](dependabot-image-bumps.md), [`cicd-tool-version-bumps.md`](cicd-tool-version-bumps.md) |
| 2. Test images that have no downstream test | locally | [`image-testing.md`](image-testing.md) |
| 3. Merge, let the publish workflow run | silta-images | [`image-testing.md`](image-testing.md) |
| 4. Bump the cache prefix (project-built images only) | silta-circleci | below |

## 1. Make the release-ready change

For dependabot PRs, always start with a dry run and read the diff:

```sh
automation/bump-all-dependabot-images.sh          # every open dependabot image PR
automation/bump-dependabot-image.sh <pr-number>   # one PR
```

Then apply (`--apply`, optionally `--push`). A dependabot PR is not
releasable until it also has:

- the `TAGS` bump (this is what triggers publishing),
- the secondary `*_VERSION` vars synced to the new `FROM` version,
- README version tables/prose updated.

The script does all three. Don't do them by hand — a manual pass is
exactly how `APP_VERSION` in mariadb got missed once.

**Consolidating several dependabot PRs into one.** It's fine (and less
noisy) to cherry-pick several dependabot commits onto one `chore/dependabot-YYYYMMDD`
branch and release them together. Run the script against that branch rather
than each original PR — it diffs against `origin/master`, so it picks up
every changed `Dockerfile` the same way. Close any original dependabot PRs
that don't auto-close once the combined one is merged. Watch for:

- `silta-php-fpm/latest/TAGS` (literal `latest`, nothing to bump — manual
  decision every time, see `dependabot-image-bumps.md`),
- stale PRs whose change is already on `master` (the script reports these;
  just close them).

For non-dependabot changes (security rebuilds, new variants), bump the last
line of each affected `TAGS` file by hand following the same two patterns
(pinned-to-upstream vs build counter) described in `dependabot-image-bumps.md`.
A new image variant also needs a `test-matrix.yml` entry if its family is
tested downstream.

## 2. Test images that have no downstream test

`silta-cicd`, `silta-backup`, `silta-rsync`, `silta-proxy` and `silta-splash`
have no entry in `test-matrix.yml`, so nothing exercises them after publishing
— the PR test-build only proves they build. Build and smoke-test them locally
before merging, e.g. for rsync:

```sh
docker build -t silta-rsync:test silta-rsync/rsync
docker run --rm silta-rsync:test rsync --version
```

Check whatever the image is actually for (backup: the dump/upload tools run;
proxy: tinyproxy starts and proxies a request; cicd: the pinned tools report
the expected versions).

## 3. Merge and publish

Publishing only happens on `master` and only for images whose `TAGS` file
changed. After merging, watch the `docker-images.yml` run: it builds and
pushes, then triggers the downstream `*-project-k8s` pipelines mapped in
`test-matrix.yml` and waits for them. A failed downstream deploy means the
image is already pushed but broken in practice — fix forward with another
`TAGS` bump.

## 4. Bump the cache prefix in silta-circleci

### Why

Some images are not used directly by Silta deployments but are the `FROM`
base of a Dockerfile in each project (`silta/php.Dockerfile` etc). Projects
reference them through **floating tags** (e.g. `wunderio/silta-php-fpm:8.3-fpm-v1`),
so their Dockerfile doesn't change when we publish a new build.

The orb's `build-docker-image` command tags project images with a hash of the
project's build context, prefixed by `docker-hash-prefix`, and by default
(`reuse_image: true`) skips the build if an image with that tag already exists
in the registry. Unchanged project code ⇒ same hash ⇒ the old image built on
the *old* base is reused, and the update never reaches the project.

Bumping `docker-hash-prefix` changes every project's image tag, which forces a
rebuild on the next deploy and pulls the new base image.

### Which prefix

| silta-images change | silta-circleci file | `identifier` |
|---|---|---|
| `silta-php-fpm` | `orb/commands/@drupal.yml` | `php` |
| `silta-php-shell` | `orb/commands/@drupal.yml` | `shell` |
| `silta-nginx` | `orb/commands/@drupal.yml` and `orb/jobs/@simple.yml` | `nginx` |
| `silta-node` | `orb/jobs/@frontend.yml` | `node` |

Everything else (the `-bc` database/service images, varnish, solr, mailhog,
backup, rsync, proxy, splash, cicd) is pulled directly by the charts or CI
by tag and needs no prefix bump.

### How

1. Only do this **after** the silta-images publish run has finished —
   otherwise projects rebuild against the old base and cache *that* under the
   new prefix.
2. Branch in silta-circleci (convention: `chore/hash-bump-<what>`), increment
   the relevant `docker-hash-prefix: vN` → `vN+1` (one bump per identifier,
   even if several variants of that image changed).
3. Commit message names the reason and each bump, e.g.

   ```
   chore: Hash bump for the Node.js December 2026 security images

   - frontend node image: v16 -> v17
   ```

4. Open a PR, merge. `master` publishes `silta/silta@dev:master`;
   production projects (pinned to a minor such as `silta/silta@1.18`) only
   get it after a new **patch tag** is created on silta-circleci (e.g.
   `1.18.10` → `1.18.11`), which publishes the production orb.
5. Projects pick it up on their next deploy. To push it out immediately
   across many projects, redeploy them in bulk.

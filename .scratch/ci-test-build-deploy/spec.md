# Spec: Test, build once, deploy the built images

**Status:** ready-for-agent

## Problem Statement

As the maintainer, I wait a long time for every pull request and every deploy. The pipeline is the same for pull requests and for `master`. It builds before it tests, and it compiles the Rust server five times per run: a release check, a release build, a Docker image build, a test build, and another check.

None of those builds is deployed. The deploy job connects to the VPS, and the VPS builds every image again from source. So a deploy runs code that CI never built, it takes as long as a fresh build, and a build that would fail on the VPS is only found during the deploy.

## Solution

- **Pull requests** only run tests: client type-check, lint, unit tests, and the fast client bundle build; server tests; and Compose validation. There is no Rust release build and no Docker build.
- **`master`** runs the same tests. If they pass, the server and client images are built once and pushed to GitHub Container Registry, tagged with the commit SHA. If the build passes, the VPS pulls exactly those images and starts them, and the health check runs.
- **The admin image** is still built on the VPS for now, because CI cannot read the private admin submodule.

## User Stories

1. As a developer, I want pull requests to run only tests, so that I get feedback in minutes instead of waiting for release builds.
2. As a developer, I want the server tests to be the only Rust compile on a pull request, so that one build covers both compiling and testing.
3. As a developer, I want the client type-check, lint, unit tests, and bundle build on a pull request, so that bundling errors are still caught cheaply.
4. As a developer, I want the Compose files validated on a pull request, so that a broken Compose file is caught before merge.
5. As a developer, I want tests to run first rather than wait for builds, so that a failing test fails the run early.
6. As the maintainer, I want `master` to build images only after tests pass, so that no time is spent building code that fails its tests.
7. As the maintainer, I want `master` to deploy only after the image build passes, so that a broken build never reaches production.
8. As the maintainer, I want production to run exactly the images CI built and tested, so that what I tested is what users get.
9. As the maintainer, I want images tagged with the commit SHA, so that I always know which commit is running and can redeploy an earlier one.
10. As the maintainer, I want the VPS to pull images instead of building them, so that a deploy takes as long as a pull and a restart.
11. As the maintainer, I want Docker layer caching between CI runs, so that unchanged dependency layers are not rebuilt on every merge.
12. As the maintainer, I want the images kept private in the registry, so that only the VPS and I can pull them.
13. As the maintainer, I want the VPS to hold only a read-only registry token, so that a compromised VPS cannot push images.
14. As the maintainer, I want the stale-deploy guard kept, so that an older run never overwrites a newer deploy.
15. As the maintainer, I want the health checks after deploy kept, so that a deploy that starts but does not serve is reported.
16. As the maintainer, I want the admin panel still deployed when it is checked out on the VPS, so that moving the other images to CI does not drop admin.
17. As an operator, I want the deploy script's full container cleanup kept as it is, so that the host's exclusive-use assumption does not silently change.
18. As an operator, I want the production Compose file to reference registry images for the server and client, so that a manual restart on the VPS uses the same images as CI.

## Implementation Decisions

- **One workflow, two event paths.** Pull requests run only the test jobs. Pushes to `master` run the test jobs, then the image-build job, then deploy. Manual dispatch behaves like `master`.
- **Test jobs:**
  - client: install, type-check, lint, unit tests, and the bundle build
  - server: tests only; the separate check steps are removed because the test build already compiles all code
  - Compose validation
  - The test jobs no longer depend on the build jobs.
- **Image build job (`master` only):**
  - It depends on both test jobs, and builds and pushes the server and client production images to GitHub Container Registry.
  - Each image is tagged with the commit SHA.
  - It uses the GitHub Actions Docker layer cache.
  - It needs package write permission. The rest of the workflow keeps read-only contents permission.
- **Deploy job:** it depends on the image-build job.
  - It keeps the stale-deploy SHA guard and the submodule update.
  - It passes the commit SHA to the VPS so that Compose resolves the image tags.
  - It logs in to the registry with a read-only token stored as a production environment secret.
- **Production Compose:**
  - The server and client services change from building from source to registry images tagged with the deployed SHA.
  - The admin service keeps building from source under its profile.
  - The development Compose file does not change.
- **Deploy script:**
  - It pulls the server and client images instead of building them, and builds only the admin service when the admin profile is active.
  - The full container cleanup before start stays unchanged.
- **The client image needs no build-time secrets.** Its Dockerfile takes no build arguments, so an image built in CI is the same as one built on the VPS. The admin image does take a build-time API URL, which is one more reason it stays on the VPS for now.
- **Images are private.** The repository is public, but the packages are not.

## Testing Decisions

- **A good test of this change watches the pipeline's behavior, not the YAML:** which jobs run for each event, in which order, and what is running on the VPS afterwards.
- **Pull request seam:** open a pull request. Only the test jobs and Compose validation run, with no image build or deploy, and a failing test fails the run.
- **`master` seam:**
  - The first merge after the change is watched by the maintainer.
  - Images with the commit SHA tag appear in the registry, and the deploy starts only after the build job succeeds.
  - The health checks pass.
  - The running server and client containers on the VPS use the SHA-tagged registry images.
  - The admin panel still serves.
- **Static checks before merge:** Compose validation of the production file with a placeholder SHA, and a shell syntax check of the deploy script.
- **Prior art:** the existing workflow's stale-deploy guard and health-check steps are kept as they are.

## Out of Scope

- Building the admin image in CI. That needs a deploy key for the private submodule and moving its build-time API URL into CI configuration.
- Building or testing the native app in CI.
- Adding a Postgres service to CI, or database-backed tests.
- Clippy in CI.
- Changing the deploy script's full container cleanup or the VPS layout.
- Running anything against the VPS from an agent. The maintainer merges and watches the first deploy.

## Further Notes

- **Branch:** `nikita/ci-test-build-deploy`, separate from the server restructure, with its own pull request.
- **One-time setup by the maintainer:**
  - Create a read-only registry token.
  - Store it as a production environment secret, and log in to the registry once on the VPS if the deploy does not log in on every run.
- **Order of work:** this work starts after the server restructure checkpoint.

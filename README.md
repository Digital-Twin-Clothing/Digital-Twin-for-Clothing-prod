# Digital Twin for Clothing: Prod

**Digital Twins** is a 3D virtual fitting room for the web. A shopper uploads four photos and their height, the app builds a 3D body that matches them, and they try clothes on that body and see which size fits before they buy.

This is the **prod** repository. Its `main` branch holds code that QA has tested and signed off. Code is never written here: it is promoted from the [QA repository](https://github.com/Digital-Twin-Clothing/Digital-Twin-for-Clothing-qa), which gets it from the [dev repository](https://github.com/Digital-Twin-Clothing/Digital-Twin-for-Clothing-dev).

**Live site (dev environment):** https://digitaltwinforclothing-878155745446.us-east4.run.app

Prod has no hosting yet, so this is the running copy of the same code in the dev cloud project. Use this address, not another Cloud Run address, because sign-in only works on it. `https://digitaltwinforclothing-878155745446.us-east4.run.app/api/health` shows which commit is running.

## Contents

1. [Current release](#current-release)
2. [What the app does](#what-the-app-does)
3. [How it works](#how-it-works)
4. [Repository layout](#repository-layout)
5. [Getting started](#getting-started)
6. [Configuration](#configuration)
7. [Building a 3D body from photos (the avatar worker)](#building-a-3d-body-from-photos-the-avatar-worker)
8. [Testing](#testing)
9. [Running with Docker](#running-with-docker)
10. [Environments and releases](#environments-and-releases)
11. [Privacy and security](#privacy-and-security)
12. [Troubleshooting](#troubleshooting)
13. [Team](#team)

## Current release

| Item | Value |
|---|---|
| Promoted from | QA `main`, commit `97647f8` (8 Dec 2026). This is dev `main` `571bc34` plus the QA documents. |
| QA decision | **Go with conditions**. 47 of 51 test cases pass, 4 are partly tested (the try-on view in the browser), 0 fail. The one High defect (account deletion leaving data behind) is verified fixed. |
| Open items | Three deferred defects (DEF-02, DEF-03, DEF-10) and a smoke test on prod before tagging v1.0.0. Details are in the QA repository's test summary report. |
| Checks | The **Prod checks** pipeline (`.github/workflows/prod.yml`) runs typecheck, unit tests, production build, Python tests, fit verification and container image builds. It has no cloud credentials and deploys nothing. |
| Deployment | Not set up yet. The prod cloud project has no billing linked, so merging here publishes the code only. The live site above is the dev copy. |

## What the app does

1. **Create an account.** Sign up with an email (a verification link is sent) or sign in with Google.
2. **Upload four photos and your height.** Front, back, left and right. The browser checks the pose and framing before anything is uploaded. Photos are JPEG, PNG or WebP, up to 10 MB each.
3. **Get a 3D body.** A GPU worker fits an SMPL-X body to the photos, scales it to your height and measures it (chest, waist, hips and more). It takes about 10 seconds on the GPU worker and about 90 seconds on a laptop. The profile page shows the progress.
4. **Try clothes on.** The try-on page puts the 3D catalog on your own body in an interactive 360° viewer. Pick an item, pick a size, and see how it sits.
5. **See your size.** Your body measurements are compared with each item's size chart. The app says which size fits and how (tight, snug, good or roomy), or that your size is not available and that the largest will fit tight.
6. **Shop.** Products from outside shops can be added to a bag. Checkout opens the shop that sells the item, where you pay.
7. **Delete your data.** One button on the profile page removes your photos, 3D body, measurements and account.

## How it works

```mermaid
flowchart LR
  B["Browser"] --> W["Web app<br/>Next.js"]
  W --> T["Try-on service<br/>FastAPI"]
  T -->|"photos + height"| M["Avatar worker<br/>CameraHMR + SMPL-X (GPU)"]
  M -->|"body.glb, body.json"| T
  W --> S[("Photos and accounts<br/>Cloud Storage + Datastore,<br/>or .local-data/ locally")]
  T --> F[("Fitted garments<br/>and 3D bodies")]
```

- **Web app (`src/`).** Pages, sign-in, the shop and bag, photo upload, the profile and the 3D viewers. It stores photos and accounts, and talks to the try-on service through an allow-listed proxy (`/api/tryon/...`).
- **Try-on service (`tryon-service/`).** Keeps each person's 3D body, sends photos to the avatar worker, tracks the build, and fits garments to bodies. Fit scoring is checked by a verification suite (72 combinations of body, garment and size).
- **Avatar worker (`ml1/`).** Turns four photos and a height into a body. CameraHMR estimates the body shape from each photo, the four estimates are averaged, and SMPL-X builds the mesh, scaled to the person's height. Output: `body.glb` (the 3D body) and `body.json` (measurements and skeleton). The try-on page only works with a body that has a skeleton.
- **Size recommendation.** `src/lib/fit.ts` compares chest, waist and hips from the 3D body with each item's size chart and recommends the best-fitting size.

## Repository layout

| Path | What is in it |
|---|---|
| `src/app/` | Pages (`shop`, `try-on`, `profile`, `create-avatar`, `cart`, `login`, `signup`) and API routes (`api/auth`, `api/avatar-photos`, `api/avatar-reconstruct`, `api/tryon`, `api/measurements`, `api/account`, `api/health`) |
| `src/components/` | Interface components: landing page, shop, try-on wardrobe, profile, 3D viewers |
| `src/lib/` | Sign-in, storage and database access, size and fit logic, cart, 3D clothing and body code (`human/`) |
| `tryon-service/` | The try-on service, garment catalog and its tests |
| `ml1/` | The avatar worker, its Dockerfiles, startup script and tests. See [ml1/README.md](ml1/README.md). |
| `scripts/` | `setup-local.sh`, `dev.sh`, `fetch-models.sh` |
| `tests/` | Web app unit tests |
| `docs/` | Avatar worker handoff and readiness notes |
| `.github/workflows/prod.yml` | The Prod checks pipeline |

## Getting started

You need **Node 22 or newer** and **Python 3.9 or newer**. From the repository root:

```sh
bash scripts/setup-local.sh   # once
bash scripts/dev.sh           # every time
```

- `setup-local.sh` creates `.env.local` with a fresh `AUTH_SECRET`, installs the web dependencies (`npm ci`) and creates the Python environment `.venv-tryon` for the try-on service. It is safe to run again.
- `dev.sh` starts the try-on service on port 8000 and the web app on port 3000. Ctrl+C stops both.

Open http://localhost:3000. With no other settings:

- Accounts, photos and avatars are kept in `.local-data/` and `tryon-service/fitted_outputs/`. You do not need Google Cloud.
- The sign-up verification link is printed in the terminal running `dev.sh`. You do not need an email key.
- Everything works except **building a new 3D body from photos**, which needs the avatar worker (next sections). The home page, shop, bag and sign-in work, and so does trying clothes on a body that already exists.

## Configuration

Settings go in `.env.local` (created from `.env.example`). Never commit secrets.

| Setting | Default | What it does |
|---|---|---|
| `AUTH_SECRET` | generated by `setup-local.sh` | Secret that signs sessions. Use a long random value in any shared environment. |
| `AUTH_URL`, `APP_URL` | `http://localhost:3000` | The site's address. In production use the one official address; sign-in fails on any other host. |
| `AUTH_TRUST_HOST` | `true` | Needed behind a proxy or load balancer. |
| `TRYON_API_URL` | `http://127.0.0.1:8000` | Where the web app finds the try-on service. |
| `ML1_API_URL` | `http://127.0.0.1:8001` | Where the try-on service finds the avatar worker. Set by `dev.sh`. |
| `ML1_API_TOKEN` | `local-test-token` | Shared secret between the try-on service and the worker. Use a random value outside local development. |
| `GCP_PROJECT_ID`, `GCS_BUCKET` | unset | Set both to use Google Cloud Datastore and Storage. When unset, local files are used. |
| `RESEND_API_KEY` | unset | Sends real verification emails. When unset, the link is printed in the terminal. |
| `AUTH_GOOGLE_ID`, `AUTH_GOOGLE_SECRET` | unset | Turns on Google sign-in. |

## Building a 3D body from photos (the avatar worker)

The worker runs CameraHMR and SMPL-X, so it needs their model files (about 12 GB). They are licensed for non-commercial research only: they are never in git or in a container image, and must not be shared or put anywhere public.

1. Get read access to the private model bucket `gs://digital-twin-clothing-dev-ml-assets` (members of the `digital-twin-clothing` project have it; otherwise ask a project owner), then run `gcloud auth login`.
2. Follow steps 1 to 3 of "Set up" in [ml1/README.md](ml1/README.md): clone CameraHMR next to this repository, apply our patch (`ml1/cameraHMR_ml1_changes.patch`) and create the Python environment.
3. Download the models into CameraHMR's `data/` folder:
   ```sh
   bash scripts/fetch-models.sh ../CameraHMR/data
   ```
4. From the CameraHMR folder, start the worker with the same token the try-on service uses (`dev.sh` defaults to `local-test-token`):
   ```sh
   ML1_API_TOKEN=local-test-token python -m uvicorn api:app --port 8001
   ```
5. Upload photos on the create-avatar page. The profile page shows the build progress.

The worker builds one body at a time. Speed and memory settings (`ML1_DETECTOR_DEVICE`, `ML1_WARM_MODELS`, `ML1_KEEP_MODELS`, `ML1_TORCH_THREADS`) and how the GPU worker is deployed and kept up to date are described in [ml1/README.md](ml1/README.md).

## Testing

| What | Command |
|---|---|
| Web app: unit tests with coverage | `npm test` |
| Web app: typecheck | `npm run typecheck` |
| Web app: production build | `npm run build` |
| Try-on service | `cd tryon-service && python -m pytest tests` |
| Fit verification (72 body, garment and size combinations) | `cd tryon-service && python tests/run_verification.py` |
| Avatar worker (the model is stubbed, no GPU needed) | `python -m pytest ml1/tests` |

The Prod checks pipeline runs all of these on every pull request and every merge to `main`.

## Running with Docker

The web app image is the one the delivery pipeline builds:

```sh
docker build --build-arg COMMIT_SHA=local -t digital-twins-web .
docker run --rm -p 8080:8080 -e APP_ENV=local -e AUTH_TRUST_HOST=true \
  -e AUTH_SECRET="$(openssl rand -base64 32)" digital-twins-web
```

The try-on service has its own `tryon-service/Dockerfile`, and the worker has `ml1/Dockerfile` (GPU) and `ml1/Dockerfile.cpu`.

## Environments and releases

| Environment | Project ID | Repository | State |
|---|---|---|---|
| dev | `digital-twin-clothing` | [Digital-Twin-for-Clothing-dev](https://github.com/Digital-Twin-Clothing/Digital-Twin-for-Clothing-dev) | Running at the live site link above; deployed on every merge to `main` |
| qa | `digital-twin-clothing-qa` | [Digital-Twin-for-Clothing-qa](https://github.com/Digital-Twin-Clothing/Digital-Twin-for-Clothing-qa) | Code and test documents; no cloud deployment |
| prod | `digital-twin-clothing-prod` | this repository | Code only; no cloud deployment yet |

**How a change reaches prod.**

1. A change is made and merged in dev, and the dev pipeline passes.
2. A dev commit is promoted to QA by pull request. QA runs its checks and system tests and records a Go or No-go decision.
3. After a Go, the QA commit is promoted here by pull request, with a note of what was tested.
4. `main` is protected: a change needs a passing pipeline and an approval from another team member. Nobody can bypass this.

## Privacy and security

- Photos are stored in a private bucket and are never public. Only the signed-in owner can see their photos and 3D body.
- Deleting an account removes the photos, the 3D body, the saved measurements and the account record. The avatar worker deletes the uploaded photos after every build, successful or not.
- Passwords are hashed. Sign-in does not reveal whether an email has an account, and neither does sign-up.
- The try-on proxy only forwards an allow-list of paths, and the worker is only reachable from the app's private network with a bearer token.
- No secrets are stored in the repository. Pipelines would sign in to Google Cloud with short-lived tokens, not stored keys.

## Troubleshooting

| What you see | Why, and what to do |
|---|---|
| "We couldn't build your 3D model: The 3D service isn't reachable right now" | The avatar worker is not running or the token does not match. Start it (see above) and check `ML1_API_URL` and `ML1_API_TOKEN`. |
| "Your 3D body comes first" on the try-on page | Trying clothes on needs a 3D body built from photos, with a skeleton. Upload photos and wait for the build to finish. |
| "Server error: problem with the server configuration" when signing in | `AUTH_SECRET` is missing, or the site is opened on an address other than `AUTH_URL`. Use the official address. |
| `npm ci` fails | You need Node 22 or newer (`node --version`). |
| The sign-up email never arrives locally | By design. The link is printed in the terminal running `dev.sh`. |
| Port 3000 or 8000 is in use | Stop the other process, or run the services on other ports and update `TRYON_API_URL`. |

## Team

| Name | GitHub | Role |
|---|---|---|
| Kritika Pant | [pkritika](https://github.com/pkritika) | Project management, dev work |
| Bijay Pandey | [bijay299](https://github.com/bijay299) | Project management, dev work |
| Prashant Timalsina | [tprashant-21](https://github.com/tprashant-21) | CI/CD, cloud setup, DevOps |
| Niya Traynham | [niyaTraynhamn](https://github.com/niyaTraynhamn) | CI/CD, cloud setup, DevOps; prod environment setup |
| Basanta Baral | [basanta2029](https://github.com/basanta2029) | CI/CD, cloud setup, DevOps; QA environment setup; documentation |

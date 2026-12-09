# Digital Twin for Clothing: Prod

**Digital Twins** is a 3D virtual fitting room for the web. Shoppers make a 3D body from four photos, try clothes on it in a 3D viewer and get a size recommendation before they buy.

**Live site: https://digital-twin-for-clothing-prod-git-878155745446.europe-west1.run.app**

This is the **prod** repository. Its `main` branch holds code that QA has tested and signed off. Code is never written here: it is promoted from the [QA repository](https://github.com/Digital-Twin-Clothing/Digital-Twin-for-Clothing-qa), which gets it from the [dev repository](https://github.com/Digital-Twin-Clothing/Digital-Twin-for-Clothing-dev).

## Current release

| Item | Value |
|---|---|
| Promoted from | QA `main`, commit `97647f8` (8 Dec 2026). This is dev `main` `571bc34` plus the QA documents. |
| QA decision | **Go with conditions**. 47 of 51 test cases pass, 4 are partly tested (the try-on view in the browser), 0 fail. The one High defect (account deletion leaving data behind) is verified fixed. |
| Release | [v1.0.0](https://github.com/Digital-Twin-Clothing/Digital-Twin-for-Clothing-prod/releases/tag/v1.0.0), commit `f12ac5e` |
| Prod tests | Smoke test on the live site: Pass (8 Dec 2026, run again after the move to Terraform). Google sign-in: Pass. 3D body built by the GPU worker on prod: Pass. |
| Open items | Three deferred defects (DEF-02, DEF-03, DEF-10). Details in the QA repository's test summary report. |
| Checks | The **Prod checks** pipeline (`.github/workflows/prod.yml`) runs typecheck, unit tests, production build, Python tests, fit verification and container image builds. It has no cloud credentials and deploys nothing. |
| Deployment | Live, see [Live site and hosting](#live-site-and-hosting). |

## Live site and hosting

| Item | Value |
|---|---|
| Site | https://digital-twin-for-clothing-prod-git-878155745446.europe-west1.run.app |
| Health check | [`/api/health`](https://digital-twin-for-clothing-prod-git-878155745446.europe-west1.run.app/api/health) answers `{"status":"ok","commit":"f12ac5e…","environment":"prod"}`, which shows the running code is this repository's `main` |
| Code | Built by a Cloud Build trigger from this repository's `main` and run on Cloud Run (europe-west1) as two containers: the web app and the try-on service |
| Settings | Managed by Terraform, the same way as dev: [`infra/environments/prod`](https://github.com/Digital-Twin-Clothing/Digital-Twin-for-Clothing-dev/tree/infrastructure/infra/environments/prod) on the dev repository's `infrastructure` branch. A change is a pull request there: the pipeline posts a plan for dev and for prod, and a merge applies it. |
| Runtime account | `web-app-prod`, prod's own |
| Network | Prod's own subnet (`digital-twin-prod-europe-west1`, 10.20.0.0/24) in the dev network, and a firewall rule that lets only that subnet reach the GPU worker on port 8000 |
| Google Cloud project | `digital-twin-clothing`, shared with dev. The separate prod project is not available to the team. |
| Data | Shared with dev: the database, secrets and storage buckets. The app reads only a project ID, so the database cannot be split inside one project, and the buckets stay with it so accounts and their files always match. |

### The GPU worker (3D body from photos)

The GPU worker is a Compute Engine VM with an NVIDIA V100, shared with dev. It costs money while it runs, so it is normally switched off.

- **Off (the usual state):** prod builds a labelled stand-in body scaled to the person's height, so no request fails.
- **On:** a project member starts the VM and sets `gpu_worker_enabled = true` in `prod.tfvars` through a pull request; it is set back to `false` and the VM stopped afterwards. The steps are in the [prod Terraform README](https://github.com/Digital-Twin-Clothing/Digital-Twin-for-Clothing-dev/blob/infrastructure/infra/environments/prod/README.md). This was tested on prod on 8 Dec 2026: a body was built from four photos by the GPU worker.

### History

- **8 Dec 2026:** QA `97647f8` promoted to this repository (pull request #3), built by Cloud Build, set up on Cloud Run by hand, smoke-tested and released as v1.0.0.
- **Later on 8 Dec 2026:** the hand-built service, subnet and firewall rule imported into Terraform without being recreated (dev repository, pull request #59). The address did not change.

## What it does

- **3D body from four photos.** Front, back, left and right photos are checked in the browser, then a GPU worker fits an SMPL-X body to them, scales it to the person's height and measures it. A build takes about 10 seconds on the GPU worker.
- **Try on.** Clothes are shown on the person's own 3D body in an interactive viewer.
- **Size recommendation.** Body measurements are compared with each item's size chart, and the app says which size fits, or that the size is not available.
- **Shop and bag.** Products from outside shops can be added to a bag; Checkout opens the shop that sells the item.
- **Privacy.** Photos are stored privately. Deleting an account removes the person's photos, 3D body, measurements and record.

## How it is built

| Part | Technologies |
|---|---|
| Web app (`src/`) | Next.js, TypeScript, Tailwind CSS, Three.js |
| Try-on service (`tryon-service/`) | Python, FastAPI |
| Avatar worker (`ml1/`) | Python, FastAPI, PyTorch, CameraHMR, SMPL-X |
| Hosting (dev and prod) | Google Cloud: Cloud Run, Compute Engine GPU VM, Cloud Storage, Datastore, Secret Manager, Artifact Registry |

The avatar worker's design, speed settings and deployment are in [ml1/README.md](ml1/README.md) and the [handoff document](docs/AVATAR_WORKER_HANDOFF.md).

## Environments

| Environment | Project ID | Repository | State |
|---|---|---|---|
| dev | `digital-twin-clothing` | [Digital-Twin-for-Clothing-dev](https://github.com/Digital-Twin-Clothing/Digital-Twin-for-Clothing-dev) | Running, deployed on every merge to `main` |
| qa | `digital-twin-clothing-qa` | [Digital-Twin-for-Clothing-qa](https://github.com/Digital-Twin-Clothing/Digital-Twin-for-Clothing-qa) | Code and test documents; no cloud deployment |
| prod | `digital-twin-clothing` (Cloud Run service `digital-twin-for-clothing-prod-git`, europe-west1) | this repository | Live: https://digital-twin-for-clothing-prod-git-878155745446.europe-west1.run.app, settings managed by Terraform |

`main` here is protected: changes arrive only through pull requests that pass the pipeline and have an approval from another member.

## Run it locally

You need Node 22 or newer and Python 3.9 or newer. From the repository root:

```sh
bash scripts/setup-local.sh   # once: creates .env.local, installs the web and Python dependencies
bash scripts/dev.sh           # starts the try-on service (:8000) and the web app (:3000)
```

Open http://localhost:3000. With no other settings, accounts and photos are kept in `.local-data/` (no Google Cloud needed) and the sign-up verification link is printed in the terminal. Everything works except building a new 3D body from photos, which needs the worker in [ml1/README.md](ml1/README.md). Its model files are licensed for non-commercial research only, are never in git or an image, and must not be shared.

Tests: `npm test` (web) and `cd tryon-service && python -m pytest tests` (try-on service).

Never commit secrets.

## Team

| Name | GitHub | Role |
|---|---|---|
| Kritika Pant | [pkritika](https://github.com/pkritika) | Project management, dev work |
| Bijay Pandey | [bijay299](https://github.com/bijay299) | Project management, dev work |
| Prashant Timalsina | [tprashant-21](https://github.com/tprashant-21) | CI/CD, cloud setup, DevOps |
| Niya Traynham | [niyaTraynhamn](https://github.com/niyaTraynhamn) | CI/CD, cloud setup, DevOps; prod environment setup |
| Basanta Baral | [basanta2029](https://github.com/basanta2029) | CI/CD, cloud setup, DevOps; QA environment setup; documentation |

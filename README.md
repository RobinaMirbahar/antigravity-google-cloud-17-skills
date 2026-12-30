---
title: "Inside Google Antigravity's Google Cloud Plugin: 17 Official Skills That Turn AI Coding Agents into Safe Cloud Engineers"
published: false
description: "A deep engineering breakdown of all 17 skills inside Google Antigravity's Google Cloud plugin: Starter Tier onboarding, independent Firestore rules auditing, PostgreSQL, Maps, Workspace, and Cloud Run deployment."
tags: googlecloud, firebase, ai, antigravity
---

Shipping a full-stack application to Google Cloud is where most AI coding agents fall apart in predictable, expensive ways:
- They hallucinate deprecated `gcloud` flags without checking the CLI reference.
- They deploy wide-open `allow read, write: if true;` Firestore rules to "make the app work quickly."
- They hardcode literal `<REGION>` placeholders or forget `--quiet`, hanging non-interactive shells.
- They run `gcloud services enable` or server-side `Dockerfile` builds on a billing-free Starter Tier sandbox, triggering cascading `PERMISSION_DENIED` errors.

**Google Antigravity's official Google Cloud Plugin** solves this at the architecture level. Instead of stuffing 10,000 tokens of cloud instructions into one fragile system prompt, it packages **17 focused, progressive-disclosure skills** (`SKILL.md` playbooks) backed by deterministic CLI guardrails and an independent read-only security auditor subagent.

In this deep dive, we will unpack all 17 skills, the exact guardrails they enforce, and how they chain together from an empty directory to a live, hardened **Google Cloud Run** URL.

> **Official Documentation:** [Google Cloud Run Docs](https://cloud.google.com/run/docs) | [Firebase Security Rules Docs](https://firebase.google.com/docs/rules) | [gcloud CLI Reference](https://cloud.google.com/sdk/gcloud/reference) | [Google Maps Platform Docs](https://developers.google.com/maps/documentation)

---

## The End-to-End Express Cloud Workflow

Antigravity separates **always-on safety invariants** (never skip `--quiet`, always confirm before IAM/delete operations) from **phase-specific skills** loaded only when needed:

```mermaid
flowchart LR
    A["1. Project & Tier\n/get-project\n/starter-tier-state"] --> B["2. Build Locally\n/build-application"]
    B --> C["3. Data & Auth\n/firebase-integration\nor /firebase-sql"]
    C --> D["4. Security Gate\n/firebase-write-rules\n-> /firebase-score-rules (>=4/5)\n-> /firebase-rules-deploy"]
    D --> E["5. Ship Live\n/canonical-location\n/cloud-run-deploy"]
```

### All 17 Skills at a Glance

| Group | Skill | Core Responsibility | Key Guardrail |
| :--- | :--- | :--- | :--- |
| **Onboarding & Tier** | `/google-cloud-onboarding` | Verify `gcloud` auth & onboard | Provisions free Starter Tier first |
| | `/get-project` | Resolve/switch active project | Checks `.firebaserc` -> `firebase-applet-config.json` -> `gcloud` |
| | `/starter-tier-state` | Classify Starter Tier vs. BYOP | Detects `google/system:managedBy/GCP-SaaS` tag |
| | `/add-billing` | Upgrade Starter Tier / check BYOP | Never attaches billing blindly on sandbox |
| **Build & Deploy** | `/build-application` | Scaffold & run new app locally | Uses `gcloud alpha express init`; no forced DB on stateless apps |
| | `/canonical-location` | Resolve canonical cloud region | Always resolves concrete region (`us-east1` fallback) |
| | `/cloud-run-deploy` | Deploy to Google Cloud Run | Uses `--no-build --run-upload --max=1` on Starter Tier |
| **Data & Security** | `/firebase-integration` | Provision Web App, Auth & Firestore | Google Sign-In + Admin SDK token verification |
| | `/firebase-sql` | Design & manage PostgreSQL | Pick one DB per app; never provision both Firestore & SQL |
| | `/firebase-write-rules` | Generate hardened `firestore.rules` | Principal access matrix + schema & size validators |
| | `/firebase-score-rules` | Read-only 1-to-5 attacker audit | Independent subagent; must score `>= 4/5` |
| | `/firebase-rules-deploy` | Release reviewed Firestore rules | Deploys via `gcloud` only after audit passes |
| **CLI, IAM & Catalog** | `/gcloud` | Safety-critical `gcloud` validation | Mandatory `gcloud help <leaf>` before non-Express commands |
| | `/google-cloud-recipe-auth` | IAM, ADC, WIF & service accounts | Least-privilege auth without leaked keys |
| | `/finding-google-skills` | On-demand Google skill catalog | Fetches `gke-*`, `agent-platform-*` temporarily without bloat |
| **Platform APIs** | `/google-maps-platform` | Maps, Places, Geocoding, Routing | Never mocks location data; handles Starter Tier demo keys |
| | `/workspace-integration` | Google Drive, Docs & Sheets OAuth | Scoped end-user Workspace APIs |

---

## Group 1: Project Discovery, Onboarding & Billing (4 Skills)

Before running a single mutating cloud command, the plugin establishes **where** it is deploying and **what rules apply to that project**.

1. **`/google-cloud-onboarding`** checks existing `gcloud` credentials non-interactively and guides free Starter Tier onboarding when no project exists.
2. **`/get-project`** deterministically resolves the active project ID by checking workspace metadata in priority order (`.firebaserc`, then `firebase-applet-config.json`, then `gcloud config`), preventing accidental deploys to the wrong project.
3. **`/starter-tier-state`** inspects the project's effective Resource Manager tags to classify whether it is a **Starter Tier** sandbox (`google/system:managedBy/GCP-SaaS`) or a **standard Bring-Your-Own-Project (BYOP)** GCP project:

```bash
gcloud resource-manager tags bindings list \
  --parent="//cloudresourcemanager.googleapis.com/projects/${PROJECT_ID}" \
  --effective \
  --filter="namespacedTagValue=google/system:managedBy/GCP-SaaS" \
  --format="value(namespacedTagValue)" \
  --quiet
```

Why does this matter? On Starter Tier, Cloud Run, Firestore, Firebase Auth, and Maps demo keys are pre-enabled, and running `gcloud services enable` or `gcloud builds submit` fails. Classifying the tier upfront eliminates wasted retry loops.

4. **`/add-billing`** handles two clean modes: guiding a Starter Tier upgrade when an app hits sandbox limits (more than 1 instance, >2 Cloud Run services, or unbundled APIs), or checking billing readiness on a standard BYOP project.

---

## Group 2: Building & Deploying to Cloud Run (3 Skills)

5. **`/build-application`** initializes new Express apps with `gcloud alpha express init` and verifies that the app builds and runs locally before any cloud deployment. Stateless apps stay stateless instead of getting unnecessary databases bolted on.
6. **`/canonical-location`** resolves the project's preferred region tag (defaulting to `us-east1` when unset) so a placeholder like `<REGION>` never leaks into CLI commands.
7. **`/cloud-run-deploy`** adapts automatically to the project tier. On Starter Tier, it builds dependencies locally and deploys with `--no-build --run-upload --max=1 --no-cpu-boost` (avoiding the `--max-instances=1` org-policy trap):

```bash
gcloud alpha run deploy "${SERVICE_NAME}" \
  --project="${PROJECT_ID}" \
  --source=. \
  --no-build \
  --base-image="nodejs24" \
  --run-upload \
  --region="us-east1" \
  --max=1 \
  --no-cpu-boost \
  --quiet
```

On standard BYOP projects, it preserves your existing `Dockerfile`, scaling configuration, and custom stack.

---

## Group 3: Databases, Auth & Independent Security Auditing (5 Skills)

This group is the centerpiece of the plugin's security architecture.

8. **`/firebase-integration`** provisions a Firebase Web App, fetches its SDK config, configures **Google Sign-In** (verifying ID tokens with the Admin SDK), and sets up a named **Firestore Enterprise** database (using `--free-tier-limited` on Starter Tier). Before sharing a live Cloud Run URL, it also authorizes the service URL, mapped `.cloud.run` domains, and `localhost` for Firebase Auth.
9. **`/firebase-sql`** handles relational **PostgreSQL** schemas, migrations, queries, and Row-Level Security (RLS) when an app needs multi-entity relational, transactional, or analytics workloads. The plugin enforces a strict **pick-one-database** rule so the agent never provisions both Firestore and SQL for the same app.
10. **`/firebase-write-rules`** writes `./firestore.rules` starting from an explicit data model, a principal access matrix (anonymous, authenticated user, resource owner, admin), schema field validators, and document size caps.
11. **`/firebase-score-rules`** enforces separation of duties: an independent, read-only **`firebase-rules-auditor` subagent** evaluates `./firestore.rules` against your app's source code via an attacker walkthrough and scores it from **1 to 5**. The main agent cannot edit rules mid-audit and must revise until the score reaches **4 or higher**.
12. **`/firebase-rules-deploy`** releases the audited rules via `gcloud` only after passing the `>= 4/5` gate.

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /tasks/{taskId} {
      allow read, update, delete: if request.auth != null
        && request.auth.uid == resource.data.ownerId;
      allow create: if request.auth != null
        && request.resource.data.ownerId == request.auth.uid
        && request.resource.data.title is string
        && request.resource.data.title.size() <= 200;
    }
  }
}
```

---

## Group 4: CLI Guardrails, IAM & On-Demand Catalog (3 Skills)

13. **`/gcloud`** wraps every Google Cloud CLI operation in strict safety invariants:
    - Always pass `--quiet` (preventing interactive stdin hangs) and explicit `--project="${PROJECT_ID}"`.
    - Always use `--limit` and `--format="json(...)"` or `--format="value(...)"` to keep context windows clean.
    - Always confirm in chat before `delete`, `destroy`, IAM policy bindings, or unrequested paid infrastructure.
    - Always run `gcloud help <leaf_command>` before non-Express commands so the CLI itself is the sole authority for flags.
14. **`/google-cloud-recipe-auth`** provides production IAM and authentication recipes across human users, Application Default Credentials (ADC), Workload Identity Federation (WIF), service accounts, and Identity-Aware Proxy (IAP).
15. **`/finding-google-skills`** keeps the local plugin lightweight by fetching specialized skills on demand from Google's public cloud skill catalog (`gke-*`, `agent-platform-*`, `cloud-logging-*`, `bigquery-basics`, `*-troubleshooting`) into a temporary directory for the current request only.

---

## Group 5: Maps & Google Workspace Integrations (2 Skills)

16. **`/google-maps-platform`** integrates real-world Maps, Places, Geocoding, and Routing APIs, manages Starter Tier demo API keys and key restrictions, forbids mocking location data, and requires surfacing Maps API errors in a visible `role="alert"` banner.
17. **`/workspace-integration`** connects web applications to end-user Google Workspace data (Google Drive, Docs, Sheets) using Google Sign-In OAuth scopes cleanly.

---

## Walkthrough: What Happens When You Prompt "Build & Deploy a Multi-User Task App"

Here is the exact chain of skills Antigravity executes automatically:

1. `/get-project` + `/starter-tier-state` resolve your active project and detect Starter Tier vs. BYOP.
2. `/build-application` scaffolds the app and verifies it runs locally.
3. `/firebase-integration` provisions Google Sign-In Auth and a named Firestore Enterprise database.
4. `/firebase-write-rules` generates owner-scoped, schema-validated `firestore.rules`.
5. `/firebase-score-rules` dispatches the independent `firebase-rules-auditor` subagent; if it scores `3/5` (for example, missing an update immutability check on `ownerId`), the agent hardens the rule and re-audits until it scores `>= 4/5`.
6. `/firebase-rules-deploy` releases the verified rules via `gcloud`.
7. `/canonical-location` + `/cloud-run-deploy` deploy the app to Cloud Run, authorize the live URL in Firebase Auth, and hand you a working production link.

---

## Key Takeaways for Agent & Platform Engineers

If you are designing your own internal developer platform or Antigravity plugin, three architectural patterns from these 17 skills stand out:

1. **Progressive disclosure beats mega-prompts:** Loading only the active phase's skill keeps token overhead low and prevents conflicting instructions.
2. **Independent subagent auditing:** Separating the author (`/firebase-write-rules`) from the verifier (`/firebase-score-rules`) catches real privilege-escalation bugs before deployment.
3. **Deterministic CLI guardrails:** Combining tier classification (`/starter-tier-state`), concrete region resolution (`/canonical-location`), and `gcloud help` validation eliminates an entire class of hallucinated cloud failures.

---

**Official Documentation:** [Google Cloud Run](https://cloud.google.com/run/docs) | [Firebase Security Rules](https://firebase.google.com/docs/rules) | [gcloud CLI Reference](https://cloud.google.com/sdk/gcloud/reference) | [Google Maps Platform](https://developers.google.com/maps/documentation)

---

⭐ Star this repo if you found it useful! 🐛 Found a bug? [Report it here](https://github.com/RobinaMirbahar/antigravity-google-cloud-17-skills/issues) · 🍌 Check out the new Nano Banana project: [embroidery-samurai-nano-banana-veo](https://github.com/RobinaMirbahar/embroidery-samurai-nano-banana-veo)

# Blueprint catalog — illustrative dev/demo seed

> **These are illustrative, PRD-stack-grounded seed blueprints — NOT the confirmed real v1
> catalog.** They exist to exercise the catalog + provisioning mechanics locally and in demos,
> grounded in the PRD's stack guidance (ADR-002: SQL Server + REDIS for HRIS sprint teams,
> Postgres/pgvector for AI-dev work, a deliberately non-Postgres-only mix; the three real v1
> network patterns). The **real** v1 catalog — confirmed blueprint set, real `owner`s, real team
> visibility scoping — comes from the dedicated blueprint repo (PRD: "Blueprint source repository
> in GitHub, separate from application repos"). Treat the names/owners/params here as placeholders
> until that lands.

The publish **mechanics** below are real (this is how *any* blueprint reaches the catalog): these
files are *authored in Git*, then **published** into the C2 catalog DB — the runtime never reads
them directly (CAP-blueprint-authoring, REQ-CAT-001):

```
blueprints/*.yaml (Git, authored)
  → tools/publish_blueprints.py   (POST /v1/blueprints — local stand-in for CI "publish on merge")
    → catalog DB                  (the C2 serving layer)
      → GET /v1/blueprints        (portal Blueprint Catalog page = a view; stores nothing)
```

## Publish them locally

```bash
# 1) start the API; seed the approved v1 network patterns if using a real DB
#    (memory mode seeds patterns automatically):
IDP_DB_MODE=sqlite IDP_SEED_DEV_DATA=true uvicorn app.main:app

# 2) publish every spec (needs: pip install pyyaml httpx):
python tools/publish_blueprints.py

# 3) verify:
curl -s http://127.0.0.1:8000/v1/blueprints -H "X-Dev-User-Id: jane" -H "X-Dev-Teams: time-off"
```

The portal's **Blueprint Catalog** page (`/catalog`) then shows them automatically — it reads
`GET /v1/blueprints` through the `/idp-api` proxy.

## Spec shape

`apiVersion: idp.platform/v1`, `kind: Blueprint`, `metadata` (name, version, owner) + `spec`
(description, category, `environment_tier_eligibility`, `parameters`, `provisions`, `outputs`,
`pattern_dependency`, optional `visibility`, `requires_architect`). The publisher maps this to
the C2 `BlueprintPublishRequest` (`api/v1/schemas/blueprints.py`).

**`pattern_dependency` must reference an INFOSEC-approved pattern** or publish returns 422. The
seeded v1 patterns are `pat-ephemeral-pool-egress`, `pat-team-subscription-egress`,
`pat-isolated-no-egress`.

## v1 starter set

| Blueprint | Tier | Backing store | Pattern | Notes |
|---|---|---|---|---|
| `dev-env-domain-minimal` | ephemeral | — | ephemeral-pool-egress | Phase-1 demo blueprint (Story 6.7); namespace + TLS ingress, manual deploy |
| `fastapi-postgres` | ephemeral | Postgres | ephemeral-pool-egress | AI-dev-flavored (ADR-002) |
| `dotnet-sqlserver-redis` | ephemeral | SQL Server + REDIS | ephemeral-pool-egress | BBSI org default mix (HRIS) |
| `node-cosmos-worker` | ephemeral | Cosmos | ephemeral-pool-egress | event/worker pattern |
| `ai-prototype` | ephemeral | Postgres (pgvector) | ephemeral-pool-egress | Phase-4 AI workload; model-API egress needs a new pattern |
| `batch-processor` | ephemeral | Blob storage | ephemeral-pool-egress | Phase-4 batch/scheduled worker |
| `static-site` | ephemeral | — | ephemeral-pool-egress | static frontend / SPA (Phase-1 landing-page shape) |
| `isolated-data-job` | ephemeral | Blob storage | **isolated-no-egress** | sensitive job, no egress except audit |
| `team-platform-stack` | long-lived | Postgres + REDIS | team-subscription-egress | Architect-only; ≥1-wk needs Cloud Eng approval |

This covers the PRD backing-store mix (Postgres / SQL Server+REDIS / Cosmos / pgvector) — the
catalog is deliberately not Postgres-only (CAP-catalog) — and exercises all three seeded v1
patterns (`ephemeral-pool-egress`, `team-subscription-egress`, `isolated-no-egress`).

## Single source of truth (`_SEED` retired)

`api/v1/repositories/blueprints.py` no longer hardcodes blueprints. Both the in-memory repo
(`IDP_DB_MODE=memory`) and `seed_dev_defaults` (sqlite/postgres) load **these YAML files** via
`_load_seed_blueprints()` — so this directory is the one source for dev/demo seeding *and* the
publish path (`tools/publish_blueprints.py`). Loading needs `pyyaml` (now a core dependency).

The version-resolution contract test no longer asserts against this dev-seed: it publishes its own
synthetic two-version fixture (`test-fixture-svc`, see `tests/conftest.py::fixture_blueprint`), so
the seed here can be replaced by the real blueprint repo without breaking tests. The old
`django-postgres` / `team-longlived-stack` fixtures were removed in the Option-B cleanup.

## Future

- This directory is the content that will move to a dedicated **blueprint repo** (PRD: "Blueprint
  source repository in GitHub, separate from application repos"); the publish step becomes CI on
  merge (REQ-CAT-001: catalog reflects merge within 5 min).
- Each `provisions` label (e.g. `postgres-database`, `redis-cache`) maps to a **Radius recipe +
  Terraform module** in `idp-infrastructure` — that's what actually creates Azure resources.
  Locally, provisioning is mock/simulated, so these specs are exercisable without that wiring.

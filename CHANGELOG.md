# Docs Changelog

Internal log of doc edits during the docs revamp. Each entry records what was there before, what changed, and which source-of-truth files informed the change.

Sources of truth:
- SDK (open source): the `sdk` repo — `js-sdk/packages/*`, `cli`, `sdk-spec`
- Platform (closed source — concepts only, no internals): the private platform monorepo. Maintainers keep a local, untracked source map at `.agents/source-map.md` (gitignored).

Sensitive info policy (must not leak — note this repo itself is public, so it applies to this file too):
- Names of hosting or infrastructure providers, and any of their product names
- Names of third-party vendors (auth, billing)
- The management API's host or any of its endpoints, bundle build internals, scheduling internals
- Internal repo structure and file paths, storage key patterns, training pipeline cadence

What is fair game:
- Concepts: parameters, layers, policies, allocations, projects, environments, assignments, definitions, warehouse-native mode
- SDK public API surface (everything exposed in the published npm packages)
- Public edge URLs the SDKs hit: `sdk.traffical.io` (don't describe what's behind it)
- User-facing concepts of dashboard features (visual editor, devtools, config-as-code)

---

## Iteration 1 — 2026-05-21

### Goals
- Fix critical correctness errors (SDK init signature is wrong in every SDK page — missing `orgId` and `env`)
- Scrub infrastructure leakage (CDN vendor name, 200+ edge locations, management-API internals)
- Bring the docs in line with the actual public SDK surface
- Add the missing React Native SDK page and the missing concept pages
- Restructure navigation around the user (not the internal product organisation)

### Edits

#### `docs.json`
**Before:** Sections were Getting started, Core concepts (parameters, layers, policies, events-and-metrics), Experimentation (ab-testing, rollouts, optimization), Developer tools (cli, visual-editor). SDKs tab had Node, JS, React, Svelte. API tab had get-config, post-events, post-decide.

**After:** Reorganised around audience. Added Guides tab for canonical experiments and best practices (mostly for PMs/marketers). Added React Native to SDKs. Added new concept pages (projects-and-environments, assignments, warehouse-native, decisions-and-attribution). Added DevTools page. Surfaced feature flags as a top-level use case. Added `/v1/resolve` to API reference.

**Why:** Current nav is product-team-internal ("Core concepts") not user-task oriented. Splitting events/metrics into separate pages also more navigable.

---

#### `how-it-works.mdx`
**Before:** Architecture diagram explicitly described "Edge API on global CDN with 200+ edge locations" and named "Control Plane" with its responsibilities. Mentioned the internal API host. Implementation details leaked through.

**After:** Reframed around what the user sees: SDK + the Traffical service. Hashing formula uses `bucketCount` (configurable) not the hardcoded 1000. Removed CDN claim, edge-location count, and any mention of the internal API host. Added evaluation modes (`bundle` vs `server`) since this is in the public SDK surface. Removed prescriptive POST endpoints (those are documented in API reference, not in concept overview).

**Why:** User wanted internal architecture reduced to a minimum. The hosting infra is not part of the product surface — only the conceptual model matters.

**Sources:** `sdk/js-sdk/packages/js-client/src/client.ts:50-120` (evaluation modes, defaults); the platform overview doc (concept of bucketCount being configurable, not just 1000).

---

#### `quickstart.mdx`
**Before:** `createTrafficalClient({ projectId, apiKey })` — incorrect.

**After:** Full required options: `orgId`, `projectId`, `env`, `apiKey`. Updated example with realistic ID prefixes (`org_`, `proj_`). Removed mention of `traffical.track(name, { value })` shape — actual SDK uses `properties` and `unitKey`/`decisionId`. Added a brief note about default values being typed.

**Why:** Current quickstart is wrong — code wouldn't compile against published SDK.

**Sources:** `sdk/js-sdk/packages/node/src/client.ts:153, 728`; `sdk/js-sdk/packages/js-client/src/client.ts:68-100`.

---

#### `concepts/parameters.mdx`
**Before:** YAML config example used the old flat `parameters:` array with a `key` field.

**After:** Updated to the actual current CLI schema with the `namespaces:` block and `default:` (not `defaultValue:`) at the parameter level. Kept the flat form mentioned as a legacy convention. Tightened the "Constraints" table.

**Why:** The CLI's actual `traffical.yaml` schema groups parameters under `namespaces:` — current doc shows a syntax the CLI won't accept.

**Sources:** Agent survey of `sdk/cli/` — the canonical schema.

---

#### `concepts/layers.mdx`
**Before:** Hardcoded "1000 buckets" everywhere; described the hash formula as `% 1000`.

**After:** Generalised to `bucketCount` (project-level setting). Default is 10000 in the platform; the doc presents 10000 as the default while acknowledging it's configurable. Example bucket ranges updated proportionally.

**Why:** The platform uses a configurable `bucketCount`. The choice affects allocation granularity.

**Sources:** the platform overview doc (config bundle structure section).

---

#### `concepts/policies.mdx`
**Before:** Lifecycle states listed `draft`, `running`, `paused`, `completed`. Adaptive policy section briefly mentioned algorithms but didn't cover per-entity or contextual bandits as policy shapes.

**After:** Added a clearer section on policy kinds (static vs adaptive) and how the same allocation primitives apply to both. Added subsections for: targeting conditions (existing, slightly trimmed), per-entity adaptive (`entityConfig`, `dynamicAllocations`), and contextual bandits (concept-level only, details in optimization page). Added a brief mention of rollouts living on top of static or adaptive policies (with link).

**Why:** The current page implies only static + plain adaptive. The platform supports more shapes — per-entity bandits and contextual bandits are real product capabilities, not just buzzwords.

**Sources:** the internal experiment-types design doc (Type 7, Type 10). SDK types: `sdk/js-sdk/packages/core/src/types.ts` (BundleAllocationCoefficients, EntityConfig).

---

#### `concepts/events-and-metrics.mdx` → split
**Before:** Single page covering exposures, track events, decision events, event definitions, value types, metrics, attribution, event pipeline.

**After:** Page kept and re-scoped to **events only** (exposure, track, decision). The metrics half was moved to a new `concepts/warehouse-native.mdx` page that introduces assignment definitions, fact definitions, metric definitions, and Traffical-native vs warehouse-native modes. The "Event pipeline" section was rewritten to remove infrastructure language.

**Why:** Events and metrics are two distinct concepts. Conflating them makes warehouse-native metrics invisible — and that's one of Traffical's biggest differentiators.

---

#### NEW — `concepts/projects-and-environments.mdx`
The platform hierarchy was never documented: Organization → Project → Environment. SDKs require `orgId`, `projectId`, and `env` — users can't follow the quickstart without knowing what these are. Explains unit-key choice (`userId` vs `companyId` etc.) which determines bucketing scope.

---

#### NEW — `concepts/assignments.mdx`
Concept-level page on assignments: a user-allocation record. Explains decision IDs, attribution (`cumulative` vs `decision`), the `decisionId` flow from SDK resolution through track events, and the bridge to warehouse-native (where assignments can come from SQL).

---

#### NEW — `concepts/warehouse-native.mdx`
Introduces entity definitions, assignment definitions, fact definitions, and metric definitions. Covers the two modes (Traffical-native events vs warehouse-native) and when to choose which. Includes the SQL template/column mapping pattern.

**Sources:** the platform overview doc's warehouse-native section; the internal experiment-types design doc, Type 11.

---

#### NEW — `sdks/react-native.mdx`
Default `evaluationMode: "server"` with AsyncStorage cache. Covers cold-start strategy (localConfig → caller defaults → cached). Device-info enrichment via `DeviceInfoProvider`.

**Sources:** `sdk/js-sdk/packages/react-native/src/`; the internal experiment-types design doc, Type 3.

---

#### NEW — `sdks/ssr.mdx`
SSR patterns for SvelteKit and Next.js. Server fetches bundle once via `loadTrafficalBundle()`, passes via load function, client hydrates without a second fetch. No FOOC.

**Sources:** the internal experiment-types design doc, Type 4.

---

#### `sdks/overview.mdx`
**Before:** Listed four SDKs (node, js-client, react, svelte). Linked to a `js-sdk` repo on GitHub.

**After:** Added React Native. Reframed "SDK behavior" around the resolution model (local resolution from a bundle, automatic refresh, graceful degradation) rather than describing what the edge serves. Clarified the `@traffical/core` shared package.

---

#### `sdks/node.mdx`, `sdks/javascript.mdx`, `sdks/react.mdx`, `sdks/svelte.mdx`
**Before:** All init examples were `{ projectId, apiKey }` only — won't compile.

**After:** Added required `orgId` and `env`. Updated options tables to match the actual `TrafficalClientOptions` interface. Removed misleading default-tracking docs and inaccurate descriptions where the README contradicted code.

---

#### `tools/cli.mdx`
**Before:** Listed commands `init, push, pull, sync, status` only. YAML format showed flat parameter array.

**After:** Full command list: `init`, `push`, `pull`, `sync`, `status`, `import`, `generate-types`, `integrate-ai-tools`. YAML format updated to use `namespaces:` block. Documented flags per command, env vars, exit codes, and the type-generation flow.

**Sources:** `sdk/cli/` — actual CLI surface.

---

#### `tools/visual-editor.mdx`
Minor: clarified that DOM bindings are applied via the JS client (and React/Svelte SDKs which wrap it). Added a note about the `bundle` mode + `localConfig` pattern as a way to avoid FOOC for SSR pages running visual experiments.

---

#### NEW — `tools/devtools.mdx`
Brief intro to the DevTools bookmarklet: live inspection of SDK state, current assignments, exposure events, and parameter overrides. No internal-API references.

---

#### `experimentation/ab-testing.mdx`
**Before:** SDK example used incomplete client config.

**After:** Same content, corrected example. Added a short "Pick your unit key" note pointing to projects-and-environments page.

---

#### `experimentation/rollouts.mdx`
**Before:** Documented the internal rollout-management endpoints as if they were public.

**After:** Reframed as a dashboard feature with a brief mention that rollouts are also automatable. Removed the raw endpoint documentation. Kept the conceptual model (proportional scaling, health checks, rollback strategies) since those are user-visible behaviours.

**Why:** User explicitly said the management API is internal-only.

---

#### `experimentation/optimization.mdx`
**Before:** Algorithm list was brief, contextual section was thin.

**After:** Expanded contextual bandits with the actual scoring model concepts (softmax, action probability floor, gamma). Per-entity optimisation expanded with the two resolution modes (`bundle` vs `edge`). Updated examples to use the canonical SDK init signature.

---

#### NEW — `experimentation/feature-flags.mdx`
Many users come from a feature-flag mental model. This page positions feature flags as a special case of a boolean parameter under a rollout policy.

---

#### NEW — `guides/canonical-experiments.mdx`
The big one. Pattern catalog covering: backend algorithm test, web UI test, mobile app test, SSR + hydration, cross-surface flag, backend → frontends, per-entity bandit, email/batch, progressive rollout, contextual bandit, warehouse-native external assignments, multi-tenant SaaS. Each pattern has: use case, project shape (layer/policy/allocation diagram), SDK integration sketch, metric setup.

**Sources:** the internal experiment-types design doc. Adapted into user-facing content with internals scrubbed.

---

#### NEW — `guides/experiment-design.mdx`
PM/marketer-oriented: how to frame a hypothesis, pick a goal metric, choose a unit key, decide on segment targeting, set guardrails, and read results. Vendor-neutral best practices.

---

#### `api/overview.mdx`
**Before:** Mentioned only three endpoints. Said "global CDN with 200+ edge locations."

**After:** Added `/v1/resolve`. Removed CDN claim. Tightened the API key types section.

---

#### `api/get-config.mdx`, `api/post-events.mdx`, `api/post-decide.mdx`
Mostly fine — only minor updates to align the example payloads with current schemas (e.g. `unitKeyValue` not `unitKey` in some places per current edge code; clarified `attribution` field on track events).

---

#### NEW — `api/post-resolve.mdx`
Documents `POST /v1/resolve` — server-side full-bundle resolution for SDKs running in `evaluationMode: "server"` (React Native default).

---

### Sensitivity audit (pass-through)
Grep'd every edited file against the sensitive-info term list (infrastructure product names, vendor names, the internal API host, "200+ edge locations"). Removed all hits.

### Iteration 1 status: complete

33 .mdx files total. Sensitivity grep clean (no infrastructure, vendor, internal-API-host, or internal-component references). `docs.json` validated. All internal links resolve.

### Pages touched
- Rewritten: index, introduction, quickstart, how-it-works, concepts/parameters, concepts/layers, concepts/policies, concepts/events-and-metrics, sdks/overview, sdks/node, sdks/javascript, sdks/react, sdks/svelte, tools/cli, tools/visual-editor, experimentation/ab-testing, experimentation/rollouts, experimentation/optimization, api/overview, api/get-config, api/post-events, api/post-decide
- Unchanged: why-traffical (still solid as a vision page)
- New: concepts/projects-and-environments, concepts/assignments, concepts/warehouse-native, sdks/react-native, sdks/ssr, tools/devtools, experimentation/feature-flags, guides/canonical-experiments, guides/experiment-design, api/post-resolve

### Deferred to iteration 2+

**High-impact next:**
- A "first experiment, end-to-end" tutorial that walks from CLI init → dashboard policy → SDK code → reading results. Cross-references everything we have.
- Type-safe events end-to-end guide (currently it's just a sub-section in the CLI page).
- Per-warehouse-connector setup pages (Postgres, BigQuery, Snowflake, Databricks, ClickHouse) — what credentials, what permissions, anything connector-specific.
- A "concept: experiment lifecycle" page that ties together draft → running → paused → completed → archived with screenshots.

**Medium-impact:**
- Migration guides — vendor-neutral phrasing of "you have assignments from another tool, here's how warehouse-native picks them up".
- Best-practices for statistical power, sample-size estimation (the current `experiment-design.mdx` only covers it lightly).
- Dashboard walkthrough pages with screenshots (depends on dashboard stability).
- Self-host / private deployment docs (if/when that becomes a thing publicly).

**Polish:**
- Code examples in every SDK page tested against the real published packages (CI: typecheck doc snippets).
- More canonical experiment patterns: holdout groups, switchback experiments, geo-randomized tests.
- Glossary page (parameter, layer, policy, allocation, decision, exposure, unit key, attribution window).
- Visual diagrams for layer/policy/allocation relationships and the warehouse-native pipeline.

### Open questions for the user before iteration 2
- Is there a per-policy "experiment lifecycle" model worth documenting beyond what's already covered? The current OVERVIEW.md mentions "archive, complete" — should there be a dedicated lifecycle page?
- Are there features in the internal design docs beyond what was surfaced via the survey agent that you'd want me to document? (I read the experiment-types doc; the others were only referenced indirectly.)
- The `/v1/resolve` endpoint shape — confirmed conceptually but I didn't dig into the wire schema. Worth verifying before publishing the API page.
- Self-hosting / private-deployment — is that on the near roadmap, or skip it for now?

---

## Iteration 2 — 2026-05-21

### Goals
- End-to-end first-experiment tutorial
- Per-connector warehouse pages (Postgres / BigQuery / Snowflake / Databricks / ClickHouse)
- Type-safe events end-to-end guide (deeper than iteration 1's section in the CLI page)
- Dashboard walkthrough pages with screenshot placeholders
- More canonical patterns: holdout groups, switchback, geo-randomized
- Glossary page
- Visual diagrams (mermaid) for the layer/policy/allocation hierarchy and the warehouse-native pipeline

### New sources I drew on this iteration
- The 20 most recent internal planning notes, especially the **event schema** series (7 plans, all completed). These showed me the type-safe events surface is *substantially* deeper than the survey agent's report. Property schemas, property groups, schema enforcement modes, `onSchemaWarnings` callback, generic `TEvents` on every SDK client — all real and shipped.
- The dashboard route structure — mapped 1:1 to the walkthrough pages I wrote.
- The per-warehouse connector source (postgres, bigquery, snowflake, databricks, clickhouse) — connection field shapes (host, account, projectId, httpPath, etc.) verified from source.
- The marketing site's features page (used for tone calibration; nothing copied directly). Noted the marketing site says "200+ edge locations" — kept that out of the docs as discussed.
- The decision-log feature plan — this is a real shipped feature (5 endpoints, 4 actor types, audit-trail use cases) and informed `dashboard/decisions.mdx`.

### Pages new in this iteration

**Guides:**
- `guides/first-experiment.mdx` — twenty-minute walkthrough from `traffical init` to reading results, with common stumbles section.
- `guides/type-safe-events.mdx` — property schemas → property groups → CLI codegen → SDK `TEvents` generic → edge validation → dashboard violation diagnostics. The piece the iteration-1 CLI page only hinted at.

**Connectors:**
- `connectors/overview.mdx` — credential model, permissions philosophy, cost considerations.
- `connectors/postgres.mdx` — `host/port/database/username/password` fields. Read-only role creation SQL. Network access. Schema design tips (indexes on time columns). Gotchas (timezones, pgbouncer, read replicas).
- `connectors/bigquery.mdx` — `projectId/datasetId/serviceAccountJson`. IAM roles (`bigquery.dataViewer` + `bigquery.jobUser`). Cost-control tips. Partitioning + clustering schema design.
- `connectors/snowflake.mdx` — key-pair auth (`account/username/privateKey/warehouse/database`). Read-only user setup. RSA key generation. Warehouse sizing.
- `connectors/databricks.mdx` — `host/httpPath/token/catalog`. Unity Catalog grants. Service principal vs PAT. ZORDER schema design.
- `connectors/clickhouse.mdx` — `host/port/username/password/database`. HTTPS API. `MergeTree` partitioning. `LowCardinality` tips.

**Dashboard:**
- `dashboard/overview.mdx` — tour with the URL hierarchy and section-by-section card layout.
- `dashboard/parameters.mdx` — list, detail, synced vs dashboard-only, layer moves, archiving.
- `dashboard/layers-and-policies.mdx` — layer list, policy editor (basics → allocations → conditions → adaptive → rollouts), policy detail tabs, manual actions.
- `dashboard/events.mdx` — events list, event detail, properties, violations, property groups, event explorer.
- `dashboard/definitions.mdx` — entities, assignments, facts; SQL editor + previews.
- `dashboard/metrics.mdx` — metric editor, attaching to policies, reading per-allocation results with cluster-robust significance.
- `dashboard/pipeline.mdx` — runs list, run detail with rendered SQL, freshness, cost monitoring.
- `dashboard/decisions.mdx` — decision log feature (from the cursor plan). Decision types, actor types, annotations, API access.
- `dashboard/settings.mdx` — API keys, warehouse connection, SDK sync, hashing, environments, maintenance.

**Reference:**
- `reference/glossary.mdx` — A–W glossary, every term cross-linked.

### Pages updated this iteration

- `concepts/events-and-metrics.mdx` — added a substantial **Property schemas** subsection covering schema declaration, enforcement modes, property groups. Cross-linked to the new type-safe events guide.
- `concepts/layers.mdx` — added a Mermaid diagram showing the project → layer → policy → allocation hierarchy.
- `concepts/policies.mdx` — added a Mermaid diagram of the resolution flow (context → bucket → policy → allocation → overrides).
- `concepts/warehouse-native.mdx` — added a Mermaid diagram of the pipeline (assignments + facts → join + aggregate → significance → dashboard).
- `guides/canonical-experiments.mdx` — appended three new patterns (Holdout group, Switchback, Geo-randomized) plus updated the summary matrix.
- `docs.json` — added Guides → first-experiment tutorial linked from Getting Started; added Dashboard group; added Warehouse connectors group; added Reference group with glossary; added `guides/type-safe-events` to Guides.

### New assets
- `/images/placeholders/README.md` — full inventory of screenshots needed for the dashboard walkthrough, with style notes for the screenshotter. The walkthrough pages reference paths like `/images/placeholders/parameters-list.png` so once real screenshots replace them, the pages will pick them up automatically.

### Iteration 2 status: complete

**File counts:**
- 51 total `.mdx` files (was 33 at end of iteration 1)
- 20 new files this iteration
- 5 existing files updated this iteration

**Audits:**
- Sensitivity grep clean (no infrastructure, vendor, internal-API-host, or "200+ edge locations" references in published content). Note: `placeholders/README.md` is internal to the docs workflow, but since this repo is public it must follow the sensitive-info policy too.
- `docs.json` validates as JSON
- Cross-link check passes (no broken internal links)

### Deferred to iteration 3+

**Content:**
- Migration guides (vendor-neutral — "you have assignments from another tool, here's how warehouse-native picks them up"). Worth doing once a couple of customers have actually migrated and we know what they hit.
- Statistical depth — sample-size planning calculator, sequential testing notes, common pitfalls with cluster-robust analysis. The `experiment-design.mdx` covers it lightly; a deeper page would help data-scientist readers.
- AI agent integration deep-dive — the decision log captures `actor: agent`, and `integrate-ai-tools` plugs Traffical into CLAUDE.md/.cursorrules/etc. A short page on the "your AI assistant can run experiments" story would land well, but I want to wait until the agent flow is more concrete.
- Type-safe events in non-TypeScript languages — the CLI codegen architecture is multi-language-ready (per `event_schema_config_cli` plan); when Python/Go/Swift codegen ships, document it.

**Quality:**
- Replace placeholder screenshots with real ones (depends on user having a demo project ready).
- CI typecheck doc code snippets against the real published SDK packages.
- Mermaid diagrams render fine in Mintlify but the styling defaults are basic — worth a custom theme block in `docs.json` eventually.

### Fix-up — fact-check pass (2026-05-21)

Two correctness errors flagged by the user and fixed against the code.

#### 1. Warehouse permissions were not read-only

**What I wrote:** every connector page said the role "should be read-only" and the overview said "Traffical needs a read-only connection". The implication was that Traffical only `SELECT`s.

**The truth:** the pipeline writes substantial intermediate data into the warehouse. Confirmed in the pipeline source (all of this is user-visible behavior in the customer's own warehouse):
- DDL — `CREATE TABLE IF NOT EXISTS` for per-policy materialized tables and staging tables.
- Ingest — overlap pattern: `DELETE FROM ... WHERE batch_date >= ...`, `INSERT INTO ... SELECT * FROM staging`, plus `DROP TABLE IF EXISTS` for staging cleanup.
- First-run bootstrap — `CREATE DATABASE IF NOT EXISTS` (ClickHouse) or `CREATE SCHEMA IF NOT EXISTS` (Postgres).
- SDK sync — `INSERT INTO` the `sdk_assignments` and `sdk_tracks` tables it creates in the same Traffical schema.

So Traffical owns a schema/database/dataset (the "Traffical schema") in your warehouse where it freely creates, writes, deletes, and drops. The role needs:
- `SELECT` on your source schemas
- `CREATE TABLE`, `INSERT`, `DELETE`, `DROP TABLE`, `SELECT` on the Traffical schema
- `CREATE SCHEMA` or `CREATE DATABASE` at the level above (Postgres / ClickHouse) — or pre-create the Traffical schema and grant `USAGE` + `CREATE` (other dialects)

**Pages updated:**
- `connectors/overview.mdx` — rewrote "Permissions" and "How connections work" sections to describe the read-only-on-source + read-write-on-Traffical-schema model. Replaced the "read-only credentials" line in the intro. Updated the optional SDK sync section to reflect that the tables (`sdk_assignments`, `sdk_tracks`) land in the same Traffical schema, not a separately-configured destination.
- `connectors/postgres.mdx` — replaced the "Creating a read-only role" section with one that grants the role full DDL/DML on a `traffical` schema plus `CREATE` on the database (so the pipeline can `CREATE SCHEMA IF NOT EXISTS` on first run). Updated the `username` row in the connection table.
- `connectors/bigquery.mdx` — replaced the IAM section. Now correctly grants `roles/bigquery.dataViewer` on source datasets but `roles/bigquery.dataEditor` on a pre-created `traffical` dataset, plus `roles/bigquery.jobUser` at the project level. BigQuery doesn't auto-create datasets so I made that explicit.
- `connectors/snowflake.mdx` — replaced "Creating a read-only user" with a script that grants `CREATE TABLE`, `CREATE VIEW`, `SELECT`/`INSERT`/`UPDATE`/`DELETE` on a `ANALYTICS.TRAFFICAL` schema. Updated the `username` row.
- `connectors/databricks.mdx` — replaced the Unity Catalog grants. Now grants `MODIFY` and `CREATE TABLE` on a pre-created `analytics.traffical` schema in addition to read access on source schemas.
- `connectors/clickhouse.mdx` — replaced the read-only setup. Now grants `CREATE TABLE`, `DROP TABLE`, `INSERT`, `ALTER`, `SELECT` on a `traffical` database. Called out that `ALTER` specifically is needed because the overlap-delete pattern on ClickHouse uses `ALTER TABLE ... DELETE WHERE ...` (point `DELETE` isn't supported on `MergeTree` engines). Updated the `username` row.
- `concepts/warehouse-native.mdx` — line that said "read-only credentials" updated to describe the actual access pattern.

#### 2. Policies are NOT environment-scoped

**What I wrote:** "You can pause a policy in `staging` without affecting `production`" (in `concepts/projects-and-environments.mdx` and `dashboard/settings.mdx`).

**The truth:** policies live at the project level — not the environment level. Confirmed in the platform source:
- The `Policy` type has `projectId` and `layerId` but no `envId` field. The `state` field (`running`/`paused`/`completed`/`draft`) is on the policy itself.
- The bundle builder fetches policies by layer and filters by `state === "running"`. There's no environment filter on policy lookup.
- `EnvironmentOverride` exists but it specifically overrides **parameter default values** per environment ("per-environment parameter value override"), not policy state.

So what environments *actually* let you do per-env is:
- Override a parameter's default value (via `EnvironmentOverride`)
- Issue separate API keys

Pausing a policy pauses it in every environment. To scope an experiment to one environment, the correct approach is a [targeting condition](/concepts/policies#targeting-conditions) on a context field the SDK sends (e.g. `env`).

**Pages updated:**
- `concepts/projects-and-environments.mdx` — rewrote the "Environment" subsection. Replaced the incorrect "pause in staging without affecting production" claim with a precise list of what environments *do* and *don't* let you do per-env. Pointed at targeting conditions as the right tool for env-scoped experiments.
- `dashboard/settings.mdx` — fixed the same claim in the "Environments" section.

#### Lesson for future iterations

I shipped both claims in iteration 1 without verifying against the code, and the iteration 2 audit didn't catch them either. Pattern to avoid: don't state operational claims about what users can do without checking the type definitions and the bundle builder. The two are the ground truth — what the type has fields for, and what the bundle builder reads.

For iteration 3: add a "claims-to-verify" pass that grep-hunts patterns like "you can X in Y without Z" and pairs each with a source-of-truth file reference before publishing.

### Fix-up — second fact-check pass (2026-05-21)

Three more claims the user flagged, all wrong against the code.

#### 1. "Without `decisionId`, attribution falls back to a time-window match" — false

**What I wrote:** in five places, that track events without a `decisionId` get attributed by a time-window match against recent decisions for the same unit key, gated by an `attributionWindowHours` setting.

**The truth:** that field exists on the optimization-config type but is never consumed anywhere outside type declarations. The actual attribution model has two layers:

1. **SDK-side, per track event.** `_buildAttribution` in `sdk/js-sdk/packages/js-client/src/client.ts:1104-1132` builds an `attribution` array and embeds it on each track event. Two modes:
   - `cumulative` (default) — includes every layer/policy/allocation the unit has been exposed to during the session, deduplicated by `layerId:policyId` last-write-wins. This is what the dashboard rollup reads from `attribution.$[0]` columns.
   - `decision` — only includes layers from the named `decisionId` (looked up in the SDK's `_decisionCache`).
2. **Pipeline-side, per metric.** The aggregation pipeline builds an `assignments` table per (unit_key, allocation_name) ordered by `assignment_at`, with `first_exposure_at` per allocation. Its temporal join then joins track events to that table: `JOIN tracks e ON a.unit_key = e.unit_key WHERE e.event_name = '...' AND e.timestamp >= a.first_exposure_at`. The join key is `unit_key`, not `decisionId`. There's no time-window cap.

So:
- Events from outside the SDK still attribute via `unit_key` + first-exposure ordering — no `decisionId` needed for pipeline-computed metrics.
- `decisionId` is the SDK's mechanism for tying a track event to a specific decision when the SDK builds the `attribution` array — important for dashboard-side breakdowns and the `decision` attribution mode.

**Pages updated:**
- `concepts/assignments.mdx` — replaced the "Time-window fallback" section with an accurate "How attribution actually runs" explainer.
- `concepts/events-and-metrics.mdx` — fixed the paragraph about events without `decisionId`.
- `guides/canonical-experiments.mdx` — fixed two paragraphs in the Backend → frontends and Email/batch sections.
- `reference/glossary.mdx` — rewrote the `Attribution` entry.

#### 2. The stableId / `identify()` framing was misleading for single-unit-of-randomization projects

**What the user pointed out:** if a project has one unit of randomization (e.g. `userId`), the "browser SDK auto-generates a stable ID, stored in localStorage" framing implies there's a separate identity dimension. There isn't. And the diversion-types design doc (which adds *layer-level entity overrides* — different entity types per layer, like `customerId` vs `merchantId`) doesn't address the anonymous-to-identified transition either.

**The truth:** `_enrichContext` in `sdk/js-sdk/packages/js-client/src/client.ts:868-881` reads `bundle.hashing.unitKey` (typically `userId`) and, if `context[unitKey]` is missing, fills it with `this._stableId.getId()`. So the stable ID *is* the unit-key value — there's no separate identity slot. `identify(value)` (line 742) sets the stable ID directly to `value`. After login, the unit-key field carries the real `userId`, the bucket hash changes, and the user almost always lands in a different allocation. There's no continuity mechanism — the SDK doesn't remember the anonymous bucket and reapply it under the new identity.

The diversion-types design work is about supporting *different entity types* per layer (a customer-keyed layer next to a merchant-keyed layer in the same project). It doesn't change how the anonymous-to-identified transition works for any one entity.

**Pages updated:**
- `sdks/javascript.mdx` — rewrote "Anonymous users and `identify`" to make explicit that the stable ID *is* the unit-key value, and added a `<Warning>` block calling out that bucketing changes at login with no continuity.
- `concepts/projects-and-environments.mdx` — fixed the "Anonymous users" subsection with the same clarification.

#### 3. "Bucket ranges only grow, never shrink" — false

**What I wrote:** in three places, that rollouts only grow bucket ranges and users in the variant at 5% stay in it at 10%, 25%, 100%.

**The truth:** rollouts support both forward ramps and rollbacks. The rollout scheduler source shows that on a health violation it can run `rollback_one_step` (decrement by `incrementPercentage`) or `full_rollback` (set to 0%). Manual `set-percentage` to a lower value is also supported. When the percentage decreases, allocation bucket ranges shrink proportionally — and users near the edge of the new smaller range fall *out* of the variant and revert to the fallback policy or parameter defaults. The user pointed out that's intentional and correct: a rollback should actually pull users back.

So "only grow, never shrink" is true only for monotonic forward auto-ramps. It's wrong as a general property of rollouts.

**Pages updated:**
- `experimentation/rollouts.mdx` — fixed the proportional-scaling paragraph and the "Stable buckets" bullet.
- `guides/canonical-experiments.mdx` — fixed the Progressive rollout section.
- `concepts/layers.mdx` — softened "ranges expand outward in increments" to acknowledge shrinking on rollback.

#### Why these slipped past two earlier audits

All three are paraphrases of the internal experiment-types design doc, which I treated as the spec when it's actually aspirational design. Lesson for iteration 3: internal design docs describe intent, not necessarily what shipped. When a claim in a design doc is operationally consequential ("can shrink", "falls back to X", "preserves Y"), verify it against the consumer in code — not just the type declaration. I've been over-trusting type declarations as evidence the behavior is wired up. The lesson is: a type without a consumer is a TODO, not a feature.

### Open questions before iteration 3
- Is there a separate audit/compliance story (SOC 2, GDPR, data residency) worth its own page? The landing-page features section mentions "data residency options"; if there's a real story there, docs should reflect it.
- The rollout endpoint documentation was scrubbed in iteration 1 because those endpoints are internal. If teams want to script rollouts via CI, they'll need *some* documented API surface for it. Worth deciding what the supported automation story is.
- For the dashboard walkthrough pages: there's a `/{orgKey}/{projectKey}/ai` route I noticed but didn't document. What's that for? If it's the AI-optimization views referenced in OVERVIEW.md, that's worth surfacing.
- The `/{orgKey}/{projectKey}/editor` route — is that the visual editor target? If so, a screenshot on the existing visual-editor page would help.

---

## Iteration 3 — 2026-07-21

Governance docs + API corrections revamp. Fixes the four prod-test discrepancies
(D1–D4, logged 2026-06-24 from the production test log), documents the
governed-changes surface, and refreshes the dashboard walkthrough against
the current UI.

### Edits

#### API reference corrections (D1–D4, batch endpoints, error contract)
`api/{overview,get-config,post-resolve,post-decide,post-events}.mdx`.
- **D1** — `get-config` example now matches prod: `bucketCount: 1000` and `hashing.algorithm: "sha256-v2"`; added a key-fields table (version/ETag basis, running-policies-only note).
- **D2** — `post-resolve` response documented as it actually returns: per-layer resolution under `metadata.layers` (the doc previously showed a top-level `decisions[]` that doesn't exist).
- **D3** — `post-decide`: `entityId` marked required; `allocationName` documented as the stringified allocation index; allocation-count fallback (stored weights → `400`) and uniform-weights cold start documented.
- **Batch** — `/v1/decide/batch` fully documented (per-request `policyId`, ordered `responses` array, per-policy state-lookup grouping); `/v1/events/batch` surfaced in the endpoint table as the browser-SDK flush path.
- **Error contract** — real envelope `{ "error": { "code", "message" } }` with stable machine-readable codes; per-endpoint Errors sections; `503` retry semantics + `Retry-After`; tenant headers (`X-Project-Id` for org-scoped keys, mismatch ⇒ `403`); events validated individually with `validationErrors`.

**Sources:** the SDK-facing API route source (config, resolve, decide, events) and its auth middleware; the production test log.

#### Switchback removal (design-only)
Switchback experiments are not part of the shipped product surface. Removed the Switchback pattern and its summary-matrix row from `guides/canonical-experiments.mdx` and the Switchback entry from `reference/glossary.mdx`. No published page mentions switchbacks anymore.

#### Bucket-count sweep: 10000 → 1000
Iteration 1 standardized on a 10000-bucket default; prod uses `bucketCount: 1000` (verified against a live bundle, 2026-06-24 — the D1 finding). Swept every page showing bucket math or ranges and rescaled examples proportionally (`0–4999`/`5000–9999` → `0–499`/`500–999`): `how-it-works`, `concepts/layers`, `concepts/projects-and-environments`, `experimentation/ab-testing`, `experimentation/optimization`, `guides/first-experiment`, `guides/canonical-experiments`, `api/get-config`.

#### Endpoint/vendor scrub
Per the sensitive-info policy above: `tools/mcp-server.mdx` no longer prints the real MCP endpoint host (now "your workspace's MCP endpoint", provided during onboarding) or the auth vendor's name (now "standard OAuth discovery" / "your Traffical account"); `dashboard/policy-health.mdx` dropped the storage-infrastructure internals from its "how it's computed" walkthrough (stops at observable behavior now). Policy grep clean across published pages.

#### New governance docs
`concepts/changes.mdx`, `concepts/surfaces.mdx`, `dashboard/changes.mdx`, `governance/{measurement-protocols,approvals-and-autonomy,roles-and-permissions}.mdx`, plus a new **Governance** nav group in `docs.json`. Covers: the governed change lifecycle (draft → canary → experiment → rollout → promote) with policies/layers as execution machinery; surfaces and bindings as the anchor for protocol matching and risk; measurement protocols resolving into approved plans; the computed risk class + autonomy resolver + approval checkpoints; org roles, team ownership, and API-key scopes; the Changes list, six-step New Change wizard, change detail page, and transition console. Consistently flagged as enabled per workspace. Cross-linked from `index`, `introduction`, `concepts/policies`, `experimentation/rollouts`, `dashboard/decisions`, and `tools/mcp-server` (which now delegates its governance model to these pages instead of restating it).

**Sources:** platform source (changes domain, autonomy resolver, protocols, MCP surface); dashboard changes routes; internal governance design docs.

#### Dashboard refreshes
Rewritten against the current UI: `dashboard/overview` (project overview with Impact section, AI optimization page), `dashboard/parameters` (two-pane editor — Basics/Constraints/Environments + live preview — namespaces, synced parameters, bulk actions), `dashboard/layers-and-policies` (swim-lanes bucket view, Create Policy modal, goal selector with Event/Metric toggle, verdict banner, Overview/Setup/Measurement policy tabs), `dashboard/metrics` (ratio and composite metrics, per-component caps, certification, CUPED, results scorecard), `dashboard/settings` (project basics, Change defaults, analysis defaults, serving mode, pipeline scheduling, SDK configuration, warehouse), `dashboard/pipeline` (what runs, workflow runs with restart/terminate/trigger-again, data freshness, scheduling). Smaller: `dashboard/decisions` (change transitions write to the same decision log; agent actor via MCP), `experimentation/choosing-an-algorithm` (goal-type suggestions incl. conversion-rate defaults, event↔metric goal toggle, composite-cap winsorization pointer). Placeholder manifest (`images/placeholders/README.md`) updated to match the new shots.

**Sources:** dashboard route source and the read-model source behind it.

#### New statistics pages
`statistics/measurement-progress.mdx` — how "how much longer does this need?" is answered: target effect, detectable-now vs target MDE, ETA with as-of stamp, what-if planner on drafts, retrospective sentence on completed policies. `statistics/impact-methodology.mdx` — how the Impact view builds a program-level number: rollout projection off frozen decision evidence, false-positive discounting, honest intervals, guardrail labeling. Both added to the Statistics nav group.

**Sources:** the statistics engine source (progress estimation); internal design docs for measurement progress and aggregated impact.

#### New reference pages
`reference/troubleshooting.mdx` — symptom-first fixes across integration, data, measurement, and governance issues. `reference/faq.mdx` — short answers on getting started, statistics, optimization, warehouse setup, governance. Both in the Reference nav group; two FAQ screenshots added to the placeholder manifest.

#### Notifications + usage & billing
`dashboard/notifications.mdx` — the feed (All/Unread/Needs-ack), acknowledgements, personal preference matrix, email/Slack delivery, shared destinations + routing rules, delivery audit log. `dashboard/usage-and-billing.mdx` — how monthly tracked units (MTU) are counted, per-project usage, plan management.

**Sources:** dashboard notification and billing routes; platform source (notification routing, usage counting).

#### Glossary governance vocabulary
`reference/glossary.mdx` — added: Autonomy, Certified, Change, Change phase, Decision record, Evidence record, Lifecycle template, Measurement plan, Measurement protocol, Risk class, Surface, Surface binding. Removed: Switchback (design-only, see above).

### Iteration 3 status: complete

77 `.mdx` files total (was 65 before this pass); 12 new pages, ~28 files touched. Sensitivity grep clean on published pages. `docs.json` validates; nav gains Governance group and the new Statistics/Dashboard/Reference pages. Per-page verification recorded in the audit ledger (D1–D4 marked resolved; the ledger has since moved out of the tracked tree — see below).

### Fix-up — public-repo scrub (2026-07-21)

This repo is public and this file is tracked — yet earlier entries enumerated exactly
what the sensitive-info policy exists to keep out of published pages: infrastructure
product names, vendor names, the internal API host, internal endpoints, and platform
file paths with line numbers. This pass rewrote the policy list above in abstract
terms and replaced every internal path, host, and endpoint citation in the log with
an abstract description; the per-page audit ledger was removed from the tracked tree,
and the source-of-truth map now lives untracked at `.agents/source-map.md` (gitignored).
Because earlier versions of these files were committed publicly, scrubbing the tip is
not sufficient on its own — rewriting the repo history (or making the repo private)
remains a follow-up for a maintainer.

## Server-side context logging — 2026-09-13

### Goal
Document two changes to how server-side resolution logs context: decision events follow the policies' logging allow-lists instead of carrying the raw request context, and unregistered keys are reported by name only unless a project setting opts into values.

### Edits

#### `concepts/attributes.mdx`
**Before:** The `logging` section described the per-attribute settings without saying how server-side resolution applies them; the `$country` section said only that the value is injected; the discovery section assumed every seen key had values and an inferred type.
**After:** `logging` gains a paragraph stating the rule is the same for local and server-side evaluation (an SDK logs exactly the allow-listed keys, registered or not) and a new **Server-side resolution** subsection: decision events carry only what the matched policies' allow-lists admit (context fields + `always` − `never`), never the raw request; unregistered keys are logged as names with `null` values by default, or with values when **Server-side context logging** under **Settings → SDK** is set to **Keys and values** (onboarding aid, switch back after registering); `never` attributes excluded in both modes; setting is server-side only. `$country` section notes it is available for targeting regardless of logging and written only when allow-listed or `always`. Discovery section documents the **names only** marker and that **Register…** prefills `string` for such rows.

#### `concepts/policies.mdx`
Context logging allowlist bullet links to the new subsection and states server-side resolution never writes the raw request context.

#### `dashboard/settings.mdx`
SDK tab gains the **Server-side context logging** setting with both modes and the switch-back advice.

**Not verified:** the setting's dashboard labels (**Server-side context logging**, **Names only**, **Keys and values**) and the discovery panel's **names only** marker were taken from the design decision, not from shipped UI strings — check them against the dashboard once the setting is live.

**Sources:** the internal context-attributes design doc, decision D14 (unregistered context on server-side resolution) and Appendix B (edge logging).

---

## Context attributes — 2026-09-12

### Goal
Document the new context-attribute registry: typed context keys, save-time coercion of condition values, per-key logging policy, system attributes, config-as-code sync, and the generated `TrafficalContext` type. Every claim was checked against the platform source, the browser/React Native/iOS SDK sources, and the CLI source; nothing that is not built is documented.

### Edits

#### `concepts/attributes.mdx` (new) + `docs.json`
**Before:** No page described what the SDK sends to `decide()`; condition fields were free text in the docs as in the product.
**After:** New Core concepts page directly after Parameters. Covers: why register (typed pickers, filtered operators, save-time coercion, validation, logging policy, context-field typing, generated types); the type/format → operator table; `values`, `range`, `identifier`, `logging` (`never` / `allowed` / `always`, stated in terms of decision and exposure events), `breakdown` (stored now, result breakdowns later — said plainly); system attributes (`$unit_key` with the test-users pattern and the **Add test users** action, `$env` resolved per environment at bundle build, `$country` on server-side resolution only, the web/mobile device keys with their default logging); enforcement modes `off` / `warn` (default) / `reject`, with the "unregistered keys keep working" guarantee; "Seen in traffic" discovery (daily, last 7 days, managed-warehouse projects only); the `attributes:` block; the `TrafficalContext` interface. Two screenshot placeholders added to the manifest.

#### `concepts/policies.mdx`
**Before:** The operator accordion listed 8 operators and said nothing about typing or field lookup.
**After:** All 14 operators (`eq neq in nin gt gte lt lte contains startsWith endsWith regex exists notExists`) with the numbers-only note on relational operators; a **Strict typing** section (no coercion at evaluation; the dashboard and API coerce condition values to the registered type at save time; unregistered fields stored as entered); a **Field lookup** section (flat key first, then dotted nested path; flat wins on conflict); `$unit_key` and `$env` examples. The contextual-bandit bullet now mentions the attribute logging policy.

#### `tools/config-file.mdx`
Added `attributes` to the directory listing, the top-level fields table, and the main example; new **Attributes** section with the block copied from the CLI schema and a field-by-field table (key pattern, 128-char limit, `$` keys rejected on push / never written on pull); push order (attributes first) and the "no `attributes:` block ⇒ untouched, including with `--prune`" rule.

#### `tools/cli.mdx`
`status` example gains the Attributes section (user-managed rows only; local-only counts as drift); `push` documents attributes-first order and the `--prune` skip for attributes still referenced by policy conditions; `pull` corrected: every active user-managed attribute is written, synced or not, system rows never; new **Typed context** section for `generate-types` (`TrafficalContext` / `TrafficalAttributeKey`, type mapping, index signature, `Attributes: N` summary, graceful skip when not linked / not logged in / registry unavailable); command reference updated.

#### `sdks/javascript.mdx`
New **Auto attributes** section: opt-in `autoAttributesPlugin()` (CDN alias), the 16-key table with derivation, the caller-wins / nothing-empty / re-derived / SSR-safe rules, and `include` / `exclude` / `persistUtm` options. Plugin table gains the row.

#### `sdks/react-native.mdx`
**Before:** Said the SDK ships no built-in device-info implementation.
**After:** Documents the opt-in `defaultDeviceInfoProvider` / `createDefaultDeviceInfoProvider({ appVersion, appBuildNumber })`, the `$` keys it emits with the availability caveats (`$device_model` Android only, `$app_version` only when supplied), the compatibility fields, and a custom-provider example using the `$` keys. Options table row updated.

#### `sdks/ios.mdx`
Device-info provider section gains the `$` key table from `DefaultDeviceInfoProvider` (`$app_version`, `$os` incl. the watchOS → `other` mapping, `$os_version` dotted, `$device_type` by idiom, `$device_model`, `$locale`, `$timezone`) and notes `appBuildNumber` is emitted as a number.

#### `tools/mcp-server.mdx`, `reference/glossary.mdx`
Read-tools table gains `list_attributes` (`attributes:read`). Glossary gains **Attribute**; **Context** links to it.

#### `images/placeholders/README.md`
New **Attributes** manifest section: `attributes-list.png`, `condition-editor-attributes.png`.

**Sources:** the platform's attribute validation, operator map, system-attribute catalog, bundle builder (`$unit_key` / `$env` / registry-driven logging), discovery rollup, and MCP tool source; the browser SDK's auto-attributes plugin and README; the React Native `device-info` module and README; the iOS `DefaultDeviceInfoProvider`; the CLI README, config schema, `push` / `pull` / `status` / `generate-types` commands and context codegen; the SDK spec changelog for the field-lookup rule; the internal context-attributes design doc for intent.

---

## Policy settings and the analysis window — 2026-11-01

### Goal
Document the per-policy analysis window and the behaviour that shipped with it: when a policy counts as started and completed, the final analysis after completion, re-analysis after a resume, and the corrected rollout warm-up. Every claim was checked against the platform source; scheduling details are described by what the user sees, not by how the platform schedules them.

### Edits

#### `dashboard/policy-settings.mdx` (new) + `docs.json`
**Before:** The Settings tab was a bullet list at the end of the layers & policies page, with no room for the analysis window.
**After:** A dedicated page after Layers & policies. Covers the policy key; the Analysis section (CUPED and sequential overrides, entry point with its confirmation on live policies, and the analysis window: the three UTC fields and their defaults, exclusion rather than re-anchoring of units first exposed before the start, zero-event units still counted, typical uses, the warning against choosing the window from the results, the required reason and its activity and decision-log records, when results update and the **Custom window** badge, what follows the window: SRM, CUPED pre-period, entry-point qualification, measurement progress; and the limits, including static policies only); results after a policy stops (one final analysis once data has caught up, timed by the project's delivery settings; re-analysis after a resume); bucket range, live edits, health checks and targeting moved over from the old list.

#### `dashboard/layers-and-policies.mdx`
The Settings tab section now summarises and links to the new page. The Measurement tab mentions the **Custom window** badge. Policy actions state that a completed policy can't be started again, the final analysis, re-analysis on resume, and what **Running for** / **Ran for** measure.

#### `experimentation/rollouts.mdx`
**Before:** Warm-up windows were described as a wait before health evaluation, with a 60-minute window in the example.
**After:** Warm-up gates the next step only when health checks are configured; without them the rollout steps once per window. The default ramp window is 15 minutes. The rollout card's effective cadence and **Next Step** / **Due now** are described.

#### `statistics/measurement-progress.mdx`
Time remaining with an analysis window: the sample is the windowed units, no estimate once the assignment end has passed, and the estimate restarts after a window change.

#### `reference/glossary.mdx`, `images/placeholders/README.md`
Glossary gains **Analysis window**. Manifest gains `policy-settings-analysis-window.png`.

**Sources:** the platform's policy settings page and analysis-window settings row, the analysis-window validation and resolution, the analysis run specification and aggregation filters, the writeback's provenance and final-analysis record, the recompute scheduling, the rollout scheduler and its cadence helper, and the measurement progress accrual logic.

---

## Entry points — 2026-11-01

### Goal
Explain entry points where users meet them: what one is, how a unit qualifies, how to create one in the catalog, how to attach one to a policy, and what changes in the results. Checked against the platform source and the live dashboard.

### Edits

#### `dashboard/policy-settings.mdx`
**Before:** One sentence: an entry point limits the analysis to units that reached a moment.
**After:** Why to use one; the qualification rule (first matching row of the source fact at or after first assignment; non-qualifiers excluded; metrics measured from the entry moment; allocation and CUPED pre-period unchanged; recomputed over the whole run; analysis-window interaction); the causal warning with a worked example; what the policy's selector offers (none, SDK exposure for this policy, entity-compatible facts and their ordering), **Create with rules…**, **Edit rules**, **View in catalog**, and that rule-bearing catalog entry points are attached through a change's measurement plan; the confirmation on live policies and the immediate re-analysis; what appears afterwards (Overview, the Diagnostics **Qualified units** card, measurement progress on qualified units, fail-closed behaviour).

#### `dashboard/definitions.mdx`
**Before:** Entry points were named in the intro only.
**After:** New **Entry points** section: the list and its columns, the System section, creating one (fields, the draft-then-editor flow), the editor (rules with their operators and missing-value behaviour, preview and what it does not count, planning, relevant surfaces, Run & Validate, Activate), using one (change measurement plans, standalone policies), and changing or retiring one (confirmation for dependents, recompute on the next run, versions, deprecation and deletion rules). Description updated.

#### `images/placeholders/README.md`
Manifest gains `entry-points-list.png`.

**Sources:** the platform's entry point catalog pages and editor, the policy's entry point selector and its confirmation and rules dialogs, entry point validation, qualification in the analysis, the qualification diagnostics and measurement progress basis, and the definition revision rules; cross-checked in the dashboard.

---

## Metric display scale — 2026-12-08

### Goal
Document the new display scale on metric definitions: where to set it, what it changes on screen, and what it leaves alone. Checked against the platform source and the dashboard components.

### Edits

#### `dashboard/metrics.mdx`
**Before:** **Unit** was one bullet under "Filters, timeframe, and direction": a display label.
**After:** New **Display: unit and scale** section under "Creating a metric". Unit moves there, next to **Show value** (As-is, Per 100, Per 1,000, Per 10,000), with a worked example table, the rule that a unit replaces the "per 1,000" label, and what a scale applies to (per-allocation value and its interval, the ratio chart) and does not (totals and counts; lift, its interval and the p-value are unchanged; no new analysis). Notes that percent formatting is off when a scale is set, and that the scale is not in the config file yet, so synced metrics show values as-is. The metrics list, the results scorecard and the Definition rail each gain a mention.

**Not done:** the `create-metric-dialog.png` placeholder still shows the dialog without the Display section.

**Sources:** the platform's metric dialog, the metric value formatting shared by the results views, the metric definition validation, and the CLI's metrics config mapping.

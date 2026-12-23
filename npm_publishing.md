# npm Publishing

**Status:** Reference / runbook
**Last updated:** 2026-10-15

## 0. TL;DR

- npm organization: **`sqlanvil`** (free tier, public packages)
- Placeholders published 2026-05-27: `@sqlanvil/cli@0.0.1`,
  `@sqlanvil/core@0.0.1` (name reservations only)
- **Versioning is sqlanvil's own SemVer line: `SQLANVIL_VERSION`** in `version.bzl`
  (currently **1.0.0**). The Bazel build stamps the npm packages from it.
  `DF_VERSION` (currently **3.0.59**) is the upstream dataform release this fork is
  synced to — kept as **metadata** (surfaced in `sqlanvil --version` as
  `sqlanvil 1.0.0 (Dataform core 3.0.59)` and exported as `dataformVersion` from
  `@sqlanvil/core`), **not** the package version. Bump `SQLANVIL_VERSION` for
  sqlanvil releases; bump `DF_VERSION` on upstream syncs. See §4.
- Real publish target: Bazel-built tarball at
  `bazel-bin/packages/@sqlanvil/cli/package.tar.gz` (and matching for `core`)
- **For testing, don't publish** — install the built tarball locally
  (`npm i ./sqlanvil-cli.tgz`). Only publish to npm when you specifically
  need the install-from-registry path (the stateless `sqlanvilCoreVersion`
  flow), and then publish a **`-beta.N` prerelease under `--tag beta`** so
  you never burn a real version number. See §3.0.

## 1. npm Organization

- **Name:** `sqlanvil`
- **Owner:** Ivan Histand (`ihistand` on npm)
- **Plan:** Free (unlimited public packages, no private packages)
- **Created:** 2026-05-27
- **URL:** https://www.npmjs.com/org/sqlanvil

Free plan is sufficient — sqlanvil is OSS, no private packages needed.

## 2. Published Packages

| Package | Version | Date | Status |
| :--- | :--- | :--- | :--- |
| `@sqlanvil/cli` | `0.0.1` | 2026-05-27 | placeholder (name reservation) |
| `@sqlanvil/core` | `0.0.1` | 2026-05-27 | placeholder (name reservation) |
| `@sqlanvil/core` | `1.4.0` | 2026-06-16 | real — compile node selection |
| `@sqlanvil/cli` | `1.4.0` | 2026-06-16 | real — compile node selection |
| `@sqlanvil/core` | `1.4.1` | 2026-06-16 | real — Postgres index-name + client-release fixes |
| `@sqlanvil/cli` | `1.4.1` | 2026-06-16 | real — Postgres index-name + client-release fixes |
| `@sqlanvil/core` | `1.5.0` | 2026-06-17 | real — MySQL/MariaDB adapter |
| `@sqlanvil/cli` | `1.5.0` | 2026-06-17 | real — MySQL/MariaDB adapter |
| `@sqlanvil/core` | `1.6.0` | 2026-06-17 | real — MySQL `mysql:{}` block + COMMENT metadata + matview emulation |
| `@sqlanvil/cli` | `1.6.0` | 2026-06-17 | real — MySQL `mysql:{}` block + COMMENT metadata + matview emulation |
| `@sqlanvil/core` | `1.7.0` | 2026-06-18 | real — `--environment` named environments |
| `@sqlanvil/cli` | `1.7.0` | 2026-06-18 | real — `--environment` named environments |
| `@sqlanvil/core` | `1.8.0` | 2026-06-18 | real — `type:"export"` file exports |
| `@sqlanvil/cli` | `1.8.0` | 2026-06-18 | real — `type:"export"` file exports (+ duckdb dep) |
| `@sqlanvil/core` | `1.8.1` | 2026-06-19 | real — multiline `rowConditions` BigQuery fix (#42) |
| `@sqlanvil/cli` | `1.8.1` | 2026-06-19 | real — multiline `rowConditions` BigQuery fix (#42) |
| `@sqlanvil/core` | `1.8.2` | 2026-06-23 | real — upstream 3.0.60 sync: `AssertionConfig.metadata` (#2208) + vm2/protobufjs bumps |
| `@sqlanvil/cli` | `1.8.2` | 2026-06-23 | real — upstream 3.0.60 sync: `AssertionConfig.metadata` (#2208) + vm2/protobufjs bumps |
| `@sqlanvil/core` | `1.8.3` | 2026-06-24 | real — MySQL pre/post-ops (#44) + DuckDB → `@duckdb/node-api` security migration (#40) |
| `@sqlanvil/cli` | `1.8.3` | 2026-06-24 | real — MySQL pre/post-ops (#44) + DuckDB → `@duckdb/node-api` security migration (#40) |
| `@sqlanvil/core` | `1.9.0` | 2026-06-24 | real — `sqlanvil validate` (pre-execution SQL validation, all 4 warehouses) + run --dry-run footgun fix |
| `@sqlanvil/cli` | `1.9.0` | 2026-06-24 | real — `sqlanvil validate` (pre-execution SQL validation, all 4 warehouses) + run --dry-run footgun fix |
| `@sqlanvil/core` | `1.10.0` | 2026-06-24 | real — queryable Parquet artifacts + `query`/`inspect`/`docs` |
| `@sqlanvil/cli` | `1.10.0` | 2026-06-24 | real — queryable Parquet artifacts + `query`/`inspect`/`docs` |
| `@sqlanvil/core` | `1.11.0` | 2026-06-25 | real — MySQL native partitioning (#45) + MySQL `introspect` (#35) |
| `@sqlanvil/cli` | `1.11.0` | 2026-06-25 | real — MySQL native partitioning (#45) + MySQL `introspect` (#35) |
| `@sqlanvil/core` | `1.12.0` | 2026-06-26 | real (`latest`) — `type:"import"` file import (DuckDB bridge / BigQuery LOAD DATA) |
| `@sqlanvil/cli` | `1.12.0` | 2026-06-26 | real (`latest`) — `type:"import"` file import (DuckDB bridge / BigQuery LOAD DATA) |
| both | `1.13.0`–`1.23.0` | 2026-06-27 → 2026-07-07 | real — per-release notes on [GitHub Releases](https://github.com/SQLAnvil/sqlanvil/releases) / whats-new (this table stopped being row-per-release at 1.12) |
| both | `1.24.0` | 2026-07-16 | real (`latest`) — `migrate-dataform --target-warehouse bigquery` (tooling swap) + scaffolded AGENTS.md/CLAUDE.md in generated projects |
| both | `1.25.0` | 2026-07-24 | real — scaffolded AGENTS.md metadata-for-AI/BI section + npm page metadata (homepage sqlanvil.com, repository/bugs, absolute README links) |
| both | `1.25.1` | 2026-07-25 | real — config-strictness: clear per-file error for object/array in scalar config fields (was a compile crash at proto encode) |
| both | `1.25.2` | 2026-07-25 | real — validate self-reference fix (#49): self() → production relation; ops dry-run against fresh stub (BQ); PG no longer EXPLAINs DDL ops |
| both | `1.26.0` | 2026-07-25 | real — BQ migrate/init: Dataform-parity auth (generated secretless ADC creds; interactive auth step) + scaffolded test environment (run --environment test before production) |
| both | `1.26.1` | 2026-07-25 | real — migrate generates scripts/introspect_all.sh (every concrete introspect command) |
| both | `1.26.2` | 2026-07-26 | real — introspect: BigQuery connections fall back to ADC (no .df-credentials.json required) |
| both | `1.27.0` | 2026-07-26 | real — declarations inert until referenced (unreferenced runner-extract declarations pruned from graph; Dataform parity) + resilient generated introspect_all.sh (collect failures, summarize) |
| both | `1.27.1` | 2026-07-27 | real — runner-extract hardening: NUMERIC coercion (Big→text), streaming batched loads (bounded memory), extract concurrency cap 4 + single-conn loader, pg client listener-leak fix |
| both | `1.27.2` | 2026-07-27 | real — stdio flush before exit (piped output >64KB truncated — broke hosted run-detail capture) + BigInt-safe query/inspect --json |
| both | `1.28.0` | 2026-07-30 | real — migration becomes three phases: new `migrate-fix` command (`* EXCEPT` expansion, `GROUP BY ALL`), argument-aware call rewriting (SAFE_CAST as `pg_input_is_valid` guard, SAFE_DIVIDE, SPLIT, DATE_DIFF, subscripts, types), BigQuery/PG quoting + raw strings + `#` comments + DAYOFWEEK, COLLATE stripping, NOT ENFORCED rewritten-and-commented, ARRAY&lt;STRUCT&gt; per-site strategy + SQL in the report, class-first agent-readable report, extract/introspect fold column names to lower case (**behaviour change**) |
| both | `1.29.0` | 2026-07-31 | real — upstream sync to dataform 3.0.62 (DF_VERSION 3.0.62): `incrementalStrategy: "insert_overwrite"` on BigQuery (partition replacement, live-verified) + compile error on postgres/supabase/mysql rather than silent fallthrough to merge; `preserveGovernanceControls`; skipped tasks record the reason; 5 proto field numbers renumbered AWAY from upstream's choices to protect stored compiled graphs |
| both | `1.30.0` | 2026-08-08 | real — `.jitCode()` fails loudly instead of silently doing nothing |
| both | `1.31.0` | 2026-08-20 | real — `format --ignore-js-files` |
| both | `1.32.0` | 2026-08-27 | real — `run --execution-timeout` + two small fixes (upstream 3.0.66 sync) |
| both | `1.32.1` | 2026-09-02 | real — upstream 3.0.67 sync: shared config objects keep `bigquery`/`assertions` across `publish()` (#2260) + our view.ts extension (filed upstream as #2267 → #2273) |
| both | `1.32.2` | 2026-09-04 | real — upstream 3.0.68 sync: failed `ref()`/`resolve()` errors name the `.sqlx` file, not `index.js` (#2271) |
| both | `1.32.9` | 2026-09-26 | real — upstream sync to dataform 3.0.71: backslashes in SQL comments no longer break the file (#2339); CLI `parse-duration` 2.1.6 for GHSA-hcrg-fc28-fcg5 (#2332), ESM-only, so the CLI now needs **Node 20.19+ / 22.12+** (declared in `engines`) |
| both | `1.32.10` | 2026-10-09 | real — `run --job-prefix` registered (read but never declared since upstream #1449, so strict mode rejected it); corrected `--database-suffix` / `validate` help; the cli package README is now the CLI reference (`cli/README.md`, upstream #2364). DF stays 3.0.71 |
| both | `1.33.0` | 2026-10-10 | real (`latest`) — the table-level `supabase: {}` block is applied (it was stored but never turned into SQL); `rlsPolicy`/`realtimePublication`/`vectorIndex` load from `actions.yaml`, missing required fields are compile errors; enum names (pg index method + partition kind, mysql partition kind, vector indexType) converted instead of silently becoming the first value; prettier 3 reformat (upstream #2315/#2342, no behavior change). DF stays 3.0.71 |
| both | `1.36.0` | 2026-10-16 | real (`latest`) — BigQuery `impersonateServiceAccount` in `.df-credentials.json` and `connections.<name>` (upstream #2362; proto field **6**, upstream's 5 is our `access_token`); `init-creds` asks for it and tests the connection impersonated; precedence accessToken → impersonate → key → ADC; google-auth-library ^10.9.1. DF stays 3.1.0 |
| cli only | `1.36.1` | 2026-10-22 | **deprecated** — cli published; the core publish returned 202 but npm left it "staged" with nothing in `npm stage list` to approve or reject, and a re-publish fails E409 "Cannot publish over previously staged version" (npm/cli#9889). Core 1.36.1 does not exist; re-released as 1.36.2 |
| both | `1.36.2` | 2026-10-22 | real (`latest`) — upstream sync to dataform 3.1.2: BigQuery `run` jobs and new datasets use `defaultLocation` instead of the credentials `location`, with a mismatch warning (#2389), extended to `validate`; `search()` drops tables deleted mid-search (#2388). #2384 Lakehouse 4-part targets declined. Same code as 1.36.1. DF 3.1.2 |
| both | `1.36.3` | 2026-10-25 | real (`latest`) — `migrate-dataform` fixes from the acuantia re-run (sqlanvil#59): double-quoted strings with `'` converted (escaped `''`), `${…}` inside a string kept atomic in the lexer, no inline markers inside `${…}` templates / multi-line strings (compile breaks), config-block apostrophes no longer hide call rewrites, `"""…"""` → `$sa$…$sa$`. DF 3.1.2 |
| both | `1.36.4` | 2026-10-26 | real (`latest`) — `migrate-fix` fixes from the #59 re-run: a subquery's columns come from its OUTERMOST select (the innermost was used — could silently drop columns from an expansion); "run migrate-fix" markers removed once their site is gone (incl. over commented-out SQL); unresolved stars say why (operations action / no columnTypes / unknown action); `EXTRACT(DAYOFWEEK)` outside SQL no longer stops the rewrite. DF 3.1.2 |
| both | `1.37.0` | 2026-10-27 | real (`latest`) — migrate-dataform marks + reports the BigQuery no rule handles (bigquery_residue.ts; changes-meaning: REGEXP_REPLACE w/o 'g', CONCAT/GREATEST/LEAST over NULLs, LOG, EXTRACT(WEEK); decisions: BQML, JS UDFs, FARM_FINGERPRINT, INFORMATION_SCHEMA); introspect maps STRUCT → jsonb and REPEATED → arrays, extract loads them; top-level-only config keys; JS `.split()` left alone; js-beautify 2.0.3 (no deprecated-glob install warning). DF 3.1.2 |
| both | `1.37.1` | 2026-10-27 | real — migrate-dataform scans SQL built in JS template literals (js blocks, .js files, `${…}`) for residual BigQuery; per-line and call rules skip SQL + JS comments; `'''…'''` (and `"""…"""`) → `$sa$…$sa$` before any rule, raw kept, escapes decoded; introspect maps RANGE<DATE/DATETIME/TIMESTAMP> → daterange/tsrange/tstzrange, extract loads ranges. DF 3.1.2 |
| both | `1.37.2` | 2026-11-02 | real (`latest`) — upstream Dataform 3.1.3 sync: compile makes its temp project copy only for pinned `sqlanvilCoreVersion` projects and removes it on every path (package.json projects leaked an empty temp dir per compile; failed install/compile leaked the copy); `Failed to install @sqlanvil/core@X`; markdown-it 14.3.3 (build-only). #2413 op concatenation declined, #2344 job labels deferred. DF 3.1.3 |
| both | `1.37.3` | 2026-11-06 | real — upstream Dataform 3.1.4 sync: a pinned compile's temp project copy skips what the root `.gitignore` excludes (#2272), plus the optional `.sqlanvilignore` to bring files back or exclude more; a failed temp-copy removal no longer fails the compile. #2408 dataset-in-first-query deferred. DF 3.1.4 |
| both | `1.38.0` | 2026-11-12 | real (`latest`) — upstream Dataform 3.1.5 sync. **Breaking:** `run --json` prints the run result (a `RunResult`; exit 1 on failure — it used to print the graph and exit 0), and the old output moves to `run --build-only --json` (#2418). BigQuery `defaultLocation` / credentials `location` optional (#2402, #2421); `run` warns when a script with `SET @@dataset_id` has no location; CLI README tables generated (#2419, adapted). Core tarball carries 11 macOS `._*` AppleDouble files (harmless; see gotcha). DF 3.1.5 |
| both | `1.39.0` | 2026-11-25 | real (`latest`) — upstream Dataform 3.1.6–3.1.8 sync (#67). **Breaking:** inline assertions follow their action's project/dataset, new `assertions: { dataset, project }` (#2455); null/undefined list and map config entries are config errors (#2463, #2482); `vscode/` removed (#2474). Fixed BigQuery `onSchemaChange` stale column list (#2320). No-dataset compile error (#2461, #2476), `compile --mermaid` (#2435), owner-only credentials (#2454), exact `sqlanvilCoreVersion` (#2448). Manifests no longer carry `pnpm`/`packageManager`; cli declares `long`. Core tarball clean (11 files, no `._*`). DF 3.1.8 |
| both | `1.40.0` | 2026-11-25 | real (`latest`) — **Breaking (BigQuery):** missing datasets are created lazily by the first action that writes to them, in the location of the data it reads (`US` if none; was always up front, in `US` with no location set); an operation creates one only with `hasOutput: true`, exports never, dry runs never (upstream #2408, #70). New `run_summary` artifacts view, one row per run even when no action ran; `inspect`/`docs` take the latest run from it; `query --help` names all five views (#68, #71). Fixed `inspect` wall time and failure order, `docs` keyed by target, empty-artifact column types, quoted project paths (#68). Tarballs clean (core 11 files, cli 6), registry integrity matched the local build. DF 3.1.8 |
| both | `1.41.0` | 2026-11-30 | real (`latest`) — Upstream Dataform 3.1.9 (#72). **Breaking:** a field and its legacy alias set together (schema/dataset, database/project, dependencies/dependencyTargets, fileName/filename) is a compile error (upstream #2481); `compile --json` `targets` carry the suffixed targets in the compiled lists' order (#2506); every task in `run --json` has `compiledSql` (#2514). New `run --full-refresh --override-protected` (#2464); fixed MySQL rebuilding protected tables on `--full-refresh`. BigQuery `onSchemaChange` runs as one script block, query staged before any ALTER (#2498, #2503, #2511); `run` skips the whole chain below a failure (#2494); `format`, actions.yaml filenames and `getContents` stay inside the project (#2486, #2517). Tarballs clean (core 11 files, cli 6), registry shasums matched the local build. The deploy run's step 5 check failed on a runbook defect (E-021); the GitHub release was created. DF 3.1.9 |
| both | `1.42.0` | 2026-12-04 | real (`latest`) — Upstream Dataform 3.1.10 and 3.2.0 (#73). **Breaking:** the CLI needs Node.js 22.12.0 or later (`engines` `>=22.12.0` and a guard at the top of the bundle that exits 1 on an older Node, upstream #2540). Target identifiers escaped in the generated SQL on every warehouse (#2520); SQLX lexer keeps escapes in strings, templates and triple quotes (#2518); tests on datasets with no query fail clearly (#2515); JS `.assertions()` takes the legacy shapes (#2542); fluent `.database()`/`.schema()` keep canonicalTarget in step (#2483). Reference docs generated by `bazel run //docs:update_reference` (#2523, #2534); Bazel 7.7.3 (#2525, #2527). Tarballs clean (core 11 files, cli 6), registry shasums matched the local build; deploy run 20261204T140006Z-all step 5 check passed (closes E-021). DF 3.2.0 |
| both | `1.43.0` | 2026-12-10 | real (`latest`) — Upstream Dataform 3.2.1. **Breaking:** inline assertions are defined once per action (a second `.assertions()`, or one after the config's `assertions:` block, is a compile error); BigQuery `run --dry-run --json` reports each task's job statistics (`metadata.bigquery`); BigQuery raw strings and line comments end where BigQuery ends them |
| both | `2.0.0` | 2026-12-23 | real (`latest`) — Upstream Dataform 3.3.0 (#78). **Breaking:** the CLI needs Node.js 24.15.0 or later (`engines` `>=24.15.0` on the CLI, upstream #2617); project YAML is read as YAML 1.2 core (unquoted dates stay strings, `!!timestamp`/`!!binary`/`!!set`/`!!omap` fail, #2616); `compile --json` leaves out default-valued fields (#2568); a `${…}` evaluating to `undefined` fails compilation (#2602). A 2.x CLI accepts a 1.x core (`>=1.0.0 <3.0.0`). Also `--filter` (#2492), the object-type check before each action on BigQuery/Postgres/Supabase (#2585), "Table updated" (#2591) |
| both | `1.35.0` | 2026-10-15 | real (`latest`) — projects compile in Node's `node:vm` via `common/vm/VmRunner` (upstream #2310; NOT a security sandbox — project code runs with the CLI's privileges; `require` confined to the project dir, empty `process.env`); vm2 dropped from the CLI's dependencies; build moved to rules_js + pnpm (upstream #2352, TS 5.5, eslint only). DF stays 3.1.0 |
| both | `1.34.0` | 2026-10-15 | real (`latest`) — Windows support (upstream #2350, adapted): compiled `fileName`s are `/`-separated on every platform, compile worker `spawn EINVAL` fixed, `format --check` accepts CRLF, `"` in a `.sqlx` name no longer breaks the action; `compile --watch` on chokidar 4; vm2 3.12.2; upstream sync to Dataform **3.1.0** (`DF_VERSION` 3.0.71 → 3.1.0; #2352 pnpm/rules_js toolchain rewrite and #2310 node:vm deferred, see `version.bzl`) |
| both | `1.33.1` | 2026-10-14 | real (`latest`) — fixed CLI/core compatibility floor (upstream #2376, adapted): the CLI accepts any `@sqlanvil/core` >=1.0.0 with the same major, so a newer CLI runs projects pinned to an older core (1.33.0 refused `sqlanvilCoreVersion: 1.32.10`); clearer incompatibility error; pre-3.0.57 caller-file bundle patch removed (dead on our line). DF stays 3.0.71 |
| both | `1.32.8` | 2026-09-22 | real — `onSchemaChange` FAIL/EXTEND/SYNCHRONIZE works on BigQuery again (upstream #2319, carried ahead of 3.0.71) |
| both | `1.32.7` | 2026-09-17 | real — compile ~2x faster inside the CLI sandbox (upstream #2300); `--no-artifacts` fixed (never worked); `preserveGovernanceControls` on incremental tables (upstream #2314); upstream sync to dataform 3.0.70 |
| both | `1.32.6` | 2026-09-16 | real — js-yaml 4.3.2 in the core bundle (upstream #2299): fixes GHSA-5p4m-2wfm-xmqj + GHSA-2883-xcg3-v3hh, CPU exhaustion on crafted YAML; typedoc removal #2313 declined |
| both | `1.32.5` | 2026-09-09 | real — clear error for a non-string `defaultProject`/`defaultDataset` (upstream #1846, unmerged); CLI entry split into `cli/commands/*` (upstream #2286, carried ahead of 3.0.70) — no behaviour change |
| both | `1.32.4` | 2026-09-07 | real — upstream 3.0.69 sync: no engine code change (#2273/#2283 already carried); `--version` reports Dataform core 3.0.69; dev-tree fast-xml-parser 5.7.3 (#2163) |
| both | `1.32.3` | 2026-09-06 | real — `declare()` no longer mutates the caller's config (database/schema renamed, `columns` replaced with protos); upstream #2280 / #2283 carried ahead of 3.0.69 |

The `0.0.1` rows are the original name-reservation placeholders (source not
committed — one-shot scaffolding under `~/sqlanvil-npm-placeholders/` on Ivan's
Mac); they were superseded by the first real `1.x` publish. The current
published version of both packages is **`2.0.0`** (`latest`, 2026-12-23).

> **Gotcha (learned on 1.38.0, FIXED at source):** macOS `tar` stores each file's extended
> attributes (`com.apple.provenance`, set on every file a native macOS Bazel build writes) as a
> hidden `package/._<file>` AppleDouble entry, and npm publishes it: core 1.38.0 shipped 22 files
> instead of 11 (harmless — nothing reads them). macOS `tar tzf` **hides** these entries, so the
> §3.3 listing looks clean. The `pkg_npm_tar` genrule now sets `COPYFILE_DISABLE=1`. Count
> entries with Python instead, which shows them:
>
> ```bash
> python3 -c "import tarfile,sys; n=tarfile.open(sys.argv[1]).getnames(); print(len(n), [x for x in n if '/._' in x])" sqlanvil-core.tgz
> ```
>
> Expect 11 entries for core, 6 for cli, and an empty list. To repack an affected tarball:
> `COPYFILE_DISABLE=1 tar -czf out.tgz $(find package -type f | sort)` from the extracted dir.

> **Gotcha (learned on 1.25.0, FIXED at source):** npm ≥11 rejects tarballs
> containing a bare `package/` directory entry with `E415 … invalid path:
> package/`. The `pkg_npm_tar` genrule (`packages/index.bzl`) now archives the
> file list instead of the directory (sqlanvil `9fc42f67`), so `npm publish
> ./package.tar.gz` works again from 1.26 builds onward. If E415 ever reappears
> (e.g. building from an older checkout), the workaround is to extract the
> tarball and publish the extracted `package/` **directory** — npm packs it
> itself, identical content.

> **Gotcha (learned on 1.5.0):** the publishable tarball target is
> `//packages/@sqlanvil/{core,cli}:package_tar` (produces `package.tar.gz`), **not**
> `:package` (the `pkg_npm` dir). Building only `:package` regenerates the dir but
> leaves a **stale `package.tar.gz`** from the previous version in the bazel volume,
> so the extracted tarball ships the old version. Always build `:package_tar`.

### Names to consider claiming later

Don't grab speculatively (npm anti-squatting policy may reclaim dormant
placeholders after 6+ months). Claim when implementation is within 1–2
phases of needing them:

| Package | Probable timing | Purpose |
| :--- | :--- | :--- |
| `@sqlanvil/postgres` | Phase 3b–4 | If Postgres adapter ships standalone |
| `@sqlanvil/supabase` | Phase 5 | Supabase variant adapter |
| `@sqlanvil/protos` | Phase 4 | Generated TS proto types as standalone module |
| `sqlanvil` (unscoped) | optional | Vanity name — easier `npm i sqlanvil` |

## 3. Workflow

### 3.0. Testing without publishing (preferred)

For almost all testing you do **not** need npm. Build the tarball and
install it locally — it's the identical artifact you'd publish, with zero
registry impact:

```bash
cd ~/projects-ivan/sqlanvil/sqlanvil
./scripts/docker-bazel build //packages/@sqlanvil/cli:package_tar \
                             //packages/@sqlanvil/core:package_tar \
                             --jobs=2 --local_ram_resources=2048

# Extract from the Docker bazel volume to the host (see §3.2), then in a
# throwaway test project:
npm i /path/to/sqlanvil-core.tgz
npm i -g /path/to/sqlanvil-cli.tgz
```

The one thing a local install can't exercise: the **stateless install**
path, where `cli/api/commands/compile.ts` runs `npm i @sqlanvil/core@<ver>`
from the registry (triggered by `sqlanvilCoreVersion:` in
`workflow_settings.yaml`). To validate that flow end-to-end the package must
be on npm — publish a beta (§3.4), never the real version, for testing.

### 3.1. Build the tarball

**As of 2026-07-01, native macOS Bazel works again** — build directly:

```bash
cd ~/projects-ivan/sqlanvil/sqlanvil
bazel build //packages/@sqlanvil/cli:package_tar //packages/@sqlanvil/core:package_tar
# Output: bazel-bin/packages/@sqlanvil/{cli,core}/package.tar.gz (real path, cp-able from the host;
# the outputs are read-only, so `rm -f` a previous copy before `cp`-ing over it)
```

Since the rules_js toolchain (2026-10-15) each package also has a `:package.publish` target
(`bazel run //packages/@sqlanvil/core:package.publish -- --tag=latest`) that runs `npm publish`
on the built package directory. It needs the same `npm login` as a manual publish; the tarball
route above stays the documented one because it is what gets inspected (§3.3) before publishing.

The old `wrapped_clang`/dyld `LC_UUID` protobuf-C++ breakage self-resolved via a macOS/CLT update
(`.bazelversion` is unchanged at 5.4.0). Verified with a forced `--compilation_mode=opt` recompile.

**Fallback — `scripts/docker-bazel` (Linux toolchain)**, kept for CI/reproducibility or if native breaks
again on a future macOS:

```bash
cd ~/projects-ivan/sqlanvil/sqlanvil
./scripts/docker-bazel build //packages/@sqlanvil/cli:package_tar \
                             --jobs=2 --local_ram_resources=2048
# Output: bazel-bin/packages/@sqlanvil/cli/package.tar.gz
```

`--jobs=2 --local_ram_resources=2048` avoids OOM-killing the in-container
Bazel JVM during the webpack bundling step.

The tarball is platform-agnostic — pure JS bundle, no native deps in the
tarball itself. Native modules like `pg` are listed in `package.json` and
rebuilt by npm on the consumer's machine.

### 3.2. Extract from container to host

`bazel-bin/` symlinks into the Docker named volume, so you can't `cp` from
the host. Run the copy inside a container with the workspace mounted:

```bash
docker run --rm \
  -v "$PWD:/workspace" \
  -v sqlanvil-bazel-cache:/root/.cache/bazel \
  -v sqlanvil-bazel-disk:/root/.cache/bazel-disk \
  sqlanvil-dev \
  cp /workspace/bazel-bin/packages/@sqlanvil/cli/package.tar.gz \
     /workspace/sqlanvil-cli.tgz
```

Tarball now at `./sqlanvil-cli.tgz` (host filesystem). Repeat for `core`.

### 3.3. Inspect before publishing

```bash
tar tzf sqlanvil-cli.tgz | head -20
# Should show: package/package.json, package/bundle.js, etc.

tar xzf sqlanvil-cli.tgz -C /tmp/inspect && cat /tmp/inspect/package/package.json
# Verify name + version are what you expect (version == SQLANVIL_VERSION, e.g. 1.0.0)
```

### 3.4. Publish

```bash
npm login                                  # REQUIRED before EVERY publish session (see §6)

# Real release (version == SQLANVIL_VERSION, e.g. 1.0.0):
npm publish ./sqlanvil-cli.tgz --access public

# Beta / test release (set SQLANVIL_VERSION = "1.0.0-beta.0" first, rebuild):
npm publish ./sqlanvil-cli.tgz --access public --tag beta
```

`--tag beta` keeps the prerelease off the `latest` dist-tag, so
`npm i @sqlanvil/cli` users never receive it; testers opt in with
`npm i @sqlanvil/cli@beta`. Publish `core` first, then `cli`.

**Do not publish `cli` until `core` is listed on the registry.** A 202 from `npm publish` is
not proof: on 1.36.1 npm accepted core (202, `+ @sqlanvil/core@1.36.1`) but left it "staged"
with nothing in `npm stage list` to approve or reject, and re-publishing failed with
`E409 Cannot publish over previously staged version` (npm/cli#9889). cli 1.36.1 went live
alone, the version number was burned, and both packages had to be re-released as 1.36.2.
After the core publish, wait until this prints the new version (a few minutes is normal;
"Your package is being processed" means it is not live yet), then publish cli:

```bash
npm view @sqlanvil/core@X.Y.Z version --prefer-online
```

If it never appears, check `npx npm@latest stage list` (npm ≥11.15 has `npm stage`); an empty
list plus E409 means the version is lost — bump to the next patch and publish both.

### 3.5. Tag + GitHub release (real releases only) — **use the script**

npm is the primary channel, but the GitHub **Releases** page is the human-facing
changelog and must be updated too — it does not auto-update from npm. **This step
was forgotten on 1.8.2 AND 1.13.0** (GitHub kept showing the prior version until
noticed), so it's automated:

```bash
cd ~/projects-ivan/sqlanvil/sqlanvil
./scripts/release_github            # releases the version in version.bzl
# DRY_RUN=1 ./scripts/release_github   # preview first (touches nothing)
```

The script reads `SQLANVIL_VERSION`, pulls the title + body from the
`sqlanvil-com` `whats-new.md` `## X.Y.Z` section (absolutising `/docs` links and
appending the Install line), finds the `release: SQLAnvil X.Y.Z` commit, creates
+ pushes the canonical **`vX.Y.Z`** tag, and runs `gh release create … --latest`.
It's **idempotent** — re-run to fix a title/notes typo (it updates the existing
release). **Prereq:** add the release's `## X.Y.Z` entry to `whats-new.md` first
(part of the docs step this runbook already requires).

**Tag convention:** `vX.Y.Z` is sqlanvil's canonical release tag. The bare
`X.Y.Z` tags (up to 1.22.2, past our current version) are **inherited upstream
Dataform tags** — leave them; do not delete or release from them.

Manual fallback (what the script runs), if `gh`/whats-new isn't available:

```bash
git tag -a vX.Y.Z <release-commit> -m "vX.Y.Z — <short desc>"
git push origin vX.Y.Z
gh release create vX.Y.Z --repo SQLAnvil/sqlanvil --verify-tag --latest \
  --title "vX.Y.Z — <short desc>" --notes-file <notes.md>
```

(`gh release create --target <short-sha>` fails with "target_commitish is
invalid" — push the tag first, then create the release with `--verify-tag`.)

### 3.6. Release sync checklist (every real release)

All of these move together with the version bump — none are optional:

1. **`sqlanvil-com`** — `whats-new.md` `## X.Y.Z` entry (BEFORE `release_github`;
   the script reads it), affected guide pages, reference regen if protos/JSDoc
   changed (`bazel run //docs:update_reference` in the engine; it writes the 12
   reference pages into the sibling `sqlanvil-com` checkout, `COM_REPO` overrides it).
2. **Engine `AGENTS.md`** — version pins + new deltas (contributor-facing canonical).
3. **`SQLAnvil/agent-skills`** (public repo, local checkout
   `~/projects-ivan/sqlanvil/agent-skills`) —
   `skills/sqlanvil-engineering-fundamentals/SKILL.md` version pins + new deltas.
   This is the **public canonical** skill (`npx skills add SQLAnvil/agent-skills`);
   the old personal claude-skills copy is a retired stub. Content-review against
   the release notes, not a blind copy of AGENTS.md (different scopes). Commit + push.
4. **`ihistand/claude-plugins`** (local checkout `~/projects-ivan/claude-plugins`) —
   after step 3 is pushed, run `./scripts/sync-skills.sh`, then commit + push. The
   `sqlanvil-toolkit` plugin ships *copies* of the agent-skills skills; skip this and
   the plugin silently falls behind (it had drifted from core 1.2 to 1.32.9 by 2026-10-04).
   Bump `version` in `sqlanvil-toolkit/.claude-plugin/plugin.json` and the matching
   entries in `.claude-plugin/marketplace.json` and `web/src/data/plugins.js`. A new
   skill added to agent-skills also needs a line in the script's `SKILLS` array.
   Then pull it into your own Claude Code, which loads the skill from the installed
   plugin (there is no `~/.claude/skills` symlink any more), and restart Claude Code:

   ```bash
   claude plugin marketplace update ihistand
   claude plugin update sqlanvil-toolkit@ihistand
   ```

   The installed copy is cached per version, so the update only finds a change if
   the plugin's version was bumped above.
5. **SQLAnvil Cloud** — `SCAFFOLD_CORE_VERSION` in `apps/web/lib/scaffold.ts`,
   runner Dockerfile CLI pin, rebuild + deploy the runner image.

## 4. Version Policy

**sqlanvil has its own SemVer line, `SQLANVIL_VERSION`** (in `version.bzl`,
currently `1.0.0`) — this is the published `@sqlanvil/*` version. **`DF_VERSION`**
(currently `3.0.59`) is the upstream `dataform-co/dataform` release the fork is
synced to, kept as **metadata** only: surfaced in `sqlanvil --version`
(`sqlanvil 1.0.0 (Dataform core 3.0.59)`) and exported as `dataformVersion` from
`@sqlanvil/core`. The two are independent (you can't express "our build N on top
of 3.0.59" in 3-segment SemVer like `3.0.59.1`, so the package version is decoupled).

Why decouple (supersedes the earlier "track `DF_VERSION`" policy): SemVer is three
segments, so pinning the package to the exact upstream patch leaves **no room for
sqlanvil's own iterative releases** between upstream syncs. `@sqlanvil/core` is a
different npm package than `@dataform/core`, so there is no version collision to
avoid — mirroring `DF_VERSION` only ever helped human signaling, which the
`--version` / `dataformVersion` metadata now provides.

The CLI's compile-time `cli/core` compatibility check derives its floor from the
**CLI's own version** (`cli/vm/compile.ts` requires a matching major + core ≥
`cli.major.minor.0`), so cli@`X` + core@`X` (both stamped from `SQLANVIL_VERSION`)
stay in lockstep automatically. Dataform-capability gates inside the SQL
generators (e.g. incremental pre/post-ops at `> 1.4.8`, the pre-3.0.57 caller-file
shim) compare against the **Dataform** version (`dataformVersion`), not the package
version — so decoupling does not disable them.

- **sqlanvil release:** bump `SQLANVIL_VERSION` in `version.bzl` (e.g. `1.0.0` →
  `1.0.1` / `1.1.0`).
- **Upstream sync:** bump `DF_VERSION` (the `scripts/update_version` helper) — this
  changes the displayed Dataform base, not the package version.
- **Prerelease / test:** `SQLANVIL_VERSION = "X.Y.Z-beta.N"`, published `--tag beta`.
  Never reuse a real version number — npm versions are permanent and immutable.
- **Don't publish at all for local testing** — use §3.0.

## 5. Future: Automate via CI

Once GitHub Actions is wired, publish becomes a tag-triggered CI step:

```yaml
# .github/workflows/release.yml
on:
  push:
    tags: ['v*']
jobs:
  publish:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: ./scripts/docker-bazel build //packages/@sqlanvil/cli:package_tar
      - run: docker cp $(docker create sqlanvil-dev):/workspace/bazel-bin/packages/@sqlanvil/cli/package.tar.gz ./pkg.tgz
      - uses: actions/setup-node@v4
        with:
          registry-url: https://registry.npmjs.org
      - run: npm publish ./pkg.tgz --access public
        env:
          NODE_AUTH_TOKEN: ${{ secrets.NPM_TOKEN }}
```

Token setup: npm → Profile → Access Tokens → Generate (Granular, scoped to
`@sqlanvil/*`) → store as `NPM_TOKEN` GitHub secret.

## 6. Auth Notes

- **`npm login` is a required step before every publish session (since 2026-10).** npm no
  longer keeps the login for long, so a publish run that skips `npm login` fails quietly
  from the publisher's point of view — on 1.34.0 the first attempt left the registry untouched
  (both packages still at 1.33.1, `time.modified` unchanged) until the publish was redone after
  a fresh login. Verify with `npm view @sqlanvil/core@X.Y.Z version` afterwards; `npm view`
  can lag a few minutes, and core often shows up later than cli.
- 2FA is enabled by default for new npm accounts. Each `npm publish` from a
  CLI triggers a browser device-auth flow.
- For automation, use **granular access tokens** (npm Profile → Access Tokens
  → "Granular") scoped only to `@sqlanvil/*` packages. Less blast radius than
  classic legacy tokens.

## 7. References

- [npm scopes docs](https://docs.npmjs.com/cli/v10/using-npm/scope)
- [npm publishing policy](https://docs.npmjs.com/policies/unpublish)
- [Anti-squatting policy](https://docs.npmjs.com/policies/disputes)
- `upstream_merge_guide.md` — how upstream syncs land on `main`
- `postgres_first_class_design.md` §9 — phase plan

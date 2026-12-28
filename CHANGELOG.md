# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

## [Unreleased]

### Fixed
- Locate the dataset candidate backlog in the archived Track 10 directory
  when checking the medium-term roadmap.
- Restored read-only conflict checks after CI completes. The observer runs
  from the default branch and reads no artifacts from the triggering run.
- Corrected YAML quoting so the dataset refresh issue form can load in GitHub.

### Added
- The owner can preview a local maintenance patch in Actions. The workflow
  checks dataset packs, guides and source metadata before and after edits.
  Creating a candidate branch requires an explicit opt-in.
- Added `CITATION.cff` with citation metadata for the repository.
- Completed Conductor Track 12 review and closeout with local GNU Rust and
  Astro/Starlight validation evidence, plus hosted CI confirmation for nextest,
  security, license/policy, coverage, and release guardrails.
- Added a fail-closed exact-file archive route for the Stats NZ *Subnational
  population estimates: At 30 June 2025 (provisional)* workbook, including
  frozen SHA-256/size checks, XLSX structure and edition validation, GitHub
  Actions routing, public archive documentation and Conductor Track 16.
- Published the exact 97,990-byte population workbook through GitHub Actions run
  `30751233863`, verified packet revision
  `4f94d300c0bea6b64972b4b67044990f7e591716` and bound it to receipt revision
  `bbe8136e4cac6052b7fb4ed5ac054822487d7aad` by hosted readback.
- Added a fail-closed Stats NZ Meshblock 2026 ArcGIS archive packet builder,
  hermetic contract tests, and a manually dispatched GitHub Actions workflow
  that publishes checksummed packets and hosted receipts to the RIOPA public
  data archive on Hugging Face.
- Captured all 57,575 Meshblock 2026 features with stable pre/post inventories,
  published the immutable packet and GitHub-bound receipt at revisions
  `3f2dc0a4d95a4fcb495551098d58fc5bce9c9202` and
  `34c093646f884d7b57447231d6605e83739bb302`, and verified the manifest plus
  boundary-page digests by hosted readback.
- Qualified the complete Meshblock packet through a three-member agent panel,
  applied redirect and publication-secret hardening, and archived Conductor
  Track 15 with no unresolved Critical or High findings.
- **Rust data engine swarm slice:**
    - Added ABS and Stats NZ provider modules with provider metadata, endpoint URL builders, async HTTP status handling, and row-level dataset parsing.
    - Added a provider registry for loading active providers from the CLI and library code.
    - Added a Polars pipeline module with schema validation and atomic Parquet write support.
    - Added data-quality assertions for non-null checks, numeric ranges, and allowed string values.
    - Extended quality assertions with uniqueness and null-limit checks plus atomic JSON quality report persistence.
    - Added a fetch-side quality gate for provider payload summary frames before Parquet writes.
    - Added a JSON-backed local catalog/cache with atomic persistence for fetched dataset metadata, quality status, quality report paths, and conditional-fetch metadata fields.
    - Added provider source URL propagation into synced catalog entries and conditional request header helpers for cached ETag/Last-Modified values.
    - Added fetch-result catalog merge behavior so fetches do not clear source URLs or provider catalog sync metadata.
    - Added conditional fetch options, provider HTTP 304 handling, and no-rewrite behavior when cached outputs are not modified.
    - Refined provider fetch results into explicit `FetchResult::Fetched` and `FetchResult::NotModified` variants.
    - Added dependency-free mocked HTTP source tests for ABS and Stats NZ conditional request headers and HTTP 304 handling.
    - Added Windows GNU Cargo linker configuration and documented the `C:\tmp` target-dir validation path to avoid Git `link.exe` and OneDrive `target/` ACL issues.
    - Fixed Polars 0.54 test DataFrame construction, added `RecordBatchBuilder` default construction, enabled CLI `--version`, and corrected the CLI integration test binary lookup.
    - Added dependency-light catalog list/search APIs and CLI subcommands over the JSON cache.
    - Added `catalog sync` to sync provider dataset metadata into the JSON-backed local catalog without overwriting existing fetch output or quality fields.
    - Extracted catalog sync into reusable registry/path helpers and `CatalogSyncReport` library support with mock-provider source tests for metadata upserts, missing-provider errors, saved partial provider syncs, and explicit partial-success reporting.
    - Added a SQLite-backed catalog using bundled `rusqlite`, with library load/save/upsert/search helpers and CLI `catalog list/search/sync --sqlite` support.
    - Replaced provider payload-byte summary fetches with ABS SDMX-JSON observation parsing and Stats NZ OData `value` row flattening.
    - Added retry, circuit-breaker, and hardened HTTP client primitives for provider calls.
    - Added a `clap`-based `open-social-data-cli` with `list`, `status`, and `fetch` subcommands plus basic console progress/status formatting.
    - Added a `catalog` CLI subcommand and fetch-side local catalog updates.
    - Updated Conductor track plans to reflect the implemented swarm slice and local validation status.
- Expanded `CONTRIBUTING.md` with dataset, scripting, Rust, documentation, licensing, and review guidelines.
- Replaced the `CODE_OF_CONDUCT.md` placeholder with project-specific community and data responsibility expectations.
- Added Stats NZ dataset packs for Population Estimates, Consumers Price Index, and Labour Market Statistics with ADE endpoint-driven fetch wrappers.
- Added ABS dataset packs for Consumer Price Index, Labour Force, and National Accounts with CLI-backed fetch wrappers.
- Updated the roadmap into short-, medium-, and long-term horizons and added Conductor Tracks 9-11 to drive them to completion.
- Completed Track 9 short-term release readiness with dataset-pack validation, a QBIS CLI-backed fetch wrapper, release checklist, and local validation evidence.
- Implemented Track 10 medium-term expansion with new Stats NZ household income/housing-costs, ABS Average Weekly Earnings, and Ministry of Health New Zealand Health Survey dataset packs; added source metadata validation, general social-data guides, runnable examples, and a medium-term roadmap validator.
- Added Rust CLI `validate` and `examples` subcommands for dataset-pack checks, source metadata checks, medium-term artefact checks, local MyHospitals summaries, and source metadata inventory output.
- Retired the R example capability and consolidated validated user-facing examples under the Rust CLI.
- Switched the Rust HTTP client dependency to native Windows TLS for local builds, removing the AWS-LC C build path from the active dependency graph.
- Validated the Rust CLI medium-term gates locally: dataset packs, source metadata, medium-term examples, standalone examples, focused CLI integration tests, and the full Rust test suite now pass with `CARGO_TARGET_DIR` outside OneDrive.
- Completed Track 11 long-term sustainability with maintenance checks, issue templates, contributor workflow, provenance and archival guidance, release process documentation, CI maintenance wiring, and an AIHW MyHospitals static dashboard prototype.
- Created `AGENTS.md` with initial guidelines for AI agent contributions.
- **AIHW MyHospitals API Integration:**
    - **MYH-ED-WAITS (ED Waiting Times):**
        - Explored MyHospitals API using Swagger definition.
        - Created `scripts/shared/aihw_api_fetcher.py` for metadata.
        - Selected `/flat-formatted-data-extract/MYH-ED-WAITS`.
        - Created repository structure under `datasets/aihw/myhospitals/`.
        - Developed and tested `datasets/aihw/myhospitals/scripts/fetch_aihw_myhospitals_data.py`, successfully fetching all ~41k records for `MYH-ED-WAITS` and saving to Parquet.
        - Populated documentation: `README.md` (overall MyHospitals), `docs/data_dictionary_ed_waits.md`, `docs/accessible_guide_ed_waits.md`.
        - Created `logs/aihw_myhospitals_session_log.md`.
    - **MYH-ADM (Admissions):**
        - Adapted `fetch_aihw_myhospitals_data.py` for `MYH-ADM`.
        - Tested data fetch for `MYH-ADM` (fetched 5k sample records, full dataset ~112k).
        - Created specific documentation: `docs/data_dictionary_admissions.md`, `docs/accessible_guide_admissions.md`.
        - Updated overall `datasets/aihw/myhospitals/README.md`.
    - **MYH-ES (Elective Surgery):**
        - Adapted `fetch_aihw_myhospitals_data.py` for `MYH-ES`.
        - Tested data fetch for `MYH-ES` (fetched 2k sample records, full dataset ~618k).
        - Created specific documentation: `docs/data_dictionary_elective_surgery.md`, `docs/accessible_guide_elective_surgery.md`.
        - Updated overall `datasets/aihw/myhospitals/README.md`.
    - **MYH-CANCER (Cancer):**
        - Adapted `fetch_aihw_myhospitals_data.py` for `MYH-CANCER`.
        - Tested data fetch for `MYH-CANCER` (successfully fetched all ~2.5k records).
        - Created specific documentation: `docs/data_dictionary_cancer.md`, `docs/accessible_guide_cancer.md`.
        - Updated overall `datasets/aihw/myhospitals/README.md`.
    - **MYH-LOS (Length of Stay):**
        - Adapted `fetch_aihw_myhospitals_data.py` for `MYH-LOS`.
        - Tested data fetch for `MYH-LOS` (fetched 2k sample records, full dataset ~517k).
        - Created specific documentation: `docs/data_dictionary_los.md`, `docs/accessible_guide_los.md`.
        - Updated overall `datasets/aihw/myhospitals/README.md`.
    - **MYH-HH (Hand Hygiene):**
        - Adapted `fetch_aihw_myhospitals_data.py` for `MYH-HH`.
        - Tested data fetch for `MYH-HH` (fetched 2k sample records, full dataset ~38k).
        - Created specific documentation: `docs/data_dictionary_hand_hygiene.md`, `docs/accessible_guide_hand_hygiene.md`.
        - Updated overall `datasets/aihw/myhospitals/README.md`.
    - Added a common flat-extract data dictionary note, local Parquet validation script, example query script, and repo-relative configurable fetch script.
- **ABS Dataset - QBIS (Business Indicators, Australia):**
    - Created directory structure under `datasets/abs/qbis_business_indicators/`.
    - Populated initial `README.md`, `docs/data_dictionary.md`, and `docs/accessible_guide.md` from templates.
    - Added `abs_api_fetcher.py` to `scripts/shared/` for common ABS API interactions (DSD fetching).
    - Updated `abs_dataset_session_log.md` with progress.
    - Updated `TODO.md` with specific tasks for QBIS data fetching and processing.
    - *Historical note: original live DSD and data fetching was blocked by network resolution issues for `api.abs.gov.au`; the current QBIS pack now has a CLI-backed wrapper and the remaining live DSD confirmation is tracked explicitly.*

### Changed
- Moved `abs_api_fetcher.py` (formerly `list_abs_datasets.py`) to `scripts/shared/` and updated its DSD fetching capabilities.
- Replaced stale ABS QBIS on-hold wording with dated wrapper and live-confirmation status.

## [2025-07-08] - Initial Setup
### Added
- Initial project philosophy, goals, and repository structure established.
- Core documentation templates (`dataset_readme_template.md`, `data_dictionary_template.md`, `accessible_guide_template.md`) created.
- Initial content for `README.md` (main), `CHANGELOG.md`, `ROADMAP.md`, `TODO.md` and `SESSION_LOG_TEMPLATE.md` written.
- Placeholders for `CONTRIBUTING.md` and `CODE_OF_CONDUCT.md` created.

## [2025-07-08] - Project Initiation
### Added
- Repository created.
- Basic placeholder files for `README.md`, `LICENSE`.

### Added - Track 12
- Opened and completed Conductor Track 12 for SOTA project hardening: Renovate automation, Astro 7/Starlight docs, Rust feature review, CLI completions/man-page, CI/security/release gates, parser benchmarks/fixtures.

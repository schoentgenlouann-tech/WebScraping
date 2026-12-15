# Publication Audit

- **Audit date:** 2026-11-20
- **Repository:** `schoentgenlouann-tech/WebScraping`
- **Baseline reviewed:** `main` at `12d94e5`
- **Scope:** Committed files and remediation changes in the working tree. Project code was not executed as part of the audit.

## Summary

No high-confidence secret values or personal data were found in the committed project files or accessible Git history. The local `.env` is ignored and is not tracked. The committed `.env.example` contains placeholders.

The repository changes now use read-only anonymous access and a separate server-side write key. The SQL migration has not been applied to the live Supabase project. Follow-up cleanup also removed non-SQL instructions from the schema and added an ignore rule for Streamlit secrets.

## Findings and recommended actions

### 1. Anonymous write access — addressed in repository; live migration required

The updated [`schema.sql`](./schema.sql#L14) revokes anonymous privileges and grants `SELECT` only. Its policy at [`schema.sql`](./schema.sql#L18) allows anonymous reads. CLI and Streamlit writes now use a separate `SUPABASE_WRITE_KEY`.

These changes do not alter the hosted database automatically. Apply the updated schema in Supabase SQL Editor and configure `SUPABASE_WRITE_KEY` in the local `.env` or server-side secret manager before scraping. Never commit or expose this key.

### 2. Non-SQL text in local `schema.sql` — resolved

The accidental setup instructions were removed from [`schema.sql`](./schema.sql); the file now contains SQL only.

### 3. Configuration example — resolved

The [`.env.example`](./.env.example) template has been restored with placeholders for the read and write keys. Replace placeholders only in the ignored local `.env`, never in the tracked example.

### 4. Ignore Streamlit secrets — resolved

The [`.gitignore`](./.gitignore#L6) excludes `.streamlit/secrets.toml` in addition to `.env`, `.venv`, Python bytecode, and common caches. No Streamlit secrets file was tracked.

## Checks that passed

- `.env` is ignored, not tracked in the current tree, and does not appear in accessible Git history.
- The `.env.example` contains placeholders, not actual credentials.
- A scan of committed text files found no known private-key or high-confidence token patterns.
- The README covers project purpose, data collection and persistence, user interaction, setup, learning, limitations, and external dependencies.
- Dependencies are declared in [`requirements.txt`](./requirements.txt).
- During the follow-up remediation, all six unit tests passed and Python syntax checks passed for the app and scraper.

## Additional consideration

A previously shared screenshot showed a Supabase publishable key. This key type is intended for public clients and is not a service-role secret. Until the updated schema is applied to the hosted project, the previous anonymous write policy may still be active. No key value is included in this report.

## Not verified

- The local `.env` contents were not inspected, so the exact credential type and value were not verified.
- The live Supabase project's current RLS policies and settings were not independently checked or changed.
- The local `.env` was not inspected; the presence or validity of `SUPABASE_WRITE_KEY` is unverified.
- No dependency-advisory scan was run during the original audit. Project tests were not run during that read-only audit; they were run separately to validate follow-up code changes.
- The repository alone cannot prove the provenance of code or independently confirm the statement that no external snippets were copied.

No credential values are recorded in this report.

## Follow-up validation — 2026-11-26

### Project actions completed

- Updated [`app.py`](./app.py) so dashboard write failures point users to the server-side write key and table policies, rather than the public publishable key.
- Added a unit test in [`tests/test_scraper.py`](./tests/test_scraper.py) confirming the read client uses the public `SUPABASE_KEY`, alongside the existing server-side write-key tests.
- Updated the audit, remediation, and open-work records to capture current validation results and outstanding actions.
- Ran a dependency advisory scan. Dependency upgrades were not applied because the configured package index did not offer all reported fixed releases.
- Exercised the live read and write paths: reads succeed; the one-record write attempt is rejected with HTTP 401. The hosted database migration and a successful write remain incomplete.

### Validation results

- All 7 unit tests pass; Python syntax checks and `pip check` pass.
- The live anonymous read connection succeeds.
- A live one-record scrape/save attempt still fails with HTTP 401 (`Invalid API key`). A successful hosted write has not been demonstrated.
- A dependency advisory scan of the installed environment reported 84 known vulnerability records across 12 packages. The configured package index did not offer all fixed releases reported by the scanner, so dependency remediation remains open.
- The live database migration remains unverified and must be applied in the Supabase project; repository changes alone do not update hosted policies.

No secrets were read, recorded, or included in this follow-up.

## Repeated audit — 2026-12-13

- **Baseline reviewed:** `main` at `19fc6f6e99e68708d45390c54bd03de1950d359a`, plus the unsaved audit-documentation changes
- **Scope:** Tracked project files and Git status for `books-to-supabase`
- **Project code:** Unit tests and syntax checks were run; no secrets or live credentials were printed or inspected

### Required publication checks repeated

| Check | Status | Evidence |
|---|---|---|
| Git status and tracked files | Pass | Only the project source, documentation, SQL, and tests are tracked. `.env` and `.venv` are ignored and remain untracked. |
| Secrets and sensitive data | Pass in repository | The tracked `.env.example` contains placeholders only. No credential values are included in audit evidence. |
| Missing or unsuitable ignore rules | Pass | `.env`, `.venv`, Python caches, pytest cache, bytecode, and Streamlit secrets are ignored. |
| Dependencies and setup instructions | Pass | `requirements.txt` declares dependencies; `README.md` and `SETUP_GUIDE.md` provide setup and run instructions. |
| README coverage | Pass | Purpose, collection, persistence, interaction, setup, learning, limitations, and external assistance are documented. |
| Unit and syntax validation | Pass | All 7 unit tests pass; application and scraper syntax compile successfully. |
| Live Supabase migration | Not verifiable here | Repository SQL is complete, but applying it requires authorized access to the hosted project. |
| Live write credentials | Not verifiable here | The recorded write attempt failed with HTTP 401 and remains disclosed in the open-work section of this file. |

### Finding classification

**Confirmed issues**

- The live database migration had not been applied.
- The live write credential had not been accepted in the recorded validation attempt.
- The project originally allowed broader anonymous database writes; repository SQL and application key separation have addressed this issue.

**Resolved repository issues**

- Anonymous database writes were removed from the SQL policy.
- Read and write Supabase clients were separated.
- Local environment and virtual-environment files were excluded with `.gitignore`.
- SQL is kept separate from setup instructions.
- Configuration examples use placeholders.
- Unit-test coverage was added for key separation and scraper behavior.

**Possible concern**

- A live Supabase project could differ from repository configuration. The repository cannot verify hosted RLS policies or credential validity without authorized access.

**Not verified**

- Secret validity or contents of the local `.env`
- Live Supabase RLS state
- Successful hosted write and dashboard display
- Dependency advisory remediation in an environment with every patched package available

This repeat audit does not prove that the live service is safe or functioning. It confirms only the repository and local validation evidence described above.

## Credential and secret publication check — 2026-12-15

- Reviewed the application source, configuration examples, ignore rules, tracked files, and accessible Git history for credential and secret publication risks.
- No hard-coded passwords, cryptographic keys, service-role credentials, private-key blocks, or high-confidence token patterns were found in tracked project files or accessible Git history.
- The local `.env` is ignored and remains untracked. Its contents were not added to the audit or documentation.
- [`.env.example`](./.env.example) contains placeholders only.
- Credential values are loaded from environment variables in [`scraper.py`](./scraper.py) and are not committed in source code.
- [`.gitignore`](./.gitignore) excludes `.env` and Streamlit secrets files.

## Remediation record

### Repository changes made

- Updated [`schema.sql`](./schema.sql) to revoke anonymous table privileges and grant anonymous users read access only.
- Split Supabase clients in [`scraper.py`](./scraper.py) and [`app.py`](./app.py): reads use `SUPABASE_KEY`; scraper and dashboard writes require a separate `SUPABASE_WRITE_KEY`.
- Added placeholder configuration for both keys in [`.env.example`](./.env.example). No actual credentials are included.
- Added `.streamlit/secrets.toml` to [`.gitignore`](./.gitignore).
- Updated [`README.md`](./README.md) with key requirements, migration instructions, and server-side handling warnings.
- Added tests confirming that writes require the separate server-side key.

### Validation performed

- All 7 unit tests pass.
- Python syntax checks pass for the application and scraper.
- `pip check` reports no broken requirements.
- The live anonymous read connection succeeds.
- Tracked configuration examples contain placeholders rather than actual credentials.
- No high-confidence secret or private-key pattern was found in the tracked text files reviewed.

### Remediation that could not be completed in this repository

The live hosted database is not changed by a Git commit or repository SQL file.

1. Replace `SUPABASE_WRITE_KEY` in the ignored local `.env` with a valid server-side key for the same Supabase project.
2. Apply [`schema.sql`](./schema.sql) in the Supabase SQL Editor.
3. Confirm the live table and row-level-security policies.
4. Restart Streamlit and rerun `python scraper.py --check-connection`.
5. Test **Scrape and save** and confirm the record appears in `public.books` and in the dashboard.

Do not share or commit credentials while completing these steps.

## Disclosure of open work

### Live Supabase writes

The most recent recorded one-book scrape/save attempt failed with HTTP 401 (`Invalid API key`). The configured `SUPABASE_WRITE_KEY` was not accepted. A successful live write has not been demonstrated.

### Live database migration

The updated SQL migration is present in this repository but has not been confirmed in the hosted Supabase project. The live table and policies remain unverified.

### End-to-end verification

The unit tests demonstrate key separation and scraper behavior, but they do not establish that the hosted write path works.

### Dependency advisories

A follow-up advisory scan on 2026-11-26 reported known vulnerability records in the installed environment. The configured package index did not provide every fixed release reported by the scanner, so dependency remediation requires a follow-up upgrade in an environment with access to those releases.

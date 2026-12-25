# Deployment preparation: Render and TiDB Cloud

The root `render.yaml` defines a free Render Docker web service for the API and a free Render static site for the frontend. Both explicitly use `tarunkumar-dev001/job-portal-campus-placement-internship-tracker` on `main`; only the frontend service sets `rootDir: frontend`. Blueprint configuration does not create or configure TiDB Cloud, upload the database TLS truststore secret file, or establish that an existing database is safe to migrate. Complete the checks below before connecting a production database. No external service has been changed by this repository preparation.

## Configuration names used by the application

### Backend

| Variable | Required | Purpose |
|---|---:|---|
| `SPRING_PROFILES_ACTIVE` | Yes | Must be exactly `prod`; the Docker entrypoint fails before Java starts if it is missing or different. |
| `PORT` | No | HTTP listener; defaults to `8080`, uses the platform-provided port when set. |
| `DB_URL` | Yes | TiDB Cloud MySQL JDBC URL, e.g. `jdbc:mysql://<TIDB_HOST>:4000/<DATABASE>?sslMode=VERIFY_IDENTITY&serverTimezone=UTC`. |
| `DB_USERNAME` | Yes | Dedicated least-privilege application database account. |
| `DB_PASSWORD` | Yes | Application database password. |
| `DB_SSL_TRUSTSTORE_PATH` | `prod` only | `/tmp/tidb-cloud-truststore.p12`; the Docker image sets this path after decoding the Render secret file. |
| `DB_SSL_TRUSTSTORE_PASSWORD` | `prod` only | Truststore password. Keep as a secret. |
| `JWT_SECRET` | Yes | Random high-entropy signing secret; provide independently of database credentials. |
| `JWT_EXPIRATION_MS` | No | Access-token lifetime; default is 900000 ms (15 minutes). |
| `CORS_ALLOWED_ORIGINS` | Yes | Comma-separated exact frontend origins, including scheme, with no trailing slash. |
| `RESUME_STORAGE_PATH` | Yes | Writable upload directory; local files are not persistent on Render Free. |
| `JPA_DDL_AUTO` | No | Defaults to `validate`; do not set production to `update` or `create`. |
| `MAILJET_API_KEY` | `prod` only | Mailjet API key; store as a secret. |
| `MAILJET_API_SECRET` | `prod` only | Mailjet API secret; store as a secret. |
| `MAIL_FROM_ADDRESS` | `prod` only | Sender address authorized in Mailjet. |
| `MAIL_FROM_NAME` | `prod` only | Display name for the sender. |
| `FRONTEND_VERIFICATION_URL` | `prod` only | HTTPS URL for the existing `/verify-email` page; the adapter appends the token query parameter. |
| `FRONTEND_PASSWORD_RESET_URL` | `prod` only | HTTPS URL for the existing `/reset-password` page; the adapter appends the token query parameter. |

Create Mailjet API credentials and authorize the sender address in Mailjet. Set `MAILJET_API_KEY` and `MAILJET_API_SECRET` as Render secrets; do not put them in source control or expose them in logs. Set `MAIL_FROM_ADDRESS`, `MAIL_FROM_NAME`, `FRONTEND_VERIFICATION_URL=https://<your-netlify-domain>/verify-email`, and `FRONTEND_PASSWORD_RESET_URL=https://<your-netlify-domain>/reset-password` to the chosen sender and frontend values. The application sends JSON to Mailjet's fixed HTTPS transactional-send endpoint using HTTP Basic Authentication, with redirects disabled and bounded connection/request timeouts. Verify sender/domain status and account sending limits in Mailjet before relying on delivery.

Verification/reset tokens are generated from 256 bits of secure randomness, SHA-256 hashed in storage, expire, and are consumed under a database lock. Raw values are included only in their email link. Delivery errors roll back the token-issuing transaction where applicable and return a generic 503 without logging provider details or returning a token. Non-success HTTP responses, rejected Mailjet message statuses, and transport failures are treated as delivery failures. Production startup fails fast when either Mailjet credential, sender setting, or HTTPS frontend URL setting is absent.

Authentication abuse limits use bounded, instance-local in-memory sliding windows: 10 login requests per normalized account per 15 minutes, 120 per socket peer per minute, and 5 verification/reset requests per normalized email per minute. The default 10,000-key budget is partitioned into hard, non-borrowable quotas: 6,000 account keys, 2,000 socket-peer IP keys, and 2,000 verification/reset email keys. Active keys are not evicted; if one category fills, new keys in that category receive the same generic HTTP 429 until entries expire, but that category cannot consume another category's reserved capacity. Keys are salted hashes, not raw email addresses or IPs. Expired entries are pruned periodically and when a category reaches capacity. State resets on restart and is not shared across instances; it is not distributed protection. Login IP attribution uses the servlet socket peer and ignores forwarded headers because this deployment has no explicit trusted-proxy configuration. Behind a reverse proxy, this may identify the proxy rather than the client; do not trust forwarding headers unless a trusted-proxy boundary is explicitly configured. Configure `app.security.rate-limit.*` properties to tune thresholds and capacity without changing API behavior.

### Local demo profile and seed data

The Maven `demo` profile and Spring `demo` profile are separate and both are required to run the demo application:

- `-Pdemo` activates the Maven profile in `pom.xml`. It adds H2 with runtime scope; without this Maven profile, H2 is only a test dependency and is not available on the normal application runtime classpath.
- `SPRING_PROFILES_ACTIVE=demo` activates Spring's demo configuration, including `application-demo.properties`, the datasource safety guard, and the demo seed runner. This does not activate Maven's profile.

For a local seeded demo, first configure `APP_DEMO_SEED_ENABLED=true` and a private, demo-only `DEMO_PASSWORD` in the ignored local `.env` file or process environment. The `.env.example` default leaves seeding disabled. Do not put a real password in source control, and do not reuse any production credential.

From the repository root in PowerShell, start the app with both profiles enabled:

```powershell
$env:SPRING_PROFILES_ACTIVE = 'demo'
$env:APP_DEMO_SEED_ENABLED = 'true'
.\mvnw.cmd -Pdemo spring-boot:run
```

To build and run the executable JAR instead, activate the Maven profile for packaging as well. The Spring profile and seed settings must also be present when the JAR runs; run it from the repository root if it reads the local `.env` file:

```powershell
$env:SPRING_PROFILES_ACTIVE = 'demo'
$env:APP_DEMO_SEED_ENABLED = 'true'
.\mvnw.cmd -Pdemo -DskipTests package
java -jar .\target\demo-0.0.1-SNAPSHOT.jar
```

The demo guard permits seeding only with the approved in-memory H2 datasource and rejects combining the demo profile with `prod`. **Never activate the Spring `demo` profile, Maven `-Pdemo` profile, or demo seeding in production.** Demo records and credentials are synthetic and local-demo-only; they must never be copied into a production database.

### Frontend

| Variable | Required | Purpose |
|---|---:|---|
| `VITE_API_BASE_URL` | Yes | Full API base URL, e.g. `https://<render-api-service>.onrender.com/api`. |

Vite embeds this value at build time. Configure it before the Render static-site build; changing it afterward requires a new build.

## Safe prerequisites

1. Obtain the actual Flyway history and schema for any existing database. Compare every applied version, script name, checksum, and success state with the exact source release. Do not infer deployed state from the current worktree alone.
2. In an authorized read-only session, inspect history:

   ```sql
   SELECT installed_rank, version, description, type, script, checksum,
          installed_on, success
   FROM flyway_schema_history
   ORDER BY installed_rank;
   ```

3. Check `success=1` for every applied migration. Compare each version and checksum with Flyway `info`/`validate` output from the exact release that originally ran; use Git (when available) to inspect those historical migration files. Compare actual tables, columns, indexes, constraints, and foreign keys with the scripts and entity mappings. Save the results before planning a change.
4. Take a verified backup and restore it to a disposable database before testing an upgrade. Never run these checks against production.
5. Resolve any checksum/schema differences with an explicit forward-only migration reviewed against the restored database. Do not run `flyway repair` merely to make validation pass.
6. Test a fresh install and upgrade on an isolated MySQL-compatible database before connecting TiDB Cloud.

The Phase 8 MySQL suite uses only a separate temporary MySQL data directory and newly generated test credentials; it does not connect to the installed `MySQL80` service. When Docker is available, the following is an alternative disposable setup (do not reuse production credentials):

```powershell
$testPassword = [Guid]::NewGuid().ToString('N')
docker run -d --rm --name careerconnect-mysql-phase8 `
  -e MYSQL_ROOT_PASSWORD=$testPassword `
  -e MYSQL_DATABASE=careerconnect_phase8 `
  -p 127.0.0.1:33306:3306 mysql:8.0
```

In the same PowerShell session, wait until the disposable container accepts connections, then set only disposable test settings and run the app (do not activate the `prod` profile for this local test):

```powershell
$env:DB_URL = 'jdbc:mysql://127.0.0.1:33306/careerconnect_phase8?serverTimezone=UTC'
$env:DB_USERNAME = 'root'
$env:DB_PASSWORD = $testPassword
$env:JWT_SECRET = [Guid]::NewGuid().ToString('N') + [Guid]::NewGuid().ToString('N')
$env:CORS_ALLOWED_ORIGINS = 'http://localhost:5173'
$env:RESUME_STORAGE_PATH = Join-Path $env:TEMP 'careerconnect-phase8-resumes'
$env:JPA_DDL_AUTO = 'validate'
.\mvnw.cmd spring-boot:run
```

Flyway then applies migrations and Hibernate validates mappings. Stop the app and dispose of the container with `docker stop careerconnect-mysql-phase8`. Never substitute a production URL or credentials. Docker was unavailable during Phase 8; instead, the test suite ran against an independently initialized temporary MySQL 8.0.41 data directory, with two fresh schemas and a generated test-only credential. The installed MySQL80 service was not used. To rerun the opt-in suite, configure both URLs as `jdbc:mysql://127.0.0.1:<high-port>/careerconnect_phase8_fresh?serverTimezone=UTC` and `jdbc:mysql://127.0.0.1:<same-high-port>/careerconnect_phase8_upgrade?serverTimezone=UTC`, set `MYSQL_TEST_USERNAME` and `MYSQL_TEST_PASSWORD` to credentials created solely for that disposable server, and explicitly set `MYSQL_TEST_CONFIRM_DISPOSABLE=true`. The schemas must already exist and be empty. Before any Flyway operation the test validates both URLs, requires the two fixed database names on the same loopback port in the high-port range, rejects inherited Spring datasource/Flyway overrides, and performs read-only checks that both selected schemas contain no tables. Missing or unsafe configuration skips the test class; a connection or schema preflight failure aborts before migration. Loopback and an empty schema do not prove the server is disposable: use a temporary local MySQL data directory, never a tunnel or shared/production server, and independently verify the server and test-only grants. Run `.\mvnw.cmd "-Dtest=MySqlCompatibilityIntegrationTests" test` only after that verification.

## TLS truststore for TiDB Cloud

Download the CA certificate from the TiDB Cloud console and create and verify a PKCS#12 truststore locally. Keep both the certificate and truststore outside the repository. Base64-encode the verified truststore locally, then add it to the Render backend service under **Environment → Secret Files**:

- Filename: `tidb-cloud-truststore.p12.b64`
- Contents: Base64 text of the PKCS#12 truststore

The Render Docker service exposes this file at `/etc/secrets/tidb-cloud-truststore.p12.b64`. The Docker entrypoint decodes it at startup to `/tmp/tidb-cloud-truststore.p12`, using restrictive file permissions, and exits without starting Java if decoding fails. The application user is in group `1000` to read Render's secret file. The image sets `DB_SSL_TRUSTSTORE_PATH=/tmp/tidb-cloud-truststore.p12`; set `DB_SSL_TRUSTSTORE_PASSWORD` separately as a Render secret. Never put the password, CA certificate, truststore, or Base64 content in Git or the Docker image.

The `prod` profile configures Connector/J with `sslMode=VERIFY_IDENTITY`, the PKCS#12 truststore, and certificate hostname verification. Keep this setting enabled and ensure the JDBC URL hostname matches the database certificate.

## Render backend

The `careerconnect-job-portal-api` service in `render.yaml` uses the repository root and Render's Docker runtime. Its health check is `/api/health`, and it sets `SPRING_PROFILES_ACTIVE=prod` and `JPA_DDL_AUTO=validate`. The Blueprint prompts for database, email, CORS, and frontend URL settings; enter their values in Render, not in source control.

- The Dockerfile build runs `mvn -B -DskipTests package`; keep its entrypoint as-is.
- Render Free web services sleep when idle and have an ephemeral filesystem. The Blueprint stores resumes under `/tmp/careerconnect-resumes`; uploaded files can be lost when the service restarts, redeploys, or spins down. This free setup is for testing/demo use, not reliable production storage.
- Add the Render Secret File `tidb-cloud-truststore.p12.b64` to the API service. Its contents must be the Base64 encoding of the verified PKCS#12 truststore; never commit or share the contents. The Docker entrypoint decodes it at startup.
- The Render API service still needs a reachable TiDB Cloud database and the production secrets described above.
- Configure `CORS_ALLOWED_ORIGINS` to the exact Render frontend origin, including `https://` and no trailing slash.

The health endpoint runs `SELECT 1`; it returns success only when the database is reachable. Flyway runs on startup and Hibernate validates the schema.

The Dockerfile pins Java 21 runtime/build images and runs the service as a non-root user. Render image build, secret-file readability, and database TLS must be tested before deployment.

## V6 production migration readiness gate

This is an operator procedure, not authorization to migrate. Do not start or restart the Render application during preflight: Flyway is enabled in the base configuration as well as `prod`, and startup may apply pending migrations. The entrypoint requires `SPRING_PROFILES_ACTIVE=prod` before Java can start.

### Required configuration names

Configure these names in the Render backend environment without copying their values into tickets, chat, source control, or logs:

- `SPRING_PROFILES_ACTIVE` (must be exactly `prod`)
- `DB_URL`, `DB_USERNAME`, `DB_PASSWORD`
- `DB_SSL_TRUSTSTORE_PASSWORD`
- `JWT_SECRET`, `CORS_ALLOWED_ORIGINS`, `RESUME_STORAGE_PATH`
- `MAILJET_API_KEY`, `MAILJET_API_SECRET`, `MAIL_FROM_ADDRESS`, `MAIL_FROM_NAME`
- `FRONTEND_VERIFICATION_URL`, `FRONTEND_PASSWORD_RESET_URL`

`DB_SSL_TRUSTSTORE_PATH` must remain `/tmp/tidb-cloud-truststore.p12`; the Docker image supplies this value. Render must also provide the existing secret file `tidb-cloud-truststore.p12.b64` (this is a secret file, not an environment-variable name). `PORT`, `JWT_EXPIRATION_MS`, and `JPA_DDL_AUTO` are optional; retain schema validation and do not configure schema creation or update. Do not substitute compatibility-test credentials or endpoints.

### Read-only production identity and history checks

1. In TiDB Cloud Console, independently verify the production instance name/ID, region, branch, and database against the approved production inventory. The test and production instances may share a gateway hostname; hostname, resolved IP, and TLS hostname verification do not by themselves identify the cluster. Confirm the production-specific account and endpoint from the console. Do not use the application startup or a Flyway migration command for this check.
2. Use an authorized read-only database account and a TLS-verified SQL client configured for the confirmed production endpoint. Run only these `SELECT` statements; do not use application credentials if they have write privileges:

   ```sql
   SELECT VERSION() AS server_version, DATABASE() AS selected_database;

   SELECT COUNT(*) AS history_table_count
   FROM information_schema.tables
   WHERE table_schema = DATABASE()
     AND table_name = 'flyway_schema_history';
   ```

3. Only if the history-table count is one, inspect its records:

   ```sql
   SELECT installed_rank, version, description, type, script, checksum, success
   FROM flyway_schema_history
   ORDER BY installed_rank;
   ```

   Confirm V1 through V5 are each present and successful, their script names and checksums match the exact release that was applied, and V6 is absent. Compare checksums with a trusted Flyway report or release artifact for that exact source revision. If the table is absent, any version is failed/missing, checksums differ, or the release baseline cannot be established, stop; do not baseline, repair, or start the application.
4. Verify the expected pre-V6 schema and estimate the planned reauthentication impact using read-only queries:

   ```sql
   SELECT column_name, column_type, is_nullable
   FROM information_schema.columns
   WHERE table_schema = DATABASE()
     AND table_name = 'refresh_tokens'
   ORDER BY ordinal_position;

   SELECT index_name, column_name, non_unique
   FROM information_schema.statistics
   WHERE table_schema = DATABASE()
     AND table_name = 'refresh_tokens'
   ORDER BY index_name, seq_in_index;

   SELECT COUNT(*) AS currently_unrevoked_refresh_tokens
   FROM refresh_tokens
   WHERE revoked_at IS NULL;
   ```

   Confirm the table and columns match the V5 release and that no undocumented schema drift exists. Before V6, the unrevoked-row count is an estimate of rows the migration will revoke because the newly added `session_id` will be null for existing rows. Record the count and expected impact without exporting account or token data.
5. Save the verified instance/database identity, history/checksum comparison, schema findings, and row-count estimate in the approved change record. If read-only access cannot establish all of these, the deployment gate remains blocked.

### V6 change, backup, monitoring, and recovery

- Take a verified, restorable backup immediately before the maintenance window. Restore it to an isolated disposable database and rehearse the V1–V5-to-V6 upgrade there; validate the backup and recovery procedure before production approval.
- V6 adds nullable `refresh_tokens.session_id VARCHAR(36)`, sets `revoked_at` on every existing row whose session ID and revocation timestamp are null, then creates `idx_refresh_tokens_session_id`. It does not delete refresh-token rows. Existing unrevoked refresh sessions are intentionally invalidated, so affected users must sign in again. Stop/drain old application instances before migration so they cannot create legacy sessionless tokens during rollout.
- During the approved rollout, allow one controlled new application startup to apply V6; keep traffic gated until Flyway reports V6 success and Hibernate schema validation succeeds. Verify the V6 history row, column definition/nullability, index, application health, and that no unrevoked row remains with a null session ID. Check startup/Flyway logs for errors without exposing secrets or personal data.
- TiDB DDL commits independently and cannot be rolled back as one transaction. If startup fails during V6, stop the rollout and prevent automatic restart/retry. Preserve logs and the backup; use read-only inspection to determine whether the column, data update, index, and Flyway history entry were applied. Do not run `flyway repair`, rerun the migration, or restore a backup until the partial state and coordinated application/data recovery plan have been reviewed by the database owner. Any recovery must account for refresh tokens that may become active again if old data is restored.

### Required confirmations before deployment

- The correct production TiDB instance, database, production-specific account, endpoint, and TLS verification have been independently confirmed.
- Render has the required variable names above, `SPRING_PROFILES_ACTIVE` is exactly `prod`, the Dockerfile entrypoint is not overridden, and the truststore secret file is available. Do not expose or paste secret values as evidence.
- Production Flyway history is a verified successful V1–V5 baseline with matching checksums; V6 is not already applied; the schema matches V5.
- The backup restore and isolated upgrade rehearsal passed; expected reauthentication impact and migration duration have been reviewed.
- The migration window, traffic/instance sequencing, monitoring owner, and partial-failure recovery decision are approved.

Do not proceed if any confirmation is missing. This runbook and the disposable TiDB v8.5.3 test results do not prove production database state or authorize a production migration.

## Render frontend

- The `careerconnect-job-portal-frontend` static site in `render.yaml` uses `frontend` as its root, runs `npm ci && npm run build`, and publishes `dist`.
- The Blueprint adds a catch-all rewrite to `/index.html` for React Router and basic security response headers.
- Set `VITE_API_BASE_URL` to the deployed API origin plus `/api`, for example `https://<render-api-service>.onrender.com/api`.
- Set `CORS_ALLOWED_ORIGINS` on the API to the exact frontend origin, for example `https://<render-frontend-service>.onrender.com`. If using a custom domain, update CORS and both email URLs to that domain and rebuild the frontend if the API URL changes.

## Migration and deployment order

1. Review/backup the database and establish the Flyway version/checksum baseline.
2. Create a least-privilege TiDB Cloud application user; download the CA and validate TLS in a disposable test.
3. Configure the Render backend secret/environment variables and add the TLS truststore Secret File. The free Blueprint stores resumes on ephemeral local storage; do not use it for real user data that must persist. Do not point the service at an existing database until the migration plan is approved.
4. Apply migrations to a fresh/disposable database first, then review the upgrade path. On production, take a backup and run the reviewed forward migration during an approved maintenance window.
5. Deploy the backend and verify `/api/health`, migration history, and application logs contain no secrets.
6. Deploy the Render Blueprint, add the API Secret File, set the exact API/frontend URLs and CORS origin, and verify login/role workflows using synthetic test accounts.

## Post-deployment smoke checks

- `GET https://<render-service>.onrender.com/api/health` returns `200` and `{"status":"UP"}`.
- Browser network requests target the configured API origin; CORS allows only the intended Render frontend origin.
- Test login, refresh rotation, logout, disabled-account rejection, and one workflow for each role with synthetic accounts.
- Verify synthetic resume upload/download ownership and TLS certificate verification. Do not store real resumes on this free deployment: uploaded files may disappear after restart, redeploy, or spin-down.
- Confirm Flyway schema history and inspect logs for credentials, JWTs, refresh/reset/verification tokens, and personal data.

## Not yet production-ready

- A disposable MySQL 8.0.41 instance was created with a temporary data directory, fresh schemas, and newly generated test credentials. The Phase 8 suite passed fresh V1–V5 migration, schema validation, synthetic V2-to-V5 upgrade, auth/workflow persistence, unique/FK constraints, and concurrent duplicate registration/offer tests. The instance and credentials were discarded. Docker's daemon is unavailable.
- The original deployed database history/schema and any persistent database status are unknown. Synthetic upgrade schemas cannot establish compatibility with a previously deployed checksum; the actual production history must be reviewed safely before an upgrade.
- Mailjet HTTPS delivery is implemented but has only been verified with mock HTTP responses; the project owner must provision API credentials and authorize the sender before use.
- `AuthContext` persists bearer and refresh tokens in `localStorage`; this exposes tokens to successful same-origin script injection. An HttpOnly-cookie design requires deliberate CSRF/CORS changes and has not been implemented.
- - The new Render Blueprint has not been deployed. The currently visible Render services are linked to the separate `tarunkumar-dev001/Campus-Placement-System` repository; leave them untouched when creating services for this repository. Render/TiDB Cloud connectivity, TLS truststore handling, free-tier sleep behavior, and the health check must be verified after the user configures provider resources.
- Render Free resume uploads are ephemeral and can be lost. Do not use this setup for real student or recruiter data that must persist.
- The `prod` Spring profile intentionally fails startup until Mailjet credentials, sender, and HTTPS frontend URL configuration is supplied.
- Local non-`prod` startup has no default email sender. Requests for an existing account fail explicitly with a generic 503 unless an email sink is supplied (the isolated E2E profile supplies a synthetic test mailbox).

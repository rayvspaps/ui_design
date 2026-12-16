# Data and File Server Integration Design

## 1. Purpose

The remake must continue using approved data from the existing native-PHP system while introducing new portal-managed content and master settings. The integration should protect the legacy database from accidental schema or data changes and should provide a controlled path to existing shared images/documents.

This document is a target design. The actual database engine, schema, file protocol and server topology have not yet been supplied; those must be confirmed in Week 1 before writing environment-specific configuration or migrations.

## 2. Recommended connection model

```mermaid
flowchart TB
    LARAVEL[Laravel 13 application]
    LARAVEL --> LEGACY[Connection: legacy<br/>read-only DB user]
    LARAVEL --> APP[Connection: app<br/>writable app-owned DB/schema]
    LARAVEL --> STORAGE[Storage disk: department_files]
    LEGACY --> LEGACYDB[(Existing legacy database)]
    APP --> APPDB[(New portal data / master settings)]
    STORAGE --> FS[(Existing file server<br/>SFTP or mounted SMB/NFS)]
```

### Existing database

- Treat legacy tables as read-only by default.
- Create a dedicated least-privilege account restricted to required schemas/tables and `SELECT` operations where the database supports that level of privilege.
- Use an isolated development copy or sanitized snapshot. Do not point local tests at production.
- Put legacy table/column knowledge inside a dedicated adapter/query layer, not throughout controllers and Vue components.
- Confirm table ownership, stable primary keys, relationships, collation, date/time formats, views, triggers and stored procedures before mapping models.
- Verify the account cannot insert, update, delete, drop or alter legacy objects.

### Application-owned data

Preferred: a separate database or schema controlled by the remake. This keeps migrations and writes isolated from the old system.

Fallback: if only one database is permitted, use a clearly namespaced table prefix such as `portal_` and a separate application migration connection. Migrations must only create/update approved portal-owned tables. A migration review is mandatory before merge and deployment.

Laravel supports multiple named database connections, and a migration can specify a non-default connection. Use this capability to isolate app-owned migrations from the legacy connection. Official references: <https://laravel.com/php/docs/13.x/database> and <https://laravel.com/php/docs/13.x/migrations>.

## 3. Candidate application-owned tables

These are proposed logical entities, not a final schema. Reuse existing legacy records when they are the system of record; avoid duplicating member data unnecessarily.

| Table / entity | Purpose | Ownership guidance |
|---|---|---|
| `portal_settings` | Theme colors, logo references, brand tokens, section visibility/order, supported global options | New app-owned |
| `portal_department_profiles` | Department name, description and approved home-page profile content | New app-owned unless an authoritative legacy record exists |
| `portal_processes` | Process title, summary, image reference, publication/order fields | New app-owned if editors need to manage process content |
| `portal_process_steps` | Step sequence, type, description, role label, decision/next-step mapping, attachment references | New app-owned |
| `portal_system_catalog` | System name, description, type (external/embedded), URL, status, display order, allowed domain key | New app-owned |
| `portal_events` | Department events, event dates, summaries, image reference, published state | New app-owned if not already managed elsewhere |
| `portal_home_sections` | Health & Wealth, Random Facts and configurable Home section metadata/content | New app-owned |
| `portal_jihan_jinku_sections` | Motto, objectives and page sections | New app-owned |
| `portal_activity_posts` | Activity title, date, description, order and gallery relationship | New app-owned |
| `portal_media_files` | Storage disk/key, original name, MIME type, size, checksum, alt text, privacy and uploader | New app-owned |
| `portal_audit_logs` | Who changed what, when and relevant record identifier | New app-owned |
| Roles/permissions | Admin access to master settings and module CRUD | Reuse existing identity/role source if sufficient; otherwise add app-owned RBAC carefully |

Members, birthdays, hierarchy and contact details may already exist in the legacy database. Confirm the authoritative source before creating duplicate tables. Store references to legacy IDs where needed. If the app and legacy data are on separate physical databases, do not assume cross-database foreign keys are available; enforce references in the integration/service layer.

## 4. Example environment variables

Use placeholders in `.env.example`; real credentials belong in the approved secret manager or protected environment configuration.

```dotenv
# Application database: writable
DB_CONNECTION=<driver>
DB_HOST=<app-db-host>
DB_PORT=<port>
DB_DATABASE=<app-db-name>
DB_USERNAME=<app-db-user>
DB_PASSWORD=<secret>

# Legacy database: read-only
LEGACY_DB_CONNECTION=<driver>
LEGACY_DB_HOST=<legacy-db-host>
LEGACY_DB_PORT=<port>
LEGACY_DB_DATABASE=<legacy-db-name>
LEGACY_DB_USERNAME=<legacy-readonly-user>
LEGACY_DB_PASSWORD=<secret>
```

The exact Laravel `config/database.php` connection block depends on the database engine. Confirm whether the legacy source is MySQL/MariaDB, SQL Server, PostgreSQL or another supported driver before writing configuration.

## 5. Data access and model strategy

1. Inventory schema and export a schema-only copy.
2. Produce a data dictionary with table, column, type, nullability, key, meaning, sample/quality notes and access owner.
3. Build a source-to-target mapping for each portal page and API response.
4. Use Eloquent models for stable, well-understood table mappings. Use Query Builder/adapter classes for complex or irregular legacy queries.
5. Keep legacy query code in `app/Services/Legacy/` or a similarly isolated integration boundary.
6. Return API Resources/DTOs from Laravel; never expose raw table names or direct database credentials to the SPA.
7. Add pagination and indexed filters for larger lists.
8. Compare selected records with the legacy application during integration/UAT.

## 6. File-server connection model

The actual file protocol must be identified before implementation.

### Option A: SFTP

Configure a Laravel filesystem disk backed by SFTP, use a dedicated service account, restrict it to approved directories, and keep credentials in environment secrets. Test list/read/upload/delete separately; only implement the operations approved by the file owner.

### Option B: SMB/NFS shared folder

Mount the approved share on the application host through the operating system using a dedicated service account and least-privilege permissions. Configure a Laravel local filesystem disk whose root points to the mounted directory. Do not expose mount credentials or UNC paths to browser clients.

### File metadata

Store only the metadata required by the app, for example:

- opaque media ID and storage disk/key;
- original display name (escaped on output);
- MIME type and byte size;
- checksum where useful;
- alt text/caption and display order;
- public/private classification and related content record;
- uploaded-by user and timestamps.

### File safety controls

- Allowlist file extensions and inspect MIME type; do not rely on browser-provided MIME values alone.
- Set a maximum file size and image dimension limit.
- Generate unique server-side filenames/keys; never trust the supplied path or filename as a storage path.
- Keep private media behind an authorization-checked Laravel route or expiring signed URL.
- Do not return raw server paths to the Vue app.
- Add malware scanning if required by the organization's security policy.
- Test denied access, missing files, large files, invalid extensions and interrupted transfers.

## 7. Authentication, permissions and audit

- Use the organization's existing user identity source if it is suitable; do not create a second user account system without a requirement.
- Use Laravel Sanctum's first-party SPA session/cookie flow when the SPA and API share the same top-level domain.
- Require an explicit administrator permission for Master Settings and each CRUD group.
- Read-only users should receive only records and fields they are allowed to view.
- Audit changes to theme, page content, process flows, system catalogue, media metadata and access configuration.
- Do not let content administrators edit database credentials, arbitrary storage roots, unrestricted HTML/JavaScript or unrestricted iframe origins.

Official Sanctum SPA guidance: <https://laravel.com/php/docs/13.x/sanctum>.

## 8. Connection and migration test checklist

- [ ] App database connection succeeds using a non-production account.
- [ ] Legacy connection succeeds from the application host using a read-only account.
- [ ] A legacy `SELECT` test returns an expected sample record.
- [ ] Legacy write attempts are denied at the database permission layer.
- [ ] `php artisan migrate:status` is checked against the application connection only.
- [ ] A test migration creates only approved portal-owned tables.
- [ ] Migration rollback is tested in a disposable application database.
- [ ] Legacy data mapping is verified against a sanitized reference dataset.
- [ ] File server can list/read approved test media from the application host.
- [ ] Upload/delete operations are tested only if approved by the file owner.
- [ ] Unauthorized file requests fail without revealing storage paths.
- [ ] Credentials are absent from Git history, logs, screenshots and test artifacts.

## 9. Decisions still required

- Actual legacy DB engine, version, schema and source-of-truth tables.
- Whether a separate application database/schema is permitted.
- File server protocol, root path, read/write permissions and account provisioning process.
- Whether media in the legacy file server can be referenced in place or must be copied/migrated.
- Retention, backup, privacy and audit requirements.

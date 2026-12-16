# Department Information Portal (System Remake)

A redevelopment of the existing native-PHP department information portal using Laravel 13, PHP 8.5, a Vue 3 Single-Page Application (SPA), and Vuetify 4.

> **Project status:** Planning / foundation setup  
> **Target delivery window:** 6 weeks (30 working days, Monday to Friday)  
> **Legacy application:** Existing native-PHP system (source code and schema review required before implementation)

## 1. Purpose

Rebuild the existing department portal with a maintainable MVC backend and a configurable Vue SPA. Content and supported settings should be managed by authorized users through the Master Settings area instead of requiring developers to edit source code for routine updates.

## 2. Main modules

- **Home:** Department name and description; process list with associated images; today's celebrants; upcoming-birthday calendar; current and past department events; Health & Wealth; and Random Facts.
- **Organizational Hierarchy:** Department head, reporting structure, positions and team members.
- **Process Flow:** Workflow for each department process, including ordered steps, decisions and related images/documents.
- **Systems:** Directory of available systems, with secure external links and approved in-page/embedded systems.
- **Contacts:** Team-member contact information subject to approved visibility rules.
- **Jihan Jinku:** Company motto, objectives and activity list/gallery with associated photos.
- **Master Settings:** Admin-only content management, theme/branding settings, section visibility/order and supported portal configuration.

## 3. Technology direction

| Layer | Target |
|---|---|
| Backend | Laravel 13, MVC + service layer |
| Runtime | PHP 8.5 production baseline |
| Frontend | Vue 3 + TypeScript + Vue Router |
| UI | Vuetify 4 |
| Build tooling | Vite, Node.js LTS compatible with the selected Vite release |
| API | Versioned Laravel REST API |
| SPA authentication | Laravel Sanctum, first-party cookie/session mode |
| Database | Existing database through a separate read-only connection; new portal data in a separate application database/schema where possible |
| Files | Existing file server via SFTP or approved mounted SMB/NFS share behind Laravel Storage |
| Repositories | Development repository for source; deployment repository for deployment configuration and release references |

Pin exact patch versions in `composer.lock` and the frontend lockfile after the Week 2 setup. Do not automatically adopt a new major release during the project.

## 4. Repositories and branches

### Development repository

Owns Laravel source, Vue source, tests, migrations for application-owned tables, API contracts and developer documentation.

Suggested branches:

- `main`: production-ready, protected branch.
- `develop`: integration branch.
- `feature/<ticket>-<short-name>`: feature work.
- `release/<version>`: release stabilization.
- `hotfix/<ticket>-<short-name>`: urgent production corrections.

### Deployment repository

Owns deployment manifests/configuration, environment templates, web-server/proxy configuration, deployment and rollback scripts, CI/CD workflow configuration where appropriate, and the application release tag/immutable artifact reference. It should **not** contain a separately maintained copy of the application source code.

### Merge rule

A feature is not merged until required backend tests, frontend lint/typecheck/build, applicable integration tests, review approval and migration review pass. Promote a tagged build through development/test, staging, then production.

## 5. Project structure

```text
department-portal/
├── app/
│   ├── Http/
│   │   ├── Controllers/Api/V1/
│   │   ├── Middleware/
│   │   ├── Requests/
│   │   └── Resources/
│   ├── Models/
│   ├── Policies/
│   └── Services/
│       ├── Legacy/
│       ├── Files/
│       ├── Content/
│       └── Theme/
├── bootstrap/
├── config/
├── database/
│   ├── migrations/          # Application-owned tables only
│   ├── seeders/
│   └── factories/
├── resources/
│   ├── js/
│   │   ├── components/
│   │   ├── layouts/
│   │   ├── pages/
│   │   │   ├── Home/
│   │   │   ├── Organization/
│   │   │   ├── ProcessFlows/
│   │   │   ├── Systems/
│   │   │   ├── Contacts/
│   │   │   ├── JihanJinku/
│   │   │   └── Admin/
│   │   ├── router/
│   │   ├── stores/
│   │   ├── composables/
│   │   ├── types/
│   │   └── plugins/
│   └── css/
├── routes/
│   ├── api.php
│   └── web.php
├── tests/
│   ├── Feature/
│   ├── Unit/
│   └── Browser/             # If browser E2E tooling is adopted
├── docs/
│   ├── SYSTEM-FLOW.md
│   └── DATA-AND-FILE-SERVER-INTEGRATION.md
├── .env.example
├── composer.json
├── package.json
└── README.md
```

Keep controllers thin: controllers receive requests and call services; Form Requests validate; policies authorize; services contain use-case/business logic; Eloquent models represent data; API Resources shape responses. Avoid adding a repository abstraction for every model unless the legacy integration or testing complexity justifies it.

## 6. Getting started (foundation stage)

### Prerequisites

- PHP 8.5 with the extensions required by Laravel 13.
- Composer compatible with the selected Laravel release.
- Node.js LTS and npm/pnpm version compatible with the pinned Vite/Vuetify packages.
- Access to the application development database.
- Approved, read-only access to a sanitized development copy of the legacy database.
- Approved file-server test account and network route.

### Setup

1. Clone the development repository.
2. Install backend and frontend dependencies.
3. Copy `.env.example` to `.env` and populate local-only credentials.
4. Generate the Laravel application key.
5. Configure the application database and the separate legacy database connection.
6. Configure the file-server disk or approved mounted share.
7. Run migrations **only against the application-owned database/schema**.
8. Seed development-only reference data.
9. Start the Laravel server and Vite development server.

Example commands (adapt to the approved package manager and actual environment):

```bash
composer install
npm install
cp .env.example .env
php artisan key:generate
php artisan migrate --database=<application-connection>
php artisan db:seed
php artisan serve
npm run dev
```

Do not run `migrate`, `migrate:fresh`, `db:wipe`, schema restore or write scripts against the legacy database. Confirm the migration connection before running any database command.

## 7. Environment configuration

Use `.env.example` with placeholders only. Never commit real passwords, tokens, private keys or production connection strings.

```dotenv
APP_NAME="Department Portal"
APP_ENV=local
APP_DEBUG=true
APP_URL=http://localhost

# Application-owned database (writable)
DB_CONNECTION=<driver>
DB_HOST=<application-db-host>
DB_PORT=<port>
DB_DATABASE=<application-db-name>
DB_USERNAME=<application-db-user>
DB_PASSWORD=<local-secret>

# Existing legacy database (read-only account)
LEGACY_DB_CONNECTION=<driver>
LEGACY_DB_HOST=<legacy-db-host>
LEGACY_DB_PORT=<port>
LEGACY_DB_DATABASE=<legacy-db-name>
LEGACY_DB_USERNAME=<legacy-read-only-user>
LEGACY_DB_PASSWORD=<local-secret>

# File server: SFTP OR approved OS-mounted SMB/NFS path
FILESYSTEM_DISK=department_files
FILE_SERVER_ROOT=<mounted-share-path-if-used>
FILE_SERVER_HOST=<sftp-host-if-used>
FILE_SERVER_USERNAME=<service-account>
FILE_SERVER_PASSWORD=<local-secret>
```

The database driver, ports, server hostnames, file protocol and folder roots are placeholders until the Week 1 infrastructure audit confirms them.

## 8. Database and file-server safety rules

- Treat the existing database as a source of truth until table ownership and write requirements are explicitly approved.
- Use a read-only database user for legacy data access wherever possible.
- Prefer a separate application database/schema for new content, master settings, media metadata and audit records.
- If a separate database is not possible, use a dedicated table prefix such as `portal_` and an application-specific migration connection. Never let application migrations alter legacy tables.
- If legacy and application data live in separate databases, do not assume cross-database foreign keys will be enforced. Store stable legacy identifiers and map them in an integration/service layer.
- Do not use a production database as the development database. Use a sanitized snapshot or approved test data.
- Access shared files through Laravel's Storage abstraction. For SMB/NFS, mount the share on the app host with least privilege; for SFTP, use a dedicated service account.
- Store file metadata and an opaque storage key/path in the application database. Do not accept arbitrary server paths from a browser.
- Validate file size, MIME type and extension; generate collision-resistant filenames; authorize private file delivery.

See [Data and File Server Integration](docs/DATA-AND-FILE-SERVER-INTEGRATION.md).

## 9. Testing and quality gates

- Backend: unit tests for services and feature tests for API validation, authentication, authorization and persistence.
- Database: test application migrations and queries against a disposable test database; verify legacy reads using a safe test account; prove writes to the legacy connection are denied.
- Files: test against a local fake/test disk, then perform a controlled integration test with the approved server account.
- Frontend: lint, TypeScript checks, component tests where useful and production build.
- End-to-end: test critical user journeys across Home, hierarchy, process flows, systems, contacts and Jihan Jinku, including admin CRUD and theme changes.
- Security: verify role checks, CSRF/session settings, safe file handling, input/output escaping and system iframe allowlists.

Each pull request must show what changed, how it was tested, migration impacts, screenshots for UI changes and any configuration changes. No direct push to protected branches.

## 10. Delivery documents

- `Department_Portal_Activity_Plan.xlsx` — 30-workday activity plan, milestones, status tracking, QA gates and risks/decisions.
- `Project-Blueprint.docx` — scope, architecture, module behavior, repository strategy and release process.
- `docs/SYSTEM-FLOW.md` — runtime, content-management and deployment flows.
- `docs/DATA-AND-FILE-SERVER-INTEGRATION.md` — database and file-server connection approach, schema proposal and safeguards.

## 11. Open items to confirm in Week 1

1. Existing database engine/version, host, schema export and approved account.
2. File server protocol (SFTP, SMB, NFS or other), folder root and permission groups.
3. Existing authentication source and whether users/member records should remain legacy-owned.
4. Which page content should be migrated and which data should continue to be read from legacy tables.
5. Whether app-owned data can be placed in a separate database/schema.
6. Production hosting OS, web server/reverse proxy, TLS, backup and deployment access.
7. Exact permissions for contacts, birthdays, admin functions and system visibility.
8. Which third-party systems are allowed to be embedded and which must open externally.

## 12. Official technical references

- Laravel 13 release and PHP compatibility: <https://laravel.com/php/docs/13.x/releases>
- Laravel 13 deployment requirements: <https://laravel.com/php/docs/13.x/deployment>
- Laravel Sanctum SPA authentication: <https://laravel.com/php/docs/13.x/sanctum>
- Laravel database connections and migrations: <https://laravel.com/php/docs/13.x/database>
- Vuetify 4 installation: <https://vuetifyjs.com/en/getting-started/installation/>
- PHP official releases: <https://www.php.net/releases/>

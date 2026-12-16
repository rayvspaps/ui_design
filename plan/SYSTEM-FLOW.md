# System Flow

## 1. Overall runtime flow

```mermaid
flowchart TD
    U[Department user / administrator] --> SPA[Vue 3 SPA<br/>Vue Router + Vuetify]
    SPA -->|HTTPS / JSON API| API[Laravel 13 REST API]
    API --> AUTH{Sanctum session valid?}
    AUTH -->|No| DENY[401 / 419 response]
    AUTH -->|Yes| POLICY[Policy + role/permission check]
    POLICY -->|Denied| FORBID[403 response]
    POLICY -->|Allowed| CTRL[API Controller]
    CTRL --> VALIDATE[Form Request validation]
    VALIDATE --> SERVICE[Application Service]
    SERVICE --> LEGACY[Legacy Data Adapter<br/>read-only]
    SERVICE --> APPDB[(Application DB<br/>content + master settings)]
    SERVICE --> FILES[File Storage Adapter]
    LEGACY --> RESOURCE[API Resource / response DTO]
    APPDB --> RESOURCE
    FILES --> RESOURCE
    RESOURCE --> SPA
    SPA --> VIEW[Render page / component]
```

The Vue SPA does not connect directly to either database or the file server. All access goes through Laravel so that authorization, validation, logging and response formatting are centralized.

## 2. Main navigation and read flow

```mermaid
flowchart TD
    START[User opens portal] --> AUTH{Authenticated?}
    AUTH -->|No| LOGIN[Sign in]
    LOGIN --> AUTH
    AUTH -->|Yes| HOME[Home]
    HOME --> ORG[Organizational Hierarchy]
    HOME --> FLOW[Process Flow]
    HOME --> SYSTEMS[Systems]
    HOME --> CONTACTS[Contacts]
    HOME --> JH[Jihan Jinku]
    HOME --> EVENTS[Events / Celebrants / Health & Wealth / Random Facts]
    ORG --> API[Laravel API + permission checks]
    FLOW --> API
    SYSTEMS --> API
    CONTACTS --> API
    JH --> API
    EVENTS --> API
    API --> SOURCES[(Legacy read model + app-owned content/settings + file storage)]
    SOURCES --> RENDER[Return authorized data and media URLs]
```

## 3. Admin content-management flow

```mermaid
flowchart TD
    ADMIN[Authorized administrator] --> ADMINUI[Master Settings]
    ADMINUI --> SELECT[Select module / setting]
    SELECT --> FORM[Create or edit form]
    FORM --> CLIENT[Client-side usability validation]
    CLIENT --> API[Laravel admin API]
    API --> AUTHZ{Admin permission?}
    AUTHZ -->|No| DENY[403 - action blocked]
    AUTHZ -->|Yes| SERVER[Server-side validation]
    SERVER --> SERVICE[Content / Theme service]
    SERVICE --> DB[(Application database)]
    SERVICE --> MEDIA[Optional authorized file upload]
    DB --> AUDIT[Audit log]
    MEDIA --> AUDIT
    AUDIT --> CACHE[Invalidate relevant cache]
    CACHE --> RESULT[Return saved record]
    RESULT --> PREVIEW[Preview updated portal content/theme]
```

Content management is available only for approved modules and fields. The UI must not allow arbitrary SQL, raw file-system paths, arbitrary script injection or unrestricted iframe URLs.

## 4. Systems directory behavior

```mermaid
flowchart TD
    USER[User opens Systems] --> LIST[Load authorized system catalogue]
    LIST --> TYPE{System type?}
    TYPE -->|External| ALLOW{URL domain allowlisted?}
    ALLOW -->|No| BLOCK[Do not open; show configuration warning]
    ALLOW -->|Yes| REDIRECT[Open external system in a new tab]
    TYPE -->|Embedded| EMBED{Domain and embed policy approved?}
    EMBED -->|No| FALLBACK[Show open-in-new-tab fallback]
    EMBED -->|Yes| FRAME[Render sandboxed embedded view]
```

Do not assume every third-party system permits iframe embedding. Maintain an administrator-controlled allowlist and a safe external-link fallback.

## 5. Build, test and deployment flow

```mermaid
flowchart LR
    DEV[Developer feature branch] --> PR[Pull request to develop]
    PR --> CI[CI: backend tests + frontend lint/typecheck/build]
    CI --> REVIEW[Code review + migration/security review]
    REVIEW -->|Approved and green| MERGE[Merge to develop]
    REVIEW -->|Changes requested| DEV
    MERGE --> TEST[Integration test environment]
    TEST --> REL[Release branch / tag]
    REL --> ART[Immutable build artifact]
    ART --> STAGE[Deployment repo deploys to staging]
    STAGE --> UAT[UAT + smoke + rollback check]
    UAT -->|Approved| PROD[Production deployment]
    UAT -->|Rejected| FIX[Defect fix branch]
    FIX --> PR
```

The deployment repository references a tested release artifact/tag and supplies environment-specific deployment configuration. It should not become a second manually edited copy of the application source.

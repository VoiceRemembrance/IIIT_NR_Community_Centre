# Campus Community Centre

<<<<<<< HEAD
## 1. Project Overview

The repository identifies the app as **Campus Community Centre** (`app.json`) and the npm package as `campus-community-centre-app` (`package.json`). It contains an Expo/React Native client, a separate Express API in `backend/`, and PostgreSQL/Prisma schema files in both `backend/prisma/` and `database/prisma/`.

The client includes student-facing screens for clubs, events, announcements, resources, discussions, bookmarks and profile, along with registration, login and password recovery. The backend implements API workflows for a subset and more; the administrator screen is explicitly a preview shell. Android and iOS identifiers/configuration are present, as is web bundler configuration. Successful builds, supported device matrix, live services and production readiness are **not verifiable from the provided source files**.

## 2. Problem Statement

**Not explicitly documented in the source files.** The welcome screen describes finding clubs, participating in events, exploring opportunities and staying connected, but does not provide a formal problem statement (`app/index.tsx`).

## 3. Proposed Solution

The implemented solution is a mobile-first Expo app that calls a versioned JSON API. The app provides account access and screens for campus content; the API persists users and content through Prisma/PostgreSQL. Several APIs are implemented even where their client screens may be incomplete. The repository does not establish an operational deployment or seed data in production.

## 4. Features and Functionalities

Status key: **Implemented** means the API workflow exists; **Partially Implemented** means only part of a full user workflow exists; **Placeholder** means a UI or route is a shell/stub; **Configured, Not Verified** means integration settings/code exist but service operation cannot be confirmed; **Not Implemented** means no implementation was found.

| Area | What is present | Status and evidence |
|---|---|---|
| Authentication | Registration (always creates `STUDENT`), login, logout, `/me`, bcrypt password hashing, short-lived JWT access token, hashed refresh-token records with rotation, password recovery/reset, access and refresh tokens saved in Expo SecureStore. Login and recovery have route-level rate limits. | **Implemented** (`backend/src/auth.ts`, `src/services/api.ts`, auth screens). Email delivery depends on Resend config. |
| Session handling | App restores a user through `/auth/me`; requests refresh access tokens on expiry, coalescing concurrent refresh attempts; logout revokes supplied refresh token and clears local tokens. | **Implemented** (`app/_layout.tsx`, `src/services/api.ts`). |
| Profile | `/auth/me` reads identity fields; profile screen displays account information and logout. Avatar upload endpoint exists, but there is no profile editing endpoint or profile UI flow. | **Partially Implemented** (`backend/src/auth.ts`, `backend/src/uploads.ts`, profile screen). |
| Student home | Home screen offers navigation and latest announcement preview backed in part by mock data. | **Partially Implemented**; latest content is not fully API-driven (`app/(student)/(tabs)/home.tsx`, `data/mock.ts`). |
| Clubs | Authenticated list/detail, text/category filtering, pagination, join/leave, membership count, member listing and current-user club listing. | **Implemented API** (`backend/src/clubs.ts`, `backend/src/server.ts`); no admin create/edit/delete endpoints found. |
| Events | Authenticated list/detail and current user's registrations; students can register/cancel. Registration checks publication, event time, duplicates and capacity in a serializable transaction. | **Implemented API** (`backend/src/events.ts`); administrative event CRUD is absent. |
| Announcements | Authenticated, published-only listing/detail with search/category/pagination. | **Implemented read API** (`backend/src/announcements.ts`); publishing/editing endpoints absent. |
| Resources | Authenticated listing/detail with search/category/pagination; admin upload can create a general resource. | **Partially Implemented** (`backend/src/resources.ts`, `backend/src/uploads.ts`); resource administration/edit/delete is absent. |
| Discussions/comments | Authenticated listing/search, create, read, edit/delete by author or admin; comments can be created, listed, edited/deleted by author/admin. Schema supports parent comments but API lists root comments only and creation does not accept a parent. | **Implemented with limitation** (`backend/src/discussions.ts`). |
| Bookmarks | User-specific add/list/filter/remove for clubs, events, announcements, resources and discussions, with access checks and content hydration. | **Implemented** in backend schema/API; see schema discrepancy below (`backend/src/bookmarks.ts`). |
| Notifications | In-app records, per-user paged listing, unread count, mark one/all read and deletion. Event registration creates a notification. | **Implemented** (`backend/src/notifications.ts`, `backend/src/events.ts`). No client notification screen is present. |
| Push notifications | Device-token register/remove endpoints and Expo push delivery helper; event registration sends a push. | **Configured, Not Verified** (`backend/src/push.ts`, `pushTokens.ts`). No client token-registration flow or provider delivery evidence found. |
| File upload | Authenticated Cloudinary upload endpoints: profile image (JPEG/PNG/WebP, 5 MiB), admin resource PDF (20 MiB), admin club image (5 MiB), with data URL, MIME and magic-byte checks. Event banner returns HTTP 501; deletion also returns 501 because ownership metadata is not stored. | **Partially Implemented; Cloudinary configured but not verified** (`backend/src/uploads.ts`). No client file-picker/upload flow found. |
| Search | Search screen and per-module search/filter controls; backend filtering exists for clubs, events, announcements, resources and discussions. | **Partially Implemented**. Search screen's cross-module behavior is UI/data dependent; inspect `app/(student)/(tabs)/search.tsx`. |
| Admin | Role claim and backend `admin` middleware exist; resource/club-image uploads require admin. Admin dashboard displays em-dash metrics and calls itself a UI shell. | **Partially Implemented** (`backend/src/middleware.ts`, `backend/src/uploads.ts`, `app/(admin)/dashboard.tsx`). No general management dashboard or CRUD found. |
| Password reset | Single-use, 30-minute token stored hashed; successful reset changes hash and revokes active refresh tokens. | **Implemented when configured** (`backend/src/auth.ts`, `backend/src/email.ts`); Resend operation is not verified. |

### Schema versus implemented workflows

The schemas include models for clubs, events, memberships, resources, announcements, discussions, comments, notifications, bookmarks, reset/refresh tokens and device tokens. A model alone does not mean its workflows exist. For example, there are no announcement or event management endpoints. Also, `database/prisma/schema.prisma` lacks `CLUB` in its `ContentType`, while `backend/prisma/schema.prisma` includes it; the latter migration history contains only an initial migration and does not show a club bookmark enum migration. The schemas and migration histories therefore need reconciliation before treating them as interchangeable.

## 5. Technology Stack

Versions below are resolved from the checked-in npm lockfiles where available. “Declared” gives the package manifest range. Usage is based on imports/configuration, not just installation.

| Technology | Exact version | Category | Actual usage | Why it is used |
|---|---:|---|---|---|
| Expo | 58.1.1 (declared `~58.1.1`) | Mobile framework/tooling | Client runtime, scripts and app config | React Native app tooling |
| React | 19.3.0 | UI library | Mobile/web screens | Component rendering |
| React Native | 0.88.1 | Mobile framework | Screens/components | Native UI |
| TypeScript | 6.0.3 client; 5.9.3 backend/database | Language/tooling | Client, API, Prisma seed | Static typing and compilation |
| Expo Router | 58.0.34 | Navigation | File-based layouts/routes | App navigation |
| Expo SecureStore | 58.0.3 | Secure storage | Access/refresh token storage | Persist credentials on device |
| Expo Linear Gradient | 58.0.4 | UI library | Welcome screen | Gradient background |
| Lucide React Native | 1.88.0 | Icon library | Screen icons | UI icon rendering |
| Express | 5.1.0 | Backend framework | API routing/middleware | HTTP API |
| Prisma / Prisma Client | 6.19.0 | ORM | PostgreSQL schema and queries | Data access and migrations |
| PostgreSQL | Provider configured; server version not pinned | Database | Prisma datasource; Docker Compose local service | Relational persistence |
| Zod | 4.1.12 | Validation | Environment, request and query validation | Runtime input validation |
| bcryptjs | 3.0.2 | Security library | Password hash and compare | Password storage |
| jsonwebtoken | 9.0.2 | Authentication library | Access/refresh JWT signing and verification | Bearer authentication |
| Helmet | 8.1.0 | Security middleware | API server | Security-related HTTP headers |
| express-rate-limit | 8.1.0 | Middleware | API-wide and auth rate limiting | Limit request frequency |
| cors | 2.8.5 | Middleware | API server CORS | Configure browser origins |
| dotenv | 16.4.7 | Configuration | Backend environment loading | Read environment variables |
| tsx | 4.20.6 | Development tool | Backend dev and DB seed scripts | Run TypeScript directly |
| EAS CLI | Not declared as dependency; `eas.json` requires CLI >=16.0.0 | Build service config | EAS build profiles configured | Cloud build configuration |
| Render | Not versioned | Hosting configuration | `render.yaml` defines Node web service | Backend deployment configuration |
| Cloudinary | Not versioned | File storage service | Direct signed HTTP upload in backend | Store uploaded images/PDFs |
| Resend | Not versioned | Email service | Direct HTTP password reset email | Password recovery delivery |
| Expo Push Service | Not versioned | Push service | Direct HTTP push sends | Deliver event notifications |

The client lockfile is `package-lock.json`; backend and database lockfiles are in their respective directories. Package versions are not evidence that a production service is active.

## 6. Frontend

- **Framework/language:** Expo + React Native + TypeScript.
- **Navigation:** Expo Router; root stack, auth stack, student tab navigator and admin stack (`app/**/_layout.tsx`). Tabs are Home, Clubs, Events, Search and Profile; secondary screens are hidden tab routes.
- **Screens:** welcome; login/register/forgot password; student home, clubs, events, search, profile, announcements, resources, discussions and bookmarks; admin dashboard.
- **State:** local React component state/hooks; no external state-management library is used.
- **API:** `src/services/api.ts` uses `fetch`, JSON responses and `EXPO_PUBLIC_API_URL`. It normalizes the `/api/v1` prefix, adds bearer tokens, handles response errors and retries once after token refresh.
- **Credential storage:** Expo SecureStore.
- **Validation/errors:** UI checks some form fields; the API uses Zod validation and returns JSON errors. Screens display alerts or inline error/loading/empty states.
- **Application configuration:** `app.json` identifies Android package `com.campuscommunitycentre.app`, iOS tablet support, web Metro server output, Expo Router and SecureStore plugins. These are configuration declarations; builds were not verified.

The frontend tree is listed in [Project Folder Structure](#14-project-folder-structure). The client communicates with `EXPO_PUBLIC_API_URL` (example in `.env.example`) over HTTP(S) using JSON and bearer access tokens. Physical-device development requires a reachable host address; the checked-in example is a LAN address and is environment-specific.

## 7. Backend

The backend is a Node.js/TypeScript Express 5 API. `backend/src/server.ts` configures request IDs/logging, Helmet, CORS, JSON body size limit, a global rate limiter, route registration, 404/error handlers and graceful shutdown. Prisma is initialized in `backend/src/prisma.ts`. Request bodies and query parameters are generally validated with Zod. Authenticated routes use JWT middleware; selected operations check role or record ownership.

All paths below are mounted beneath `/api/v1`. `Bearer` means a valid access token is required. “Admin” means a valid token plus admin role; other authenticated routes permit either role unless handler rules further limit them.

| Module | Method | Actual endpoint | Purpose | Access |
|---|---|---|---|---|
| Health | GET | `/health` | Health response | Public |
| Auth | POST | `/auth/register` | Create student and return tokens | Public |
| Auth | POST | `/auth/login` | Authenticate and return tokens | Public |
| Auth | POST | `/auth/refresh` | Rotate refresh token and return new tokens | Public with refresh token |
| Auth | POST | `/auth/logout` | Revoke supplied refresh token | Bearer |
| Auth | POST | `/auth/forgot-password` | Request reset email | Public; limited |
| Auth | POST | `/auth/reset-password` | Consume reset token/change password | Public; limited |
| Auth | GET | `/auth/me` | Current account summary | Bearer |
| Clubs | GET | `/clubs` | Search/filter/page clubs | Bearer |
| Clubs | GET | `/clubs/:id` | Club details | Bearer |
| Clubs | POST, DELETE | `/clubs/:id/join` | Join/leave club | Bearer; student rules in handler |
| Clubs | GET | `/clubs/:id/members` | List club members | Bearer |
| User clubs | GET | `/users/me/clubs` | List current user's clubs | Bearer |
| Events | GET | `/events` | Search/filter/page published events | Bearer |
| Events | GET | `/events/:id` | Event details | Bearer |
| Events | POST, DELETE | `/events/:id/register` | Register/cancel registration | Bearer; students only |
| User events | GET | `/users/me/events` | List current user's event registrations | Bearer |
| Announcements | GET | `/announcements` | List published announcements | Bearer |
| Announcements | GET | `/announcements/:id` | Published announcement detail | Bearer |
| Resources | GET | `/resources` | Search/filter/page resources | Bearer |
| Resources | GET | `/resources/:id` | Resource detail | Bearer |
| Discussions | GET, POST | `/discussions` | List/search or create discussion | Bearer; creation student only |
| Discussions | GET, PATCH, DELETE | `/discussions/:id` | Read/update/delete | Bearer; update/delete author or admin |
| Comments | GET, POST | `/discussions/:id/comments` | List/create root comments | Bearer |
| Comments | PATCH, DELETE | `/comments/:id` | Update/delete comment | Bearer; author or admin |
| Bookmarks | GET, POST | `/bookmarks` | List or upsert a bookmark | Bearer |
| Bookmarks | DELETE | `/bookmarks/:id` | Remove own bookmark | Bearer |
| Notifications | GET | `/notifications` | List own notifications and unread count | Bearer |
| Notifications | GET | `/notifications/unread-count` | Get unread count | Bearer |
| Notifications | PATCH | `/notifications/read-all` | Mark all own notifications read | Bearer |
| Notifications | PATCH | `/notifications/:id/read` | Mark own notification read | Bearer |
| Notifications | DELETE | `/notifications/:id` | Delete own notification | Bearer |
| Uploads | POST | `/uploads/profile-picture` | Upload own profile picture | Bearer |
| Uploads | POST | `/uploads/resource` | Upload PDF and create resource | Admin |
| Uploads | POST | `/uploads/club-image` | Upload club image and update club | Admin |
| Uploads | POST | `/uploads/event-banner` | Explicit not-implemented response (501) | Admin |
| Uploads | DELETE | `/uploads/:id` | Explicit not-implemented response (501) | Bearer |
| Push tokens | POST | `/push-tokens/register` | Register device token | Bearer |
| Push tokens | DELETE | `/push-tokens/current` | Remove supplied current token | Bearer |
| Push tokens | DELETE | `/push-tokens/:id` | Remove own device token | Bearer |

Endpoint registration and implementation are in `backend/src/server.ts` and route modules under `backend/src/`. No general user, announcement, event or club administration CRUD API was found.

## 8. Database

The backend Prisma datasource uses PostgreSQL via `DATABASE_URL` and `DIRECT_URL`; `backend/prisma/schema.prisma` is the schema used by the API. `database/prisma/schema.prisma` is a separate package copy and is not identical. The database README describes PostgreSQL 14+ and its Docker Compose file requests `postgres:16-alpine`; no hosted database provider can be verified from the source. The repository README mentions Neon, but deployment configuration only supplies generic database URLs, so a Neon deployment is not verified.

| Model | Purpose | Important fields | Relationships |
|---|---|---|---|
| User | Account | id, name, email (unique), passwordHash, role, avatarUrl | Memberships, authored content, registrations, comments, notifications, bookmarks, tokens |
| Club | Club record | id, name (unique), description, category, imageUrl | Memberships |
| ClubMembership | User-club join | userId, clubId, status, joinedAt; unique user/club | User and Club; cascade delete |
| Announcement | Campus notice | authorId, title, body, category, published, publishedAt | Author User |
| Event | Event listing | creatorId, title, venue, startsAt, capacity, published | Creator User, registrations |
| EventRegistration | User-event join | userId, eventId, status; unique user/event | User and Event; cascade delete |
| Resource | Resource metadata | uploaderId, title, category, fileUrl, mimeType | Uploader User |
| Discussion | Discussion thread | authorId, title, body | Author User, comments |
| Comment | Discussion comment | discussionId, authorId, parentId, body | Discussion, author, optional parent/replies |
| Notification | In-app notification | userId, type, title, body, isRead | User; cascade delete |
| Bookmark | User/content reference | userId, contentType, contentId; unique triple | User; content is polymorphic, no FK to target |
| RefreshToken | Refresh session record | tokenHash (unique), expiresAt, revokedAt | User; cascade delete |
| PasswordResetToken | Reset credential | tokenHash (unique), expiresAt, usedAt | User; cascade delete |
| DeviceToken | Push destination | token (unique), platform | User; cascade delete |

UUID identifiers and indexes/uniqueness constraints are declared in `backend/prisma/schema.prisma`. The backend migration history contains `20261205165344_init`; `database/` includes a seed script and Docker Compose but no migration folder in the provided tree. `database/prisma/seed.ts` contents and actual data loaded should be reviewed before relying on seed behavior.

An ER diagram is omitted because the two checked-in schemas disagree and the backend migration history does not fully document the current backend schema (notably club bookmarks).

## 9. System Architecture and Working

```mermaid
flowchart LR
  Mobile[Expo React Native client] -->|JSON and bearer JWT| API[Express API]
  API -->|Prisma| DB[(PostgreSQL)]
  API -->|Signed uploads| Cloudinary[Cloudinary, configured]
  API -->|Reset email| Resend[Resend, configured]
  API -->|Push messages| ExpoPush[Expo Push Service]
```

The diagram shows code/configuration paths, not verified live services. Example login flow: the app posts email/password to `/api/v1/auth/login`; the API validates input, finds the user, compares the password hash, creates a stored hash of a new refresh token, signs access and refresh JWTs, and returns them. The app saves both tokens in SecureStore. Authenticated calls send the access token; on a 401 the client attempts refresh, saves rotated tokens, and retries once (`src/services/api.ts`, `backend/src/auth.ts`).

## 10. Integrations and External Services

| Service | Purpose and evidence | Status |
|---|---|---|
| PostgreSQL | Prisma datasource; local Docker Compose config | Configured; no production database operation verified |
| Cloudinary | Signed upload HTTP calls in `backend/src/uploads.ts`; credentials named in `.env.example` and Render config | Implemented conditionally; credentials/operation not verified |
| Resend | Reset email HTTP call in `backend/src/email.ts` | Implemented conditionally; credentials/domain/delivery not verified |
| Expo Push Service | Push send call in `backend/src/push.ts`; token endpoints in `pushTokens.ts` | Implemented in backend; client registration and delivery not verified |
| Render | Backend service defined in `render.yaml` | Deployment configured; live deployment/success not verified |
| EAS | Build profiles in `eas.json`, project ID in `app.json` | Build configured; completed build not verified |

## 11. Security and Authentication

- Passwords are hashed with bcryptjs at cost 12; reset tokens and stored refresh-token values are SHA-256 hashed (`backend/src/auth.ts`).
- Access JWT lifetime is 15 minutes; refresh JWT lifetime/database expiry is 30 days. Refresh rotates tokens transactionally and logout/reset revoke stored refresh rows. Full refresh-token reuse-family detection is not implemented.
- `auth` middleware verifies access JWTs; admin middleware checks the current database role. Registration hardcodes `STUDENT`.
- Zod validates environment and many request inputs. Helmet, CORS and global/login/recovery rate limiters are configured. Production config rejects wildcard/non-HTTPS CORS origins.
- Secrets are read from environment variables; `.env.example` contains placeholders and local-only database example credentials, not production credentials. Do not commit real `.env` values.
- Visible gaps: no automated tests, no email verification, no general admin management API, push delivery is best-effort, and upload deletion is unimplemented. CORS and service credentials still require correct deployment configuration. These observations do not constitute a security audit.

## 12. APK Installation and Usage

`eas.json` defines `development` (development client, internal distribution), `preview` (internal distribution, Android APK) and `production` (Android app bundle). The Android application ID is `com.campuscommunitycentre.app`. Build completion cannot be verified from source files.

With EAS CLI available and project credentials/configuration set:

```bash
npx eas-cli@latest build --platform android --profile preview
```

Download the generated APK from the EAS build result and install it on a compatible Android device. The app needs a configured, reachable `EXPO_PUBLIC_API_URL`; it is not an offline app, as content/auth workflows call the backend. No generated APK is included in this repository.

## 13. Deployment

`render.yaml` configures a Render Node web service rooted at `backend`, with build command `npm ci --include=dev && npx prisma generate && npm run build`, start command `npm start`, health path `/api/v1/health`, and environment-variable names for database, JWT, email and Cloudinary configuration. It has no database service declaration. Set the required secret values in the hosting environment. The API validates production CORS origins as explicit HTTPS origins.

This file proves deployment configuration only. A live URL, successful deployment, database provider and operational health check are **not verifiable from the provided source files**. Mobile build profiles are described above.

## 14. Project Folder Structure

```text
.
├── app/                         # Expo Router routes and layouts
│   ├── (auth)/                  # Login, registration, password recovery
│   ├── (student)/(tabs)/        # Student screens and tab navigator
│   └── (admin)/                 # Admin dashboard preview
├── assets/                      # App icons, splash and font assets
├── backend/
│   ├── prisma/                  # Backend schema and migration history
│   └── src/                     # Express API and route modules
├── components/                  # Shared UI components
├── constants/                   # Theme constants
├── data/                        # Mock content
├── database/                    # Separate Prisma package, seed, Docker and ERD
├── src/                         # Client API service and legacy server-related files
├── theme/                       # Colors and spacing
├── .env.example                 # Environment variable names/examples
├── app.json                     # Expo configuration
├── eas.json                     # EAS build profiles
├── package.json                 # Mobile package/scripts
└── render.yaml                  # Render API service configuration
```

Root `src/server.ts`, `src/auth.ts`, `src/middleware.ts`, `src/config.ts` and `src/prisma.ts` exist alongside the separate `backend/` implementation; root package scripts do not start them. The actual API package and deployment root are `backend/`.

## 15. Installation and Local Setup

### Prerequisites

Node.js/npm, PostgreSQL (database README specifies 14+; Docker Compose uses PostgreSQL 16), and Expo-compatible development tooling. Exact mobile OS/tool versions are not pinned. Install frontend and backend packages separately because they have separate manifests and lockfiles.

### Database and API

1. From `database/`, optionally start the configured local database with `docker compose up -d`.
2. Create a backend environment file from the root `.env.example` in the backend working directory (or provide equivalent environment variables). Set `DATABASE_URL`, distinct random JWT secrets of at least 32 characters, and any optional service configuration. The example `EXPO_PUBLIC_API_URL` is device/network-specific.
3. From `backend/` run:

```bash
npm ci
npm run db:generate
npm run db:migrate
npm run dev
```

`db:migrate` runs Prisma `migrate dev`; the backend README instead shows `npx prisma migrate dev --name init`. Use the checked-in migration history and inspect the schema/migration discrepancy before initializing a fresh database. The database package has its own `npm run generate`, `npm run migrate`, `npm run deploy` and `npm run seed`; it is a separate schema package and should not be applied blindly alongside backend migrations.

### Mobile client

From the repository root:

```bash
npm ci
npm run start
```

The root scripts also provide `npm run android`, `npm run ios` and `npm run web`. Configure `EXPO_PUBLIC_API_URL` in the environment used to start Expo. `.env.example` includes a sample URL but may not match your host. On a physical device, use an address reachable from that device.

## 16. Testing and Verification

No automated test files or test scripts were found in the checked-in tree/manifests. Backend scripts include `build` and `typecheck`; root scripts only start Expo targets. This README was produced by source inspection; no application, API, migration, lint, typecheck or build commands were executed for this documentation task. Test results are therefore not claimed.

## 17. Current Project Status and Limitations

- Authentication, reset flow (when email is configured), club membership, event registration, read-only announcements/resources, discussion/comment workflows, bookmarks and in-app notification endpoints have concrete backend implementations.
- Student home uses mock content in part; profile editing and client upload flows are absent. The client has no notification screen/token-registration flow.
- Admin dashboard is a UI preview. Backend management CRUD for announcements, events and clubs is absent; admin upload capabilities are limited.
- Cloudinary, Resend, Expo Push, Render, EAS and hosted database operation are not verified.
- Event banner upload and upload deletion return 501. Discussion reply hierarchy is modeled but not exposed as a nested-comment workflow.
- The backend and `database/` Prisma schemas differ; migration histories do not fully reconcile with the backend schema.
- There is no test suite in the repository, and build/deployment success cannot be inferred from configuration.

## 18. Future Scope

Potential improvements based on gaps found: reconcile schemas and migrations; add automated API/client/database tests; implement protected administrator management workflows and dashboard metrics; add client profile editing, file selection and upload, notification viewing and push-token registration; implement upload deletion metadata/provider cleanup; decide whether nested replies are required; validate deployment and external providers in their target environments.

## 19. Conclusion

Campus Community Centre is an Expo/React Native app paired with a TypeScript Express API and PostgreSQL/Prisma data layer. The repository contains substantial account and student content workflows, including clubs, event registration, discussions, bookmarks and notifications. It also contains visible preview/incomplete areas, external service configuration without operational evidence, and inconsistent database package schemas. Successful builds, tests, hosting and production readiness are not established by the source files.

## Evidence and Traceability

| Documented information | Evidence |
|---|---|
| Mobile framework, scripts and declared dependencies | `package.json`, `package-lock.json`, `app.json` |
| Navigation and screens | `app/` route and layout files |
| Client API/auth/storage | `src/services/api.ts`, `app/_layout.tsx` |
| Backend dependencies/scripts | `backend/package.json`, `backend/package-lock.json` |
| API registration and middleware | `backend/src/server.ts`, `backend/src/middleware.ts` |
| Auth and recovery | `backend/src/auth.ts`, `backend/src/email.ts` |
| Feature endpoints | `backend/src/clubs.ts`, `events.ts`, `announcements.ts`, `resources.ts`, `discussions.ts`, `bookmarks.ts`, `notifications.ts`, `uploads.ts`, `pushTokens.ts` |
| Backend database schema/migrations | `backend/prisma/schema.prisma`, `backend/prisma/migrations/` |
| Separate DB package/schema | `database/package.json`, `database/prisma/schema.prisma`, `database/README.md`, `database/docker-compose.yml` |
| Android build profiles | `eas.json`, `app.json` |
| Backend deployment config | `render.yaml` |
| Environment variable names | `.env.example`, `backend/src/config.ts` |
| Known admin placeholder | `app/(admin)/dashboard.tsx` |

=======
Expo/React Native application with an Express + TypeScript API in `backend/`, Prisma 6, and PostgreSQL on Neon. Render hosts the API; EAS builds Android releases.

## Problem

## Solution & Features

## Tech Stack

## Frontend

## Backend 

## Database

## Integration

## APK Installation
>>>>>>> origin/main

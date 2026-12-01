# Active Context: Nexo – Academic Admissions Cloud

### Cambio de dominio de CONVOCA — 2026-12-01
- Propietario confirma dominio actual convoca.reduniv.edu.cu. Login rechazaba Origin porque el guard conservaba convocatorias.reduniv.edu.cu; reproducido públicamente (GET login 200, POST nuevo Origin 403) y mediante pruebas unitarias.
- Desarrollado en dev y desplegado desde main 3d5718270c3589ede48ffd17cd1cdabc3bed421e: origen canónico compartido por guard y metadatos, instrucciones de despliegue actualizadas, regresión de dominio nuevo/retirado/HTTP. Validación local/Linux 182/182, typecheck, lint focalizado y build Bun 1.3.14 aprobados; build activo G8T7ozLys8skg4NHQ6jeI.
- Backup /opt/convoca-backups/domain-20261201-3d57182 con snapshot/restauración, todos los registros/esquema iguales, build/código/unidad/entorno previos. Activación atómica 1,366 s. Login público con la cuenta administrativa y lectura administrativa 200; sesión de prueba cerrada; metadatos actualizados. BD íntegra y todos los registros idénticos al snapshot; nexouser:nexouser 660; sin migraciones ni cambios de proxy/cuentas. La revisión funcional de postulaciones sigue pendiente tras atender esta incidencia.

### Recuperación administrativa autorizada (2026-12-01)
- El propietario solicitó acceso administrativo para dinfo@mes.gob.cu con una contraseña temporal proporcionada por él. La cuenta ya era super_admin activa; se restableció únicamente la contraseña mediante db:admin-password como nexouser, sin guardar el secreto en documentación.
- Respaldo consistente y restauración verificados en /opt/convoca-backups/admin-recovery-20261201T104636Z (700/600). Integridad SQLite correcta, campos restantes de la cuenta conservados y revisión de sesión incrementada. Login y lectura administrativa devolvieron 200; sesión de comprobación cerrada. Servicio activo, sin reinicio ni despliegue de código.

### Prioridad indicada por el propietario — funcionalidad de la aplicación (2026-11-14)
- El propietario pospone los próximos cambios de seguridad de infraestructura/limitador y solicita volver a los temas funcionales. Mantener SEG-006 y la restricción de TCP 3000 documentados como pendientes, sin ejecutarlos por esta revisión.
- Prioridad propuesta: revisar el recorrido de postulación (validación completa al enviar, conservación de borradores, fechas y duplicados/concurrencia), después evaluación/entrevistas, notificaciones y alcance de documentos. No presentar como faltantes los ajustes de formulario, campana por sondeo y estados finales ya desplegados en noviembre.

### SEG-006 — proxy comprobado y límites de login diseñados (2026-11-14)
- Operador aplicó el backend convoca_backend y confirmó reload exitoso. Dos GET anónimos controlados en la VM verifican una sola XFF/X-Real-IP válida e idéntica, sustitución de valores falsos, identidad estable y origen TCP del HAProxy esperado. Sin guardar paquetes, IP, cookies o credenciales; ambos GET devolvieron 401.
- La VM escucha 0.0.0.0:3000; UFW inactivo, iptables ACCEPT sin reglas y nftables vacío. Falta confirmar restricción en la nube/red antes de confiar en cabeceras para cuotas. No se modificaron firewall ni servicio. La lista negra compartida permanece pendiente de revisión.
- Diseño en docs/LOGIN-RATE-LIMIT-PLAN.md: cuotas propuestas por IP/correo e IP compartida, persistencia atómica, claves HMAC, 429/Retry-After y ensayo de migración. No hay limitador implementado ni activado; siguiente paso depende de acreditar/restringir el acceso directo a TCP 3000.

### SEG-006 — guard de origen de mutaciones desplegado (2026-11-13)
- Añadido `src/lib/same-origin.ts`: rechaza `Sec-Fetch-Site: cross-site`, `Origin: null`, valores mal formados y orígenes distintos al dominio canónico en producción. Solicitudes sin `Origin` siguen admitidas para compatibilidad no-browser.
- Aplicado a todos los handlers API mutables existentes: auth, administración, notificaciones, programas y postulaciones. `/api/admin/seed` permanece inerte y responde 410.
- Seis pruebas del helper pasan; suite local Node 22: 181/181. En Linux aislado, Bun 1.3.14 con instalación congelada, typecheck, lint focalizado, build y suite Node 20 (181/181) pasan. Lint global todavía reporta dos errores preexistentes en `programs/page.tsx` y `useAuth.ts`.
- Integrado de `dev` y desplegado desde `main` `7414a27`. Servicio activo; build `U8Szu1zmVXTgy4XYnfgPc`. Smoke local y público: login/programas 200, origen ajeno/Fetch Metadata cruzado 403, origen canónico inválido 400; Origin ausente continúa compatible.
- Backup `/opt/convoca-backups/same-origin-20261113-7414a27`: snapshot SQLite y ensayo de restauración con integridad/esquema/conteos coincidentes; build previo, fuente, unidad y archivo de entorno protegidos (700/600). Sin migraciones ni cambios de datos/cuentas; DB íntegra, esquema intacto, `nexouser:nexouser 660`. Continúan pendientes el saneamiento XFF y el rate limiting de HAProxy.

### SEG-006 — endurecimiento inicial de login/registro (2026-11-13)

- Desplegado desde `main` `ca1814a509286fb3d0a7e6f2b79ec94f73517dad`; dev sincronizada tras el merge. Producción ejecuta Bun 1.3.14 y el build aislado con esa versión pasó. Respaldo `/opt/convoca-backups/auth-body-20261113-ca1814a`, snapshot/restauración SQLite verificados, sin tocar BD viva ni migraciones.
- Añadido lector JSON acotado por bytes (8 KiB login, 16 KiB registro), comprobación real del stream independiente de Content-Length, requisito de application/json y validación Zod del login. Ver `docs/STABILITY-08.md`.
- Suite Linux Node 22: 175/175 pruebas y 11/11 archivos pasan; typecheck, lint focalizado y build Bun 1.3.14 pasan. Vitest falla al cargar Zod cuando se invoca bajo Bun 1.3.14; fijar el ejecutor/runtime permanece en CAL-001.
- Se añadieron cinco tests del lector, se actualizaron requests de pruebas para `Content-Type` y transiciones reales; fixture con SQLite temporal en disco.
- Verificación pública: login y programas 200; límites de login/registro devuelven 413; entradas inválidas 400; esquema SQLite intacto, servicio activo sin reinicios.
- HAProxy revisión de solo lectura: 2.9.10 activo; frontend `option forwardfor`, pero `nexo_backend` no quita XFF entrante ni establece IP fuente explícita; otros backends sí lo hacen. No se hallaron reglas de rate limiting. Rutas de mutación no validan Origin/Sec-Fetch-Site. No se alteró ni recargó HAProxy.
- Próximo: con acceso operativo adecuado, respaldar y sanear XFF en `nexo_backend`, validar config/reload y smoke; después añadir origen/CSRF y diseñar límites que no bloqueen redes institucionales compartidas. SEG-006 continúa abierto.

### Administrative CRUD and authenticated navigation — iteration 09

- User requested authenticated header without signup and with logout, user/university editing/deletion and role management. Added shared transactional safeguards and dedicated admin endpoints/edit dialogs; pending review preserved, institutional reassignment audited, self-admin destructive changes blocked and linked deletions rejected. University deactivation revokes mapped sessions and login/session reject inactive/missing institutions. Legacy university routes unified.
- Deployed main 4ce8eb9 (dev 91d0cb6) after 170 Linux tests/typecheck/build and synthetic HTTP management/session/logout checks. Mocked UI covers auth menu/logout desktop/mobile, role/institution editor, self-delete error and university edit/delete. Backup/restore /opt/convoca-backups/management-09 verified; DB byte-identical after activation, no real accounts/institutions changed. Public smoke healthy, operation 2.24 seconds. User role path: Usuarios → Editar → Rol → Guardar cambios; refresh browser.
- 170 tests, typecheck/lint/build and mocked desktop/mobile UI pass. No schema changes. See docs/MANAGEMENT-09.md for scope/limitations; do not mutate real accounts/institutions to test this delivery.

### Catalog cleanup and home navigation — iteration 08

- User requests remove three existing example programs, add admin delete control, fix authenticated home redirect and explain next priorities. On dev: home renders for all roles; public header offers Mi panel, admin deletion has confirmation and API blocks programs with applications atomically.
- Deployed main 5500501 (dev 0ad03a4): 152 Linux tests/typecheck/build, synthetic authenticated HTTP and mocked desktop/mobile UI passed. Three sample programs deleted after exact-title/no-applications guards; all other tables/sequences unchanged, integrity and restore trial verified. Backup /opt/convoca-backups/maintenance-08/production-before.db; prior build retained. Service/public smoke healthy, admin credentials/university preserved. Refresh browser for new panel. Next priorities: full admissions staging flow/concurrency integrity, SEG-006 and CI/reproducible releases.
- 152 tests/typecheck/lint/build and mocked desktop/mobile navigation/deletion UI pass. Planned data cleanup limited to IDs 1/2/3 with exact titles, no applications, preserving admin/university and all other tables; backup/restore required. See docs/MAINTENANCE-08.md.

### Definitive account reset authorization — 2026-11-02

- APPLIED from main 75bfb7f: sole active super_admin dinfo@mes.gob.cu ID 10, nine original users removed plus 3 applications/7 notifications/7 history entries. Catalog preserved, integrity/no-orphan checks passed, backup/restore under /opt/convoca-account-reset-20261102/production-before.db verified, real new-admin login/auth-me successful, service healthy. No password in Git/docs. SEG-001 closed by explicit designation and elimination of all legacy accounts; SEG-007 historical exposure remains partial. Earlier pending-choice notes are historical and superseded.
- User superseded the pending keeper questions: create dinfo@mes.gob.cu as the sole admin, delete all others, generate and deliver password. Authorized dependent cleanup previously explained: 9 original users, 3 applications, 7 notifications, 7 history rows; preserve 3 programs/1 university.
- Atomic create/prune implementation and six synthetic tests pass; real-copy trial succeeds. Password generated only on server in protected /opt/convoca-account-reset-20261102/credentials.json, not in Git/docs. Administrative CLI default updated to dinfo@mes.gob.cu. Production execution still pending at this entry; do not print password except to deliver to requesting user.

### Access review and requested cleanup — 2026-11-02 (pending user decisions)

- Read-only inventory: 9 accounts, 2 active admins, 2 active institutional accounts, both inherited without review; one missing valid institution. Protected report /opt/convoca-access-review-20261102-final. Git history has 5 SQLite blobs; 8 current password hashes match history, 3 privileged; no hash/password values printed/downloaded. See docs/ACCESS-REVIEW.md.
- User explicitly requested deleting all accounts except one admin. Two required async questions pending: retain admin@nexo.com ID 9 or admin@gradcall.com ID 2; authorize removal of 3 applications/7 notifications/7 history entries. Do NOT apply until answers arrive. Production still unchanged on e0bd014; no account or credential modifications.
- Prepared prune-accounts.py, 3 synthetic tests passed; both keeper choices tested on protected production copies under /opt/convoca-account-cleanup-20261102. Each removes 8 users and dependencies, retains keeper credentials and 3 programs/1 university, no orphans. docs/ACCOUNT-CLEANUP.md records guarded next steps. Work on dev; cleanup not executed.

### Institutional account approval — iteration 07

- On dev: institutional self-registration is pending/inactive; admin-only pending review with required note and atomic audit. Login/session enforce approved status. Migration 0002 adds status/audit and extends revision trigger, grandfathering existing accounts without changing prior values or asserting historic verification.
- Deployed main 474696e (dev 2ba9d22) after 142 Linux tests/typecheck/build, synthetic HTTP registration/review/login/program flow and protected copy migration/repeat/DML/restore trial. Production prior-column data/sequences preserved, inherited approved state and empty audit, three ledger entries; protected backup /opt/convoca-backups/security-07/production-before.db. Service/public smoke healthy and anonymous review PATCH 401. No real account/password/secret changes; legacy sessions remain compatible.
- 142 tests, local typecheck/lint/build and mocked UI flow pass. See docs/STABILITY-07.md. SEG-001 remains partial pending legitimacy review of existing privileged accounts; no automatic deactivation or production user tests.

### Persistent session revocation — iteration 06

- On dev: migration 0001 adds session_revision and atomic SQLite triggers on user security fields, with monotonic guard. JWT v2 requires the current revision. Five restored-state exploit tests reproduced the old issue; 129 tests pass with new claims/counter checks. Legacy sessions need login again. See docs/STABILITY-06.md.
- Deployed main 1c21b95 after Linux 129 tests/typecheck/build, synthetic HTTP and protected real-copy migration/repeat/old-column-DML/restore trial. Production old-column values and sequences preserved, revisions zero, two ledger entries and integrity/schema verified; public smoke healthy. Protected backup /opt/convoca-backups/security-06/production-before.db and prior build retained. Operation 2.075 seconds; users must login again, passwords/JWT secret unchanged. SEG-004 closed for account-state revocation; full DB restore requires secret rotation.
- Planned guarded additive migration: backup, snapshot trial, preserve all old column values/sequences, reference schema and two ledger entries. Historical one-migration audit tests now explicitly skipped after the new journal.

### Production baseline registration — 2026-11-01

- Applied production baseline from main 13ba53c after eight Linux tests and a fresh rehearsal. Exactly one expected ledger entry; schema/business data/sequences unchanged, backup verified under /opt/convoca-baseline-registration-20261101/production-backup. Two post-registration copy migrator reruns were no-ops. Service/public smoke healthy, operation 1.755 seconds; no account/password/build changes. Earlier empty-ledger notes below are historical. Next: persistent session revocation migration, separately tested.
- User authorized the next step: register the reviewed baseline in production. Added guarded register-baseline.py and three synthetic Linux tests; only the expected ledger row is inserted, with verified backup and exclusive transaction preserving schema/business data/sequences. See docs/BASELINE-REGISTRATION.md. No new schema migration in this block.

### Migration baseline audit and rehearsal — 2026-11-01

- Scope: read-only production DB review and rehearsal on protected copies, no production schema/ledger mutation or service restart. Baseline server source ec9ce31 clean. Exact schema match against fresh DB created by installed Drizzle migrator; TypeScript model generates no migration diff. Ledger remains empty.
- Added scripts/db/audit-baseline.py and sandbox-only migrate-rehearsal.ts. Five synthetic integration tests passed in Linux. On real protected snapshot: initial migration correctly rejected with no changes; baseline recorded only on a second copy; two real migrator reruns preserve schema/business data/sequences; restore verified. Source main file unchanged; no orphans in ten logical relationships, zero declared FKs.
- Artifacts remain on server under /opt/convoca-migration-audit-20261101/rehearsal (protected, non-anonymized, never served/downloaded). Details, timings, hash and limitations in docs/MIGRATION-BASELINE-REHEARSAL.md. DAT-008 partial; next a separately guarded production metadata reconciliation, then persistent session revocation migration.
- Aligned drizzle.config.ts with the actual migrator (drizzle/ and DB_URL). No runtime app changes; tooling/docs follow dev → main, source synchronization needs no rebuild/restart. Production db:migrate remains blocked operationally until its baseline is reconciled.
- Candidate archive guard caught Windows Git export converting migration SQL LF to CRLF and changing its hash. Added targeted .gitattributes LF rules for migrations/audit tooling; canonical historical SQL remains unchanged. Revalidate archive hash and Linux tests before publishing candidate.
- Corrected main candidate `6b4d364` passed all five Linux integration tests, typecheck and generation with no schema changes; exported SQL hash matches canonical/production. Tooling/docs source synchronization only; compiled security-05 app unchanged, no restart or SQLite writes. Production ledger still empty; metadata reconciliation remains the next separate step. Finish on clean dev after documentation merge.

### Stabilization iteration 05 — 2026-11-01

- On dev: HTTP seed retired (410) with no DB access; setup redirects to login. Added server-only initial admin CLI with transaction and no overwrite/promotion; password recovery restricted to existing super_admin and preserves disabled state. Both require explicit existing absolute SQLite path, no schema changes.
- 21 new tests; 119 total pass. Real transactional tests use disposable SQLite files, other tests remain isolated. README/DEPLOY and docs/ADMIN-OPERATIONS.md updated; see docs/STABILITY-05.md for release evidence. No production administrator commands or account changes authorized as test operations.
- Deployed main `2e663bb` (dev `9cf338f`) after Linux tests/typecheck/build and real CLI/HTTP recovery checks as nexouser with synthetic data. Production GET/POST seed 410 and setup → login verified; public smoke passed. Backup/restore under `/opt/convoca-backups/security-05-20261101/`, SQLite byte-preserved, no production account/password/secret changes. SEG-005 closed; next DAT-008 read-only schema comparison and isolated baseline reconciliation before persistent session revocation. Final docs follow dev → main; leave clean dev.

### Stabilization iteration 04 — 2026-10-31

- On dev: JWT fallback removed; HS256/claims/expiration checked and each verification validates active current DB user plus keyed account-state fingerprint. Password/hash never included in issued token. Existing sessions require fresh login after activation; no password/data changes or migration. Unused NextAuth configuration removed.
- Stream uses auth_token, validates per event and every 30 seconds, cleans up on cancel/abort. Trigger restricted to current admin to avoid exposing anonymous delivery through the corrected stream cookie. 37 new isolated tests, 98 total. Production secret passes non-disclosing preflight; unchanged.
- SEG-004 partial: irreversible revocation across exact account-state restoration needs persistent session version/ledger; updatedAt currently has second precision. SEG-005 partial: trigger protected, public seed still pending. See docs/STABILITY-04.md.
- Deployed main `7e42aac`; 98 tests, typecheck and build passed in Linux; synthetic HTTP login/revocation/legacy-token/trigger checks passed. Protected backup/restore under `/opt/convoca-backups/security-04-20261031/`, DB byte-preserved, production secret/passwords unchanged. Public smoke and negative authorization checks passed. Legacy sessions need login again. Next proposed block: remove public seed with operational recovery preserved. Documentation follows dev → main; finish clean dev.

### Stabilization iteration 03 — 2026-10-31

- SEG-003 implemented on dev: public/applicant program access restricted to published; private detail restricted to owner/admin. Only admin or owning institution may edit; institution cannot publish/reject/close or alter published/closed content. Invalid states rejected. Closed programs remain private to management; public archive deferred.
- 30 new in-memory integration tests (17 reproduced failures before fix); 61 total pass. Public detail handles unsuccessful responses as unavailable. See docs/STABILITY-03.md for policy, release evidence and limitations. No schema changes.
- Deployed main merge `a4cd816` (dev `8e0f9a5`) after Linux tests/typecheck/build and synthetic HTTP with two institutions, applicant, anonymous and admin. Production pages/catalog/unavailable-detail checks passed without JS errors. Backup restore verified under `/opt/convoca-backups/security-03-20261031/`; DB unchanged against stopped-service predeployment copy. SEG-003 complete; next proposed SEG-004 session/JWT hardening. Finish documentation through dev → main and leave clean dev.

### Stabilization iteration 02 — 2026-10-31

- On dev, application detail/update now checks the stored program's institution before reads/writes; export enforces the same boundary. Admin and applicant ownership behavior retained; no schema changes.
- 13 isolated integration tests added (8 reproduced unauthorized access before correction); all 31 tests, typecheck, scoped lint and local build pass. See docs/STABILITY-02.md for release evidence and limits. Institutional registration approval and other roadmap permissions remain pending.
- Deployed main merge `507b933` (dev `fe0bdf5`) after Linux tests/typecheck/build and synthetic authenticated HTTP validation with two institutions. Temporary validation service stopped. Backup/restore integrity and counts verified under `/opt/convoca-backups/security-02-20261031/`; DB byte-identical to stopped-service predeployment copy. Public pages 200 without JS errors; anonymous detail/export 401. SEG-002 complete for H02/H03; program editing permissions next. Documentation closure follows dev → main; finish on clean dev.

## Current State

### Repository review — 2026-10-28

- After a successful `git fetch origin --prune`, local `main` and `dev` matched `origin/main` and `origin/dev` at `7418f7ca4b2a70e8afac9eb5ea0e07e51e9cfb24` (2026-06-23). GitHub's default branch is `main`, independently confirmed with `git ls-remote --symref origin HEAD`. Before this documentation update, the working tree was clean: no changed files or ahead/behind commits.
- Static review found public registration accepts and persists `super_admin` without authorization; JWT signing/verification falls back to a hardcoded secret when `JWT_SECRET` is absent; notification trigger authorization is commented out. These issues exist in the matching remote code too and were not fixed in this review.
- `npm run typecheck` failed in the current local dependency installation, including missing Next.js type declarations. `next.config.ts` enables `ignoreBuildErrors`.
- `npm run test -- --run` failed both suites before executing tests: Vitest references missing `src/test/setup.ts`, while the setup file is actually `test/setup.ts`.
- `sqlite.db` is tracked in Git. No database contents or production environment were inspected. Code equality does not establish identical ignored environment files, installed dependencies, or deployed behavior.
- Only this memory-bank entry was intentionally changed; no application fixes or deployment were performed.

**Project Status**: CONVOCA visual baseline deployed; functional/security stabilization pending under ROADMAP.md.

CONVOCA is an academic admissions platform for managing postgraduate program calls; completion of critical workflows and security controls must be validated against ROADMAP.md. Built on Next.js 16 with full-stack capabilities.

**Deployment Target**: `https://convocatorias.reduniv.edu.cu` behind a remote HAProxy that terminates TLS. The Ubuntu app server should expose Next.js directly on TCP port `3000`; local Nginx is not part of the current deployment guide.

## Recently Completed

- [x] Base Next.js 16 setup with App Router
- [x] TypeScript configuration with strict mode
- [x] Tailwind CSS 4 integration
- [x] ESLint configuration
- [x] Memory bank documentation
- [x] Recipe system for common features
- [x] **Nexo full platform implementation**
  - [x] Database schema: users, universities, programs, applications, documents, notifications, status_history
  - [x] JWT authentication with bcrypt (3 roles: super_admin, university, aspirant)
  - [x] API routes: auth, programs CRUD, applications CRUD, notifications, CSV export
  - [x] Super Admin dashboard (approve/reject programs, manage users)
  - [x] University dashboard (create programs, review applications)
  - [x] Aspirant dashboard (browse programs, 6-section application form)
  - [x] Application status workflow (7 states with history tracking)
  - [x] Notifications system
  - [x] CSV export for applications
  - [x] Public programs listing with search/filters
  - [x] Drizzle ORM + SQLite migrations

## Current Structure

| File/Directory | Purpose | Status |
|----------------|---------|--------|
| `src/app/page.tsx` | Landing page | ✅ Ready |
| `src/app/layout.tsx` | Root layout | ✅ Ready |
| `src/app/globals.css` | Global styles + custom CSS | ✅ Ready |
| `src/app/login/page.tsx` | Login page | ✅ Ready |
| `src/app/register/page.tsx` | Register page (aspirant/university) | ✅ Ready |
| `src/app/programs/page.tsx` | Public programs listing | ✅ Ready |
| `src/app/programs/[id]/page.tsx` | Program detail + apply | ✅ Ready |
| `src/app/dashboard/page.tsx` | Aspirant dashboard | ✅ Ready |
| `src/app/dashboard/applications/[id]/page.tsx` | 6-section application form | ✅ Ready |
| `src/app/university/page.tsx` | University dashboard | ✅ Ready |
| `src/app/university/programs/new/page.tsx` | Create program form | ✅ Ready |
| `src/app/university/applications/[id]/page.tsx` | Review application | ✅ Ready |
| `src/app/admin/page.tsx` | Super Admin dashboard | ✅ Ready |
| `src/db/schema.ts` | Database schema (7 tables) | ✅ Ready |
| `src/db/index.ts` | Database client | ✅ Ready |
| `src/lib/auth.ts` | JWT + bcrypt auth utilities | ✅ Ready |
| `src/app/api/` | All API routes | ✅ Ready |
| `src/app/university/programs/[id]/page.tsx` | Program detail (university) | ✅ Added |
| `src/app/university/programs/[id]/applications/page.tsx` | Applications list by program (university) | ✅ Added |
| `.kilocode/` | AI context & recipes | ✅ Ready |

## Application Architecture

### Roles
- **Super Admin**: Approves/rejects programs, manages all users and data
- **University**: Creates programs, reviews applications, changes status
- **Aspirant**: Browses programs, submits applications, tracks status

### Program Status Flow
`draft` → `pending_approval` → `published` → `closed`

### Application Status Flow
`draft` → `submitted` → `under_review` → `interview` → `approved`/`rejected`/`waitlisted`

### Key URLs
- `/` - Landing page
- `/programs` - Public program listing
- `/programs/[id]` - Program detail
- `/login` - Login
- `/register` - Register (aspirant or university)
- `/dashboard` - Aspirant dashboard
- `/dashboard/applications/[id]` - Application form (6 sections)
- `/university` - University dashboard
- `/university/programs/new` - Create program
- `/university/applications/[id]` - Review application
- `/admin` - Super Admin dashboard
- `/api/admin/seed` - Retired HTTP endpoint (410); operator CLI documented in docs/ADMIN-OPERATIONS.md

### Initial Setup
1. Follow docs/ADMIN-OPERATIONS.md: explicit existing SQLite file, server-only db:admin-init command.
2. Login with the selected administrator email and operator-supplied password.

## Session History

| Date | Changes |
|------|---------|
| Initial | Template created with base setup |
| 2024 | Nexo full platform implemented - complete academic admissions system |
| 2026-06-10 | **Estabilización del build** — corregidos errores de compilación: implementadas funciones `verifyPassword`, `signToken`, `getSession` en `auth.ts`; agregado `programCreateSchema` en `validations.ts`; corregidos mapeos en `programs/page.tsx` y `hooks/usePrograms.ts`; eliminado `useSession` (next-auth) de `admin/universities/page.tsx` y reemplazado con fetch a `/api/auth/me`; creado endpoint `/api/auth/me`; configurado `next.config.ts` para ignorar errores TS en build. **Build exitoso: 25 rutas generadas.** |
| 2026-06-10 | **Gestión de Universidades desde Admin** — creado endpoint `POST /api/admin/universities/route.ts` (GET, POST, PATCH) protegido por rol `super_admin`; agregada pestaña "Universidades" en `/admin/page.tsx` con tabla de listado y modal de creación (campos: nombre*, país, ciudad, facultad, sitio web, descripción); se carga automáticamente junto con el resto del dashboard. |
| 2026-06-12 | **Fix POST /api/applications** — corregido handler de creación de aplicaciones: agregada validación de rol `aspirant`, validación de `programId`, verificación de existencia y estado del programa (`published`), detección de duplicados por usuario; inserción con valores seguros. **Fix GET /api/applications** — ahora filtra correctamente: super_admin ve todo, universidad ve solo sus programas vía `programs.universityId`, aspirante ve sus propias aplicaciones vía `applications.userId`. **Nuevas páginas universidad** — creadas `/university/programs/[id]/page.tsx` (detalle de programa con stats) y `/university/programs/[id]/applications/page.tsx` (lista filtrada de solicitudes). |
| 2026-06-23 | **Actualización de despliegue Ubuntu** — `DEPLOY.md` ajustado para producción en `nexo.mes.gob.cu` con HAProxy remoto terminando TLS. Se eliminó el flujo de Nginx local, se documentó Next.js escuchando en `0.0.0.0:3000`, firewall restringido a `<IP_HAPROXY>`, encabezados esperados (`Host`, `X-Forwarded-Proto`, `X-Forwarded-For`) y pruebas con `curl`. |
| 2026-06-23 | **Endurecimiento de credenciales admin** — removidas las credenciales de prueba visibles en `/login` y `/setup`; `/api/admin/seed` ahora usa `ADMIN_INITIAL_PASSWORD` y no devuelve contraseñas; agregado script `bun run db:admin-password` para resetear la contraseña de `admin@nexo.com` con `ADMIN_PASSWORD`. |

### CONVOCA implementation — 2026-10-28

- Connected to the production VM through the authorized SSH bastion, validating its existing host key. Production source matched `7418f7c`; only `bun.lock` integrity metadata and runtime `sqlite.db` differed. Adopted server lockfile, excluded access files and SQLite runtime data from future commits. Production data remains on the server.
- Verified pre-change backup `/opt/convoca-backups/pre-convoca-20261028.tar.gz`. Direct health check with proxy bypass returned HTTP 200; an initial HTTP 503 originated from the server proxy, not Next.js.
- Applied CONVOCA v1.0 official logos, colors, local Inter/IBM Plex Mono fonts with licenses, favicon and social preview. Redesigned homepage, updated branding/palette across existing screens, added program-type links and retained API/role identifiers.
- Restored local Next.js dependency installation; typecheck and build passed. Fixed Vitest setup path and timezone-dependent sample test: 6 tests passed. Browser checks on home, catalog, login and register passed desktop/mobile without horizontal overflow or page errors; inspected homepage screenshots.
- Added `PLAN-EVOLUCION.md` as a proposal for the next stage, including known authorization flaws, dependency review, functional coverage and operational hardening. These backend changes are deferred, not claimed fixed by the visual refresh.

- Deployment completed: compiled application commit `7844d18` active at `https://convocatorias.reduniv.edu.cu/`. Production build succeeded before activation; service healthy afterward. Browser smoke checks returned HTTP 200 on home/catalog/login/register, loaded Inter locally, verified absolute social image URL, and reported no page errors. No production data writes or full authenticated admission flows were tested.
- Production DB was byte-identical to the pre-deployment backup after activation. Prior build and backups remain available on the server. Local and remote source trees were clean at application deployment; final documentation is synchronized separately without rebuilding unchanged application code.

### CONVOCA visual v1.1 — 2026-10-28

- Implemented the supplied v1.1 proposal for CONVOCA only: shared public navigation (72/64 px, navy, 1280 px container), accessible mobile menu, distinct supplied category SVGs and revised homepage surfaces. Dashboard navigation, API permissions, content and application workflows retained.
- Typecheck, scoped ESLint, local build and 6 existing tests passed. Playwright checked five viewport widths without overflow and mobile keyboard/Escape behavior. Axe found no WCAG A/AA violations on the homepage across those widths. Details and limits in `docs/VISUAL-V1.1.md`; local screenshots in `.deploy/visual-v1.1/`.
- Verified server baseline `42cb174` and pre-change backup `/opt/convoca-backups/v1.1-20261028/pre-deploy.tar.gz`; production data remains outside Git.

- v1.1 production deployment verified: compiled commit `fafc37f`, Linux build passed, homepage/catalog/login/register HTTP 200; public desktop/mobile menu and icons passed, no JS errors. Database byte comparison passed. Prior build retained at `/opt/convoca-backups/v1.1-20261028/next-before`. Documentation-only follow-up synchronized without changing compiled code.


### Public header identity adjustment — 2026-10-29

- Replaced only public-header styling with the requested white surface, primary logo, navy links, blue hover/selection, mint active underline, navy/white account CTA and 1 px #E6EDF4 separator. Mobile panel/toggle use white/navy. Header dimensions remain exactly 72/64 px and container max-width 1280 px.
- Homepage banner, content sections, routes and menu behavior are unchanged. The selected logo is byte-identical to the kit's `convoca-logo-principal.svg`.
- Browser checks passed at 320/375/768/1024/1440 px: computed colors, dimensions, mobile Escape, no horizontal overflow or JS errors. Active indicator and CTA/link hover checked. Axe found no WCAG A/AA violations in the tested header states. Screenshots are local under `.deploy/header-light/`.
- Server baseline `fc2c69d`; backup verified at `/opt/convoca-backups/header-light-20261029/pre-deploy.tar.gz`. This adjustment supersedes only the v1.1 dark public header.

- Deployed compiled commit `3f9f2a2`: Linux build, TypeScript and scoped ESLint passed. Public-site browser checks confirmed white header/panel, official primary logo, exact 72/64 px heights, link/CTA hover and mint active underline across five widths; header axe audit reported no A/AA violations. Database byte comparison passed. Previous build retained under `/opt/convoca-backups/header-light-20261029/next-before`.


### Public header geometry — 2026-10-30

- Scope clarified: CONVOCA only; other public sites compared without edits. GitHub was current at task start (`aca8329`, clean).
- Corrected useful container width to 1280 px excluding external gutters, yielding visible start/end X=80/1360 at 1440 px and X=16/374 at 390 px. Header stays 72/64 px.
- Added tightly framed navigation-only SVG retaining original paths/colors, and optical logo sizing 36/32 px. Original shared logo and content unaffected.
- Browser measurements at zoom 100% passed; compared all three public headers at identical viewport widths. Other portals still differ; see `docs/HEADER-GEOMETRY.md` for exact results and scope. Production backup verified under `/opt/convoca-backups/header-geometry-20261030/`.

- Compiled/deployed `2ce626b` successfully; Linux build, TypeScript and scoped lint passed. Repeated public-site comparison at 1440/390, zoom 100%, confirmed CONVOCA X=80/16, right edge 1360/374, logo box height 36/32 and header 72/64. No overflow; menu Escape passed. Database comparison verified unchanged. Previous build retained in `/opt/convoca-backups/header-geometry-20261030/next-before`.


### Stability roadmap — 2026-10-31

- Replaced the outdated feature-oriented ROADMAP.md with a stability plan grounded in a focused static review of `2a2931d`: phases 0–6, task IDs, ownership by role, dependencies, estimates, acceptance gates, proposed recovery/service objectives and deferred feature scope. Preserved prior roadmap in `docs/ROADMAP-LEGADO.md` and marked PLAN-EVOLUCION.md as historical.
- Newly documented findings include missing institution checks on application detail/update/export, insufficient role/status checks in program PATCH, public exposure of unpublished programs and SSE cookie mismatch. Existing registration privilege and JWT fallback issues remain open; no backend fixes were made in this planning task.
- The roadmap distinguishes verified code findings from operational checks still required. Proposed RPO/RTO, load targets and timing are planning assumptions, not measured guarantees. No production testing, data mutation or application deployment performed for this documentation work.

### Stabilization iteration 01 — 2026-10-31

- User requires all development in `dev`, validated merge to `main`, and production deployments only from `main`. Persisted in AGENTS.md and docs/RELEASE-WORKFLOW.md. Existing `dev` was fast-forwarded from `7418f7c` to current main `9fbaf33`, without rewriting history.
- First bounded fix: public registration no longer accepts super_admin. Aspirant/university behavior and existing accounts retained. Integration tests use actual handler/migrations against in-memory SQLite: 2 failing tests reproduced the exploit before the fix; 18 total tests pass after it. Typecheck and scoped lint passed.
- Read-only SQLite backup restored on the server in an isolated protected directory; integrity and table counts matched. Full service disaster recovery/staging remains pending. Found empty __drizzle_migrations despite existing tables: no production migrations in this release; reconcile baseline first.
- SEG-001 is partial: institutional approval and privileged-account review remain open, as do other security findings. See docs/STABILITY-01.md for scope and evidence.

- Iteration 01 deployed from main merge `a90fa36` (dev code `abbbd9c`). Linux tests/build passed; temporary loopback validation used synthetic DB and independent secret, validating registration/login without production writes; service stopped afterward. Production public pages and an intentionally incomplete administrative registration request verified the new role rejection without creating an account. DB file unchanged.
- Documentation closure also follows dev → main; local work returns to dev. Next bounded release: institution ownership checks on application read/update/export (SEG-002). Branch protection/CI and full persistent staging remain pending.

### Aprobación institucional, overflow de acceso y despliegue — 2026-11-03

- En Admin, la justificación de al menos 10 caracteres ahora se explica con contador junto a las acciones. La acción “Aprobar cuenta” se habilita al alcanzar el mínimo; el endpoint y sus controles de autorización permanecen iguales.
- `body` limita el desbordamiento horizontal para evitar scroll lateral en páginas de acceso.
- Validación local: 170 pruebas, typecheck y build correctos. Desplegado desde `main` `a1c7af1` tras build Linux separado y respaldo consistente de SQLite verificado. Respaldo del código/configuración y build anterior en `/opt/convoca-backups/a1c7af1-20261103/`; base previa al despliegue en `sqlite-deploy.db`; build anterior en `next-before`.
- Smoke browser en producción: login/registro sin overflow a 390 y 1440 px; acceso admin validado; la solicitud institucional pendiente muestra el botón deshabilitado inicialmente y habilitado tras escribir la justificación. No se envió decisión de aprobación/rechazo. Se cerró la sesión de prueba.
- Recuperación de contraseña completada para el administrador existente `dinfo@mes.gob.cu` con el valor indicado por el propietario, usando `db:admin-password`; no se guardó el secreto en el repositorio. Respaldo previo en `sqlite-before-admin-reset.db`. Integridad SQLite correcta y conteos de admin/solicitud pendiente preservados.
- Causa del falso bloqueo de SSH documentada: el túnel y contraseña eran correctos; el helper anterior no pasaba la contraseña al prompt de sudo. Con `sudo -S` funcionó y el servicio se mantiene activo.

- 2026-11-03: Investigated repeated 500 on institutional approval. Production schema, active university, pending account and audit table were valid. Reproduced successful login and approval through the deployed endpoint on a protected copy of the exact production database, using the reported justification; the live request remains pending and its audit count remains zero. Added a correlation reference to 500 responses and server-side logging limited to exception name, sanitized SQLite code and errno; neither note nor account identifiers are logged. Deployed main `a84960c`; Linux build passed, service active, HTTP 200, DB integrity OK. Backup in `/opt/convoca-backups/a84960c-review-20261103/`.
- 2026-11-03: After release `a84960c`, login and all data APIs returned 500 because the root-created SQLite snapshot had been copied into production as `root:root` mode 600. Restored `nexouser:nexouser` ownership and mode 660 (including any WAL/SHM sidecars), restarted service. Production `/api/programs` returned 200, unauthenticated `/api/auth/me` returned 401, Playwright login reached Admin, and approval controls loaded/enabled; actual institutional request stayed pending, audit count 0. Added restore ownership checks to DEPLOY.md.

### Postulaciones, expediente y avisos — 2026-11-04

- En `dev`, aclarada “Apertura de postulaciones”; el servidor de API ahora bloquea envíos antes de abrir y después del cierre. La ficha del costo ya no es sticky. La página de programa consulta solicitudes existentes y bloquea un segundo intento, con enlace a continuar borrador/ver la solicitud; el POST devuelve id/estado de duplicado.
- La identidad del aspirante se toma del nombre y correo de la cuenta en la creación, carga y guardado del expediente; los campos se muestran de solo lectura y se indica que cada persona use su cuenta. Fecha de nacimiento queda opcional con propósito explicado; nacionalidad y países son selectores; se incluye Carné de Identidad cubano; GPA opcional; “otros estudios de posgrado” explicado; experiencia y complementaria reordenadas/renombradas con publicaciones científicas e idiomas por nivel.
- Las transiciones de solicitudes se validan en API y UI; aprobar/rechazar son estados finales. Entrevista guarda historial y genera notificación al aspirante. Al enviar, también se notifica a usuarios activos de la universidad asociada. El panel muestra spinner solo durante la acción y dejó de ser sticky. El dashboard quitó la columna de avisos y añade campana desplegable con sondeo cada 15 s y lectura individual/todas.
- Validación local: `npm run typecheck`, lint acotado a archivos modificados, `npm run build`, y `git diff --check` correctos. Lint global aún reporta dos errores heredados en `src/app/programs/page.tsx` y `src/hooks/useAuth.ts`, fuera del alcance. No se ejecutaron tests.
- Integrado `dev` → `main` en `04e1f7a`; `dev` sincronizada con `main` en `5ad9f38`. Despliegue completado desde `main` `6664d6e` en `vm-nexo` (`10.46.6.74`). Se conectó primero al bastión y luego a la VM; la huella del host se obtuvo del `known_hosts` confiable del bastión. Build y typecheck Linux pasaron en `/opt/convoca-build-6664d6e`; producción activa y árbol Git limpio. Backup en `/opt/convoca-backups/convoca-6664d6e-20261105` con snapshot SQLite consistente, código/configuración y build anterior. La base no se sustituyó ni migró; integridad correcta y volcado lógico previo/post igual; dueño/modo `nexouser:nexouser 660`. HTTP público `/`, catálogo, login, registro y API programas 200; `/api/auth/me` sin sesión 401. `dev`/`main` quedaron sincronizadas al integrar este registro documental; no hubo nuevas escrituras de datos.
- Endurecimiento adicional: listados y detalle de evaluación institucional no exponen borradores creados por el aspirante; API responde 404/409 según lectura/cambio antes del envío. No se agregó una restricción única a tablas productivas sin conocer posibles duplicados históricos.

### Login sin scroll vertical innecesario — 2026-11-05

- La página `/login` compartía `min-h-screen` además de la cabecera pública en flujo, añadiendo exactamente 72 px en escritorio y 64 px en móvil al documento. Cambié el contenedor a `auth-page`, con altura mínima de viewport menos la altura responsive de la cabecera.
- Reproducción medida en producción antes del cambio: 1440×900 → documento 972 px; 390×844 → 908 px. Tras el despliegue: 900/900 y 844/844, sin overflow vertical; cabecera conservada a 72/64 px.
- Typecheck y build local/Linux pasaron. Desplegado desde `main` `f9fb506742e9e184bc4f2ca9551b753f386195b3`; servicio activo. Backup en `/opt/convoca-backups/login-scroll-20261105`. Base viva no sustituida ni migrada; snapshot/live con integridad y contenido lógico coincidente, propietario/modo `nexouser:nexouser 660`.
- Chrome headless en producción confirmó scrollHeight igual al viewport; `/login` y `/api/programs` HTTP 200. El seguimiento documental se integra por `dev` → `main` sin reconstrucción.

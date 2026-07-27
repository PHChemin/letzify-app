# Product Requirements Document (PRD) — Letzify Mobile

**Product:** Letzify (Visual Identity Management) — Android app  
**Version:** 1.0.0  
**Status:** Defined (offline MVP scope)  
**Related web docs:** [PRD](https://github.com/PHChemin/letzify/blob/develop/docs/prd.md) · [SDD](https://github.com/PHChemin/letzify/blob/develop/docs/sdd.md)  
**Delivery map:** [delivery.md](./delivery.md)

---

## 1. Vision and goal

**Letzify (web)** is a full-cycle platform for managing visual identity, aimed at designers. It centralizes branding projects in one place—color palettes, typography, and visual assets—so consistency is kept across deliverables, versions, and clients.

**Letzify Mobile** is a second way to use the same product: the convenience of a phone app. Designers can create and consult branding projects **without network access**, using the device as a local workspace that later can sync with the backend (Phase 4+).

**Primary audience today:** the author (portfolio + learning Android).  
**Product persona for the app:** Designer (single local user on device). Admin and Client roles are **out of the offline MVP** but the domain and docs must stay expandable for them later.

**Why native mobile (beyond learning):** quality of life—open projects on the phone offline, without depending on a browser or connectivity.

**UI language:** Portuguese (pt-BR).  
**Docs, code, commits, and PRs:** English (portfolio / industry norm). Existing GitHub issue bodies remain in Portuguese.

---

## 2. Ubiquitous language

| Term | Meaning |
| --- | --- |
| Brand project | Root entity that groups palette, typography, and assets for one brand |
| Palette | Named set of colors belonging to a project |
| Palette color | Single color entry (hex and/or RGB required; CMYK optional) |
| Typography | Font choice and metadata for a project |
| Visual asset | Brand file (logo, icon, etc.) stored as an **app-owned copy** on device |
| Offline-first | Create / edit / query work fully without internet (Phases 0–3) |
| Sync (future) | Push/pull local data with a remote backend after authentication (Phase 4+) |

Domain entity names match the web SDD: `BrandProject`, `ColorPalette`, `PaletteColor`, `Typography`, `VisualAsset`.

---

## 3. Actors and permissions

| Actor | Offline MVP (Phases 0–3) | Future (Phase 4+) |
| --- | --- | --- |
| **Designer** | Implicit single local user; full CRUD on local data | Authenticated designer; sync ownership |
| **Admin** | Not present | Platform governance (web-aligned) |
| **Client** | Not present | Read / share flows (e.g. share with clients in late phases) |
| **System** | Local persistence, validation, file copies | Auth, sync queue, background workers |

**Constraints for MVP:**

- No multi-user on one device.
- No login in Phases 0–3.
- Ownership fields (`ownerId`, `uploadedById`) are **omitted** from the local schema until Phase 4, so they can be introduced cleanly when auth exists (nullable / mapped to remote user). Prefer this over a fake `"local-user"` that must be migrated later.

---

## 4. Scope, user stories, and MoSCoW (offline MVP)

> Offline MVP = tag `v0.1.0-offline` (Phases 0–3). A story is Done only when all acceptance criteria pass and the linked GitHub issues are closed.

### MUST — US-M01: Brand projects (CRUD)

**Actor:** Designer  
**Story:** As a designer, I want to create, list, edit, and delete brand projects offline so I can manage identities on my phone without internet.

**Acceptance criteria:**

- [ ] Full CRUD for `BrandProject` persists after process kill and device reboot.
- [ ] Works in Airplane Mode after install.
- [ ] Fields aligned with web: `id`, `name`, `slug`, `description`, `status`, `createdAt`, `updatedAt` (no `ownerId` until Phase 4).
- [ ] `name` is required; `description` optional.
- [ ] `slug` is derived from `name` (lowercase, hyphen-separated; document exact rule in implementation).
- [ ] `status` is one of: `alignment` | `in-progress` | `finished`.
- [ ] Project names are **not** required to be unique on device (same rule spirit as web across users).
- [ ] Deleting a project deletes related palettes, colors, typographies, and assets (**cascade**), including asset files under app storage.

**Traceability:** [LETZ-010](https://github.com/PHChemin/letzify-app/issues/5)–[LETZ-014](https://github.com/PHChemin/letzify-app/issues/9)

### MUST — US-M02: Palettes and colors

**Actor:** Designer  
**Story:** As a designer, I want to manage palettes and colors per project offline so brand colors stay consistent.

**Acceptance criteria:**

- [ ] CRUD for `ColorPalette` scoped to a project.
- [ ] CRUD for `PaletteColor` scoped to a palette.
- [ ] `isPrimary` is **per palette** (at most one primary palette semantics as implemented; flag lives on palette).
- [ ] Each color requires **either** valid `#RRGGBB` hex **or** RGB value (both may be stored; at least one required).
- [ ] CMYK is optional.
- [ ] Airplane Mode / persistence same as US-M01.

**Traceability:** [LETZ-020](https://github.com/PHChemin/letzify-app/issues/10)–[LETZ-021](https://github.com/PHChemin/letzify-app/issues/11), polish [LETZ-024](https://github.com/PHChemin/letzify-app/issues/14)

### MUST — US-M03: Typography

**Actor:** Designer  
**Story:** As a designer, I want to register typographies per project offline so font decisions are documented with the brand.

**Acceptance criteria:**

- [ ] CRUD for `Typography` with fields aligned to web: `name`, `fontFamily`, `provider` (free text — source of the font), `category` (e.g. sans-serif, serif), optional `weightMin` / `weightMax`.
- [ ] Google Fonts download/preview is **not** required in the offline MVP; treat as a late enhancement.
- [ ] Airplane Mode / persistence same as US-M01.

**Traceability:** [LETZ-022](https://github.com/PHChemin/letzify-app/issues/12), polish [LETZ-024](https://github.com/PHChemin/letzify-app/issues/14)

### MUST — US-M04: Visual assets (local copies)

**Actor:** Designer  
**Story:** As a designer, I want to import brand images into a project offline so logos and related files live with the identity—without touching the original gallery file.

**Acceptance criteria:**

- [ ] User picks a file via system Photo Picker / SAF; the app **copies** it into app-private storage.
- [ ] Original URI/file is never mutated or deleted by the app.
- [ ] Metadata persisted (name, asset type, local path, mime, size; checksum optional).
- [ ] Preview in UI; delete removes **Room row + local copy** only.
- [ ] Soft limit ~**10 MB** per file; reject or warn above limit.
- [ ] `assetType` is a designer-oriented classification (e.g. logo, icon, photo, other). Concrete enum values may be refined during implementation and documented in the SDD when locked.
- [ ] Accepted formats: common designer image types (PNG, JPEG, WebP; SVG if feasible—document final allow-list in SDD/implementation).

**Traceability:** [LETZ-023](https://github.com/PHChemin/letzify-app/issues/13), polish [LETZ-024](https://github.com/PHChemin/letzify-app/issues/14)

### SHOULD — US-M05: Search and sort projects

**Actor:** Designer  
**Story:** As a designer, I want to find projects by text and see newest first so navigation stays fast as the list grows.

**Acceptance criteria:**

- [ ] Search by name/description (local).
- [ ] Default sort: most recently updated (or created) first.
- [ ] Empty search result is distinct from empty library.

**Traceability:** [LETZ-030](https://github.com/PHChemin/letzify-app/issues/15)

### COULD — US-M06: Demo seed data

**Actor:** Designer (demo / portfolio)  
**Story:** As a presenter, I want optional demo projects on first launch so demos look complete without manual setup.

**Acceptance criteria:**

- [ ] Idempotent seed (does not duplicate).
- [ ] Toggleable / gated by a DataStore flag.
- [ ] Realistic sample project data.

**Traceability:** [LETZ-031](https://github.com/PHChemin/letzify-app/issues/16)

### Future (not offline MVP) — tracked for roadmap clarity

| Theme | MoSCoW vs full product | Phase |
| --- | --- | --- |
| Google account login | Future Must (product) | 4+ |
| Biometric unlock | Future Should | 5 |
| Share with clients | Future Could / late Must | late 5 / post |
| Auth + sync engine | Future Must | 4 |
| FCM, Crashlytics, a11y polish, dark theme | Future Should | 5 |

These are **goals of later phases**, not non-goals of the product.

---

## 5. Business rules (offline)

| ID | Rule |
| --- | --- |
| **BR-M01** | Palettes, typographies, and assets always belong to a valid project. |
| **BR-M02** | Deleting a project cascades to all related rows and asset files in app storage. |
| **BR-M03** | Assets are always **copies** under app control; originals outside the app are never modified. |
| **BR-M04** | Project `name` uniqueness is **not** enforced on device. |
| **BR-M05** | Hex, when provided, must match `#RRGGBB`. Color entry requires hex **or** RGB. |
| **BR-M06** | Local UUIDs identify entities; remote ids appear only when sync is designed (Phase 4 ADR). |
| **BR-M07** | Phases 0–3 must not depend on network, auth tokens, or remote APIs. |

---

## 6. Non-goals (through completion of all planned phases)

Explicitly **out of product scope** even after Phases 0–5:

- Advanced in-app image editing
- Real-time collaboration / simultaneous visual editing
- Marketplace of branding templates
- Shipping the web client as a mobile PWA instead of (or as) this native app

**Not non-goals** (they are later-phase goals): login, sync, biometrics, FCM, Crashlytics, accessibility pass, dark theme, Google Fonts integration, client sharing.

---

## 7. Non-functional requirements

| Area | Requirement |
| --- | --- |
| Offline | After install, core journeys work in Airplane Mode (Phases 0–3). |
| Persistence | Data and asset copies survive app process death and device reboot (Room + app files). |
| Performance | UI should feel smooth for typical designer workloads (small–medium project sets; not large media libraries). Target: fluid lists and navigation under normal use. |
| Accessibility | TalkBack / a11y polish in **Phase 5** only for the planned backlog. |
| Theming | Dark theme in **Phase 5** only. |
| Platform | `minSdk` **26** (Android 8.0+): covers modern APIs used by Compose/Photo Picker patterns while keeping a wide device set. Exact AGP/Kotlin = current LTS/stable at scaffold time ([LETZ-002](https://github.com/PHChemin/letzify-app/issues/2)). |
| Quality | Unit tests + CI (lint + unit tests + `assembleDebug`) by Phase 3. |
| Secrets | No secrets in git; Firebase/API keys only when Phase 4+ lands. |

---

## 8. Evolution: auth and sync (explicitly post-MVP)

- **Backend choice (NestJS vs Firebase vs other):** undecided → decided in [LETZ-040](https://github.com/PHChemin/letzify-app/issues/20) ADR.
- **Sync strategy (manual queue vs WorkManager vs both):** decided together with the backend ADR.
- **Login optional:** user may stay local-only; after login, sync runs; conflict / merge rules are defined in Phase 4, not in this PRD.
- **Schema evolution fields** (`remoteId`, `syncedAt`, pending ops, etc.): documented as future work; not required in offline Room schema.

Offline MVP docs must never present JWT, login screens, or network sync as Phase 0–3 deliverables.

---

## 9. Traceability: mobile stories → GitHub issues

| Story | Issues | Milestone |
| --- | --- | --- |
| Docs (this PRD/SDD) | [#1](https://github.com/PHChemin/letzify-app/issues/1) LETZ-001 | Phase 0 |
| Scaffold / theme / nav | [#2](https://github.com/PHChemin/letzify-app/issues/2)–[#4](https://github.com/PHChemin/letzify-app/issues/4) | Phase 0 |
| US-M01 Projects | [#5](https://github.com/PHChemin/letzify-app/issues/5)–[#9](https://github.com/PHChemin/letzify-app/issues/9) | Phase 1 |
| US-M02 Palettes | [#10](https://github.com/PHChemin/letzify-app/issues/10)–[#11](https://github.com/PHChemin/letzify-app/issues/11) | Phase 2 |
| US-M03 Typography | [#12](https://github.com/PHChemin/letzify-app/issues/12) | Phase 2 |
| US-M04 Assets | [#13](https://github.com/PHChemin/letzify-app/issues/13) | Phase 2 |
| Branding polish | [#14](https://github.com/PHChemin/letzify-app/issues/14) | Phase 2 |
| US-M05 Search | [#15](https://github.com/PHChemin/letzify-app/issues/15) | Phase 3 |
| US-M06 Seed | [#16](https://github.com/PHChemin/letzify-app/issues/16) | Phase 3 |
| Tests / CI / README portfolio | [#17](https://github.com/PHChemin/letzify-app/issues/17)–[#19](https://github.com/PHChemin/letzify-app/issues/19) | Phase 3 |
| Auth + sync | [#20](https://github.com/PHChemin/letzify-app/issues/20)–[#24](https://github.com/PHChemin/letzify-app/issues/24) | Phase 4 |
| Platform extras | [#25](https://github.com/PHChemin/letzify-app/issues/25)–[#28](https://github.com/PHChemin/letzify-app/issues/28) | Phase 5 |

### Diff vs web PRD (domain alignment)

| Topic | Web | Mobile offline |
| --- | --- | --- |
| Domain entities | Same branding model | Same names/fields where local |
| Auth / JWT / roles | MVP Must | Phase 4+ |
| Storage | PostgreSQL + object URLs | Room + app-private files |
| Actors | Admin, Designer, Client | Designer local only |
| Ownership FKs | `ownerId`, `uploadedById` | Deferred until sync |
| Collaboration / marketplace / advanced edit | Non-goals | Same non-goals |

---

## 10. Success criteria for offline MVP (`v0.1.0-offline`)

- Designer can complete project → palette → typography → asset journey fully offline.
- Cascade delete and asset-copy rules hold.
- CI green; basic unit tests present; README explains setup and architecture.
- Docs clearly separate offline MVP from future sync/auth.

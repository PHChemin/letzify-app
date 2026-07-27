# Software Design Document (SDD) — Letzify Mobile

**Product:** Letzify Android (Kotlin + Jetpack Compose)  
**Version:** 1.0.0  
**Status:** Ready for Phase 0–3 implementation  
**Product requirements:** [prd-mobile.md](./prd-mobile.md)  
**Web domain reference:** [SDD (web)](https://github.com/PHChemin/letzify/blob/develop/docs/sdd.md)  
**Delivery map:** [delivery.md](./delivery.md)

---

## 1. Architectural decisions (locked for Phases 0–3)

| Decision | Choice | Rationale |
| --- | --- | --- |
| Data strategy | **Local-first / offline-first** | Full CRUD without network; sync is Phase 4+ |
| UI toolkit | Jetpack Compose + Material 3 | Current Android UI standard |
| Presentation | MVVM (`ViewModel` + unidirectional UI state) | Clear testability; RN→Android mental model |
| Persistence | Room | Typed local SQL; Flow for reactive lists |
| DI | Hilt | Standard Android DI; testable repositories |
| Images | Coil | Compose-friendly image loading from file paths/URIs |
| Preferences | DataStore (Preferences) | Typed flags (e.g. demo seed done)—not for domain entities |
| Navigation | Navigation Compose | Nested project-centric graph (no global tab bar in MVP) |
| IDs | UUID v4 generated on device | Stable local identity; easier future sync mapping |
| Migrations (0–3) | `fallbackToDestructiveMigration` allowed | Schema still evolving; document reset behavior for testers |
| Domain models | Separate from Room entities | UI/ViewModel never talk to DAOs; mappers at repository boundary |

**Explicit non-decisions (Phase 4 ADR — LETZ-040):** auth provider, sync protocol, remote id / queue schema, migration off destructive strategy.

---

## 2. Layered architecture

```mermaid
flowchart TB
  subgraph ui [ui]
    Screens[Compose screens]
    VM[ViewModels + UiState]
    Nav[navigation]
    Theme[theme]
  end
  subgraph domain [domain]
    Models[domain models]
  end
  subgraph data [data]
    Repo[Repositories]
    Local[Room DAO / entities]
    Files[App file storage]
  end
  Screens --> VM
  VM --> Repo
  Repo --> Models
  Repo --> Local
  Repo --> Files
  Nav --> Screens
  Theme --> Screens
```

**Rules:**

- UI and ViewModels depend on repositories and domain models only.
- DAOs and Room entities stay inside `data`.
- No Retrofit/Ktor/Firebase in Phases 0–3.

---

## 3. Package structure

Recommended layout (Android application module):

```text
com.letzify.app/
  LetzifyApp.kt                 # @HiltAndroidApp
  MainActivity.kt
  di/                           # Hilt modules (Database, etc.)
  data/
    local/
      db/                       # AppDatabase, converters
      entity/                   # Room entities
      dao/
      file/                     # Asset copy / delete helpers
    repo/                       # Repository implementations + mappers
  domain/
    model/                      # BrandProject, ColorPalette, …
  ui/
    theme/                      # Color, Typography, Theme
    navigation/                 # NavHost, routes
    projects/
    palettes/
    typography/
    assets/
    common/                     # Shared composables, UiState helpers
```

Adjust package root (`com.letzify.app` vs similar) at scaffold time ([LETZ-002](https://github.com/PHChemin/letzify-app/issues/2)); keep the layer split above.

---

## 4. Data model (Room)

### 4.1 Entity dictionary (offline)

Aligned with web names; ownership FKs deferred.

| Domain (web) | Mobile entity | Notes |
| --- | --- | --- |
| `BrandProject` | `BrandProjectEntity` | No `ownerId` until Phase 4 |
| `ColorPalette` | `ColorPaletteEntity` | `isPrimary` per palette |
| `PaletteColor` | `PaletteColorEntity` | Hex **or** RGB required at validation layer |
| `Typography` | `TypographyEntity` | `provider` free text; `category` e.g. sans-serif |
| `VisualAsset` | `VisualAssetEntity` | `localPath` instead of remote `fileUrl` / `fileKey`; no `uploadedById` |

### 4.2 Status values (`BrandProject.status`)

| Value | Meaning |
| --- | --- |
| `alignment` | Aligning brand direction |
| `in-progress` | Active production |
| `finished` | Delivery complete |

Store as lowercase hyphenated strings (not SCREAMING_SNAKE).

### 4.3 ER diagram (offline Room)

```mermaid
erDiagram
    BRAND_PROJECT ||--o{ COLOR_PALETTE : contains
    BRAND_PROJECT ||--o{ TYPOGRAPHY : contains
    BRAND_PROJECT ||--o{ VISUAL_ASSET : contains
    COLOR_PALETTE ||--o{ PALETTE_COLOR : contains

    BRAND_PROJECT {
        string id PK
        string name
        string slug
        string description
        string status
        datetime createdAt
        datetime updatedAt
    }

    COLOR_PALETTE {
        string id PK
        string projectId FK
        string name
        string description
        boolean isPrimary
        datetime createdAt
        datetime updatedAt
    }

    PALETTE_COLOR {
        string id PK
        string paletteId FK
        string name
        string hexCode
        string rgbValue
        string cmykValue
        int sortOrder
        datetime createdAt
    }

    TYPOGRAPHY {
        string id PK
        string projectId FK
        string name
        string fontFamily
        string provider
        string category
        int weightMin
        int weightMax
        datetime createdAt
        datetime updatedAt
    }

    VISUAL_ASSET {
        string id PK
        string projectId FK
        string name
        string assetType
        string localPath
        string mimeType
        int fileSizeBytes
        string checksumSha256
        datetime createdAt
        datetime updatedAt
    }
```

### 4.4 Referential integrity

- Foreign keys with **ON DELETE CASCADE** from project → palettes / typographies / assets, and palette → colors.
- Repository (or coordinated DAO transaction) also deletes asset files under `filesDir` when rows are removed.

### 4.5 Visual assets vs web

| Web | Mobile (offline) |
| --- | --- |
| `fileUrl` / `fileKey` (remote object storage) | `localPath` under app-private storage |
| `uploadedById` | Deferred until auth |
| Shared CDN URL | Device-local copy only |

If the web API later needs a unified asset contract, map `localPath` → upload → `fileUrl`/`fileKey` during sync (Phase 4). Offline schema does not block that evolution.

### 4.6 Asset types and formats

- **`assetType`:** designer-oriented labels (candidates: `logo`, `icon`, `photo`, `other`). Final enum locked during [LETZ-023](https://github.com/PHChemin/letzify-app/issues/13) and reflected here.
- **Formats:** allow PNG, JPEG, WebP; evaluate SVG support when implementing.
- **Size:** soft max ~10 MB per file.

### 4.7 Migrations policy

**Phases 0–3:** `fallbackToDestructiveMigration()` is acceptable. Schema changes may wipe local DB on upgrade—acceptable while there are no production users. Call this out in README / PR notes when the schema changes.

**Phase 4+:** introduce real Room migrations before shipping sync/auth, so user data is preserved across upgrades.

---

## 5. File storage

| Concern | Design |
| --- | --- |
| Root | `context.filesDir` / `assets/{projectId}/` |
| Import | Photo Picker / SAF → copy bytes into root → persist `localPath` |
| Delete | Delete file + DB row |
| Never | Mutate or delete the user’s original gallery/document file |

---

## 6. Navigation (MVP)

**IA choice:** nested, project-centric (list → detail → section). **No global bottom tab bar** in the offline MVP; may be revisited later.

### Routes (stub in LETZ-004, filled in later phases)

| Route | Purpose |
| --- | --- |
| `projects` | Project list |
| `projectForm` / `projectForm/{id}` | Create / edit project |
| `projectDetail/{id}` | Project shell + section entry points |
| `palettes/{projectId}` (+ color editors as needed) | Palette CRUD |
| `typography/{projectId}` | Typography CRUD |
| `assets/{projectId}` | Asset list / import / preview |

Type-safe routes (Navigation Compose serialization APIs) are preferred when the scaffold supports them.

### Screens to document / implement

1. Project list (empty / content; later search)
2. Project form (create / edit)
3. Project detail (sections: Palettes | Typography | Assets)
4. Palette + color CRUD UI
5. Typography CRUD UI
6. Asset list + import + preview

---

## 7. Stack and libraries by phase

| Library | Phase | Role |
| --- | --- | --- |
| Kotlin, Compose, Material 3 | 0 | UI foundation |
| Navigation Compose | 0 | Graph / args |
| Room | 1–2 | Persistence |
| Hilt | 1 | DI |
| Coil | 2 | Image preview from disk |
| DataStore | 3 | Flags (seed, prefs) |
| Coroutines test / Turbine | 3 | Unit tests |
| Detekt or Android Lint | 3 | CI quality gate |
| WorkManager | 4 | Background sync (if chosen) |
| Auth client (TBD) | 4 | Login |
| BiometricPrompt | 5 | App lock |
| FCM / Crashlytics | 5 | Platform |

**Versions:** use current **stable / LTS** toolchains at the time of [LETZ-002](https://github.com/PHChemin/letzify-app/issues/2) (AGP, Kotlin, Compose BOM). Pin versions in Gradle; bump deliberately later.

**minSdk:** 26 (Android 8.0).

---

## 8. Design tokens (brand)

### Colors

| Role | Hex | Name |
| --- | --- | --- |
| Primary | `#6B4773` | Old Heliotrope |
| Accent | `#BB3F95` | Royal Fuchsia |
| Secondary | `#231F48` | Space Cadet |
| Secondary deep | `#560A39` | Tyrian Purple |
| Neutral surface | `#E0E1F6` | Lavender Mist |
| Neutral | `#FFFFFF` | White |

Tokens live in `ui/theme`; screens consume `MaterialTheme`, not raw hex literals.

### Typography

Sans-serif for UI (Inter / Poppins / system UI). Custom font files are optional; document the choice in the theme PR ([LETZ-003](https://github.com/PHChemin/letzify-app/issues/3)).

---

## 9. Cross-cutting quality

| Topic | Approach |
| --- | --- |
| UiState | Sealed types: Loading / Empty / Content / Error where applicable |
| Validation | ViewModel / domain rules (hex format, required name, color hex-or-RGB, file size) |
| Testing | Repository + at least one ViewModel by Phase 3 |
| CI | PR to `main`: lint + unit tests + `assembleDebug` |
| Git | Feature-branch workflow; see [delivery.md](./delivery.md) |

---

## 10. Future sync surface (informational only)

When Phase 4 starts, expect additive schema (examples only—finalized in ADR):

- `remoteId`, `syncedAt`, pending operation queue
- Reintroduce `ownerId` / uploader mapping after auth
- Asset upload path: local file → remote object → store `fileUrl`/`fileKey`

Until then, Room remains the **only** source of truth on device.

# Letzify App

Native Android app (**Kotlin + Jetpack Compose**) for managing visual identities—**offline-first**.

Letzify centralizes branding projects: color palettes, typography, and visual assets. The [web platform](https://github.com/PHChemin/letzify) is the full-cycle product; this app is a second surface—built for learning Android the same way the web stack was built for learning Node—and for using Letzify on a phone **without internet**.

| | |
| --- | --- |
| **Status** | Phase 0 — Foundation |
| **Offline MVP target** | `v0.1.0-offline` (Phases 0–3) |
| **UI language** | pt-BR |
| **Code / docs / PRs** | English |

---

## Documentation

| Doc | Purpose |
| --- | --- |
| **[PRD — Mobile](docs/prd-mobile.md)** | Vision, actors, user stories (MoSCoW), non-goals, NFRs, traceability |
| **[SDD — Mobile](docs/sdd-mobile.md)** | Layers, Room ER, packages, navigation, stack by phase |
| **[Delivery](docs/delivery.md)** | Epics, issues, PR combos, Git Feature Branch workflow |
| Issues | [github.com/PHChemin/letzify-app/issues](https://github.com/PHChemin/letzify-app/issues) |
| Milestones | [github.com/PHChemin/letzify-app/milestones](https://github.com/PHChemin/letzify-app/milestones) |
| Web product | [github.com/PHChemin/letzify](https://github.com/PHChemin/letzify) |

---

## Architecture (offline)

```mermaid
flowchart LR
  UI[Compose UI] --> VM[ViewModel]
  VM --> Repo[Repository]
  Repo --> Room[(Room)]
  Repo --> Files[App file storage]
```

Local Room + app-private asset copies are the source of truth through Phase 3. Login and sync land in Phase 4 (ADR first).

---

## Stack (target)

- Kotlin, Jetpack Compose, Material 3  
- MVVM + Hilt + Room + Navigation Compose  
- Coil (images), DataStore (flags)  
- Later: WorkManager, auth/sync (TBD), BiometricPrompt, FCM, Crashlytics  

---

## Roadmap

| Phase | Focus | Tag when done |
| --- | --- | --- |
| **0 — Foundation** | Docs, Compose scaffold, theme, nav stub | `v0.0.1-phase0` |
| **1 — Projects** | Room + Hilt + project CRUD | `v0.0.2-phase1` |
| **2 — Branding** | Palettes, typography, local assets | `v0.0.3-phase2` |
| **3 — Quality** | Search, seed, tests, CI, portfolio README | `v0.1.0-offline` |
| **4 — Auth & sync** | ADR → login → sync queue → WorkManager | `v0.2.0-sync` |
| **5 — Platform** | Biometrics, FCM, Crashlytics, a11y / dark theme | `v0.3.0-platform` |

---

## Start here (Phase 0)

1. [#1 LETZ-001](https://github.com/PHChemin/letzify-app/issues/1) — Mobile docs *(this PR)*  
2. [#2 LETZ-002](https://github.com/PHChemin/letzify-app/issues/2) — Android scaffold  
3. [#3](https://github.com/PHChemin/letzify-app/issues/3) + [#4](https://github.com/PHChemin/letzify-app/issues/4) — Theme and navigation (solo or allowed combo)

Workflow: **Git Feature Branch** — short-lived branch → PR → `main`. Details in [docs/delivery.md](docs/delivery.md).

---

## License / intent

Portfolio and learning project with production-minded structure: documented requirements, layered architecture, and issue-driven delivery.

---
name: Letzify Android Learning
overview: Plano de aprendizado e desenvolvimento do Letzify como app Android nativo (Kotlin + Jetpack Compose), offline-first com Room, issues versionadas via Git Feature Branch Workflow, e rubrica de review por PR para feedback de aprendizado.
todos:
  - id: fase-0-scaffold
    content: "Epic Fase 0: issues LETZ-001 a LETZ-004 (docs, scaffold, tema, nav)"
    status: pending
  - id: fase-1-projects-room
    content: "Epic Fase 1: issues LETZ-010 a LETZ-014 (Room, Hilt, CRUD projetos)"
    status: pending
  - id: fase-2-branding-entities
    content: "Epic Fase 2: issues LETZ-020 a LETZ-024 (paletas, tipografias, assets)"
    status: pending
  - id: fase-3-quality
    content: "Epic Fase 3: issues LETZ-030 a LETZ-034 (busca, testes, CI, README)"
    status: pending
  - id: fase-4-auth-sync
    content: "Epic Fase 4: issues LETZ-040 a LETZ-044 (auth, sync queue, WorkManager)"
    status: pending
  - id: fase-5-platform
    content: "Epic Fase 5: issues LETZ-050 a LETZ-053 (biometria, FCM, Crashlytics)"
    status: pending
isProject: false
---

# Letzify Android: Plano de Aprendizado e Desenvolvimento

## Decisão arquitetural (travada)

- **Fases 0–3:** app **local-first / offline-first** — criar, editar e consultar sem internet.
- **Fases 4–5:** **login + sync**, depois biometria, Firebase/FCM e telemetria.
- Domínio do [Letzify web](https://github.com/PHChemin/letzify): `BrandProject`, `ColorPalette`, `PaletteColor`, `Typography`, `VisualAsset`.
- Repo: [letzify-app](https://github.com/PHChemin/letzify-app).
- Ritmo: você está full-time no projeto — **prazos curtos e issues atômicas** (abaixo). Meta MVP offline (Fases 0–3): **~6 semanas**.

```mermaid
flowchart LR
  subgraph offline [Fases 0 a 3]
    UI[Compose UI]
    VM[ViewModel + Flow]
    Repo[Repository]
    Room[(Room DB)]
    UI --> VM --> Repo --> Room
  end
  subgraph online [Fases 4 a 5]
    Auth[Auth]
    Sync[Sync Engine]
    Remote[Backend]
    Auth --> Sync
    Sync --> Room
    Sync --> Remote
  end
  offline -->|"evolucao"| online
```

## Git Feature Branch Workflow (obrigatório)

Modelo clássico (não é GitFlow): **uma branch longa (`main`) + branches curtas de feature**. Cada issue vira uma feature branch e volta para `main` via Pull Request.

Branches:

- `main` — única branch de integração; sempre deve buildar; base de demos/entrevista.
- `feature/LETZ-XXX-slug` — **uma branch por issue** (preferencialmente **1 PR = 1 issue**).
- `chore/…` ou `docs/…` — só quando a issue for puramente docs/infra.
- **Sem `develop`**, sem `release/*` / `hotfix/*` neste projeto (isso seria GitFlow).

Fluxo por issue:

1. Issue aberta no GitHub (título = ID + nome; body = template abaixo).
2. `git checkout main && git pull && git checkout -b feature/LETZ-XXX-slug`
3. Commits pequenos, mensagens no imperativo (`Add Room BrandProject entity`).
4. PR para **`main`**: título `LETZ-XXX: …`, body com **o que aprendi** + **como testar** + auto-checagem da rubrica.
5. Review (eu atuo como revisor usando a rubrica da issue).
6. Merge em `main` após aprovação (squash ou merge commit — escolher um padrão e manter).
7. Apagar a feature branch após o merge.
8. Ao fechar um epic/fase: **tag** em `main` (ex.: `v0.0.1-phase0`, `v0.1.0-offline`) — não há PR de “release branch”.

```mermaid
flowchart LR
  mainBranch[main]
  feat[feature/LETZ-XXX]
  pr[Pull_Request]
  mainBranch --> feat
  feat --> pr
  pr --> mainBranch
```

Labels sugeridas: `phase-0` … `phase-5`, `learning`, `feature`, `infra`, `docs`, `blocked`.

Milestone = epic da fase (ex.: `Phase 0 — Foundation`).

### Template de Issue (copiar no GitHub)

```markdown
## Objetivo
…

## Escopo (fazer)
- [ ] …

## Fora de escopo
- …

## Aprender nesta issue
- …

## Como testar
1. …

## Rubrica de review (preencher na PR)
Ver critérios da issue no plano / na própria issue.
```

### Template de PR

```markdown
## Summary
- …

## Como testar
1. …

## O que eu aprendi (obrigatório)
- …

## Auto-avaliação (rubrica)
| Critério | Nota 1–5 | Nota |
|---|---|---|
| … | | |

## Checklist
- [ ] Roda no emulador sem crash
- [ ] Sem internet (Airplane Mode) quando aplicável
- [ ] Não há código de rede/auth nesta fase (0–3)
```

---

## Rubrica global de review (eu uso em toda PR)

Cada issue tem rubrica específica; estas dimensões são sempre avaliadas (nota **1–5** + feedback escrito):

| Dimensão | 5 significa |
|---|---|
| **Arquitetura** | UI não acessa DAO/DB; ViewModel não conhece Room types se o padrão do repo for domain/UI models; Repository é a porta |
| **Kotlin/Compose** | Null safety, sealed types para estado, coroutines no escopo certo, Compose idiomático (sem anti-patterns óbvios) |
| **Funcional** | Critérios de aceite da issue 100% cobertos; Airplane Mode ok nas fases offline |
| **UX mínima** | Empty / loading / erro (quando couber); navegação previsível; sem placeholder eterno sem justificativa |
| **Aprendizado** | Seção “O que eu aprendi” concreta; consegue explicar decisões no review |
| **Git** | 1 preocupação por PR; commits legíveis; branch nomeada; sem segredos |

**Nota de corte sugerida para merge:** média ≥ **3.5** e nenhum critério em **1**. Abaixo disso: request changes com tarefas objetivas.

---

## Stack alvo

- Kotlin, Jetpack Compose, Material 3
- MVVM + `ui` / `data` (+ `domain` leve quando ajudar)
- Coroutines + Flow/StateFlow, Room, Hilt, Navigation Compose, Coil, DataStore
- Depois: WorkManager, BiometricPrompt, Firebase Auth/FCM, HTTP client

Pacotes:

```text
…/letzify/
  LetzifyApp.kt
  di/
  data/local/  data/repo/
  domain/model/
  ui/theme/  ui/navigation/  ui/projects/  ui/palettes/
  ui/typography/  ui/assets/  ui/common/
```

## Mapa RN → Android

| Expo/RN | Android |
|---|---|
| Component / hooks | Composable + state |
| React Navigation | Navigation Compose |
| Context / Redux | ViewModel + UiState + Flow |
| AsyncStorage / SQLite | DataStore + Room |
| fetch / axios | Retrofit/Ktor (fase 4+) |
| SecureStore | Encrypted prefs / Keystore |
| Notifications | FCM |
| LocalAuthentication | BiometricPrompt |
| ImagePicker / FileSystem | SAF + Coil + app storage |

## Como usar IA (eixo paralelo)

1. Docs/issue antes de código.
2. Você define intenção e estados de UI; IA implementa no padrão do repo.
3. Você revisa camadas antes de abrir PR.
4. Prompt com arquivos existentes; peça o *porquê*.
5. Na PR, escreva o aprendizado com suas palavras (isso eu avalio).

---

# Backlog por fase (Epics + Issues)

Prazos assumem **dedicação full-time** (~5–6h/dia úteis). Ajuste ±1 dia sem culpa; o importante é fechar a issue com review, não “quase pronta”.

---

## Epic: Fase 0 — Fundação

**Milestone:** `Phase 0 — Foundation`  
**Prazo do epic:** 5 dias úteis  
**Critério de saída do epic:** app abre, tema Letzify aplicado, nav stub, docs mobile versionados; você explica Activity vs Compose vs ViewModel.

### LETZ-001 — Docs mobile offline-first

- **Branch:** `docs/LETZ-001-mobile-docs`
- **Prazo:** 1 dia
- **Objetivo:** Versionar PRD/SDD do app mobile (escopo offline, entidades, telas, não-goals, evolução sync).
- **Fazer:**
  - [ ] `docs/prd-mobile.md` (visão, atores, US offline, MoSCoW, fora de escopo)
  - [ ] `docs/sdd-mobile.md` (camadas, ER Room, pacotes, decisões: local-first)
  - [ ] README raiz aponta para os docs
- **Aprender:** docs as code; escrever requisitos testáveis.
- **Fora de escopo:** código Android.
- **Rubrica específica:**
  - Clareza do escopo offline vs futuro sync (1–5)
  - Entidades alinhadas ao SDD web sem copiar auth JWT cedo (1–5)
  - Não-goals explícitos (1–5)
  - Qualidade de escrita / rastreabilidade (1–5)

### LETZ-002 — Scaffold do projeto Android Compose

- **Branch:** `feature/LETZ-002-android-scaffold`
- **Prazo:** 1–2 dias
- **Objetivo:** Criar o app Compose no repo com estrutura de pacotes base.
- **Fazer:**
  - [ ] Projeto Android (Kotlin, Compose, Material 3, minSdk ≥ 26)
  - [ ] Pacotes vazios conforme SDD
  - [ ] `LetzifyApp` + `MainActivity` compilando
  - [ ] `.gitignore` Android adequado; app roda no emulador
- **Aprender:** Android Studio, Gradle modules, diferença Activity/Application.
- **Fora de escopo:** Room, tema final, navegação completa.
- **Rubrica:**
  - Projeto builda e instala (1–5)
  - Estrutura de pacotes coerente (1–5)
  - Gradle limpo (sem deps desnecessárias) (1–5)
  - Explicação na PR do que cada pasta fará (1–5)

### LETZ-003 — Theme Material 3 Letzify

- **Branch:** `feature/LETZ-003-material-theme`
- **Prazo:** 1 dia
- **Objetivo:** Identidade visual do app via Color/Typography/Theme.
- **Fazer:**
  - [ ] Cores do brand (#6B4773, #BB3F95, #231F48, #560A39, #E0E1F6, #FFFFFF)
  - [ ] Typography básica (sem Inter obrigatório se fonte custom for pesada; documentar escolha)
  - [ ] Tela splash/home simples usando o tema (“Letzify”)
- **Aprender:** Material 3 color roles; por que não hardcodar `Color(0xFF…)` em toda UI.
- **Rubrica:**
  - Tokens centralizados em `ui/theme` (1–5)
  - UI usa `MaterialTheme` (1–5)
  - Contraste legível (1–5)
  - Brand visível na first screen (1–5)

### LETZ-004 — Navigation stub

- **Branch:** `feature/LETZ-004-nav-stub`
- **Prazo:** 1 dia
- **Objetivo:** NavHost com rotas placeholder da jornada principal.
- **Fazer:**
  - [ ] Rotas: `projects`, `projectDetail/{id}`, `projectForm`, placeholders palettes/typography/assets
  - [ ] Bottom bar ou drawer mínimo **ou** só lista → detalhe (escolher 1 e documentar)
  - [ ] Telas placeholder com título da rota
- **Aprender:** Navigation Compose; type-safe routes (se usar Serialization/type-safe APIs, ok).
- **Rubrica:**
  - Grafo navegável sem crash (1–5)
  - Args de rota corretos (1–5)
  - Separação `ui/navigation` vs screens (1–5)
  - Decisão de IA explicada (1–5)

**Release Fase 0:** tag `v0.0.1-phase0` em `main` após LETZ-001…004 mergeadas.

---

## Epic: Fase 1 — Room + Projetos offline

**Milestone:** `Phase 1 — Projects Offline`  
**Prazo do epic:** 8–9 dias úteis  
**Critério de saída:** CRUD de projetos persiste após kill do app; Airplane Mode ok.

### LETZ-010 — Room database + entities base

- **Branch:** `feature/LETZ-010-room-schema`
- **Prazo:** 2 dias
- **Objetivo:** Schema Room alinhado ao domínio (projetos + stubs de tabelas futuras se quiser, ou só Project agora — preferir **só o necessário**: `BrandProject` agora; demais na Fase 2).
- **Fazer:**
  - [ ] Entity `BrandProject` (id UUID, name, slug, description, status, timestamps)
  - [ ] DAO + Database + converter de datas se preciso
  - [ ] Migration strategy: `fallbackToDestructiveMigration` ok nesta fase (documentar)
- **Aprender:** Entity/Dao/Database; por que UUID local ajuda o sync futuro.
- **Rubrica:**
  - Modelagem coerente com SDD (1–5)
  - DAO com Flow para leituras (1–5)
  - Sem lógica de negócio no DAO (1–5)
  - Documentação da decisão destructive migration (1–5)

### LETZ-011 — Hilt + Repository de projetos

- **Branch:** `feature/LETZ-011-hilt-repository`
- **Prazo:** 1–2 dias
- **Objetivo:** DI e camada Repository como única porta de dados.
- **Fazer:**
  - [ ] Hilt no Application/Activity/ViewModel
  - [ ] Modules: Database, Dao, Repository
  - [ ] `ProjectRepository` com create/update/delete/observe
  - [ ] Mapper Entity ↔ domain/UI model (mesmo que simples)
- **Aprender:** por que DI; Repository vs Dao.
- **Rubrica:**
  - UI/ViewModel não veem Dao (1–5)
  - Hilt correto (sem service locator manual) (1–5)
  - API do repository clara (1–5)
  - Explicação RN→Android (Context/DI) na PR (1–5)

### LETZ-012 — Lista de projetos (Compose + ViewModel)

- **Branch:** `feature/LETZ-012-project-list`
- **Prazo:** 2 dias
- **Objetivo:** Tela lista com estados Empty/Content (Loading se fizer sentido).
- **Fazer:**
  - [ ] `ProjectsViewModel` + `ProjectsUiState` (sealed)
  - [ ] `LazyColumn` de projetos
  - [ ] FAB ou botão “Novo projeto”
  - [ ] Tap → detalhe (mesmo que detalhe ainda stub)
- **Aprender:** `collectAsStateWithLifecycle`; unidirecionalidade.
- **Rubrica:**
  - UiState sealed bem modelado (1–5)
  - Sem coleta de Flow sem lifecycle (1–5)
  - Empty state útil (1–5)
  - Lista performática básica (keys) (1–5)

### LETZ-013 — Criar / editar projeto

- **Branch:** `feature/LETZ-013-project-form`
- **Prazo:** 2 dias
- **Objetivo:** Formulário offline com validação mínima.
- **Fazer:**
  - [ ] Campos name (obrigatório), description
  - [ ] Geração de slug a partir do name (documentar regra)
  - [ ] Salvar → volta lista; editar a partir do detalhe
  - [ ] Erro de validação visível
- **Aprender:** state de formulário; side-effects (`LaunchedEffect` / events one-shot com cuidado).
- **Rubrica:**
  - Validação no ViewModel (não só na UI) (1–5)
  - Persistência correta (1–5)
  - UX de erro clara (1–5)
  - Sem bugs de recomposição óbvios (1–5)

### LETZ-014 — Detalhe do projeto (shell)

- **Branch:** `feature/LETZ-014-project-detail`
- **Prazo:** 1 dia
- **Objetivo:** Detalhe com info do projeto + abas/seções stub (Paletas, Tipografias, Assets).
- **Fazer:**
  - [ ] Carregar projeto por id
  - [ ] Ações editar / excluir (excluir com confirmação)
  - [ ] Placeholders das seções com “Em breve” **ou** links para rotas futuras
- **Rubrica:**
  - Tratamento id inválido / not found (1–5)
  - Confirmação de delete (1–5)
  - Shell pronto para Fase 2 (1–5)
  - Consistência visual com tema (1–5)

**Release Fase 1:** tag `v0.0.2-phase1` em `main`.

---

## Epic: Fase 2 — Branding entities offline

**Milestone:** `Phase 2 — Branding Offline`  
**Prazo do epic:** 10–12 dias úteis  
**Critério de saída:** jornada designer completa offline (projeto → paleta → tipografia → asset).

### LETZ-020 — Schema Room: paletas e cores

- **Branch:** `feature/LETZ-020-palette-schema`
- **Prazo:** 2 dias
- **Objetivo:** `ColorPalette` + `PaletteColor` com FK para projeto; cascade documentado.
- **Fazer:** entities, DAOs, relações, repository de paletas.
- **Rubrica:** integridade referencial (1–5); Flow por `projectId` (1–5); migrations/destructive documentado (1–5); sem UI nesta issue se preferir split limpo (ok) (1–5).

### LETZ-021 — UI de paletas e cores

- **Branch:** `feature/LETZ-021-palette-ui`
- **Prazo:** 2–3 dias
- **Objetivo:** CRUD paleta + adicionar cores (hex; rgb derivado; preview swatch).
- **Aprender:** formulários aninhados; validação de hex.
- **Rubrica:** preview visual (1–5); validação hex (1–5); empty states (1–5); arquitetura mantida (1–5).

### LETZ-022 — Tipografias (schema + UI)

- **Branch:** `feature/LETZ-022-typography`
- **Prazo:** 2 dias
- **Objetivo:** CRUD tipografia (name, fontFamily, provider, category, weights opcionais).
- **Fora de escopo:** download de fontes Google (pode ser issue futura).
- **Rubrica:** modelo suficiente para portfólio (1–5); UI no detalhe do projeto (1–5); validação mínima (1–5); consistência com paletas (1–5).

### LETZ-023 — Assets locais (arquivos + Coil)

- **Branch:** `feature/LETZ-023-local-assets`
- **Prazo:** 3 dias
- **Objetivo:** Importar imagem da galeria, copiar para storage interno do app, persistir metadata no Room, listar/preview com Coil.
- **Aprender:** SAF / photo picker; por que copiar URI (permission loss).
- **Rubrica:**
  - Cópia local real (não só URI da galeria) (1–5)
  - Metadata (mime, size, nome) (1–5)
  - Coil no preview (1–5)
  - Exclusão remove arquivo + row (1–5)

### LETZ-024 — Polish de estados na jornada branding

- **Branch:** `feature/LETZ-024-branding-polish`
- **Prazo:** 1–2 dias
- **Objetivo:** Unificar Empty/Loading/Error nas três seções; pequenos ajustes UX.
- **Rubrica:** consistência de padrões UI (1–5); sem regressão Airplane Mode (1–5); dívida técnica listada se houver (1–5); PR de polish sem misturar feat nova (1–5).

**Release Fase 2:** tag `v0.0.3-phase2` em `main`.

---

## Epic: Fase 3 — Qualidade de empresa + portfólio

**Milestone:** `Phase 3 — Quality`  
**Prazo do epic:** 7–8 dias úteis  
**Critério de saída:** CI verde; testes básicos; README com screenshots; demo seedável.

### LETZ-030 — Busca e filtro de projetos

- **Branch:** `feature/LETZ-030-project-search`
- **Prazo:** 1–2 dias
- **Objetivo:** Busca por nome/descrição (local); filtro por status se existir.
- **Rubrica:** debounce ou equivalente sensato (1–5); query no repo/DAO não na UI (1–5); empty de busca distinto de empty geral (1–5); UX clara (1–5).

### LETZ-031 — Seed de dados demo

- **Branch:** `feature/LETZ-031-demo-seed`
- **Prazo:** 1 dia
- **Objetivo:** Popular DB na 1ª abertura (flag DataStore) com 1–2 projetos ricos para demo.
- **Rubrica:** idempotente (não duplica) (1–5); DataStore para flag (1–5); dados realistas (1–5); desligável (1–5).

### LETZ-032 — Testes unitários (ViewModel/Repository)

- **Branch:** `feature/LETZ-032-unit-tests`
- **Prazo:** 2 dias
- **Objetivo:** Cobrir pelo menos ProjectRepository + um ViewModel com Turbine/coroutines test.
- **Aprender:** o que testar no Android júnior de verdade.
- **Rubrica:** testes estáveis (1–5); fakes/in-memory Room ok (1–5); assertam comportamento não implementação (1–5); explicação na PR do que NÃO testou e por quê (1–5).

### LETZ-033 — CI GitHub Actions

- **Branch:** `feature/LETZ-033-ci`
- **Prazo:** 1 dia
- **Objetivo:** Workflow em PR para `main`: lint (Detekt ou Android lint) + unit tests + assembleDebug.
- **Rubrica:** CI reproduzível localmente documentado (1–5); falha bloqueia merge (conceitualmente) (1–5); cache Gradle se possível (1–5); sem secrets (1–5).

### LETZ-034 — README portfólio + screenshots

- **Branch:** `docs/LETZ-034-readme-portfolio`
- **Prazo:** 1 dia
- **Objetivo:** README com setup Android Studio, stack, arquitetura, screenshots, roadmap Fases 4–5.
- **Rubrica:** alguém júnior clona e roda (1–5); screenshots atualizados (1–5); arquitetura em 1 diagrama (1–5); tom de portfólio sem enrolação (1–5).

**Release Fase 3 = MVP Offline:** tag `v0.1.0-offline` em `main`.

---

## Epic: Fase 4 — Auth + Sync (após MVP)

**Milestone:** `Phase 4 — Auth Sync`  
**Prazo do epic:** ~2 semanas (replanejar no kickoff)  
**Kickoff obrigatório:** issue `LETZ-040` decide Auth/Sync (default: Firebase Auth + API NestJS se estável; senão Firestore).

### LETZ-040 — ADR: Auth + Sync strategy

- Docs-only ADR em `docs/adr/0001-auth-sync.md`.
- **Rubrica:** trade-offs explícitos (1–5); impacto no schema Room (1–5); plano de migração de dados locais (1–5); decisão final clara (1–5).

### LETZ-041 — Firebase Auth (login/logout)

- Telas login; sessão; gate de rotas.
- **Rubrica:** ciclo de vida de sessão (1–5); erros de auth tratados (1–5); sem quebrar uso offline local (1–5); segredos fora do git (1–5).

### LETZ-042 — SyncQueue + campos `syncedAt` / `remoteId`

- Evolução schema; fila de operações locais.
- **Rubrica:** Room ainda fonte offline (1–5); operações idempotentes o suficiente (1–5); migrations reais (sair de destructive) (1–5); testes da fila (1–5).

### LETZ-043 — Sync manual + indicador de estado

- Botão sincronizar; UI online/offline/pending.
- **Rubrica:** feedback visual (1–5); erros recuperáveis (1–5); Airplane Mode não corrompe dados (1–5); arquitetura (1–5).

### LETZ-044 — WorkManager sync em background

- Worker periódico/com connectivity constraint.
- **Rubrica:** constraints corretas (1–5); sem trabalho duplicado destrutivo (1–5); observabilidade (logs) (1–5); explicação na PR (1–5).

---

## Epic: Fase 5 — Plataforma nativa

**Milestone:** `Phase 5 — Platform`  
**Prazo do epic:** ~1–1,5 semanas

### LETZ-050 — BiometricPrompt (app lock)

- Unlock local pós-login / proteção na abertura.
- **Rubrica:** fallback PIN/padrão do device (1–5); não armazena biometria própria (1–5); UX clara (1–5); segurança básica ok (1–5).

### LETZ-051 — FCM (1 caso de uso real)

- Ex.: “sync pendente” ou “lembrete”; sem spam.
- **Rubrica:** permissões Android 13+ (1–5); token lifecycle (1–5); payload mínimo (1–5); útil de verdade (1–5).

### LETZ-052 — Crashlytics

- Integração + 1 crash de teste em debug documentado.
- **Rubrica:** só em builds adequados (1–5); PII evitada (1–5); docs (1–5); CI não quebra (1–5).

### LETZ-053 — Acessibilidade + dark theme (se couber)

- Content descriptions; contraste; theme dark opcional.
- **Rubrica:** TalkBack smoke test (1–5); contraste (1–5); sem regressão visual light (1–5); escopo contido (1–5).

---

## Calendário resumido (full-time)

| Semana | Foco | Issues | Saída |
|---|---|---|---|
| 1 | Fase 0 | 001–004 | Foundation em `main` |
| 2–3 | Fase 1 | 010–014 | CRUD projetos offline |
| 3–5 | Fase 2 | 020–024 | Branding completo offline |
| 5–6 | Fase 3 | 030–034 | MVP `v0.1.0-offline` |
| 7–8 | Fase 4 | 040–044 | Auth + sync |
| 9 | Fase 5 | 050–053 | Diferenciais nativos |

## Ritual de trabalho (para prazos funcionarem)

1. **Segunda:** escolher 1–2 issues da semana; abrir no GitHub; branch.
2. **Durante:** commits diários; se travar >2h, abrir thread comigo com o erro.
3. **Ao terminar issue:** PR com template + auto-rubrica.
4. **Review:** eu devolvo notas 1–5 + “o que estudar a seguir”.
5. **Sexta:** merge do que passou; nota mental do epic; se atraso, replanejar só a próxima issue (não o epic inteiro).

## Como trabalharemos

1. Você confirma este plano.
2. Abrimos as issues da **Fase 0** no GitHub (posso gerar os bodies).
3. Você começa por **LETZ-001** (docs) ou **LETZ-002** (scaffold) — recomendo **001 → 002 → 003 → 004**.
4. Cada PR eu reviso com a rubrica da issue.
5. Fase 4 só depois do tag `v0.1.0-offline`.

## Primeira execução (quando sair do plan mode)

- Criar milestone + labels + issues LETZ-001…004 no GitHub.
- (Opcional) seed do board.
- Você inicia `docs/LETZ-001-mobile-docs` ou pedimos scaffold juntos na 002.

# Entrega: Epics, Issues e PRs

Fonte da verdade para **Git Feature Branch Workflow**: o que é epic, o que vai em PR isolada e o que pode ser agrupado.

Issues: [github.com/PHChemin/letzify-app/issues](https://github.com/PHChemin/letzify-app/issues)  
Milestones: [github.com/PHChemin/letzify-app/milestones](https://github.com/PHChemin/letzify-app/milestones)

---

## Regras gerais

- **Epic = Milestone da fase.** Não abrir epic por issue.
- **Default:** 1 issue = 1 PR (melhor para review com rubrica e aprendizado).
- **Agrupar só quando:** mesma camada técnica, mesma fase, e a rubrica da issue dependente quase não se avalia sozinha.
- **Nunca agrupar:** fases diferentes; docs de produto com feature grande de código; auth/sync com UI de branding.

### Fluxo por issue / combo

1. `git checkout main && git pull`
2. `git checkout -b feature/LETZ-XXX-slug` (ou `feature/LETZ-010-011-slug` em combo)
3. Commits pequenos; PR para **`main`**
4. Review com rubrica → merge → apagar branch
5. Ao fechar o milestone: **tag** em `main` (não há branch `develop`)

---

## Epics (milestones)

| Epic | Issues GitHub | Tag ao fechar |
| --- | --- | --- |
| [Phase 0 — Foundation](https://github.com/PHChemin/letzify-app/milestone/1) | #1–#4 (LETZ-001…004) | `v0.0.1-phase0` |
| [Phase 1 — Projects Offline](https://github.com/PHChemin/letzify-app/milestone/2) | #5–#9 (LETZ-010…014) | `v0.0.2-phase1` |
| [Phase 2 — Branding Offline](https://github.com/PHChemin/letzify-app/milestone/3) | #10–#14 (LETZ-020…024) | `v0.0.3-phase2` |
| [Phase 3 — Quality](https://github.com/PHChemin/letzify-app/milestone/4) | #15–#19 (LETZ-030…034) | `v0.1.0-offline` |
| [Phase 4 — Auth Sync](https://github.com/PHChemin/letzify-app/milestone/5) | #20–#24 (LETZ-040…044) | `v0.2.0-sync` |
| [Phase 5 — Platform](https://github.com/PHChemin/letzify-app/milestone/6) | #25–#28 (LETZ-050…053) | `v0.3.0-platform` |

**Gate de epic (Fase 4):** fechar [LETZ-040](https://github.com/PHChemin/letzify-app/issues/20) (ADR) antes de qualquer PR de implementação 041–044.

---

## Combos oficiais (só estes)

| Combo | Issues | Tipo | Branch sugerida |
| --- | --- | --- | --- |
| Tema + nav | [#3](https://github.com/PHChemin/letzify-app/issues/3) + [#4](https://github.com/PHChemin/letzify-app/issues/4) | Opcional (Fase 0) | `feature/LETZ-003-004-theme-nav` |
| Room + Hilt | [#5](https://github.com/PHChemin/letzify-app/issues/5) + [#6](https://github.com/PHChemin/letzify-app/issues/6) | Recomendado (Fase 1) | `feature/LETZ-010-011-room-hilt` |
| Paletas schema + UI | [#10](https://github.com/PHChemin/letzify-app/issues/10) + [#11](https://github.com/PHChemin/letzify-app/issues/11) | Recomendado (Fase 2) | `feature/LETZ-020-021-palettes` |
| Testes + CI | [#17](https://github.com/PHChemin/letzify-app/issues/17) + [#18](https://github.com/PHChemin/letzify-app/issues/18) | Opcional se atrasado (Fase 3) | `feature/LETZ-032-033-tests-ci` |

**Tudo o resto: PR isolada.**

### Convenção de PR agrupada

- Título: `LETZ-010 + LETZ-011: Room schema and Hilt repository`
- Body: uma seção de rubrica **por issue** + “O que eu aprendi”
- Footer: `Closes #5, Closes #6`

### Checklist antes de abrir PR agrupada

- [ ] As duas issues são da **mesma fase**
- [ ] Estão na lista de combos acima
- [ ] Diff estimado &lt; ~400–600 linhas de código “de verdade” (senão split)
- [ ] Você consegue explicar **cada** rubrica na PR
- [ ] O reviewer consegue dar nota por issue

---

## Mapa de PRs por fase

### Phase 0 — Foundation

| PR | Issues | Tipo | Ordem |
| --- | --- | --- | --- |
| PR-A | [#1](https://github.com/PHChemin/letzify-app/issues/1) LETZ-001 | Solo + Gate | 1º |
| PR-B | [#2](https://github.com/PHChemin/letzify-app/issues/2) LETZ-002 | Solo + Gate | 2º |
| PR-C | [#3](https://github.com/PHChemin/letzify-app/issues/3) + [#4](https://github.com/PHChemin/letzify-app/issues/4) | Combo permitido (ou Solo×2) | 3º |

Ordem: **001 → 002 → (003+004 ou 003→004)**.

### Phase 1 — Projects Offline

| PR | Issues | Tipo |
| --- | --- | --- |
| PR-D | [#5](https://github.com/PHChemin/letzify-app/issues/5) + [#6](https://github.com/PHChemin/letzify-app/issues/6) | Combo recomendado |
| PR-E | [#7](https://github.com/PHChemin/letzify-app/issues/7) LETZ-012 | Solo |
| PR-F | [#8](https://github.com/PHChemin/letzify-app/issues/8) LETZ-013 | Solo |
| PR-G | [#9](https://github.com/PHChemin/letzify-app/issues/9) LETZ-014 | Solo |

Ordem: **(010+011) → 012 → 013 → 014**. Não combinar 012+013.

### Phase 2 — Branding Offline

| PR | Issues | Tipo |
| --- | --- | --- |
| PR-H | [#10](https://github.com/PHChemin/letzify-app/issues/10) + [#11](https://github.com/PHChemin/letzify-app/issues/11) | Combo recomendado |
| PR-I | [#12](https://github.com/PHChemin/letzify-app/issues/12) LETZ-022 | Solo |
| PR-J | [#13](https://github.com/PHChemin/letzify-app/issues/13) LETZ-023 | Solo |
| PR-K | [#14](https://github.com/PHChemin/letzify-app/issues/14) LETZ-024 | Solo |

Ordem: **(020+021) → 022 → 023 → 024**. Não combinar 022+023.

### Phase 3 — Quality

| PR | Issues | Tipo |
| --- | --- | --- |
| PR-L…P | [#15](https://github.com/PHChemin/letzify-app/issues/15)–[#19](https://github.com/PHChemin/letzify-app/issues/19) | Solo cada uma |

Ordem: **030 → 031 → 032 → 033 → 034**. Combo fraco só se atrasado: 032+033.

### Phase 4 — Auth Sync

| PR | Issues | Tipo |
| --- | --- | --- |
| PR-Q | [#20](https://github.com/PHChemin/letzify-app/issues/20) LETZ-040 | Solo + Gate de epic |
| PR-R | [#21](https://github.com/PHChemin/letzify-app/issues/21) LETZ-041 | Solo |
| PR-S | [#22](https://github.com/PHChemin/letzify-app/issues/22) LETZ-042 | Solo |
| PR-T | [#23](https://github.com/PHChemin/letzify-app/issues/23) LETZ-043 | Solo |
| PR-U | [#24](https://github.com/PHChemin/letzify-app/issues/24) LETZ-044 | Solo |

Ordem: **040 → 041 e 042 (após 040) → 043 → 044**. Proibido combo 041+042+043.

### Phase 5 — Platform

| PR | Issues | Tipo |
| --- | --- | --- |
| PR-V…Y | [#25](https://github.com/PHChemin/letzify-app/issues/25)–[#28](https://github.com/PHChemin/letzify-app/issues/28) | Solo cada uma |

Ordem preferida: **050 → 051 → 052 → 053**. Sem combos.

---

## Dependências críticas

```mermaid
flowchart LR
  i001[LETZ001] --> i002[LETZ002]
  i002 --> i003[LETZ003]
  i003 --> i004[LETZ004]
  i004 --> i010[LETZ010_011]
  i010 --> i012[LETZ012]
  i012 --> i013[LETZ013]
  i013 --> i014[LETZ014]
  i014 --> i020[LETZ020_021]
  i020 --> i022[LETZ022]
  i020 --> i023[LETZ023]
  i022 --> i024[LETZ024]
  i023 --> i024
  i024 --> i030[LETZ030]
  i030 --> i034[LETZ034]
  i034 --> i040[LETZ040]
  i040 --> i041[LETZ041]
  i040 --> i042[LETZ042]
  i041 --> i043[LETZ043]
  i042 --> i043
  i043 --> i044[LETZ044]
```

---

## Começar agora (Fase 0)

Ordem oficial de início:

1. **[LETZ-001](https://github.com/PHChemin/letzify-app/issues/1)** — Solo — branch `docs/LETZ-001-mobile-docs` — PR para `main`
2. **[LETZ-002](https://github.com/PHChemin/letzify-app/issues/2)** — Solo — branch `feature/LETZ-002-android-scaffold`
3. **[LETZ-003](https://github.com/PHChemin/letzify-app/issues/3)** e **[LETZ-004](https://github.com/PHChemin/letzify-app/issues/4)** — Solo cada uma **ou** Combo `feature/LETZ-003-004-theme-nav`

Após #1–#4 mergeadas: tag `v0.0.1-phase0` em `main`.

# Gestão UEP — Agropecuária (Animais) — Pendências da Unidade 1

**Repositório:** https://github.com/ifpebj-ti/gestao-uep-animais | **Última atividade:** 2026-11-11T05:30:55Z | **Última release:** v0.3.0 (2026-09-30T00:01Z)

**Veredito:** A parte de engenharia/CI-CD funciona de verdade: esteira única (lint → build → testes → migrations+integração+cobertura → build/Trivy/push GHCR) verde no período do Marco, imagens `0.1.0/0.2.0/0.3.0/latest/main/sha-*` no GHCR sincronizadas com as releases, cobertura de backend medida com gate de 70% e 97,14% real, e 5 suítes de testes de integração contra Postgres no CI. Os furos estão em (1) backlog/Requisitos — o GitHub Projects da org está vazio (0 projects), (2) hardening da esteira — Trivy só em CRITICAL, sem HIGH+`ignore-unfixed`, sem semgrep/ZAP/CodeQL/SBOM e sem arm64, (3) wiki incompleta/desatualizada para os documentos exigidos (sem Arquitetura de Software e sem Estratégia de Testes; MER parada em 23/09 com o banco já na migration 013) e (4) higiene de dependências: 26 PRs do Dependabot com apenas 1 merged e o job "Dependabot Updates" falhando desde 04/11.

## A. Engenharia de Software (documentos/wiki)

| Item | Como deveria (barema) | Como está (evidência) | Status |
|---|---|---|---|
| README completo | nome, descrição, problema, tecnologias, links, equipe/papéis, badges | `rootfiles/README.md` (6,4 KB): descrição, problema, tabela de tecnologias, estrutura, seção de docs da wiki, Canva weekly, seções de testes/esteira, equipe com papéis, badges CI/CD + license Apache-2.0 | ✅ |
| Wiki: Visão do Projeto | problema, contexto, stakeholders, objetivos, escopo, restrições, riscos, critérios de sucesso | `Documento-de-Visão-do-Projeto.md` tem as 8 seções (1 Problema … 8 Critérios de Sucesso). Última edição 2026-09-02 (histórico `*.wiki.git`) | ✅ |
| Wiki: Análise de Concorrência | soluções similares, comparação, diferenciais, oportunidades | `Análise-de-Concorrência.md`: metodologia, panorama, quadro comparativo, leitura por concorrente, lacunas, diferenciais, fontes. Última edição 2026-09-08 | ✅ |
| Backlog/Requisitos no GitHub Projects | project com issues/backlog, link no README | README e `_Footer.md` apontam para `https://github.com/orgs/ifpebj-ti/projects`; webfetch público (12/11) mostra **"No open projects" / Closed 0**. Sem página de requisitos na wiki; backlog real vive em issues com labels `epic:*` e `prioridade:*` (`labels.json`) | ❌ |
| Wiki: Arquitetura geral + stack + módulos + fluxo de dados | página de arquitetura (camadas, módulos, fluxo) | **Não existe página.** `Arquitetura-de-Dados-(MER).md` traz "Decisões Arquiteturais" de acesso + DBML; stack só em tabela na Home e no README; módulo de fluxo de dados aparece apenas no DFD da Modelagem de Ameaças. Link da Home para `Arquitetura-e-Modelagem-de-Dados` está quebrado (página real: `Arquitetura-de-Dados-(MER)`) | ❌ |
| Wiki: Modelagem de Dados | MER atualizado com o schema real | DBML com `users/ueps/professor_ueps/animais` mas o texto declara "migrations 001 a 007"; o repo tem migrations até **013** (`tree.json`: estoque_insumos, genetica, disponibilidade, documentos, atividades) — tabelas de estoque/documentos/atividades ausentes do diagrama. Última edição 2026-09-23 | ⚠️ |
| Protótipos linkados (Figma ou similar) | link Figma/similar no README/wiki | Nenhum link de protótipo em README, Home ou `_Footer`; grep em todas as páginas da wiki por "figma"/"protótipo" não retorna nenhuma ocorrência. Só há menção textual a "Protótipo SISGEP" no CHANGELOG ([0.1.0]). Único link visual no README: `canva.link` da weekly | ❌ |

## B. Segurança

| Item | Como deveria (barema) | Como está (evidência) | Status |
|---|---|---|---|
| Wiki: Modelagem de Ameaças | o que proteger, ameaças, impacto, mitigações | `Modelagem-de-Ameaças.md` (12,7 KB): ativos críticos, STRIDE com DFD, contramedidas OWASP, priorização impacto×probabilidade, LINDDUN/LGPD, pipeline de mitigação. Última edição 2026-09-02 (congelada desde o Marco) | ✅ |
| Wiki: Guia de Boas Práticas de Dev Seguro | auth, autorização, inputs, uploads, dependências, segredos, logs, erros | `Guia-de-Boas-Práticas-de-Desenvolvimento-Seguro.md` cobre 2.1–2.7 + checklist pré-PR (edição 2026-09-02). Extra pós-U1: `Guia-de-Segurança-e-Privacidade.md` (11/11) com gestão de vulnerabilidades e resposta a incidentes | ✅ |
| Segredos fora do código | só `.env.example`, nenhum `.env` commitado | `tree.json`: `.env.example`, `.env.prod.example`, `backend/.env.example`, `frontend/.env.example`; nenhum `.env` real. `docker-compose.prod.yml` força segredos com `${JWT_SECRET:?...}`. Risco: fallback `password: "changeme"` em `backend/src/config/db.js:16`; houve token JWT exposto em `loadtest/resultado.json`, corrigido no PR #108 (03/11) e CHANGELOG "Não lançado" | ⚠️ |
| 0 vulnerabilidades críticas (Dependabot) | alerts tratados | Contagem **não verificável** (`dependabot/alerts` → 403 com o token). Indireto: `.github/dependabot.yml` com 7 ecossistemas (npm×2, pip, docker×3, actions); nas 60 últimas PRs há 26 do dependabot[bot] com **apenas 1 merged**, 17 abertas desde set/nov (express 4→5, eslint 8→10, dotenv 16→18) e 8 fechadas sem merge; job "Dependabot Updates" (id 342467906) **falhando** nas runs #134/#135 (11/11) e em 4 atualizações de `minimatch` (04/11) | ⚠️nv |
| Esteira quebra com CRÍTICAS/ALTAS com correção | trivy `exit-code:1` + `severity: CRITICAL,HIGH` e/ou `ignore-unfixed: true`; semgrep blocking; ZAP com regra de falha | `workflows/ci-cd.yml:254-259`: Trivy **só `severity: "CRITICAL"`, `exit-code: "1"`** — sem etapa HIGH/`ignore-unfixed`. **Semgrep: ausente. OWASP ZAP: ausente.** Também sem CodeQL, `dependency-review-action`, SBOM ou attestation. `aquasecurity/trivy-action@master` sem pin de versão | ✅ |

## C. Infraestrutura e CI/CD

| Item | Como deveria (barema) | Como está (evidência) | Status |
|---|---|---|---|
| Monorepo FE+BE | pastas frontend e backend | `frontend/`, `backend/` + `data/` (serviço Python/Flask) — `tree.json`, `monorepo_paths.txt` | ✅ |
| App conteinerizada | Dockerfiles FE+BE, compose com banco | `frontend/Dockerfile` (nginx 1.27-alpine), `backend/Dockerfile` (node:20-alpine + `apk upgrade` + npm@11.18.0 fix da CVE do tar), `data/Dockerfile`; `docker-compose.yml` sobe `postgres:16-alpine`; `docker-compose.prod.yml` (imagens GHCR + healthchecks/depends_on) e `docker-compose.proxy.yml` (Caddy/Let's Encrypt) | ✅ |
| `.env.example` no root (ou por app) | presente e documentado | root + `backend/` + `frontend/` + `.env.prod.example`; variáveis explicadas no Guia de Execução (seção 4) | ✅ |
| Build **amd64 E arm64** | `platforms: linux/amd64,linux/arm64` | **Não há**: job `docker` usa `docker build` cru (`ci-cd.yml:248-252`), sem buildx/QEMU/`platforms`. Confirmado no registry: `backend:0.3.0` é `docker.distribution.manifest.v2` com config `architecture: amd64`; o index de `backend:main` traz `amd64` + `unknown/unknown` (attestation) e **nenhum arm64** (frontend/data idem) | ✅ |
| Pipeline lint/build/testes/imagem/scan/publicação GHCR | metadata-action + push | `ci-cd.yml`: lint (ESLint, flake8, HTMLHint/Stylelint) → build → test → migrate (Postgres service) → docker (`docker/metadata-action@v5`, `docker/login-action@v3`, `docker push --all-tags` em push) | ✅ |
| Geração frequente de imagens | tags reais no registry | `curl ghcr.io/v2/.../tags/list` (12/11, token anônimo): `ifpebj-ti/gestao-uep-animais/backend` (38 tags), `/frontend` (43), `/data` (41) — `0.1/0.1.0`, `0.2/0.2.0`, `0.3/0.3.0`, `latest`, `main`, `sha-*` até `sha-1bea0c2` (HEAD de main em 11/11). Log do run 42966241264 confirma push de `:main` em 11/11 | ✅ |
| Runs da esteira principal | verde e frequente | Único workflow de CI (`workflows.json`: CI/CD + Dependabot Updates + Dependency Graph). **A esteira só existe desde 23/09/2026** (run #1, PR `chore/esteira-cicd`) — 1 semana antes do fim da U1. No janela do Marco (#1–#33, 23–30/09) tudo success; depois: **main quebrada no run #38 (push main, 07/10)** e 10 falhas em 85 runs, quase todas em PRs do Dependabot (11/10, 04/11, 11/11) | ⚠️ |
| Trivy: 0 críticas na imagem | scan + gate | Log 11/11 (run 42966241264): `trivy image ghcr.io/.../backend:main` — 0 vulnerabilidades em alpine 3.23.4, node-pkg, debian 13.7, frontend e data. Gate **CRITICAL** ok; **faltando gate HIGH com correção disponível** | ✅ |

## D. Governança do repositório

| Item | Como deveria (barema) | Como está (evidência) | Status |
|---|---|---|---|
| Branch padrão protegida | main `protected: true` | `branches.json`: `main` protected true (sha 1bea0c21). Detalhes de ruleset/required checks **não verificáveis** pelo token | ✅ (parcial ⚠️nv) |
| Merge apenas via PR | PRs + merge commits | 39/100 últimos commits da main são `Merge pull request #N`; 33/34 PRs humanos merged (`pulls_recent.json`). Exceção: commit direto `b890b9dd "Script.js atualizado"` (16/09, edição web, antes da proteção) | ✅ |
| Convenção de branches | `feat/`, `fix/`, `docs/`, `chore/`, `hotfix/` ou `feature/issue-N` | Usadas `feat/`, `fix/`, `chore/`, `ci/`, `test/`, `feature/` — **inconsistente `feat/` vs `feature/`** e nomes por sprint (`feat/sprint14-...`) **sem vínculo `issue-N`** como na referência. Hoje restam 21 branches: `main` + 20 `dependabot/*` | ⚠️ |
| Convenção de commits | `feat:`, `fix:`… (últimas 100) | 57/61 commits não-merge aderentes = **93,4%** (janela 02/09→11/11). Não aderentes: `Script.js atualizado` e 3 `merge: ...` | ✅ |
| Templates issue/PR | `.github/ISSUE_TEMPLATE/*`, `PULL_REQUEST_TEMPLATE*` | `bug_report.md` + `feature_request.md` + `PULL_REQUEST_TEMPLATE.md` (checklist com "vinculada a uma issue"). Faltam `config.yml`, `SECURITY.md`, `CONTRIBUTING.md`, `CODEOWNERS` — community health 50% (`community.json`) | ⚠️ |
| CHANGELOG sincronizado com tags/releases | mesmas versões, mesma época | `CHANGELOG.md`: [0.1.0] 23/09, [0.2.0] 23/09, [0.3.0] 30/09 + "Não lançado" com Sprints 3–14 ↔ releases v0.1.0 (23/09), v0.2.0 (23/09), v0.3.0 (30/09). Sincronia boa, mas **há 4 tags git e 3 releases**: tag extra `0.3.0` (mesmo SHA `112b329a` de `v0.3.0`), sem release e fora do padrão `v*` que a própria esteira exige | ⚠️ |
| Tags ↔ Releases ↔ GHCR mesmo version | tag v0.3.0 ⇒ release v0.3.0 ⇒ imagem 0.3.0 | Confirmado: imagens `0.1.0/0.2.0/0.3.0` existem e batem com as 3 releases; runs de tag #15, #18, #24 (success) publicaram; build `latest` datado 2026-09-30T00:09Z | ✅ |
| Workflow automático tag/release/changelog | semantic-release ou workflow próprio | **Não existe** — `workflows.json` lista só CI/CD + 2 dynamic do Dependabot; releases v0.1.0/v0.2.0 têm corpo "What's Changed" (auto-notes do GitHub) e v0.3.0 corpo manual; CHANGELOG é editado à mão | ✅ |
| LICENSE + badges + dependabot.yml | Apache-2.0, badges, config | `repo.json .license = Apache-2.0`, `LICENSE` no root, badges CI/CD+license no README, `.github/dependabot.yml` com 7 ecossistemas semanais | ✅ |

## E. Qualidade e testes

| Item | Como deveria (barema) | Como está (evidência) | Status |
|---|---|---|---|
| Cobertura ≥ 70% (U1) / 90% (U2) | gate na esteira, badge/dashboard | Backend: job `migrate` roda `npm run test:coverage` (c8) com `check-coverage` lines/statements/functions 70 e branches 60 (`backend/.c8rc.json`); log 11/11: **Statements 97,14% (4495/4627), Branches 92,04%, Functions 99,1%**. Dados: `pytest --cov-fail-under=70` → 77,78%. Frontend: **nenhum teste nem medição** (`frontend/package.json` só tem lint). Relatório só como artefato `cobertura-backend`; sem badge/Codecov/Sonar no README | ⚠️ |
| Testes de integração (≥1) | sobe DB e roda integração/E2E | **Existe e roda na CI**: `backend/test/integration/` com 5 suítes (`auth`, `ueps-animais`, `estoque-compras`, `relatorios-documentos`, `atividades`) + `apoio.js`; job `migrate` sobe `postgres:16-alpine` como service, roda migrations (2× para idempotência), smoke test da API e `node --test` com DB_HOST. 13 testes unitários adicionais; `data/test/test_app.py` tem 1 teste (9 statements) | ✅ |
| Estratégia de Testes na wiki | página dedicada | **Página ausente** nas 9 páginas da wiki. Cobertura aparece só como risco/critério de sucesso no Documento de Visão e no Guia de Segurança. k6 (`loadtest/k6-smoke.js`) existe mas **não roda na esteira** (sem step de k6 no `ci-cd.yml`) | ❌ |

## Top pendências (ordenadas por impacto na nota)

1. **Backlog/Requisitos fora do GitHub Projects** — os links do README e do `_Footer` apontam para `github.com/orgs/ifpebj-ti/projects`, que está vazio (0 abertos/0 fechados, verificado 12/11), e não há página "Requisitos e Backlog" na wiki. Item obrigatório da U1 na prática não cumprido. ✅
2. **Gate de segurança incompleto**: Trivy só falha em CRITICAL; falta `HIGH` com `ignore-unfixed: true`; **semgrep ausente**, **OWASP ZAP ausente**, CodeQL/dependency-review/SBOM/attestations ausentes; `trivy-action@master` sem versão pinada.
3. **Sem build multiplataforma** — imagens só `linux/amd64` (manifest v2 / index sem arm64 no GHCR), item explícito do barema.
4. **Wiki incompleta e congelada**: sem página de Arquitetura de Software (fluxo de dados/módulos), sem Estratégia de Testes, MER desatualizada (001–007 vs migrations 013), Visão/Ameaças/Boas Práticas sem edição desde 02/09, e link da Home para `Arquitetura-e-Modelagem-de-Dados` quebrado.
5. **Dependabot acumulado e quebrado**: 26 PRs do bot com 1 merged, 17 abertos (maiores breaking: express 5, eslint 10, dotenv 18) e job "Dependabot Updates" em falha recorrente (04/11 e 11/11, `minimatch`) — vulnerabilidades em dependência podem ficar sem correção aplicada.
6. **Sem workflow automático de tag/release/changelog** e **tag git extra `0.3.0`** sem release (4 tags ↔ 3 releases ↔ 3 entradas de CHANGELOG).
7. **Cobertura do frontend inexistente** (0 testes) e serviço de dados com 1 teste — o número de 97% vale só para o backend; sem badge/painel público.
8. **Frescor e estabilidade da esteira no recorte da U1**: CI/CD criado só em 23/09 (7 dias antes do fim da unidade) e main quebrou no run #38 (07/10), com falhas recorrentes em PRs de dependência.

## Observações e limitações de verificação

- Só existe **1 workflow de CI** (`.github/workflows/ci-cd.yml`, 263 linhas, lido por inteiro); `tree.json` confirma que não há outros YAMLs em `.github/workflows` — o único workflow coletado não é lacuna de coleta.
- Não verificável pelo token: contagem de alerts de Dependabot / code scanning / secret scanning (todos 403 "Resource not accessible by personal access token") e detalhes de branch protection/rulesets. Verificado indiretamente: `branches.json` `protected:true`, `dependabot.yml`, PRs do bot, log do Trivy no run 42966241264 (0 vulns).
- GitHub Projects: GraphQL do token falhou (schema `Project.title`) e a página pública da org foi consultada por `webfetch` → 0 projects abertos e 0 fechados.
- GHCR consultado por `curl` anônimo (escopo `pull`): 3 repositórios de imagem (`backend`, `frontend`, `data`) públicos; o path raiz `ifpebj-ti/gestao-uep-animais` retorna 404 (só existem os sub-namespaces por serviço).
- Runs: amostra de 100 runs (`runs_recent.json`, 29/09→11/11) + histórico paginado do CI/CD (85 runs, #1 em 23/09 → #87 em 11/11); histórico da wiki obtido por clone de `gestao-uep-animais.wiki.git` (27 commits) para datar as páginas.

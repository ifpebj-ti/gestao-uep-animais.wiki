# Matriz de Rastreabilidade

**Projeto:** Gestão da UEP – Agropecuária (Animais) · **Versão:** 1.5 · **Data:** 18/11/2026 · **Sprint 16**

Esta matriz liga cada User Story do Backlog à cadeia **Story → Issue → PR → Testes → Pipeline → Demo → Release**. As issues vêm do repositório (`US-01` a `US-39`); PRs, testes e releases foram levantados do histórico do código. As colunas **Execução do pipeline** e **Demo** dependem de evidências que só existem no GitHub Actions e no sistema em execução, e estão marcadas com `___`.

---

## 1. Como ler

| Coluna | O que é | Onde está a evidência |
|---|---|---|
| **US / Issue** | User Story e a issue correspondente (`#nº`) | Aba Issues e GitHub Projects |
| **PR** | Pull Request mergeado na `main` que entregou a story | Aba Pull requests |
| **Testes** | Arquivo de teste (nº de casos) que cobre a story | `backend/test/...` |
| **Pipeline** | Job do CI/CD que executa os testes | Aba Actions, execução do merge |
| **Demo** | Print ou vídeo em produção (`https://uepanimais.me`) | Anexos do PDF de entrega |

### Pipeline (`.github/workflows/ci-cd.yml`)

| Job | O que valida |
|---|---|
| `lint` | ESLint (backend), flake8 (data), HTMLHint e Stylelint (frontend) |
| `build` | Sintaxe de todos os módulos do backend e compilação do serviço de dados |
| `test` | Testes unitários do backend e do serviço de dados (`pytest`, cobertura mínima de 70%) |
| `migrate` | Migrações contra Postgres (duas vezes, para checar idempotência), **smoke test** da API (`backend/scripts/smoke.js`) e **testes de integração com cobertura mínima de 70%** (c8); publica o artefato `cobertura-backend` |
| `docker` | Build das imagens, **Trivy** (bloqueia CRITICAL) e publicação no GHCR |
| `release` | Cria tag, Release e imagens versionadas a cada merge na `main` |

Legenda de status: ✅ entregue e coberto · ⚠️ entregue com ressalva (ver coluna Observação) · ❌ sem implementação encontrada.

---

## 2. Matriz por User Story

### Épico: Autenticação

| US | Issue | PR | Testes | Pipeline | Demo | Status | Observação |
|---|---|---|---|---|---|---|---|
| US-01 Autocadastro por perfil | #22 | #16, #19 | `auth.int` (register), `emailInstitucional` (2), `validacao` (3) | `test`, `migrate` | Fig. 1 | ✅ | |
| US-02 Login único com token de sessão | #23 | #16, #19, #68, #109 | `jwt` (4), `auth.int` (login e token) | `test`, `migrate` | Fig. 1 | ✅ | Inclui login com Google institucional (#68, #78) |
| US-03 Diretoria concede, altera e remove acesso | #24 | #75, #78, #79 | `usersPolicy` (8), `roles` (3), `auth.int` (hierarquia) | `test`, `migrate` | Fig. 6, 12 | ✅ | |
| US-04 Recuperação de senha | #25 | — | — | — | — | ❌ | Issue fechada, mas não há endpoint nem tela de recuperação no código |
| US-05 Troca de senha pelo usuário logado | #26 | — | `usersPolicy` | `test` | — | ⚠️ | Existe `PATCH /api/users/:id/senha`, restrito a gestores; o usuário não troca a própria senha |

### Épico: UEPs

| US | Issue | PR | Testes | Pipeline | Demo | Status | Observação |
|---|---|---|---|---|---|---|---|
| US-06 Listar UEPs | #27 | #16, #19 | `ueps-animais.int` (6) | `migrate` | Fig. 2 | ✅ | |
| US-07 Cadastrar UEP | #28 | #16 | `uepsPolicy` (4), `ueps-animais.int` | `test`, `migrate` | ___ | ✅ | Escrita só para a Diretoria (#110) |
| US-08 Editar UEP | #29 | #16, #110 | `uepsPolicy`, `ueps-animais.int` | `test`, `migrate` | ___ | ✅ | |
| US-09 Remover UEP | #30 | #16, #110 | `uepsPolicy`, `ueps-animais.int` | `test`, `migrate` | ___ | ✅ | |

### Épico: Rebanho

| US | Issue | PR | Testes | Pipeline | Demo | Status | Observação |
|---|---|---|---|---|---|---|---|
| US-10 Listar animais com paginação | #31 | #16, #21 | `ueps-animais.int`, `animaisValidators` (9) | `test`, `migrate` | Fig. 8 | ✅ | |
| US-11 Cadastrar animal | #32 | #21, #16 | `ueps-animais.int` (cadastro), `animaisValidators`, `animaisGenetica` (6) | `test`, `migrate` | ___ | ✅ | PR #21 vinculado à issue |
| US-12 Censo por categoria e raça | #33 | #16, #111 | `ueps-animais.int` (censo), `smoke.js` | `migrate` | Fig. 8 | ✅ | |
| US-13 Detalhamento do animal | #34 | #66, #112 | `ueps-animais.int` (detalhe), `animaisGenetica` | `test`, `migrate` | ___ | ✅ | |
| US-14 Editar animal | #35 | #66 | `ueps-animais.int` (edição parcial), `animaisValidators` | `test`, `migrate` | ___ | ✅ | |
| US-15 Remover animal | #36 | #66 | `ueps-animais.int` (remoção no escopo) | `migrate` | ___ | ✅ | |
| US-16 Filtrar por categoria, raça, status e disponibilidade | #37 | #16, #112, #113 | `ueps-animais.int` (filtros), `animaisDisponibilidade` (7) | `test`, `migrate` | Fig. 8 | ✅ | |
| US-17 Buscar animal por identificador | #38 | #16 | `ueps-animais.int` (busca) | `migrate` | Fig. 8 | ✅ | |

### Épico: Estoque

| US | Issue | PR | Testes | Pipeline | Demo | Status | Observação |
|---|---|---|---|---|---|---|---|
| US-18 Registrar entrada e saída de ração | #39 | #98, #99, #114 | `estoqueValidators` (7), `estoque-compras.int` (5) | `test`, `migrate` | ___ | ✅ | |
| US-19 Ver nível atual e consumo estimado | #40 | #98, #99, #114 | `estoqueAlertas` (5), `estoque-compras.int` | `test`, `migrate` | ___ | ✅ | |
| US-20 Alerta de nível crítico | #41 | #115 | `estoqueAlertas` (5), `estoque-compras.int` | `test`, `migrate` | ___ | ⚠️ | Issue fechada em 16/09; o PR que implementa é de 03/11. O alerta do Painel é texto fixo; o indicador real está em Estoque de Insumos |

### Épico: Infraestrutura (CI/CD, testes, deploy)

| US | Issue | PR | Testes | Pipeline | Demo | Status | Observação |
|---|---|---|---|---|---|---|---|
| US-26 Pipeline de CI real | #47 | #67, #76 | O próprio pipeline | `lint`, `build`, `test` | Aba Actions | ✅ | |
| US-27 Build e publicação de imagem Docker com Trivy | #48 | #61, #76, #78 | Trivy (CRITICAL bloqueia) | `docker` | Aba Packages | ✅ | |
| US-28 Smoke test automatizado no CI | #49 | #67 | `backend/scripts/smoke.js` | `migrate` | Job | ✅ | |
| US-31 Teste de carga básico | #52 | #106, #108 | `loadtest/k6-smoke.js` (10 VUs por 80 s, 0% de falhas, p95 142 ms) | Execução manual | Saída do k6 | ✅ | |

### Épico: Segurança

| US | Issue | PR | Testes | Pipeline | Demo | Status | Observação |
|---|---|---|---|---|---|---|---|
| US-32 Modelagem de ameaças | #53 | Wiki | n/a | n/a | Aba na Wiki | ✅ | |
| US-33 Guia de boas práticas de desenvolvimento seguro | #54 | Wiki | n/a | n/a | Aba na Wiki | ✅ | |
| US-34 Zero vulnerabilidades críticas | #55 | #61, #68, #91, #100, #122 | Trivy, `npm audit` | `docker` | Dependabot | ✅ | Alertas de `minimatch` do Dependabot em análise |

### Épico: Documentação

| US | Issue | PR | Testes | Pipeline | Demo | Status | Observação |
|---|---|---|---|---|---|---|---|
| US-35 README principal completo | #56 | #1, #91, #121 | n/a | n/a | Aba README | ✅ | |
| US-36 Wiki com documentação consolidada | #57 | Wiki | n/a | n/a | Aba Wiki | ✅ | |
| US-37 Templates de Issue e Pull Request | #58 | commit `e970955` | n/a | n/a | Templates em .github\ISSUE_TEMPLATE e .github\PULL_REQUEST_TEMPLATE.md | ✅ | |
| US-38 CHANGELOG e releases | #59 | #126; `CHANGELOG.md` | Job `release` | `release` | Aba Releases | ✅ | Releases automáticas a partir da `v0.4.1` |
| US-39 Branch principal protegida | #60 | n/a (configuração do GitHub) | n/a | n/a | Settings → Branches | ✅ | |

### Issues sem prefixo US

| Issue | Título | PR | Pipeline | Status |
|---|---|---|---|---|
| #83 | Visibilidade do professor restrita às suas UEPs | #79, #110 | `migrate` | ✅ |
| #84 | Alinhar nome e tag semver das imagens no GHCR | #78 | `docker` | ✅ |
| #85 | Limitar cadastro ao domínio `*.ifpe.edu.br` e aprovação por admin | #70, #78 | `test` | ✅ |
| #86 | Tela para gerenciar perfil de usuário e vínculo com UEPs | #75, #79 | `lint` | ⚠️ (o item "Meu perfil" do menu ainda é placeholder) |
| #87 | `docker-compose` de produção consumindo imagens do GHCR | #89 | `docker` | ✅ |
| #88 | Guia de execução em ambiente local e produção | #91; Wiki | n/a | ✅ |

---

## 3. Entregas do Marco 2 sem issue no Backlog

Estas entregas estão no Cronograma e no código, mas não têm User Story nas issues listadas. Entram aqui com PRs e testes, e a issue será criada depois.

| Entrega (Sprint) | PR | Testes | Pipeline |
|---|---|---|---|
| Genética, genealogia e estágio de vida (6) | #112 | `animaisGenetica` (6) | `test` |
| Regra de disponibilidade do animal no setor (7) | #113 | `animaisDisponibilidade` (7) | `test` |
| Edição de insumo e validações de movimentação (10) | #114 | `estoqueValidators` (7) | `test` |
| Necessidades de compra (12) | #101, #102 | `comprasAlgoritmo` (8), `estoque-compras.int` | `test`, `migrate` |
| Relatórios PDF/Excel e documentos com união de PDFs (13) | #103, #116 | `relatorios` (9), `documentos` (4), `relatorios-documentos.int` (3) | `test`, `migrate` |
| Calendário de atividades (14) | #107, #117, #124, #127 | `atividadesValidators` (5), `atividades.int` (3) | `test`, `migrate` |
| Testes de integração com cobertura (14) | #117, #118 | 5 arquivos `*.int.test.js`; cobertura de ~97% de linhas no backend | `test`, `migrate` |
| CORS configurável por ambiente (14) | #105 | `smoke.js` | `migrate` |
| VM em nuvem (IaaS), deploy conteinerizado, proxy reverso e HTTPS (10–11) | #121 | k6 contra `https://api.uepanimais.me` | `docker` |
| Manual de Uso do Sistema (15) | Wiki | n/a | n/a |
| Guia de Segurança e Privacidade (15) | Wiki | n/a | n/a |
| Observabilidade: métricas, logs e traces (13) | — | — | ❌ não realizada |

---

## 4. Releases e tags

| Tag | Data | Conteúdo | Evidência |
|---|---|---|---|
| `v0.1.0` | 23/09/2026 | Estrutura inicial, autenticação, UEPs, censo e CI/CD | Aba Releases, `CHANGELOG.md` |
| `v0.2.0` | 23/09/2026 | Hierarquia de perfis, múltiplas UEPs, login Google institucional | Aba Releases, `CHANGELOG.md` |
| `v0.3.0` | 29/09/2026 | Entrega do Marco 1 (documentação e `docker-compose.prod.yml`) | Aba Releases, `CHANGELOG.md` |
| `v0.4.0` | 18/11/2026 | Sprints 3 a 15: estoque, compras, relatórios, atividades, HTTPS, testes e k6 | Aba Releases, `CHANGELOG.md` |
| `v0.4.1` | 18/11/2026 | Primeira release automática (job `release`, PR #126) | Aba Releases e aba Packages (imagens `0.4.1`) |

A partir da `v0.4.1`, **cada merge na `main` gera tag, Release e imagens versionadas** (`frontend`, `backend` e `data` com a mesma versão). Mudanças de minor ou major são tagueadas manualmente (`vX.Y.0`).

---

## 5. Lacunas conhecidas

- **Frontend sem testes automatizados:** validado por lint (`lint:html`, `lint:css`) e por demonstração.
- **US-04 (recuperação de senha):** issue fechada sem implementação no código.
- **US-05 (troca de senha pelo próprio usuário):** só existe a troca por gestor.
- **US-20 (alerta de estoque):** issue fechada antes do PR que a implementa.
- **Backlog incompleto:** os números `US-21` a `US-25`, `US-29` e `US-30` não aparecem na lista de issues fechadas; as entregas da seção 3 precisam de issues.
- **Painel do frontend com valores fixos:** "1 alerta de estoque", "3 notas fiscais recentes", o alerta "Estoque abaixo do nível crítico" e a linha "NF-e anexada" estão escritos no `index.html`, e não vêm da API; contradizem as telas de Estoque e Notas Fiscais, que aparecem vazias.
- **Observabilidade (Sprint 13):** não implementada.
- **Execuções do pipeline e demos:** links e prints ainda não anexados.

## 6. Execuções do pipeline (evidência)

| Merge | Commit | O que comprova | Execução |
|---|---|---|---|
| PR #117 (testes de integração e cobertura) | `b85a899` | Gate de cobertura mínima de 70% no backend (`migrate`), testes unitários (`test`) e `docker` com Trivy | [Actions #41762881280](https://github.com/ifpebj-ti/gestao-uep-animais/actions/runs/41762881280) |
| PR #121 (proxy reverso e HTTPS) | `88fb6e3` | Pipeline completo antes do deploy com Caddy e domínio | [Actions #42959724236](https://github.com/ifpebj-ti/gestao-uep-animais/actions/runs/42959724236) |
| PR #126 (release automática) | `dea02e8` | Job `release`: tag `v0.4.1`, Release e imagens `0.4.1` | [Actions #44236116976](https://github.com/ifpebj-ti/gestao-uep-animais/actions/runs/44236116976) |

Na coluna **Pipeline** das seções 2 e 3, os jobs citados (`test`, `migrate`, `docker`, `release`) podem ser verificados nestas execuções.

---

## 7. Demonstração em produção (`https://uepanimais.me`)

Capturas feitas com HTTPS ativo (cadeado do navegador), com os perfis **Diretoria** (`admin`, Fig. 1 a 6) e **Professor** (Fig. 7 a 12).

| Figura | Tela | Comprova |
|---|---|---|
| Fig. 1 | Login do SISGEP (e-mail e senha, "Continuar com o Google" e "Cadastre-se") | US-01, US-02, HTTPS com domínio próprio |
| Fig. 2 | Seleção de setor (Avicultura, Bovinocultura, Cunicultura, Suinocultura) | US-06 |
| Fig. 3 | Notas Fiscais: envio de PDF (até 10 MB) com tipo e descrição | Documentos (Sprint 13) |
| Fig. 4 | Relatórios: filtros por setor e período, Censo geral, Status reprodutivo e Movimentação de estoque | Relatórios (Sprint 13) |
| Fig. 5 | Unir PDFs: junção de notas fiscais, PDFs enviados e relatórios gerados na hora | União de PDFs (Sprint 13) |
| Fig. 6 | Controle de Acesso: professores, UEPs vinculadas, status e concessão de novo acesso | US-03 |
| Fig. 7 | Painel do Professor | Navegação por setor; os indicadores de alerta e notas fiscais são fixos (ver seção 5) |
| Fig. 8 | Gestão do Rebanho: censo por categoria e raça, busca, filtros de categoria, raça, fase e disponibilidade | US-10, US-12, US-16, US-17 |
| Fig. 9 | Estoque de Insumos e Ração (sem dados no momento da captura) | Tela de US-18, US-19 e US-20; sem insumos cadastrados, não comprova o alerta |
| Fig. 10 | Calendário de atividades (0 atividades em 2026) | Tela do calendário (Sprint 14); sem atividades cadastradas |
| Fig. 11 | Notas Fiscais do Professor: envio de PDF para a Diretoria | Documentos (Sprint 13) |
| Fig. 12 | Minha Equipe: integrantes, perfis, status e inclusão de integrante | US-03 (Professor gerencia a própria equipe) |

**Ainda sem demonstração:** cadastro, detalhe, edição e remoção de animal (US-11, US-13, US-14, US-15), e Estoque, alertas, Compras e Calendário **com dados** (US-18 a US-20 e Sprints 10 a 14). As Fig. 9 e 10 mostram as telas vazias; o ideal é recapturar depois de popular o banco (Sprint 17).

---

## 8. Documentação publicada na Wiki

| Documento | Sprint | Story relacionada |
|---|---|---|
| Documento de Visão do Projeto | 1 | Descoberta com o cliente |
| Análise de Concorrência | 1 | Descoberta com o cliente |
| Arquitetura de Dados (MER) | 2 | Modelagem do banco |
| Modelagem de Ameaças | 2 e 8 | US-32 (#53) |
| Guia de Boas Práticas de Desenvolvimento Seguro | 4 e 8 | US-33 (#54) |
| Guia de Execução, Configuração, Deploy e Operação | 7 | #88 |
| Guia de Segurança e Privacidade | 15 | Sprint 15 (DevOps) |
| Manual de Uso do Sistema | 15 | Sprint 15 (Backend e Frontend) |
| Matriz de Rastreabilidade (este documento) | 16 | Sprint 16 |

## Lista de figuras

### Fig. 1 – Login do SISGEP
![Fig. 1 – Login do SISGEP](https://github.com/user-attachments/assets/3c5e8813-38a6-45ab-9a09-cb3bd35b9054)

### Fig. 2 – Seleção de setor
![Fig. 2 – Seleção de setor](https://github.com/user-attachments/assets/fd31600e-78fe-46f2-8978-517221d1d2ba)

### Fig. 3 – Notas Fiscais (Diretoria)
![Fig. 3 – Notas Fiscais da Diretoria](https://github.com/user-attachments/assets/bf4b92d6-5106-421f-9e60-e2dabe01cf47)

### Fig. 4 – Relatórios
![Fig. 4 – Relatórios](https://github.com/user-attachments/assets/1194d747-978c-4da3-9b70-9e30714b5a6d)

### Fig. 5 – Unir PDFs
![Fig. 5 – Unir PDFs](https://github.com/user-attachments/assets/e55bf8e9-48df-44d4-bb8c-e2df311784dc)

### Fig. 6 – Controle de Acesso (Diretoria)
![Fig. 6 – Controle de Acesso](https://github.com/user-attachments/assets/befbb3f5-d5f4-4b9c-923b-657555061d3b)

### Fig. 7 – Painel do Professor
![Fig. 7 – Painel do Professor](https://github.com/user-attachments/assets/7020d9e1-1fba-4d8e-999c-f071246169ea)

### Fig. 8 – Gestão do Rebanho
![Fig. 8 – Gestão do Rebanho](https://github.com/user-attachments/assets/1adc1565-c82a-49c4-9aed-3e132afa4d18)

### Fig. 9 – Estoque de Insumos e Ração
![Fig. 9 – Estoque de Insumos e Ração](https://github.com/user-attachments/assets/07706e1a-a12e-4d39-8638-67c86000f60d)

### Fig. 10 – Calendário de atividades (agenda)
![Fig. 10 – Calendário de atividades](https://github.com/user-attachments/assets/044eabb6-d8cd-4057-86f8-ac7b95a3d5ee)

### Fig. 11 – Notas Fiscais (Professor)
![Fig. 11 – Notas Fiscais do Professor](https://github.com/user-attachments/assets/b764074f-a1bf-476f-b07d-2b63f8996402)

### Fig. 12 – Minha Equipe
![Fig. 12 – Minha Equipe](https://github.com/user-attachments/assets/7c5e4d4d-bb31-4411-9a27-20060e4e1dd5)
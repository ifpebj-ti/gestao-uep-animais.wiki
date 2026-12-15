# Matriz de Rastreabilidade
 
**Projeto:** Gestão da UEP – Agropecuária (Animais) · **Versão:** 2.1 · **Data:** 08/12/2026 · **Sprint 18**
 
Esta matriz liga cada item do Backlog à cadeia **Issue → PR → Testes → Pipeline → Demo → Release**. Os itens são identificados pelo **número da issue** (`#N`); a numeração antiga `US-NN` foi abandonada (para as issues #22 a #60, `US-NN` correspondia a `#N − 21`). PRs, testes e releases foram levantados do histórico do código na `main` de 02/12/2026, até o PR #240. O endurecimento da produção (#177 a #180) foi verificado na VM em 02/12/2026; as saídas dos comandos estão citadas nas linhas correspondentes. O estado das issues e os links das execuções do pipeline vêm da exportação do GitHub de 02/12/2026, 20h: 109 issues, 26 abertas, e 157 PRs, até o #266. As colunas **Execução do pipeline** e **Demo** dependem de evidências que só existem no GitHub Actions e no sistema em execução, e as capturas que ainda faltam anexar estão listadas na seção 11.

**Atualização de 08/12/2026:** o estado das issues e dos PRs foi conferido de novo no GitHub (133 issues, 7 abertas; 154 PRs mergeados, até o #332). Os marcadores `🔓`, os status e as execuções do pipeline refletem essa data.
 
---
 
## 1. Como ler
 
| Coluna | O que é | Onde está a evidência |
|---|---|---|
| **Issue** | Número da issue. `🔓` = issue ainda aberta no GitHub em 08/12/2026, embora a entrega esteja comprovada no código | Aba Issues e GitHub Projects |
| **PR** | Pull Request mergeado na `main` que entregou o item | Aba Pull requests |
| **Testes** | Arquivo de teste (nº de casos) que cobre o item | `backend/test/...`, `frontend/tests/...` |
| **Pipeline** | Job do CI/CD que executa os testes | Aba Actions, execução do merge |
| **Demo** | Print ou vídeo em produção (`https://uepanimais.me`) | Anexos do PDF de entrega |
 
**Como a matriz está dividida:** a seção 2 traz o que foi entregue até **30/09/2026**, data do Marco 1, e a seção 3 o que foi entregue de **01/10 em diante**, no Marco 2. O critério é a data em que a entrega chegou à `main`, não a data de criação da issue, e segue as duas fases do Cronograma de Sprints. Ao épico original foi acrescentado **Frontend e usabilidade**, para as entregas de interface que não cabiam nos demais.
 
### Pipeline (`.github/workflows/`)
 
| Workflow | Job | O que valida |
|---|---|---|
| **CI** (`ci.yml`) | `lint` | ESLint (backend), flake8 (data), HTMLHint e Stylelint (frontend) |
| | `sast` | **Semgrep** bloqueante (achados ERROR) no backend, no serviço de dados e no frontend (`frontend/src`) |
| | `build` | Sintaxe de todos os módulos do backend e compilação do serviço de dados |
| | `test` | Testes unitários do backend e `pytest` do serviço de dados (cobertura mínima de 90%) |
| | `test-frontend` | **Playwright** com a API simulada; cobertura mínima de 90% de statements do `script.js`; publica o artefato `cobertura-frontend` |
| | `migrate` | Migrações contra Postgres (duas vezes, para checar idempotência), **smoke test** da API (`backend/scripts/smoke.js`) e **testes de integração com cobertura mínima de 90%** (c8); publica o artefato `cobertura-backend` |
| | `docker` | Em PR: build multiplataforma (amd64 e arm64), **Trivy** (bloqueia CRITICAL e HIGH com correção) |
| | `badges-cobertura` | Na `main`: gera os badges de cobertura de linhas e de branches |
| **Security** (`security.yml`) | `sca` | `npm audit` (backend e frontend) e `pip-audit` (data) |
| | `dependency-review` | Em PR: bloqueia dependência nova com vulnerabilidade alta |
| | `secrets` | **Gitleaks** no histórico completo do Git |
| | `dast` | **OWASP ZAP** baseline no frontend e na API; reprova risco alto e alerta novo (regras em `.zap/rules.tsv`) |
| **PR** (`pr.yml`) | `vinculo-issue` | Exige `Closes #N` no corpo do PR |
| **CodeQL** (configuração padrão do GitHub) | `analyze` | Análise de segurança do JavaScript, do Python e dos workflows em cada PR e push na `main` |
| **CD** (`cd.yml`) | `publicar` | Build e publicação das imagens no GHCR (amd64 e arm64), com Trivy, SBOM e attestation assinada |
| | `release` | Cria tag, Release e imagens versionadas a cada merge na `main` |
 
Legenda de status: ✅ entregue e coberto · ⚠️ entregue com ressalva (ver coluna Observação) · ⏳ pendente ou em revisão · ❌ sem implementação encontrada.
 
**Resumo dos testes na `main`:** backend com 137 casos unitários e 100 de integração (c8: 90% de linhas, statements e funções, 85% de branches); frontend com 89 casos Playwright (gate de 90% de statements); serviço de dados com `pytest` (gate de 90%).

### Cobertura por componente

Backend medido em 08/12/2026 e frontend em 15/12/2026. Os relatórios completos ficam como artefatos de cada execução do [CI na `main`](https://github.com/ifpebj-ti/gestao-uep-animais/actions/workflows/ci.yml?query=branch%3Amain); os badges do README mostram a cobertura atual do backend.

| Componente | Ferramenta | Gate no CI | Linhas | Branches | Funções | Relatório |
|---|---|---|---|---|---|---|
| Backend (API) | c8, testes unitários e de integração | 90% (branches 85%) | 97,5% | 93,4% | 98,8% | artefato `cobertura-backend` (job `migrate`) e [badges do README](https://github.com/ifpebj-ti/gestao-uep-animais#readme) |
| Frontend (`js/script.js`) | Playwright + cobertura V8 (monocart) | 90% de statements (92,6%) | 97,2% | 74,5% | 92,6% | artefato `cobertura-frontend` (job `test-frontend`, abrir `coverage/index.html`) |
| Serviço de dados (só `/health`, ADR 0019) | pytest-cov | 90% | 100% | — | — | log do job `test` (`--cov-report=term-missing`) |

Os fluxos críticos do frontend cobertos por teste: login e sessão, setores e navegação, rebanho (cadastrar, editar e excluir animal), estoque (cadastrar, editar e movimentar insumo), calendário, Minha Equipe, recuperação de senha, envio de documentos, controle de acesso, relatórios, segurança (CSP, cookie HttpOnly, botão do Google) e acessibilidade.
 
---
 
## 2. Matriz da Unidade 1 por issue
 
Entregas concluídas até **30/09/2026**, data do Marco 1 (Sprints 1 a 9). A divisão segue a data em que a entrega chegou à `main`, e não a data de criação da issue: um requisito pensado na Unidade 1 mas implantado depois aparece na Unidade 2.
 
### Épico: Autenticação
 
| Issue | Requisito | PR | Testes | Pipeline | Demo | Status | Observação |
|---|---|---|---|---|---|---|---|
| #22 | Cadastro por perfil | #16, #19, #220 | `auth.int`, `emailInstitucional` (2), `validacao` (4), `contas.int` (4) | `test`, `migrate` | Fig. 1 | ⚠️ | O **autocadastro público foi desligado** (#220, ADR 0009): a entrada é pelo login Google institucional (conta pendente) ou pela Diretoria. A tela de login ainda exibe o link "Cadastre-se" |
| #23 | Login único com token de sessão | #16, #19, #68, #109, #213, #214, #215, #216 | `jwt` (7), `auth.int` (7), `authGoogle.int` (9), `limiteLogin.int` (5), `loginTempo.int` (2), `senhaPadrao.int` (1), `sessao.int` (3) | `test`, `migrate` | Fig. 1 | ✅ | Login com Google (#68, #78); limite de tentativas por conta e IP; mesma resposta e mesmo tempo para qualquer falha; sessão revogável e logout no servidor |
| #24 | Gerenciar permissões e acessos de usuários | #75, #78, #79, #218, #221, #232 | `usersPolicy` (9), `roles` (3), `contas.int` (4), `senhaTerceiro.int` (3), `avisos.int` (2) | `test`, `migrate` | Fig. 6, 12 | ✅ | Troca de senha de terceiro exige reautenticação da Diretoria e avisa o titular |
 
### Épico: UEPs
 
| Issue | Requisito | PR | Testes | Pipeline | Demo | Status | Observação |
|---|---|---|---|---|---|---|---|
| #27 | Listar UEPs | #16, #19, #223 | `ueps-animais.int` (6), `uepsEscopo.int` (3) | `migrate` | Fig. 2 | ✅ | Cada perfil enxerga só as próprias UEPs |
| #28 | Cadastrar UEP | #16, #223, #231 | `uepsPolicy` (4), `ueps-animais.int` | `test`, `migrate` | Fig. 14 | ✅ | Escrita só para a Diretoria (#110); responsável precisa ser Professor e ter vínculo |
| #29 | Editar UEP | #16, #110, #223 | `uepsPolicy`, `ueps-animais.int` | `test`, `migrate` | Fig. 15 | ✅ | |
| #30 | Remover UEP | #16, #110, #222 | `uepsPolicy`, `uepExclusao.int` (5) | `test`, `migrate` | Fig. 16 | ✅ | Exclusão lógica com confirmação e restauração (ADR 0008) |
 
### Épico: Rebanho
 
| Issue | Requisito | PR | Testes | Pipeline | Demo | Status | Observação |
|---|---|---|---|---|---|---|---|
| #31 | Listar animais com paginação | #16, #21, #225 | `ueps-animais.int`, `animaisValidators` (9) | `test`, `migrate` | Fig. 8 | ✅ | Teto nas listagens (#225) |
| #32 | Cadastrar animal | #21, #16 | `ueps-animais.int` (cadastro), `animaisValidators`, `animaisGenetica` (6), `telas.spec` (tela) | `test`, `migrate`, `test-frontend` | Fig. 17 | ✅ | |
| #33 | Censo por categoria e raça | #16, #111 | `ueps-animais.int` (censo), `smoke.js` | `migrate` | Fig. 8 | ✅ | |
| #34 | Detalhamento do animal | #66, #112 | `ueps-animais.int` (detalhe), `animaisGenetica` | `test`, `migrate` | Fig. 18 | ✅ | |
| #35 | Editar animal | #66, #227 | `ueps-animais.int` (edição parcial), `animaisValidators`, `animaisEstados` (5), `animaisEstados.int` (2) | `test`, `migrate` | Fig. 19 | ✅ | Status reprodutivo com transições definidas; óbito e venda sem volta |
| #36 | Remover animal | #66 | `ueps-animais.int` (remoção no escopo) | `migrate` | Fig. 20 | ✅ | |
| #37 | Filtrar por categoria, raça, status e disponibilidade | #16, #112, #113 | `ueps-animais.int` (filtros), `animaisDisponibilidade` (7) | `test`, `migrate` | Fig. 8 | ✅ | |
| #38 | Buscar animal por identificador | #16 | `ueps-animais.int` (busca) | `migrate` | Fig. 8 | ✅ | |
 
### Épico: Frontend e usabilidade
 
| Issue | Requisito | PR | Testes | Pipeline | Demo | Status | Observação |
|---|---|---|---|---|---|---|---|
| #86 | Tela para gerenciar perfil de usuário e vínculo com UEPs | #75, #79, #191 | `fluxos.spec` | `lint`, `test-frontend` | Fig. 12 | ✅ | Diálogo "Meu perfil" implementado |
| #250 | Protótipo navegável do SISGEP | #13, #15, #19 | — | — | Fig. 1, 2 | ✅ | Telas de login, seleção de setor e painéis por perfil no padrão GOV.BR, com dados estáticos. Issue criada em retrospecto em 02/12 |
 
### Épico: Infraestrutura (CI/CD, testes, deploy)
 
| Issue | Requisito | PR | Testes | Pipeline | Demo | Status | Observação |
|---|---|---|---|---|---|---|---|
| #47 | Pipeline de CI real | #67, #76, #188 | O próprio pipeline | `lint`, `build`, `test` | Aba Actions | ✅ | CI e CD separados em #188 |
| #48 | Build e publicação de imagem Docker com Trivy | #61, #76, #78, #134, #135 | Trivy (CRITICAL e HIGH) | `docker`, `publicar` | Aba Packages | ✅ | Imagens amd64 e arm64 (conferido com `docker buildx imagetools inspect`) |
| #49 | Smoke test automatizado no CI | #67 | `backend/scripts/smoke.js` | `migrate` | Job | ✅ | |
| #84 | Alinhar nome e tag semver das imagens no GHCR | #78 | n/a | `docker` | Aba Packages | ✅ | |
| #87 | `docker-compose` de produção consumindo imagens do GHCR | #89 | n/a | `docker` | n/a | ✅ | |
| #251 | Contas de demonstração e animais de teste | #63 | Seed do backend | `migrate` | — | ✅ | Uma conta por perfil e 15 animais de teste; em produção as contas demo foram desligadas (#181). Issue criada em retrospecto em 02/12 |
 
### Épico: Segurança
 
| Issue | Requisito | PR | Testes | Pipeline | Demo | Status | Observação |
|---|---|---|---|---|---|---|---|
| #53 | Modelagem de ameaças | Wiki | n/a | n/a | Aba na Wiki | ✅ | |
| #54 | Guia de boas práticas de desenvolvimento seguro | Wiki | n/a | n/a | Aba na Wiki | ✅ | |
| #55 | Zero vulnerabilidades críticas | #61, #68, #91, #100, #122, #134, #190, #237 | Trivy, `npm audit`, `pip-audit` | `docker`, `sca` | Dependabot | ✅ | libxml2 HIGH corrigido com `nginx:1.29-alpine` (#190); alerta crítico de `cross-spawn` corrigido em #237 |
| #83 | Visibilidade do professor restrita às suas UEPs | #79, #110, #223 | `uepsEscopo.int` (3) | `migrate` | Fig. 7 | ✅ | |
| #85 | Limitar cadastro ao domínio `*.ifpe.edu.br` e aprovação por admin | #70, #78, #220 | `emailInstitucional` (2), `authGoogle.int` (9) | `test` | n/a | ✅ | Conta nova nasce pendente de aprovação da Diretoria |
 
### Épico: Documentação
 
| Issue | Requisito | PR | Testes | Pipeline | Demo | Status | Observação |
|---|---|---|---|---|---|---|---|
| #56 | README principal completo | #1, #91, #121, #160, #188 | n/a | n/a | Aba README | ✅ | Badges de CI, CD e cobertura; diagrama de arquitetura |
| #57 | Wiki com documentação consolidada | Wiki | n/a | n/a | Aba Wiki | ✅ | Inclui Requisitos e Backlog e esta Matriz |
| #58 | Templates de Issue e Pull Request | `e970955`, #160, #238 | n/a | n/a | `.github/ISSUE_TEMPLATE` e `PULL_REQUEST_TEMPLATE.md` | ✅ | DoD no template (#160); `config.yml` e `CODEOWNERS` (#238) |
| #60 | Proteger a branch principal | #238 (CODEOWNERS); configuração do GitHub | n/a | n/a | Settings → Rules | ✅ | `main` protegida pelo ruleset `proteger-main`, com checks obrigatórios e 1 aprovação; #141, #175 e #176 fechadas em 02/12 |
| #88 | Guia de execução em ambiente local e produção | #91; Wiki | n/a | n/a | Aba Wiki | ✅ | |
 
---
 
## 3. Matriz da Unidade 2 por issue
 
Entregas de **01/10/2026 em diante** (Sprints 10 a 18, Marco 2, com entrega final em 09/12). Inclui as issues criadas em retrospecto em 02/12 (#250 a #264), que registram no Backlog entregas que tinham ido para a `main` sem issue própria, e as issues do Marco 2 (#241 a #249).
 
### Épico: Autenticação
 
| Issue | Requisito | PR | Testes | Pipeline | Demo | Status | Observação |
|---|---|---|---|---|---|---|---|
| #25 | Recuperação de senha | #156, #219, #191 | `recuperacaoSenha.int` (6), `redefinirSenha` (1), `redefinirSenha.int` (2), `email` (5) | `test`, `migrate` | Fig. 21 | ⚠️ | Endpoints `/api/auth/esqueci-senha` e `/api/auth/redefinir-senha` e tela "Esqueci minha senha". **Limitação aceita em 08/12/2026:** a produção roda sem SMTP, porque a equipe não tem uma conta de envio institucional; a API responde 503 e a tela orienta a pedir a redefinição ao professor ou à Diretoria, que a fazem no servidor (`redefinir-senha.js`) |
| #26 | Troca de senha pelo usuário logado | #217, #226 | `propriaSenha.int` (5), `senha` (3) | `test`, `migrate` | Fig. 22 | ✅ | `PATCH /api/users/me/senha`; política de senha forte |
 
### Épico: Estoque
 
| Issue | Requisito | PR | Testes | Pipeline | Demo | Status | Observação |
|---|---|---|---|---|---|---|---|
| #39 | Registrar entrada e saída de ração | #98, #99, #114, #235 | `estoqueValidators` (7), `estoque-compras.int` (5), `insumoExclusao.int` (1), `telas.spec` (movimentação) | `test`, `migrate`, `test-frontend` | Fig. 23 | ✅ | Rota de exclusão de insumo criada em #235 |
| #40 | Ver nível atual e consumo estimado | #98, #99, #114 | `estoqueAlertas` (5), `estoque-compras.int` | `test`, `migrate` | Fig. 23 | ✅ | |
| #41 | Alerta de nível crítico | #115, #128 | `estoqueAlertas` (5), `estoque-compras.int` | `test`, `migrate` | Fig. 23 | ✅ | Issue fechada em 16/09, antes do PR #115 (03/11). O alerta do Painel passou a usar dados reais em #128 |
| #253 | Necessidades de compra de insumos | #101, #102 | `comprasAlgoritmo` (8), `estoque-compras.int` | `test`, `migrate` | Fig. 9 | ✅ | Registro por UEP e acompanhamento pela Diretoria. Issue criada em retrospecto em 02/12 |
 
### Épico: Notas fiscais
 
| Issue | Requisito | PR | Testes | Pipeline | Demo | Status | Observação |
|---|---|---|---|---|---|---|---|
| #42 🔓 | Anexar nota fiscal (PDF ou imagem) | #103, #116, #230, #233 | `documentos` (4), `relatorios-documentos.int` (3), `uploadLimites.int` (3) | `test`, `migrate` | Fig. 3, 11 | ⚠️ | Módulo Notas Fiscais em produção com envio de PDF (até 10 MB), tipo e descrição; PDF repetido é recusado. Imagem e vínculo da nota a uma compra ou entrada de animal não foram comprovados; nenhum critério de aceite está marcado |
| #43 | Listar notas fiscais cadastradas | #103, #116 | `relatorios-documentos.int` (3) | `migrate` | Fig. 3, 11 | ✅ | Entrega comprovada; fechar a issue |
 
### Épico: Relatórios
 
| Issue | Requisito | PR | Testes | Pipeline | Demo | Status | Observação |
|---|---|---|---|---|---|---|---|
| #44 | Relatório em PDF do censo geral | #103, #116, #225 | `relatorios` (9), `relatorios-documentos.int` (3), `limiteExportacao.int` (2) | `test`, `migrate` | Fig. 4 | ✅ | Limite de exportações por minuto |
| #45 | Relatório em PDF do status reprodutivo | #103, #116, #225 | `relatorios` (9), `relatorios-documentos.int` | `test`, `migrate` | Fig. 4 | ✅ | |
| #46 | Exportar dados em Excel | #103, #116, #225 | `relatorios`, `limiteExportacao.int` | `test`, `migrate` | Fig. 4 | ✅ | |
 
### Épico: Frontend e usabilidade
 
| Issue | Requisito | PR | Testes | Pipeline | Demo | Status | Observação |
|---|---|---|---|---|---|---|---|
| #255 | Calendário de atividades da UEP | #107, #117, #124, #127, #129 | `atividadesValidators` (7), `atividades.int` (3), `calendario.spec` (14) | `test`, `migrate`, `test-frontend` | Fig. 10 | ✅ | Criação, edição e remoção com data e responsável, restrito às UEPs do usuário. Issue criada em retrospecto em 02/12 |
| #261 | Navegação, sessão e confirmações no frontend | #191, #192, #194 | `fluxos.spec` (17), `calendario.spec` (14) | `test-frontend` | Fig. 7, 12 | ✅ | Sessão expirada tratada, confirmação em ações destrutivas e layout mobile. Issue criada em retrospecto em 02/12 |
 
### Épico: Infraestrutura (CI/CD, testes, deploy)
 
| Issue | Requisito | PR | Testes | Pipeline | Demo | Status | Observação |
|---|---|---|---|---|---|---|---|
| #50 | Deploy em VM na nuvem, com domínio, proxy reverso e HTTPS | #105, #121 | k6 contra `https://api.uepanimais.me` | `docker` | `https://uepanimais.me` | ✅ | Entrega comprovada; fechar a issue. Endurecimento da produção (#177 a #180) entregue no #240 e verificado na VM |
| #51 | Observabilidade: métricas, logs e traces | #317, #318, #320, #329 | n/a | n/a | Painel no Grafana Cloud | ✅ | Agente Alloy na VM envia ao Grafana Cloud as métricas da VM e de cada contêiner, os logs por serviço e os traces; painel versionado em `grafana/painel-sisgep.json`; logs sem o ruído de robôs e painel só com erros reais (#329) |
| #52 | Teste de carga básico | #106, #108 | `loadtest/k6-smoke.js` (10 VUs por 80 s, 0% de falhas, p95 142 ms) | Execução manual | Saída do k6 | ✅ | |
| #252 | Imagem do backend sem npm, yarn e corepack | #69, #136 | Trivy sobre a imagem | `docker` | — | ✅ | Reduz a superfície de ataque; Trivy sem CRITICAL ou HIGH com correção disponível. Issue criada em retrospecto em 02/12 |
| #254 | Origem de CORS configurável por ambiente | #105 | `smoke.js` | `migrate` | — | ✅ | `CORS_ORIGINS` por ambiente; pré-requisito do deploy com domínio (#50). Issue criada em retrospecto em 02/12 |
| #257 | Testes de integração com gate de cobertura | #117, #118, #211 | 28 arquivos `*.int.test.js` (100 casos) | `migrate` | — | ✅ | Gate de 90% de linhas, instruções e funções e 85% de ramos; login com Google coberto. Issue criada em retrospecto em 02/12 |
| #259 | SAST com Semgrep bloqueante no CI | #133 | Job `sast` | `sast` | — | ✅ | Semgrep em versão fixa; bloqueia o merge em achados ERROR. Issue criada em retrospecto em 02/12 |
| #260 | Cache do buildx e origem da base do Trivy | #162 | Job `docker` | `docker` | — | ✅ | `cache-to` só no push e base do Trivy vinda do GHCR, autenticada. Issue criada em retrospecto em 02/12 |
| #245 | Maintainability e Reliability acima de Good no GitHub Code Quality | #316 | n/a | `CodeQL - Code Quality` | Fig. 13 | ✅ | As duas notas em **Excellent**, com 0 achados, em 07/12/2026, depois de corrigir os dois últimos apontamentos do CodeQL (condicional inútil em `script.js` e função sem uso em `fluxos.spec.js`, #315) |
| #246 | Cobertura mínima de 70% nos componentes e fluxos críticos | #204, #211 | backend 90%, dados 90%, frontend 70% | `test`, `migrate`, `test-frontend` | — | ✅ | Gates elevados em 08/12: frontend de 55% para 70% (78,3% medido, com testes de animal, movimentação, documentos, acessos e relatórios) e serviço de dados de 70% para 90% (100%). Em 15/12, o frontend subiu para 90% de statements (92,6% medido, 97,2% de linhas), com testes de documentos, união de PDFs, Controle de Acesso, equipe, rebanho, painel e login com Google, e a correção da coleta que perdia o que rodava antes de um F5. Cobertura por componente na seção 1 |
| #248 | Plataforma de gerenciamento de contêineres | #321, #322 | n/a | n/a | Portainer na VM | ✅ | Portainer CE para gerenciar os contêineres da VM (#321); o passo das estatísticas saiu da documentação (#322) |
| #249 | Preparar o ambiente de produção para a demonstração | #328 | `scripts/testar-restauracao.sh`, k6 e smoke contra produção | `docker` | Guia de Execução, 12.4 | ✅ | Backup diário restaurado num banco descartável, com a contagem das 11 tabelas conferida em 08/12; `JWT_SECRET` rotacionado em 05/12 (#182); release `v0.5.0` publicada em 05/12 |
 
### Épico: Segurança
 
| Issue | Requisito | PR | Testes | Pipeline | Demo | Status | Observação |
|---|---|---|---|---|---|---|---|
| #256 | Remoção do resultado do k6 com token exposto | #108 | Gitleaks sobre o histórico | `secrets` | — | ✅ | `JWT_SECRET` rotacionado e achado antigo registrado no `.gitleaksignore`. Issue criada em retrospecto em 02/12 |
| #258 | Senha do banco obrigatória e log SQL sem parâmetros | #130, #131 | `db` (configuração) | `test` | — | ✅ | Produção recusa iniciar sem `DB_PASSWORD` ou com o valor de exemplo. Issue criada em retrospecto em 02/12 |
| #262 | Trilha de auditoria somente inserção | #212 | `auditoria.int` | `test`, `migrate` | — | ✅ | `GET /api/auditoria` restrito à Diretoria; registro imutável; ADR 0007. Issue criada em retrospecto em 02/12 |
| #263 | Cabeçalhos da API e fim da enumeração de contas | #228, #229 | `seguranca` (middleware) | `test` | — | ✅ | Sem `X-Powered-By`, health enxuto e respostas de login iguais para e-mail certo e errado. Issue criada em retrospecto em 02/12 |
| #247 | Zero bugs críticos abertos | — | n/a | n/a | Aba Issues | ✅ | **Verificado em 08/12/2026:** nenhuma issue aberta com label `bug` (22 fechadas) ou `prioridade-1` (4 fechadas). As 7 abertas são melhorias e processo, nenhuma é bug: #42, #168, #173, #184, #304, #307 e esta. Comandos na seção 10 |
 
### Épico: Documentação
 
| Issue | Requisito | PR | Testes | Pipeline | Demo | Status | Observação |
|---|---|---|---|---|---|---|---|
| #59 | CHANGELOG e releases | #126, #193; `CHANGELOG.md` | Job `release` | `release` | Aba Releases | ✅ | Releases automáticas a partir da `v0.4.1` |
| #241 | Estratégia de Testes do projeto | Wiki | n/a | n/a | — | ✅ | Issue fechada em 02/12; confirmar o link na Home da Wiki |
| #242 | Manual de Uso do Sistema | Wiki | n/a | n/a | — | ✅ | Publicado na Wiki (Sprint 15) |
| #243 | Guia de Segurança e Privacidade | Wiki | n/a | n/a | — | ✅ | Publicado na Wiki (Sprint 15) |
| #264 | Documentação de segurança do backend e ADRs 0006 a 0009 | #234 | n/a | n/a | — | ✅ | ADRs de sessão revogável, trilha de auditoria, política de senha e fim do autocadastro. Issue criada em retrospecto em 02/12 |
| #244 | Consolidar as evidências story → PR → testes → pipeline → demo | Este documento | n/a | n/a | Esta página | ✅ | Revisada em 08/12: estado das issues, PRs até o #332, todas as execuções da seção 6 com link, cobertura por componente e uma figura de demonstração para cada story (seção 11); vinculada na Home da Wiki |
 
---
 
## 4. Tarefas DevSecOps (#137 a #149 e #189)
 
| Issue | Tarefa | PR | Evidência no código | Pipeline | Status |
|---|---|---|---|---|---|
| #137 | Gate de SCA no CI e correção das falhas do Dependabot | #152, #157 | Job `sca`; `overrides` do `minimatch`/`glob` | `sca` | ✅ |
| #138 | DAST com OWASP ZAP baseline | #152, #157, #161 | Job `dast`; relatórios em `docs/seguranca` | `dast` | ✅ |
| #139 | Varredura de segredos no histórico e automação no CI | #152, #157 | Job `secrets` (Gitleaks); `.gitleaksignore` | `secrets` | ✅ |
| #140 | Backlog no GitHub Projects, milestones e critérios de aceitação | — | Issues organizadas por épico e prioridade | n/a | ✅ |
| #141 | Branch protection na `main` | #238 (CODEOWNERS) | Ruleset `proteger-main` ativo | Settings → Rules | ✅ |
| #142 | Registrar revisões técnicas cruzadas nos PRs | — | `CONTRIBUTING.md` e o ruleset `proteger-main` exigem a aprovação de outro integrante; revisões com comentários na timeline dos PRs | n/a | ✅ |
| #143 | DoD no template de PR | #160 | `.github/PULL_REQUEST_TEMPLATE.md` | n/a | ✅ |
| #144 | ADRs em `docs/adr/` | #153 | `docs/adr` com 9 ADRs na entrega; 20 hoje (0001 a 0020) | n/a | ✅ |
| #145 | Diagrama de arquitetura em Mermaid no README | #160 | README | n/a | ✅ |
| #146 | Revisão de Clean Code | #154 | Comentários e nomes do backend | `lint` | ✅ |
| #147 | Acesso de leitura e contas de teste ao time auditor | #155, #215 | Seed de produção sem contas demo com senha padrão | n/a | ⚠️ |
| #148 | Badges automáticos de cobertura no README | #188 | Job `badges-cobertura` | `badges-cobertura` | ✅ |
| #149 | Resumo e URL na seção About | — | Configuração do repositório | n/a | ✅ |
| #189 | Separar badges de CI e CD | #188 | `ci.yml`, `cd.yml` e README | `ci`, `cd` | ✅ |
 
---
 
## 5. Achados da auditoria cruzada (#163 a #187) e correções de segurança
 
O estado das issues e a coluna **Status** refletem o GitHub e o código da `main` de 08/12/2026.
 
### Backend
 
| Issue | Correção | PR | Testes | Status |
|---|---|---|---|---|
| #163 | Limitar tentativas de login e de cadastro | #213, #214, #225 | `limiteLogin.int` (5), `loginTempo.int` (2), `limiteExportacao.int` (2), `limiteTentativas` (5) | ✅ |
| #164 | Autocadastro deve criar conta pendente | #220 | `contas.int` (4), `authGoogle.int` (9) | ✅ (autocadastro desligado; conta nova pelo Google nasce pendente) |
| #165 | Perfis somente leitura não criam atividades | #224 | `atividadesAutoria.int` (2) | ✅ |
| #166 | Reduzir validade do token e encerrar a sessão no servidor | #216, #293 | `sessao.int` (3), `jwt` (7) | ✅ Sessão revogável, `POST /api/auth/logout` e sessão de 2 h renovada enquanto está em uso (#293) |
| #167 | Rejeitar HTML em campos de texto livre | #236 | `htmlArmazenado.int` (2), `validacao` (4) | ✅ |
| #168 | Testes para o serviço de dados (Flask) | #246, ADR 0019 | `data/test/test_app.py` (3 testes, 100% de cobertura) | ✅ Escopo registrado no ADR 0019: o serviço fica só com `/health`, o gate de 90% declara que mede a saúde e a subida, e rota nova só entra com testes de sucesso, erro de entrada e banco indisponível |
 
### Frontend
 
| Issue | Correção | PR | Testes | Status |
|---|---|---|---|---|
| #169 | Corrigir XSS armazenado: escapar os dados da API | #236 (backend), #269 (frontend) | `htmlArmazenado.int` (2), `seguranca.spec` (escape da saída) | ✅ O backend recusa HTML e o frontend escapa todo dado da API antes de inserir no HTML |
| #170 | Preparar para CSP restrita e SRI | #287, #292 | `seguranca.spec` (CSP e iframe do Google) | ✅ CSP aplicada sem `unsafe-inline` nos estilos, com fontes do próprio site e o botão do Google isolado num iframe com CSP própria |
| #171 | Tela de cadastro avisa que a conta aguarda aprovação | #220 | `contas.int` (4) | ✅ Fechada em 05/12: o autocadastro foi desligado no backend (#220); o link "Cadastre-se" continua na tela de login (seção 10) |
| #172 | Chamar o logout do servidor ao clicar em Sair | #286 | `seguranca.spec` (cookie HttpOnly) | ✅ Sessão em cookie HttpOnly e o Sair chama `POST /api/auth/logout` |
| #173 🔓 | Testes automatizados do front-end | #204, #246 | `login.spec` (5), `calendario.spec` (14), `fluxos.spec` (18), `seguranca.spec` (19), `acessibilidade.spec` (2), `telas.spec` (13), `documentos.spec` (4), `gestao.spec` (13) | ⚠️ Playwright no CI com gate de 90% de statements e teste que reprova HTML sem escape; falta o critério dos testes unitários com Vitest |
| #174 | Remover comentários HTML com nomes de perfis | #291 | `seguranca.spec` (comentários do HTML) | ✅ Nenhum comentário do HTML publicado descreve perfis ou rotas da API |
 
### DevOps
 
| Issue | Correção | PR | Status |
|---|---|---|---|
| #175 | Status checks obrigatórios para o merge | — | ✅ Checks obrigatórios no ruleset `proteger-main`; fechada em 02/12. Evidência em Settings → Rules |
| #176 | 1 aprovação, sem autoaprovação, CODEOWNERS | #238 | ✅ `CODEOWNERS` no #238 e exigência de 1 aprovação no ruleset; fechada em 02/12 |
| #177 | Cabeçalhos de segurança no Caddy | #240 | ✅ Snippet `(seguranca)` no `Caddyfile`: HSTS, `nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy`, `Permissions-Policy`, `-Server` e `-X-Powered-By`; CSP em Report-Only. Verificado com `curl -sI` nos dois domínios |
| #178 | Atualizar o nginx e esconder a versão | #80, #190, #240 | ✅ Base `nginx:1.29-alpine`; `server_tokens off` em `frontend/nginx-security.conf`, copiado para `/etc/nginx/conf.d/00-server-tokens.conf`. Verificado na VM: `nginx -T` mostra a diretiva e a resposta traz `Server: nginx` sem versão |
| #179 | Parar de publicar as portas 3000 e 5000 | #240 | ✅ Nenhum serviço de aplicação publica porta no `docker-compose.prod.yml`; só o Caddy expõe 80 e 443. Security List sem regras para 3000, 5000 e 8080 e regras residuais removidas do iptables. Verificado de fora: `Test-NetConnection` retorna `False` em 3000, 5000 e 8080, e `True` em 443 |
| #180 | Limpar logs antigos da VM e limitar o tamanho dos logs | #240 | ✅ Âncora `x-logging` nos compose de produção e de proxy (`json-file`, `max-size 10m`, `max-file 3`). Verificado na VM: os 5 contêineres rodam com essa configuração e os logs ocupam 380 kB; disco em 24% |
| #181 | Trocar as senhas padrão das contas semente | #155, #215 | ✅ Produção não cria contas demo com senha padrão e recusa o login delas |
| #182 | Rotacionar o `JWT_SECRET` de produção | — (feito na VM) | ✅ Rotacionado em 05/12/2026, com 96 caracteres hexadecimais; as sessões antigas foram encerradas |
| #183 | Exigir `Closes #N` em todo PR | #239 | ✅ Check `vinculo-issue` no `pr.yml` e obrigatório no ruleset; fechada em 02/12. O PR #266 já passou por ele |
| #184 🔓 | Registrar Sprints e retrospectivas | — | ⏳ |
| #185 | Endurecer a esteira (Actions por SHA, imagens fixas, ZAP ativo, Dockerfiles sem root) | #132, #134, #209, #330 | ✅ Todas as Actions e as imagens do Gitleaks e do ZAP fixadas por SHA; ZAP reprova alerta novo (`.zap/rules.tsv`); os contêineres do backend, do frontend e do serviço de dados rodam sem root (#330) |
| #186 | Triar e agrupar os PRs do Dependabot | #205 | ✅ `dependabot.yml` agrupado, limite de PRs e major ignorado em npm e pip |
| #265 | Remover o cabeçalho `Via` e a CSP duplicada da API | #266 | ✅ Achado na verificação do #240. `-Via` no snippet `(seguranca)` e CSP Report-Only retirada do bloco da API, que já recebe a política aplicada do backend |
| #187 | Padronizar nomes de branch e impedir commits diretos | #238 | ✅ `CONTRIBUTING.md` define `tipo/issue-N-descricao` e o push direto é bloqueado pelo ruleset; fechada em 02/12 |
 
### Correções do relatório de segurança de 30/11 (CONS-01 a CONS-38, parte do backend)
 
| PR | Correção | Testes |
|---|---|---|
| #211 | Login com Google coberto e cobertura mínima do backend em 90% | `authGoogle.int` (9) |
| #212 | Trilha de auditoria somente inserção (`GET /api/auditoria`), ADR 0007 | `auditoria.int` (5), `auditoria` (4) |
| #213, #214 | Limite de tentativas de login; mesma resposta e tempo para qualquer falha | `limiteLogin.int`, `loginTempo.int` |
| #215 | Conta semente com senha padrão não entra em produção | `senhaPadrao.int` |
| #216 | Sessão revogável (`sessao_versao`), logout no servidor e JWT só em HS256, ADR 0006 | `sessao.int` |
| #217, #218 | Troca da própria senha; reautenticação ao trocar a de terceiros | `propriaSenha.int`, `senhaTerceiro.int` |
| #219 | Recuperação de senha por e-mail | `recuperacaoSenha.int` (6) |
| #220, #221 | Autocadastro desligado; contas sem vínculo e desativação da própria conta, ADRs 0009 e 0021 | `contas.int` |
| #222, #223 | Exclusão lógica de UEP; escopo e validação, ADR 0008 | `uepExclusao.int`, `uepsEscopo.int` |
| #224, #231 | Autoria de atividades; responsável da UEP com vínculo | `atividadesAutoria.int` |
| #225, #226 | Teto nas listagens e limite de exportações; política de senha e textos | `limiteExportacao.int`, `senha` |
| #227 | Estados do animal com transições definidas | `animaisEstados` (5), `animaisEstados.int` (2) |
| #228, #229 | Cabeçalhos da API, CORS e health enxuto; mensagens sem enumeração | `borda.int` (4), `mensagens.int` (2) |
| #230, #233, #235 | PDF repetido recusado; limites de upload; exclusão de insumo | `uploadLimites.int` (3), `insumoExclusao.int` (1) |
| #232 | Aviso por e-mail às outras contas da Diretoria em ações de alto impacto | `avisos.int` (2) |
| #234 | Documentação de segurança do backend e ADRs 0006 a 0009 | n/a |
| #236, #237 | HTML recusado nos textos; `cross-spawn` atualizado | `htmlArmazenado.int` (2) |
 
---
 
## 6. Execuções do pipeline (evidência)
 
| Merge | Commit | O que comprova | Execução |
|---|---|---|---|
| PR #117 (testes de integração e cobertura) | `b85a899` | Gate de cobertura (`migrate`), testes unitários (`test`) e `docker` com Trivy | [Actions #41762881280](https://github.com/ifpebj-ti/gestao-uep-animais/actions/runs/41762881280) |
| PR #121 (proxy reverso e HTTPS) | `88fb6e3` | Pipeline completo antes do deploy com Caddy e domínio | [Actions #42959724236](https://github.com/ifpebj-ti/gestao-uep-animais/actions/runs/42959724236) |
| PR #126 (release automática) | `dea02e8` | Job `release`: tag `v0.4.1`, Release e imagens `0.4.1` | [Actions #44236116976](https://github.com/ifpebj-ti/gestao-uep-animais/actions/runs/44236116976) |
| PR #157 (SCA, segredos e DAST) | `bfdd643` | Jobs `sca`, `secrets` e `dast` do `security.yml` | [Security #45257985087](https://github.com/ifpebj-ti/gestao-uep-animais/actions/runs/45257985087) · [CI/CD #45257985081](https://github.com/ifpebj-ti/gestao-uep-animais/actions/runs/45257985081) |
| PR #188 (CI e CD separados, badges) | `2aeaf58` | `ci.yml`, `cd.yml` e job `badges-cobertura` | [CI #46326352792](https://github.com/ifpebj-ti/gestao-uep-animais/actions/runs/46326352792) · [CD #46326352733](https://github.com/ifpebj-ti/gestao-uep-animais/actions/runs/46326352733) |
| PR #204 (testes do frontend) | `e744db3` | Job `test-frontend` com Playwright e gate de 55% | [CI #46567954009](https://github.com/ifpebj-ti/gestao-uep-animais/actions/runs/46567954009) |
| PR #239 (`vinculo-issue`) | `1387dc2` | Check `vinculo-issue` em `pr.yml` | [CI #46804863544](https://github.com/ifpebj-ti/gestao-uep-animais/actions/runs/46804863544) |
| PR #240 (endurecimento da produção) | `34330e0` | `ci.yml` completo antes do deploy do endurecimento | [CI #46974171557](https://github.com/ifpebj-ti/gestao-uep-animais/actions/runs/46974171557) · [Security #46974171754](https://github.com/ifpebj-ti/gestao-uep-animais/actions/runs/46974171754) |
| PR #266 (cabeçalho `Via` e CSP da API) | `5da9f6f` | Check `vinculo-issue` exigindo `Closes #265`; CI, CD e Security verdes | [CI #46980370746](https://github.com/ifpebj-ti/gestao-uep-animais/actions/runs/46980370746) · [CD #46980370955](https://github.com/ifpebj-ti/gestao-uep-animais/actions/runs/46980370955) |
| PR #328 (teste de restauração do backup) | `85c770a` | Pipeline completo do script de restauração (#249) | [CI #47981582655](https://github.com/ifpebj-ti/gestao-uep-animais/actions/runs/47981582655) · [CD #47981582667](https://github.com/ifpebj-ti/gestao-uep-animais/actions/runs/47981582667) |
| PR #330 (esteira endurecida, contêineres sem root) | `89ccaff` | Actions fixadas por SHA, ZAP reprovando alerta novo (`dast`) e imagens sem root (#185) | [CI #48182057628](https://github.com/ifpebj-ti/gestao-uep-animais/actions/runs/48182057628) · [Security #48182057672](https://github.com/ifpebj-ti/gestao-uep-animais/actions/runs/48182057672) · [CD #48182057640](https://github.com/ifpebj-ti/gestao-uep-animais/actions/runs/48182057640) |
| PR #332 (SBOM e attestation) | `a83454a` | Imagens publicadas com SBOM, proveniência e attestation assinada; CodeQL padrão | [CD #48184611415](https://github.com/ifpebj-ti/gestao-uep-animais/actions/runs/48184611415) · [CodeQL #48184612489](https://github.com/ifpebj-ti/gestao-uep-animais/actions/runs/48184612489) |
 
Na coluna **Pipeline** das seções 2 e 3, os jobs citados podem ser verificados nestas execuções. Todas foram conferidas em 08/12/2026 e terminaram com sucesso. O PR #157 é anterior à separação de CI e CD (#188), por isso o workflow aparece como `CI/CD`.
 
Além dos quatro workflows do repositório, rodam o **CodeQL - Code Quality** e, desde 08/12, a análise de segurança **CodeQL** (configuração padrão do GitHub), em cada PR e merge na `main`.
 
---
 
## 7. Demonstração em produção (`https://uepanimais.me`)
 
Capturas feitas com HTTPS ativo (cadeado do navegador), com os perfis **Diretoria** (`admin`, Fig. 1 a 6) e **Professor** (Fig. 7 a 12).
 
| Figura | Tela | Comprova |
|---|---|---|
| Fig. 1 | Login do SISGEP (e-mail e senha, "Continuar com o Google" e "Cadastre-se") | #22, #23, HTTPS com domínio próprio |
| Fig. 2 | Seleção de setor (Avicultura, Bovinocultura, Cunicultura, Suinocultura) | #27 |
| Fig. 3 | Notas Fiscais: envio de PDF (até 10 MB) com tipo e descrição | Documentos (Sprint 13) |
| Fig. 4 | Relatórios: filtros por setor e período, Censo geral, Status reprodutivo e Movimentação de estoque | Relatórios (Sprint 13) |
| Fig. 5 | Unir PDFs: junção de notas fiscais, PDFs enviados e relatórios gerados na hora | União de PDFs (Sprint 13) |
| Fig. 6 | Controle de Acesso: professores, UEPs vinculadas, status e concessão de novo acesso | #24 |
| Fig. 7 | Painel do Professor | Navegação por setor; os indicadores de alerta e notas fiscais são fixos (ver seção 7) |
| Fig. 8 | Gestão do Rebanho: censo por categoria e raça, busca, filtros de categoria, raça, fase e disponibilidade | #31, #33, #37, #38 |
| Fig. 9 | Estoque de Insumos e Ração (sem dados no momento da captura) | Tela de #39, #40 e #41; sem insumos cadastrados, não comprova o alerta |
| Fig. 10 | Calendário de atividades (0 atividades em 2026) | Tela do calendário (Sprint 14); sem atividades cadastradas |
| Fig. 11 | Notas Fiscais do Professor: envio de PDF para a Diretoria | Documentos (Sprint 13) |
| Fig. 12 | Minha Equipe: integrantes, perfis, status e inclusão de integrante | #24 (Professor gerencia a própria equipe) |
 
| Fig. 14 | Cadastro de UEP pela Diretoria | #28 |
| Fig. 15 | Edição de UEP | #29 |
| Fig. 16 | Remoção de UEP com confirmação | #30 |
| Fig. 17 | Cadastro de animal | #32 |
| Fig. 18 | Detalhe do animal | #34 |
| Fig. 19 | Edição do animal (status reprodutivo) | #35 |
| Fig. 20 | Remoção de animal com confirmação | #36 |
| Fig. 21 | Esqueci minha senha, com o aviso de envio indisponível | #25 |
| Fig. 22 | Troca da própria senha em "Meu perfil" | #26, #86 |
| Fig. 23 | Estoque com insumos, nível, consumo estimado e alerta crítico | #39, #40, #41 |

As Fig. 14 a 23 completam a demonstração das stories; enquanto não forem anexadas, a seção 11 as marca como pendentes.
 
---
 
## 8. Releases e tags
 
| Tag | Data | Conteúdo | Evidência |
|---|---|---|---|
| `v0.1.0` | 23/09/2026 | Estrutura inicial, autenticação, UEPs, censo e CI/CD | Aba Releases, `CHANGELOG.md` |
| `v0.2.0` | 23/09/2026 | Hierarquia de perfis, múltiplas UEPs, login Google institucional | Aba Releases, `CHANGELOG.md` |
| `v0.3.0` | 29/09/2026 | Entrega do Marco 1 (documentação e `docker-compose.prod.yml`) | Aba Releases, `CHANGELOG.md` |
| `v0.4.0` | 18/11/2026 | Sprints 3 a 15: estoque, compras, relatórios, atividades, HTTPS, testes e k6 | Aba Releases, `CHANGELOG.md` |
| `v0.4.1` a `v0.4.63` | 18/11 a 02/12/2026 | Releases patch automáticas, uma por merge na `main` (job `release`, PR #126) | Aba Releases e aba Packages |
| `v0.5.0` | 05/12/2026 | Fechamento da Unidade 2: segurança da auditoria, sessão em cookie HttpOnly, CSP estrita | Aba Releases, `CHANGELOG.md` |
| `v0.5.1` a `v0.5.24` | 05 a 08/12/2026 | Releases patch automáticas: observabilidade, Portainer, teste de restauração, esteira endurecida, SBOM e attestation | Aba Releases e aba Packages |
 
A partir da `v0.4.1`, **cada merge na `main` gera tag, Release e imagens versionadas** (`frontend`, `backend` e `data` com a mesma versão, em amd64 e arm64). Mudanças de minor ou major são tagueadas manualmente (`vX.Y.0`); o `CHANGELOG.md` registra só as minor e as mudanças ainda não lançadas, e a `v0.5.0` marca o fechamento da Unidade 2.
 
---
 
## 9. Documentação publicada na Wiki
 
As 14 páginas da Wiki do repositório (fora a Home e o rodapé), na ordem em que foram produzidas.
 
| Documento | Sprint | Unidade | Issue ou origem |
|---|---|---|---|
| Documento de Visão do Projeto | 1 | 1 | Descoberta com o cliente |
| Análise de Concorrência | 1 | 1 | Descoberta com o cliente |
| Arquitetura de Dados (MER) | 2 | 1 | Modelagem do banco |
| Modelagem de Ameaças | 2 e 8 | 1 | #53 |
| Guia de Boas Práticas de Desenvolvimento Seguro | 4 e 8 | 1 | #54 |
| Guia de Execução, Configuração, Deploy e Operação | 7 | 1 | #88 |
| Guia de Segurança e Privacidade | 15 | 2 | #243 |
| Manual de Uso do Sistema | 15 | 2 | #242 |
| Pendências Unidade 1 | 16 | 2 | Relatório do professor; origem das issues #137 a #149 |
| Matriz de Rastreabilidade (este documento) | 16 a 18 | 2 | #244 |
| Relatório de Segurança | 17 | 2 | Avaliação de segurança de 30/11/2026 (CONS-01 a CONS-38), retrato daquela data |
| Requisitos e Backlog | 18 | 2 | #140 |
| Arquitetura de Software | 18 | 2 | #57 |
| Estratégia de Testes | 18 | 2 | #241 |

## 10. Lacunas conhecidas

Situação em 08/12/2026.

- **Bugs críticos (#247):** nenhum aberto. Verificação feita com `gh issue list --state open --label bug` e `gh issue list --state open --label prioridade-1`, que não retornam nenhuma issue; as 22 issues `bug` e as 4 `prioridade-1` do projeto estão fechadas.
- **Serviço de dados:** só tem a rota `/health`, por decisão registrada no ADR 0019 (#168); a cobertura de 100% dele não mede regra de negócio.
- **Testes do frontend (#173):** falta o critério de testes unitários (Vitest e jsdom) para o `escaparHtml`.
- **Notas fiscais (#42):** o envio de PDF está em produção, mas o vínculo da nota a uma compra ou entrada de animal não foi comprovado.
- **Processo (#184):** falta a Sprint 17 como campo `Iteration` no GitHub Projects, a automação que move o card para `Done` e a issue de retrospectiva.
- **Depois da entrega:** #304 (segundo fator no login da Diretoria) e #307 (HSTS preload, que só deve ser pedido com o domínio estável).
- **Tela de login:** mantém o link "Cadastre-se", embora o autocadastro público esteja desligado no backend (#220).
- **E-mail desligado em produção (limitação aceita em 08/12/2026):** a VM roda sem SMTP porque a equipe não tem uma conta de envio institucional. As regras de segurança não dependem do e-mail: trocar a senha de outra pessoa exige a senha de quem age e encerra as sessões da conta, excluir uma UEP exige o nome exato e um motivo e é reversível, e tudo fica na trilha de auditoria. O que não sai são as mensagens: o link de recuperação de senha (#25, a API responde 503 e a tela orienta a pedir a redefinição, feita no servidor com `redefinir-senha.js`), o aviso ao titular quando a senha dele é trocada e os avisos às outras contas da Diretoria. Para ligar, basta preencher `SMTP_*` e `MAIL_FROM` no `.env` da VM (Guia de Execução, seção 15); o remetente não precisa ser `@ifpe.edu.br`.
- **Painel do frontend:** o KPI "Notas fiscais recentes" (valor 3) continua escrito no `index.html`, e não vem da API.
- **Demonstração:** faltam anexar as capturas das Fig. 14 a 23 (seção 11).

## 11. Lista de figuras
 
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

### Fig. 13 – GitHub Code Quality (07/12/2026)
![Fig. 13 – Maintainability e Reliability em Excellent, com 0 achados, no GitHub Code Quality em 07/12/2026](https://github.com/user-attachments/assets/aeab46eb-2f2f-4ea4-9360-7d6afcfec64b)

### Fig. 14 – Cadastro de UEP pela Diretoria
_Captura pendente._

### Fig. 15 – Edição de UEP
_Captura pendente._

### Fig. 16 – Remoção de UEP com confirmação
_Captura pendente._

### Fig. 17 – Cadastro de animal
_Captura pendente._

### Fig. 18 – Detalhe do animal
_Captura pendente._

### Fig. 19 – Edição do animal
_Captura pendente._

### Fig. 20 – Remoção de animal com confirmação
_Captura pendente._

### Fig. 21 – Esqueci minha senha
_Captura pendente._

### Fig. 22 – Troca da própria senha
_Captura pendente._

### Fig. 23 – Estoque com insumos e alerta crítico
_Captura pendente._

# Requisitos e Backlog
 
**Projeto:** Gestão da UEP – Agropecuária (Animais) · **Repositório:** [ifpebj-ti/gestao-uep-animais](https://github.com/ifpebj-ti/gestao-uep-animais) · **Versão do documento:** 1.1 · **Data:** 30/11/2026
 
> **Retrato de 30/11/2026.** As issues abertas depois disso (até a #343) e o estado de cada story ficam no GitHub Projects e na [Matriz de Rastreabilidade](Matriz-de-Rastreabilidade), atualizada em 08/12/2026.

Este documento consolida os requisitos do sistema e o estado do Backlog, levantado a partir das **84 issues** do repositório (#22 a #189). O Backlog é mantido em **Issues** e organizado no **GitHub Projects** (link na seção 2). A ligação de cada story com PR, testes, pipeline e release está na [Matriz de Rastreabilidade](Matriz-de-Rastreabilidade).
 
## Resumo do Backlog
 
| Grupo | Issues | Fechadas | Abertas |
|---|---|---|---|
| Histórias de usuário (#22 a #60) | 39 | 32 | 7 |
| Issues complementares (#83 a #88) | 6 | 6 | 0 |
| Tarefas DevSecOps (#137 a #149 e #189) | 14 | 2 | 12 |
| Achados da auditoria cruzada (#163 a #187) | 25 | 0 | 25 |
| **Total** | **84** | **40** | **44** |
 
Das 44 issues abertas, 15 já têm entrega no código (6 histórias de usuário e 9 tarefas DevSecOps); uma issue aberta não significa funcionalidade ausente. Ver as colunas **Entrega** das seções 3 e 4.
 
---
 
## 1. Perfis de usuário
 
| Perfil | O que faz no sistema |
|---|---|
| **Diretoria (ADMIN)** | Acessa todas as UEPs; cria, edita e remove UEPs; concede, altera e remove acessos; recebe notas fiscais e relatórios. Não está disponível no autocadastro |
| **Professor** | Acessa apenas as UEPs concedidas; gerencia a própria equipe; opera rebanho, estoque, compras e calendário do setor. Exige e-mail `@ifpe.edu.br` |
| **Aluno, Técnico e Estagiário** | Equipe do setor: acessa a UEP em que está vinculada, com as operações liberadas pelo Professor |
 
O cadastro é limitado ao domínio institucional `*.ifpe.edu.br`, com aprovação pela Diretoria (#85). A auditoria apontou que o autocadastro ainda não cria conta pendente de aprovação (#164).
 
---
 
## 2. Como o Backlog é gerenciado
 
| Item | Como funciona |
|---|---|
| Unidade de trabalho | Issue com título no padrão de commits (`feat:`, `fix(...)`, `chore(devops):`, `docs:`, `test:`), criada pelos templates `feature_request.md` e `bug_report.md` |
| Estrutura da story | **História** (Como… quero… para…), **Objetivo**, **Critério de aceite** (checklist Dado/Quando/Então), **Dependências/bloqueios** e **Prioridade** |
| Identificação | Cada item é identificado pelo número da issue (`#N`), em todos os documentos e PRs. A Matriz de Rastreabilidade ainda usa a numeração antiga `US-NN` (para #22 a #60, `US-NN` = nº da issue − 21) e deve migrar para `#N` |
| Épicos | Labels `epic:autenticacao`, `epic:ueps`, `epic:rebanho`, `epic:estoque`, `epic:notas-fiscais`, `epic:relatorios`, `epic:infra`, `epic:seguranca` e `epic:docs` |
| Prioridade | Labels `prioridade:alta`, `prioridade:media` e `prioridade:baixa`. Os achados da auditoria usam `prioridade-1` (mais urgente) a `prioridade-3`, além dos labels `auditoria` e da área (`backend`, `frontend`, `devops`) |
| Quadro | GitHub Projects da organização: **[LINK DO PROJECT]** (colunas: Backlog · Em andamento · Em revisão · Concluído). O alinhamento do Project, milestones e critérios foi tratado na issue #140 |
| Entrega | Branch `feat/`, `fix/`, `docs/` ou `chore/` → Pull Request com `Closes #N` → CI verde → revisão → merge na `main` |
| Definição de pronto | Checklist de DoD do template de PR (Requisito, Qualidade, Segurança, Documentação e revisão) |
| Ciclo | Sprints semanais, conforme o Cronograma de Sprints |
 
---
 
## 3. Requisitos funcionais (histórias de usuário)
 
Legenda de **Entrega**: ✅ entregue · ⚠️ entregue com ressalva · ❌ não implementado.
**Estado da issue:** situação no GitHub (fechada ou aberta).
 
### Autenticação (`epic:autenticacao`)
 
| Issue | Requisito | Prioridade | Estado da issue | Entrega |
|---|---|---|---|---|
| #22 | Autocadastro por perfil | Alta | Fechada | ✅ |
| #23 | Login único com token de sessão (inclui login com Google institucional) | Alta | Fechada | ✅ |
| #24 | Diretoria gerencia permissões e acessos de usuários | Alta | Fechada | ✅ |
| #25 | Recuperação de senha | Alta | Fechada | ⚠️ |
| #26 | Troca de senha pelo usuário logado | Alta | Fechada | ⚠️ |
| #83 | Visibilidade do professor restrita às suas UEPs | Baixa | Fechada | ✅ |
| #85 | Limitar cadastro ao domínio `*.ifpe.edu.br` e aprovação por admin | Alta | Fechada | ⚠️ |
| #86 | Tela para gerenciar perfil de usuário e vínculo com UEPs | Alta | Fechada | ⚠️ |
 
### UEPs (`epic:ueps`)
 
| Issue | Requisito | Prioridade | Estado da issue | Entrega |
|---|---|---|---|---|
| #27 | Listar UEPs disponíveis | Alta | Fechada | ✅ |
| #28 | Cadastrar nova UEP | Média | Fechada | ✅ |
| #29 | Editar dados de uma UEP | Média | Fechada | ✅ |
| #30 | Remover uma UEP | Baixa | Fechada | ✅ |
 
### Rebanho (`epic:rebanho`)
 
| Issue | Requisito | Prioridade | Estado da issue | Entrega |
|---|---|---|---|---|
| #31 | Listar animais da UEP com paginação | Alta | Fechada | ✅ |
| #32 | Cadastrar novo animal | Alta | Fechada | ✅ |
| #33 | Censo agregado por categoria e raça | Alta | Fechada | ✅ |
| #34 | Detalhamento de um animal | Alta | Fechada | ✅ |
| #35 | Editar dados de um animal | Média | Fechada | ✅ |
| #36 | Remover um animal | Baixa | Fechada | ✅ |
| #37 | Filtrar por categoria, raça, status e disponibilidade | Média | Fechada | ✅ |
| #38 | Buscar animal por identificador | Média | Fechada | ✅ |
 
### Estoque (`epic:estoque`)
 
| Issue | Requisito | Prioridade | Estado da issue | Entrega |
|---|---|---|---|---|
| #39 | Registrar entrada e saída de ração | Alta | Fechada | ✅ |
| #40 | Exibir nível atual de estoque e consumo estimado | Alta | Fechada | ✅ |
| #41 | Emitir alerta de nível crítico de estoque | Média | Fechada | ⚠️ |
 
### Notas fiscais (`epic:notas-fiscais`)
 
| Issue | Requisito | Prioridade | Estado da issue | Entrega |
|---|---|---|---|---|
| #42 | Anexar nota fiscal (PDF ou imagem) | Média | **Aberta** | ⚠️ |
| #43 | Listar notas fiscais cadastradas | Média | **Aberta** | ✅ |
 
### Relatórios (`epic:relatorios`)
 
| Issue | Requisito | Prioridade | Estado da issue | Entrega |
|---|---|---|---|---|
| #44 | Relatório em PDF do censo geral | Média | **Aberta** | ✅ |
| #45 | Relatório em PDF do status reprodutivo | Média | **Aberta** | ✅ |
| #46 | Exportar dados em Excel | Baixa | **Aberta** | ✅ |
 
### Infraestrutura (`epic:infra`)
 
| Issue | Requisito | Prioridade | Estado da issue | Entrega |
|---|---|---|---|---|
| #47 | Pipeline de CI real | Alta | Fechada | ✅ |
| #48 | Build e publicação de imagem Docker com Trivy | Alta | Fechada | ✅ |
| #49 | Smoke test automatizado no CI | Alta | Fechada | ✅ |
| #50 | Deploy em VM na nuvem, com domínio, proxy reverso e HTTPS | Média | **Aberta** | ✅ |
| #51 | Observabilidade: métricas, logs e traces | Baixa | **Aberta** | ❌ (depende de #180) |
| #52 | Teste de carga básico | Baixa | Fechada | ✅ |
| #84 | Alinhar nome e tag semver das imagens no GHCR | Média | Fechada | ✅ |
| #87 | `docker-compose` de produção consumindo imagens do GHCR | Alta | Fechada | ✅ |
 
### Segurança (`epic:seguranca`)
 
| Issue | Requisito | Prioridade | Estado da issue | Entrega |
|---|---|---|---|---|
| #53 | Modelagem de ameaças | Alta | Fechada | ✅ |
| #54 | Guia de boas práticas de desenvolvimento seguro | Alta | Fechada | ✅ |
| #55 | Eliminar vulnerabilidades críticas | Alta | Fechada | ✅ |
 
### Documentação (`epic:docs`)
 
| Issue | Requisito | Prioridade | Estado da issue | Entrega |
|---|---|---|---|---|
| #56 | README principal completo | Alta | Fechada | ✅ |
| #57 | Consolidar documentação na Wiki | Alta | Fechada | ✅ |
| #58 | Templates de Issue e Pull Request | Alta | Fechada | ✅ |
| #59 | CHANGELOG e releases | Média | Fechada | ✅ |
| #60 | Proteger a branch principal | Alta | Fechada | ✅ |
| #88 | Guia de execução em ambiente local e produção | Média | Fechada | ✅ |

---
 
## 4. Tarefas DevSecOps (#137 a #149 e #189)
 
**Entrega** indica o que já existe no código; as issues abertas devem ser fechadas quando o PR correspondente for mesclado.
 
| Issue | Tarefa | Prioridade | Estado da issue | Entrega |
|---|---|---|---|---|
| #137 | Gate de SCA no CI e correção das falhas do Dependabot | Alta | Aberta | ✅ job `sca` e correção do `minimatch`/`glob` via `overrides`; triagem dos PRs em #186 |
| #138 | DAST com OWASP ZAP baseline | Alta | Aberta | ✅ job `dast`, relatórios em `docs/seguranca` |
| #139 | Varredura de segredos no histórico do Git e automação no CI | Alta | Aberta | ✅ job `secrets` (Gitleaks) com `.gitleaksignore` documentado |
| #140 | Alinhar backlog no GitHub Projects, milestones e critérios de aceitação | Média | Fechada | ✅ |
| #141 | Branch protection na `main` (1 aprovação e checks obrigatórios) | Alta | Aberta | ⏳ pendente (detalhada em #175 e #176) |
| #142 | Padronizar e registrar revisões técnicas cruzadas nos PRs | Média | Aberta | ⏳ pendente |
| #143 | Checklist completo de DoD no template de PR | Média | Aberta | ✅ template atualizado |
| #144 | ADRs em `docs/adr/` | Alta | Aberta | ✅ `docs/adr` criado |
| #145 | Diagrama de arquitetura em Mermaid no README | Média | Aberta | ✅ |
| #146 | Revisão de Clean Code e limpeza de comentários | Baixa | Aberta | ✅ |
| #147 | Acesso de leitura e contas de teste para o time auditor | Alta | Aberta | ✅ |
| #148 | Badges automáticos de cobertura no README | Baixa | Aberta | ✅ PR #188 (em revisão) |
| #149 | Resumo e URL na seção About do repositório | Baixa | Fechada | ✅ |
| #189 | Separar badges de CI e CD | Média | Aberta | ✅ PR #188 (em revisão) |
 
---
 
## 5. Achados da auditoria cruzada (#163 a #187)
 
São correções geradas pela auditoria cruzada de segurança, todas abertas. `prioridade-1` é a mais urgente; nos itens de DevOps com label `prioridade:alta` ou `prioridade:media`, vale a prioridade indicada.
 
### Backend (6 issues)
 
| Issue | Correção | Prioridade |
|---|---|---|
| #163 | Limitar tentativas de login e cadastro (5 tentativas a cada 15 min, resposta `429`) | 1 |
| #164 | Autocadastro deve criar conta pendente de aprovação | 2 |
| #165 | Perfis somente leitura não podem criar atividades | 3 |
| #166 | Reduzir a validade do token e permitir encerrar a sessão no servidor | 3 |
| #167 | Rejeitar HTML em campos de texto livre (defesa em profundidade contra XSS) | 3 |
| #168 | Testes para o serviço de dados (Flask) | 3 |
 
### Frontend (6 issues)
 
| Issue | Correção | Prioridade |
|---|---|---|
| #169 | Corrigir XSS armazenado: escapar todos os dados vindos da API | 1 |
| #170 | Preparar o frontend para CSP restrita e SRI nos scripts externos | 2 |
| #171 | Tela de cadastro avisa que a conta aguarda aprovação | 2 |
| #172 | Chamar o logout do servidor ao clicar em Sair | 3 |
| #173 | Testes automatizados do frontend | 3 |
| #174 | Remover comentários HTML com nomes de perfis | 3 |
 
### DevOps (13 issues)
 
| Issue | Correção | Prioridade | Situação |
|---|---|---|---|
| #175 | Status checks do CI obrigatórios para o merge na `main` | 1 | ⏳ pendente |
| #176 | Exigir 1 aprovação, proibir autoaprovação e criar CODEOWNERS | 1 | ⏳ pendente |
| #177 | Cabeçalhos de segurança no Caddy | 1 | ⏳ pendente |
| #178 | Atualizar o nginx do frontend e esconder a versão | 2 | ⚠️ base atualizada para `nginx:1.29-alpine`; `server_tokens off` e redeploy a confirmar |
| #179 | Parar de publicar as portas 3000 e 5000 no host | 2 | ⏳ pendente (hoje bloqueadas só pelo firewall) |
| #180 | Limpar logs antigos da VM e limitar o tamanho dos logs | 2 | ⏳ pendente |
| #181 | Trocar as senhas padrão das contas semente em produção | 2 | ⚠️ o seed de produção já não cria contas demo com senha padrão |
| #182 | Rotacionar o `JWT_SECRET` de produção | 2 | ⏳ pendente |
| #183 | Exigir referência a issue (`Closes #N`) em todo PR | 2 | ⏳ pendente |
| #184 | Registrar Sprints e retrospectivas de forma verificável | Média | ⏳ pendente |
| #185 | Endurecer a esteira: Actions por SHA, imagens fixas, ZAP ativo e Dockerfiles sem root | Alta | ⚠️ parcial: Trivy fixado por commit e container do backend sem root |
| #186 | Triar e agrupar os PRs do Dependabot | Média | ⚠️ em andamento (configuração agrupada do Dependabot) |
| #187 | Padronizar nomes de branch e impedir commits diretos na `main` | Alta | ⏳ pendente |
 
---
 
## 6. Requisitos não funcionais
 
| Categoria | Requisito | Como é atendido / verificado |
|---|---|---|
| **Segurança: autenticação** | Sessão por token JWT; `JWT_SECRET` obrigatório em produção; conta do token conferida a cada requisição | Backend; testes `jwt` e `auth.int`. Limite de tentativas de login ainda não implementado (#163); validade do token e logout no servidor em #166 |
| **Segurança: autorização** | Controle por perfil (RBAC) e isolamento por UEP | Testes `roles`, `usersPolicy`, `uepsPolicy` |
| **Segurança: segredos** | Nenhum segredo no repositório; apenas `.env.example`; `DB_PASSWORD` obrigatório em produção | Gitleaks no CI; validação em `backend/src/config/db.js` |
| **Segurança: código e dependências** | Análise estática, auditoria de dependências e de imagens a cada PR | Semgrep, `npm audit`/`pip-audit`, Trivy (CRITICAL e HIGH com correção) |
| **Segurança: aplicação em execução** | Varredura dinâmica do frontend e da API | OWASP ZAP baseline e coleção Bruno em `docs/seguranca`. Achados: XSS armazenado (#169), CSP e SRI (#170), cabeçalhos no Caddy (#177) |
| **Privacidade (LGPD)** | Minimização de dados e cadastro restrito ao domínio institucional | Modelagem de Ameaças (LINDDUN) e Guia de Segurança e Privacidade; aprovação do cadastro em #164 |
| **Qualidade** | Cobertura mínima: 90% no backend (85% de branches), 90% no serviço de dados e 90% de statements no frontend (#246) | Gate no CI (c8, pytest-cov e Playwright com monocart) |
| **Desempenho** | Teste de carga básico sem falhas | k6: 10 VUs por 80 s, 0% de falhas, p95 de 142 ms |
| **Portabilidade** | Imagens para amd64 e arm64, executáveis com Docker Compose | Build multiplataforma no CI; imagens no GHCR |
| **Implantação** | Deploy reproduzível, com HTTPS e portas diretas fechadas | Compose de produção, Caddy e Let's Encrypt; remoção da publicação das portas no host em #179 |
| **Manutenibilidade** | Lint, convenção de commits e branches, PR com checklist | ESLint, flake8, HTMLHint, Stylelint; templates do repositório; padronização de branches em #187 |
| **Rastreabilidade** | Cada story ligada a issue, PR, testes e release | Matriz de Rastreabilidade; exigência de `Closes #N` em #183 |
| **Observabilidade** | Métricas, logs estruturados e traces | ❌ planejado em #51, ainda não entregue |
 
---
 
## 7. Pendências priorizadas
 
| Prioridade | Pendências |
|---|---|
| **Urgente** (`prioridade-1`) | #163 limite de tentativas · #169 XSS armazenado · #175 checks obrigatórios · #176 aprovação e CODEOWNERS · #177 cabeçalhos de segurança no Caddy |
| **Alta** | #141 branch protection · #164 conta pendente · #170 CSP/SRI · #171 aviso de cadastro · #178 a #183 hardening de infraestrutura · #185 esteira · #187 branches · #147 contas do time auditor |
| **Média e baixa** | #165 a #168, #172 a #174, #184, #186, #142 · observabilidade (#51) · recuperação e troca de senha (#25 e #26) · #86 "Meu perfil" |
| **Gestão do Backlog** | Fechar as issues já entregues (#42 a #46, #50, #137 a #139, #143 a #146, #148, #189) ao mesclar o PR #188 · Painel do frontend com valores fixos · testes do serviço de dados (#168) |
 
---
 
## 8. Critérios de aceite e definição de pronto
 
Cada issue carrega seus critérios de aceite no formato **Dado / Quando / Então**. Uma story só é concluída quando:
 
1. há uma issue com critérios de aceite e um PR com `Closes #N`;
2. o CI está verde (lint, SAST, build, testes, migrations, scan de imagem);
3. a cobertura mínima de cada componente (90% em backend, dados e frontend) é mantida;
4. nenhum segredo foi adicionado e os scans de segurança passam;
5. a documentação afetada foi atualizada e o PR foi revisado por outro membro;
6. a story aparece na Matriz de Rastreabilidade com testes e release.
---
 
## 9. Documentos relacionados
 
- [Matriz de Rastreabilidade](Matriz-de-Rastreabilidade)
- [Documento de Visão do Projeto](Documento-de-Visão-do-Projeto)
- [Modelagem de Ameaças](Modelagem-de-Ameaças)
- [Guia de Execução, Configuração, Deploy e Operação](Guia-de-Execução)
- [Guia de Segurança e Privacidade](Guia-de-Segurança-e-Privacidade)
- [CHANGELOG](https://github.com/ifpebj-ti/gestao-uep-animais/blob/main/CHANGELOG.md)
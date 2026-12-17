# Estratégia de Testes

Esta página descreve como o SISGEP é testado: o que cada camada cobre, quais ferramentas são usadas, quais metas de cobertura existem e o que a esteira de CI faz quando algo falha. O desenho geral do sistema está em [Arquitetura de Software](Arquitetura-de-Software).

## 1. Princípios

- **Tudo que importa roda na esteira.** Um teste que só funciona na máquina de quem o escreveu não conta. Nenhum PR entra na `main` com a esteira vermelha.
- **Cada camada tem o teste mais barato que consegue provar o comportamento.** Regras de negócio em testes unitários, rotas contra um banco de verdade em integração, telas em um navegador de verdade.
- **Metas de cobertura são piso, não objetivo.** Se a cobertura cair abaixo do mínimo, a esteira falha; passar do mínimo não dispensa pensar nos casos de borda.
- **Segurança também é teste.** Análise estática, de dependências, de segredos e de execução rodam na mesma esteira.

## 2. Pirâmide de testes

| Nível | Camada | Ferramenta | Quantidade | O que prova |
|---|---|---|---|---|
| Unitário | Backend (Node.js) | `node --test` | cerca de 166 testes em 32 arquivos | Validadores, políticas de permissão (RBAC), JWT e renovação da sessão, cookie de sessão, limite de tentativas, política de senha, algoritmo de compras, alertas de estoque, PDF sem conteúdo ativo, geração de documentos, tratamento de erros |
| Integração | Backend + PostgreSQL | `node --test` com banco real | cerca de 129 testes em 35 suítes | Rotas HTTP de ponta a ponta: autenticação, sessão revogável, UEPs (com exclusão lógica) e animais, estoque e compras, relatórios e documentos, atividades, recuperação e troca de senha, auditoria (inclusive a transacional), comandos de operação da VM (`conta-diretoria.js`, `redefinir-senha.js`) |
| Unitário | Serviço de dados (Python) | `pytest` + `pytest-cov` | 3 testes | `GET /health` e a subida do serviço (o escopo é só saúde, ADR 0019) |
| Interface (E2E) | Frontend | Playwright + Chromium | cerca de 89 testes em 8 arquivos | Login, sessão, calendário, animais, insumos, documentos, equipe, acessos, relatórios, recuperação de senha, rotas por endereço, layout no celular, e defesas do navegador (CSP, escape de HTML, cookie HttpOnly, botão do Google isolado) |
| Acessibilidade | Frontend | axe-core (dentro do Playwright) | incluído nos 63 | Regras WCAG 2.1 A/AA nas telas principais |
| Carga | API em produção | k6 | fumaça + 3 cenários (100, 1.000 e 10.000 requisições) | Latência p95 abaixo de 800 ms e menos de 1% de falhas |

## 3. Metas de cobertura

| Componente | Mínimo exigido | Medido | Onde é verificado |
|---|---|---|---|
| Backend | 90% de linhas, instruções e funções; 85% de branches | cerca de 98,5% de linhas e 94% de branches na última medição | `backend/.c8rc.json`, job `migrate` |
| Serviço de dados | 90% | 100% (mede a saúde e a subida, não regra de negócio; ADR 0019) | `--cov-fail-under=90`, job `test` |
| Frontend (`js/script.js`) | 90% de statements | cerca de 92,6% de statements e 97% de linhas (15/12/2026) | `COBERTURA_MINIMA` em `tests/apoio/global-teardown.js`, job `test-frontend` |

Os relatórios ficam como artefatos de cada execução da esteira (`cobertura-backend` e `cobertura-frontend`). O backend também publica badges de cobertura no README.

## 4. Como cada camada é testada

### 4.1 Backend: unitário

Os testes ficam em `backend/test/` e rodam com o executor nativo do Node (`npm test`). Cobrem funções puras e módulos isolados, sem banco: validação de entradas, políticas de acesso por perfil, assinatura e verificação de JWT, algoritmo de sugestão de compras, alertas de estoque, regras de disponibilidade e genética dos animais, montagem de documentos e relatórios, tratamento de erros e configuração do banco.

### 4.2 Backend: integração

As suítes de `backend/test/integration/` sobem a API contra um PostgreSQL real. No CI o banco é um serviço `postgres:16-alpine`; as migrações são aplicadas duas vezes para provar que são idempotentes, a API sobe e passa por um teste de fumaça, e só então as suítes rodam com cobertura. Sem a variável `DB_HOST`, essas suítes são puladas, o que permite rodar os testes unitários sem banco no computador local.

### 4.3 Frontend: interface

Os testes ficam em `frontend/tests/` e usam Playwright com Chromium. A API é **simulada** na própria camada de rede do navegador (`tests/apoio/api.js` e `api-completa.js`), então não precisam de banco, Docker nem backend no ar. Cada teste faz login pela tela, como uma pessoa faria, executa a ação e confere o resultado. Rotas que o backend ainda não oferece respondem 404 "Rota não encontrada", como o servidor real.

| Arquivo | Cobre |
|---|---|
| `login.spec.js` | login inválido, abas por perfil, abas pelo teclado |
| `calendario.spec.js` | agenda por mês: listar, criar, editar, remover, permissões, filtros, virada de ano, erros, foco do teclado |
| `acessibilidade.spec.js` | auditoria axe-core de calendário, janela de atividade, login, esqueci minha senha e confirmação de exclusão |
| `fluxos.spec.js` | recarregar sem perder a sessão, botão Voltar, token vencido, Meu perfil, Configurações, confirmação de exclusão, editar e excluir animal e insumo, equipe, esqueci minha senha, layout em 375 px |
| `telas.spec.js` | cadastrar animal, movimentar estoque, enviar documento (só PDF), novo integrante, acesso de Professor, baixar relatório, rotas com nome de método herdado (`#/constructor`) |
| `documentos.spec.js` | abrir e remover documento, erro ao abrir e ao carregar a lista, união de PDFs (fila com documentos e relatórios, reordenar, PDF do computador, erro e download) |
| `gestao.spec.js` | Controle de Acesso (aprovar, chips de UEP, remover), perfil na Minha Equipe, filtros e paginação do rebanho, Tab preso nas janelas, alertas do painel, reconexão no F5, conta sem UEP, limites do envio de documento, período pronto de relatório |
| `seguranca.spec.js` | escape de HTML na saída (XSS armazenado), CSP sem `unsafe-inline`, `data-click` só com ações da lista, token fora do `localStorage`, botão do Google no iframe, fontes do próprio site, HTML publicado sem comentários internos |

Os testes de celular usam o mesmo código com a janela em 375 px e conferem, por exemplo, que a página não passa da largura da tela e que os botões têm tamanho de toque suficiente.

### 4.4 Segurança

| Verificação | Ferramenta | Quando roda | Falha a esteira? |
|---|---|---|---|
| Análise estática (SAST) | Semgrep, regras de JavaScript, Python e segredos, em `backend/src` e `data/scripts` | PRs e `main` (`ci.yml`) | Sim, para achados de severidade ERROR |
| Dependências vulneráveis | `npm audit` (backend e frontend, só produção), `pip-audit`, `dependency-review-action` | PRs, `main` e toda segunda-feira (`security.yml`) | Sim, a partir de severidade alta |
| Segredos no histórico | Gitleaks, sobre todo o histórico do Git | `security.yml` | Sim, se achar segredo; relatório publicado como artefato |
| Teste dinâmico (DAST) | OWASP ZAP baseline, passivo, no frontend e na API, com o sistema no `docker compose` | `security.yml` | Sim, para risco alto ou alerta novo; as regras analisadas ficam em `.zap/rules.tsv` e o relatório vai como artefato |
| Vulnerabilidades na imagem | Trivy: CRITICAL e HIGH com correção disponível | `ci.yml` (job `docker`, em PR) e `cd.yml`, antes de publicar | Sim |
| Análise semântica do código | CodeQL, configuração padrão do GitHub: JavaScript, Python e os workflows | todo push e PR | Os alertas aparecem no PR e em **Security → Code scanning** |

### 4.5 Carga

`loadtest/k6-smoke.js` faz login uma vez e sobe a carga de 5 para 10 usuários virtuais por cerca de 80 segundos, com limites de 1% de falhas e p95 abaixo de 800 ms. É um teste de fumaça manual contra o ambiente publicado, **não roda na esteira**, porque a VM tem 1 vCPU e o login com bcrypt consome CPU.

`loadtest/k6-carga.js` mede carga baixa, média e alta: 100 requisições com 5 usuários, 1.000 com 20 e 10.000 com 100, só leituras, alternando entre perfil, setores, animais, censo, insumos e alertas. O roteiro, os resultados e a análise completa estão em [`loadtest/README.md`](https://github.com/ifpebj-ti/gestao-uep-animais/blob/main/loadtest/README.md).

Resultado de 07/12/2026, com o limite padrão da época, de 600 requisições por IP por minuto (desde 17/12/2026 o padrão é 3000):

| Cenário | Vazão | Falhas | p95 |
|---|---|---|---|
| Baixa | 8,8 req/s | 0% | 1.231 ms |
| Média | 38,4 req/s | 47% (429, limite por IP) | 1.095 ms |
| Alta | 47,9 req/s | 76% (429, limite por IP) | 7.405 ms |

- **Nenhum erro 5xx:** a API fica lenta, mas não cai.
- **O primeiro a barrar a carga é o limite por IP** (429), de propósito.
- **O gargalo é a CPU da VM:** a E2.1.Micro só garante 1/8 de OCPU, e sob carga a Oracle retém a CPU (*steal* de 25% no painel do Grafana). A vazão para em ~48 requisições por segundo, todas as rotas têm o mesmo tempo, e no cenário alto até o agente de monitoramento parou de coletar.
- **Principal sugestão:** trocar a VM por uma Ampere A1 do plano gratuito (até 4 OCPUs e 24 GB). As demais sugestões estão no `loadtest/README.md`.

## 5. Fluxo na esteira

```mermaid
flowchart LR
    PR["Pull Request"] --> L["lint"]
    PR --> S["SAST (Semgrep)"]
    PR --> CQ["CodeQL"]
    L --> B["build"]
    B --> T["testes unitários<br/>backend + dados"]
    B --> TF["testes do frontend<br/>Playwright"]
    T --> M["migrações x2<br/>+ integração<br/>+ cobertura"]
    M --> D["imagens Docker"]
    PR --> SEC["Security:<br/>auditoria, Gitleaks, ZAP"]
    D --> OK["revisão e merge"]
    TF --> OK
    SEC --> OK
    CQ --> OK
```

- Falhou lint, build, qualquer teste ou o mínimo de cobertura: o PR não pode ser integrado.
- A branch `main` é protegida: o merge exige PR aprovado por outra pessoa da equipe.
- O CD só publica imagens depois de passar pelo Trivy.
- O CI roda com permissões mínimas: o `GITHUB_TOKEN` só lê o código, e cada job que precisa de mais declara no próprio bloco.

## 6. Como rodar localmente

```bash
# Backend: testes unitários (sem banco)
cd backend && npm install && npm test

# Backend: unitários + integração + cobertura (precisa do Postgres do docker compose)
cd backend && DB_HOST=localhost npm run test:coverage

# Serviço de dados
cd data && pip install -r requirements-dev.txt && pytest test/ --cov=scripts --cov-fail-under=90

# Frontend
cd frontend && npm install && npx playwright install chromium
npm run test:coverage        # relatório em frontend/coverage/index.html
```

Detalhes de como escrever um teste novo de interface estão em `frontend/tests/README.md`.

## 7. Limites conhecidos e próximos passos

- Os testes de interface usam dados simulados, então não provam que o backend real responde do jeito esperado. Essa garantia vem dos testes de integração do backend. Um teste de ponta a ponta com o sistema inteiro no `docker compose` é o próximo passo natural.
- O serviço de dados só tem a rota de saúde, e os 3 testes cobrem isso. Rota nova só entra com testes de sucesso, de erro de entrada e de banco indisponível (ADR 0019).
- O teste de carga não roda na esteira. Rodá-lo em horário agendado contra um ambiente de homologação evitaria sobrecarregar a VM de produção.
- A meta do frontend é a mesma do backend (90%) desde 15/12/2026, conferida em statements: o "lines" do monocart conta também linhas como `}` e `} else {` e fica abaixo do "Lines" do resumo. A coleta de cobertura é somada antes de cada `page.reload()` e `page.goto()`; antes disso, o que rodava antes de um F5 ficava de fora da conta. Os branches (cerca de 74%) são o ponto mais fraco: muitos são caminhos de erro de rede.
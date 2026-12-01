<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Estratégia de Testes</h1>
<p>Esta página descreve como o SISGEP é testado: o que cada camada cobre, quais ferramentas são usadas, quais metas de cobertura existem e o que a esteira de CI faz quando algo falha. O desenho geral do sistema está em <a href="https://claude.ai/chat/Arquitetura-de-Software">Arquitetura de Software</a>.</p>
<h2>1. Princípios</h2>
<ul>
<li><strong>Tudo que importa roda na esteira.</strong> Um teste que só funciona na máquina de quem o escreveu não conta. Nenhum PR entra na <code>main</code> com a esteira vermelha.</li>
<li><strong>Cada camada tem o teste mais barato que consegue provar o comportamento.</strong> Regras de negócio em testes unitários, rotas contra um banco de verdade em integração, telas em um navegador de verdade.</li>
<li><strong>Metas de cobertura são piso, não objetivo.</strong> Se a cobertura cair abaixo do mínimo, a esteira falha; passar do mínimo não dispensa pensar nos casos de borda.</li>
<li><strong>Segurança também é teste.</strong> Análise estática, de dependências, de segredos e de execução rodam na mesma esteira.</li>
</ul>
<h2>2. Pirâmide de testes</h2>

Nível | Camada | Ferramenta | Quantidade | O que prova
-- | -- | -- | -- | --
Unitário | Backend (Node.js) | node --test | 103 testes em 21 arquivos | Validadores, políticas de permissão (RBAC), JWT, algoritmo de compras, alertas de estoque, geração de documentos, tratamento de erros
Integração | Backend + PostgreSQL | node --test com banco real | 26 testes em 6 suítes | Rotas HTTP de ponta a ponta: autenticação, UEPs e animais, estoque e compras, relatórios e documentos, atividades, redefinição de senha
Unitário | Serviço de dados (Python) | pytest + pytest-cov | 1 teste | Rotina de processamento tabular
Interface (E2E) | Frontend | Playwright + Chromium | 38 testes em 4 arquivos | Login, sessão, calendário, animais, insumos, equipe, recuperação de senha, layout no celular
Acessibilidade | Frontend | axe-core (dentro do Playwright) | incluído nos 38 | Regras WCAG 2.1 A/AA nas telas principais
Carga (fumaça) | API em produção | k6 | 1 roteiro | Latência p95 abaixo de 800 ms e menos de 1% de falhas com até 10 usuários


<h3>4.5 Carga</h3>
<p><code>loadtest/k6-smoke.js</code> faz login uma vez e sobe a carga de 5 para 10 usuários virtuais por cerca de 80 segundos, com limites de 1% de falhas e p95 abaixo de 800 ms. É um teste de fumaça manual contra o ambiente publicado, <strong>não roda na esteira</strong>, porque a VM tem 1 vCPU e o login com bcrypt consome CPU.</p>
<h2>5. Fluxo na esteira</h2>
<pre><code class="language-mermaid">flowchart LR
    PR["Pull Request"] --&gt; L["lint"]
    PR --&gt; S["SAST (Semgrep)"]
    L --&gt; B["build"]
    B --&gt; T["testes unitários&lt;br/&gt;backend + dados"]
    B --&gt; TF["testes do frontend&lt;br/&gt;Playwright"]
    T --&gt; M["migrações x2&lt;br/&gt;+ integração&lt;br/&gt;+ cobertura"]
    M --&gt; D["imagens Docker"]
    PR --&gt; SEC["Security:&lt;br/&gt;auditoria, Gitleaks, ZAP"]
    D --&gt; OK["revisão e merge"]
    TF --&gt; OK
    SEC --&gt; OK
</code></pre>
<ul>
<li>Falhou lint, build, qualquer teste ou o mínimo de cobertura: o PR não pode ser integrado.</li>
<li>A branch <code>main</code> é protegida: o merge exige PR aprovado por outra pessoa da equipe.</li>
<li>O CD só publica imagens depois de passar pelo Trivy.</li>
</ul>
<h2>6. Como rodar localmente</h2>
<pre><code class="language-bash"># Backend: testes unitários (sem banco)
cd backend &amp;&amp; npm install &amp;&amp; npm test

# Backend: unitários + integração + cobertura (precisa do Postgres do docker compose)
cd backend &amp;&amp; DB_HOST=localhost npm run test:coverage

# Serviço de dados
cd data &amp;&amp; pip install -r requirements-dev.txt &amp;&amp; pytest test/ --cov=scripts

# Frontend
cd frontend &amp;&amp; npm install &amp;&amp; npx playwright install chromium
npm run test:coverage        # relatório em frontend/coverage/index.html
</code></pre>
<p>Detalhes de como escrever um teste novo de interface estão em <code>frontend/tests/README.md</code>.</p>
<h2>7. Limites conhecidos e próximos passos</h2>
<ul>
<li>Os testes de interface usam dados simulados, então não provam que o backend real responde do jeito esperado. Essa garantia vem dos testes de integração do backend. Um teste de ponta a ponta com o sistema inteiro no <code>docker compose</code> é o próximo passo natural.</li>
<li>O serviço de dados tem apenas 1 teste; ampliar os casos é prioridade se ele ganhar mais responsabilidades (ver ADR 0003).</li>
<li>O teste de carga não roda na esteira. Rodá-lo em horário agendado contra um ambiente de homologação evitaria sobrecarregar a VM de produção.</li>
<li>A meta do frontend (55%) está abaixo da do backend (70%). Subir gradualmente conforme novos fluxos ganharem teste.</li>
</ul></body></html><!--EndFragment-->
</body>
</html># Estratégia de Testes

Esta página descreve como o SISGEP é testado: o que cada camada cobre, quais ferramentas são usadas, quais metas de cobertura existem e o que a esteira de CI faz quando algo falha. O desenho geral do sistema está em [[Arquitetura de Software](https://claude.ai/chat/Arquitetura-de-Software)](Arquitetura-de-Software).

## 1. Princípios

- **Tudo que importa roda na esteira.** Um teste que só funciona na máquina de quem o escreveu não conta. Nenhum PR entra na `main` com a esteira vermelha.
- **Cada camada tem o teste mais barato que consegue provar o comportamento.** Regras de negócio em testes unitários, rotas contra um banco de verdade em integração, telas em um navegador de verdade.
- **Metas de cobertura são piso, não objetivo.** Se a cobertura cair abaixo do mínimo, a esteira falha; passar do mínimo não dispensa pensar nos casos de borda.
- **Segurança também é teste.** Análise estática, de dependências, de segredos e de execução rodam na mesma esteira.

## 2. Pirâmide de testes

| Nível | Camada | Ferramenta | Quantidade | O que prova |
|---|---|---|---|---|
| Unitário | Backend (Node.js) | `node --test` | 103 testes em 21 arquivos | Validadores, políticas de permissão (RBAC), JWT, algoritmo de compras, alertas de estoque, geração de documentos, tratamento de erros |
| Integração | Backend + PostgreSQL | `node --test` com banco real | 26 testes em 6 suítes | Rotas HTTP de ponta a ponta: autenticação, UEPs e animais, estoque e compras, relatórios e documentos, atividades, redefinição de senha |
| Unitário | Serviço de dados (Python) | `pytest` + `pytest-cov` | 1 teste | Rotina de processamento tabular |
| Interface (E2E) | Frontend | Playwright + Chromium | 38 testes em 4 arquivos | Login, sessão, calendário, animais, insumos, equipe, recuperação de senha, layout no celular |
| Acessibilidade | Frontend | axe-core (dentro do Playwright) | incluído nos 38 | Regras WCAG 2.1 A/AA nas telas principais |
| Carga (fumaça) | API em produção | k6 | 1 roteiro | Latência p95 abaixo de 800 ms e menos de 1% de falhas com até 10 usuários |

## 3. Metas de cobertura

| Componente | Mínimo exigido | Medido | Onde é verificado |
|---|---|---|---|
| Backend | 70% de linhas, instruções e funções; 60% de branches | acima de 97% de instruções na última medição | `backend/.c8rc.json`, job `migrate` |
| Serviço de dados | 70% | 77,78% na última medição | `--cov-fail-under=70`, job `test` |
| Frontend (`js/script.js`) | 55% de linhas | cerca de 63% | job `test-frontend` |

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

Os testes de celular usam o mesmo código com a janela em 375 px e conferem, por exemplo, que a página não passa da largura da tela e que os botões têm tamanho de toque suficiente.

### 4.4 Segurança

| Verificação | Ferramenta | Quando roda | Falha a esteira? |
|---|---|---|---|
| Análise estática (SAST) | Semgrep, regras de JavaScript, Python e segredos, em `backend/src` e `data/scripts` | PRs e `main` (`ci.yml`) | Sim, para achados de severidade ERROR |
| Dependências vulneráveis | `npm audit` (backend e frontend, só produção), `pip-audit`, `dependency-review-action` | PRs, `main` e toda segunda-feira (`security.yml`) | Sim, a partir de severidade alta |
| Segredos no histórico | Gitleaks, sobre todo o histórico do Git | `security.yml` | Sim, se achar segredo; relatório publicado como artefato |
| Teste dinâmico (DAST) | OWASP ZAP baseline, passivo, no frontend e na API, com o sistema no `docker compose` | `security.yml` | Não: só gera relatório, publicado como artefato `zap-report` |
| Vulnerabilidades na imagem | Trivy: CRITICAL e HIGH com correção disponível | `cd.yml`, antes de publicar | Sim |

### 4.5 Carga

`loadtest/k6-smoke.js` faz login uma vez e sobe a carga de 5 para 10 usuários virtuais por cerca de 80 segundos, com limites de 1% de falhas e p95 abaixo de 800 ms. É um teste de fumaça manual contra o ambiente publicado, **não roda na esteira**, porque a VM tem 1 vCPU e o login com bcrypt consome CPU.

## 5. Fluxo na esteira

```mermaid
flowchart LR
    PR["Pull Request"] --> L["lint"]
    PR --> S["SAST (Semgrep)"]
    L --> B["build"]
    B --> T["testes unitários<br/>backend + dados"]
    B --> TF["testes do frontend<br/>Playwright"]
    T --> M["migrações x2<br/>+ integração<br/>+ cobertura"]
    M --> D["imagens Docker"]
    PR --> SEC["Security:<br/>auditoria, Gitleaks, ZAP"]
    D --> OK["revisão e merge"]
    TF --> OK
    SEC --> OK
```

- Falhou lint, build, qualquer teste ou o mínimo de cobertura: o PR não pode ser integrado.
- A branch `main` é protegida: o merge exige PR aprovado por outra pessoa da equipe.
- O CD só publica imagens depois de passar pelo Trivy.

## 6. Como rodar localmente

```bash
# Backend: testes unitários (sem banco)
cd backend && npm install && npm test

# Backend: unitários + integração + cobertura (precisa do Postgres do docker compose)
cd backend && DB_HOST=localhost npm run test:coverage

# Serviço de dados
cd data && pip install -r requirements-dev.txt && pytest test/ --cov=scripts

# Frontend
cd frontend && npm install && npx playwright install chromium
npm run test:coverage        # relatório em frontend/coverage/index.html
```

Detalhes de como escrever um teste novo de interface estão em `frontend/tests/README.md`.

## 7. Limites conhecidos e próximos passos

- Os testes de interface usam dados simulados, então não provam que o backend real responde do jeito esperado. Essa garantia vem dos testes de integração do backend. Um teste de ponta a ponta com o sistema inteiro no `docker compose` é o próximo passo natural.
- O serviço de dados tem apenas 1 teste; ampliar os casos é prioridade se ele ganhar mais responsabilidades (ver ADR 0003).
- O teste de carga não roda na esteira. Rodá-lo em horário agendado contra um ambiente de homologação evitaria sobrecarregar a VM de produção.
- A meta do frontend (55%) está abaixo da do backend (70%). Subir gradualmente conforme novos fluxos ganharem teste.
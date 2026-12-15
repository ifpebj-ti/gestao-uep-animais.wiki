# Arquitetura de Software

Esta página descreve como o SISGEP (Sistema de Gestão Pecuária) é organizado: componentes, módulos, fluxo de dados e como o código chega à produção. Para o modelo do banco, veja [Arquitetura de Dados (MER)](Arquitetura-de-Dados-(MER)). As decisões e seus motivos estão nos [ADRs](https://github.com/ifpebj-ti/gestao-uep-animais/tree/main/docs/adr).

## 1. Visão geral

```mermaid
flowchart LR
    U([Usuário<br/>navegador])
    G([Google OAuth<br/>contas institucionais IFPE])
    CF["Cloudflare<br/>DNS, proxy e anti-DDoS"]
    GC([Grafana Cloud<br/>métricas, logs e traces])

    subgraph VM["VM Oracle · Docker Compose"]
        C["Caddy<br/>HTTPS Let's Encrypt<br/>proxy reverso"]
        F["Frontend<br/>Nginx + HTML/CSS/JS"]
        B["Backend<br/>Node.js 25 + Express<br/>JWT em cookie HttpOnly + RBAC"]
        D["Serviço de dados<br/>Python 3.12 + Flask<br/>só /health"]
        DB[("PostgreSQL 16")]
        P["Portainer CE<br/>gerenciamento"]
        A["Grafana Alloy<br/>agente"]
    end

    U -->|"HTTPS<br/>APP_DOMAIN, api. e painel."| CF
    CF -->|"portas 80 e 443<br/>só faixas da Cloudflare"| C
    C -->|páginas estáticas| F
    C -->|API REST| B
    C -->|painel.APP_DOMAIN| P
    B -->|SQL| DB
    B -->|valida login| G
    B -.->|traces OTLP| A
    A -->|envia| GC
```

O navegador carrega as telas pelo domínio principal e chama a API pelo subdomínio `api.`, ambos atendidos pelo mesmo Caddy. Em produção, todo acesso passa antes pela Cloudflare (ADR 0016), e as portas 80 e 443 da VM só aceitam as faixas de IP dela. O serviço de dados não é exposto pelo proxy e só responde `GET /health` (ADR 0019). O agente Alloy lê as métricas e os logs dos contêineres e recebe os traces da API (ADR 0017).

## 2. Stack

| Camada | Tecnologia | Por quê |
|---|---|---|
| Frontend | HTML, CSS e JavaScript puro, servido pelo Nginx | Sem build: simples de manter e de auditar |
| Backend | Node.js 25, Express | API REST com JWT em cookie HttpOnly e controle de acesso por perfil (ADRs 0001 e 0010) |
| Dados | Python 3.12, Flask | Só a rota de saúde; o escopo e o que uma rota nova precisa estão no ADR 0019 |
| Banco | PostgreSQL 16 | Relacional, volume persistente (ADR 0002) |
| Proxy | Caddy, atrás da Cloudflare | HTTPS automático e CSP das páginas (ADRs 0004, 0011 e 0016) |
| Empacotamento | Docker e Docker Compose | Mesmo ambiente em desenvolvimento e produção |
| Imagens | GitHub Container Registry (GHCR) | Publicadas pela esteira de CD, com SBOM e attestation assinada |
| Operação | Grafana Cloud (Alloy), Portainer CE, backup com age no Object Storage | Observabilidade, gerenciamento e recuperação (ADRs 0014, 0017 e 0018) |

## 3. Módulos

### Backend (`backend/src/modules`)

| Módulo | Responsabilidade |
|---|---|
| `auth` | Login por e-mail e senha e por Google, limite de tentativas, recuperação de senha por e-mail; emissão do JWT no cookie de sessão |
| `users` | Cadastro, edição, perfil (aluno, técnico, estagiário, professor, diretoria) e acesso por setor |
| `ueps` | Setores (UEPs), com exclusão lógica e restauração, e o isolamento das rotas por setor (`/ueps/:uepId/...`) |
| `animais` | Cadastro, edição, exclusão, censo e busca do rebanho |
| `estoque` | Insumos, movimentações de entrada e saída, saldo e alertas |
| `compras` | Registro de compras ligadas ao estoque |
| `atividades` | Calendário de vacinas, vermífugos, gestações e aulas de manejo |
| `documentos` | Notas fiscais e PDFs enviados pelos professores, consultados pela diretoria |
| `relatorios` | Relatórios consolidados em PDF e união de PDFs (Diretoria) |
| `auditoria` | Trilha somente inserção de logins e escritas, consultada pela Diretoria em `GET /api/auditoria`; nas ações críticas, gravada na mesma transação (ADRs 0007 e 0020) |

Cada módulo segue a mesma divisão: `routes` (URLs e permissões), `controller` (entrada e saída HTTP), `service` (regras de negócio) e acesso ao banco. Os middlewares compartilhados (`rbac`, `errorHandler`) ficam em `backend/src/middlewares`.

### Frontend (`frontend/src`)

| Parte | Responsabilidade |
|---|---|
| `index.html` | Telas (login, cadastro, recuperação de senha, seleção de setor e as abas do app) e janelas |
| `css/style.css` | Estilos, incluindo o layout para celular |
| `js/script.js` | Estado da sessão, chamadas à API (`apiFetch` envia o cookie de sessão com `credentials: 'include'`), rotas por hash (`#/painel`, `#/estoque`...), regras de exibição por perfil, janelas de confirmação |
| `js/config.js` | Gerado no container a partir de variáveis de ambiente (`API_BASE`, `GOOGLE_CLIENT_ID`); não vai para o Git |

Navegação: cada tela e cada aba tem uma rota na URL (`#/entrar`, `#/setores`, `#/painel`, `#/estoque`...). O botão Voltar do navegador percorre essas rotas e o F5 mantém a sessão, o setor e a aba.

## 4. Fluxo de dados

```mermaid
sequenceDiagram
    participant U as Navegador
    participant B as Backend
    participant DB as PostgreSQL
    U->>B: POST /api/auth/login (e-mail e senha)
    B->>DB: busca o usuário
    B-->>U: dados do usuário + Set-Cookie (JWT, HttpOnly)
    Note over U: o JavaScript não lê o token
    U->>B: GET /api/ueps/:id/animais (cookie de sessão)
    B->>B: valida o JWT, a versão da sessão, o perfil e o acesso ao setor
    B->>DB: consulta filtrada pela UEP
    B-->>U: JSON
    Note over U: token vencido (401) leva ao login
```

Regras principais:

- Toda rota (exceto login e recuperação de senha) exige JWT válido. O autocadastro público foi desligado (ADR 0009).
- Com metade da validade vencida, a API devolve um cookie novo; a sessão dura até 12 h desde o login (ADR 0012).
- **Perfis de escrita:** professor, técnico e administrador criam, editam e excluem. Aluno e estagiário só consultam. A diretoria consulta documentos e relatórios.
- Cada usuário só enxerga as UEPs às quais tem acesso, e as rotas de dentro de um setor passam sempre por `/ueps/:uepId`.
- O frontend esconde o que o perfil não pode usar, mas quem decide é o backend.

## 5. Entrega (CI/CD e segurança)

```mermaid
flowchart LR
    DEV([Dev]) -->|Pull Request| GH[GitHub]
    GH --> CI["ci.yml<br/>lint · SAST Semgrep · testes<br/>frontend · migrações · imagens (PR)"]
    GH --> SEC["security.yml<br/>SCA · Gitleaks · ZAP"]
    GH --> CQ["CodeQL<br/>configuração padrão do GitHub"]
    GH -->|merge na main| CD["cd.yml<br/>Trivy · publicação · release"]
    CD -->|imagens amd64 e arm64| GHCR[(GHCR)]
    GHCR -->|docker compose pull| VM[VM Oracle]
```

Mais detalhes no [Guia de Execução, Configuração, Deploy e Operação](Guia-de-Execução,-Configuração,-Deploy-e-Operação) e no [Guia de Segurança e Privacidade](Guia-de-Segurança-e-Privacidade).

## 6. Decisões de arquitetura

| ADR | Decisão |
|---|---|
| 0001 | Autenticação stateless com JWT e conferência da conta a cada requisição |
| 0002 | PostgreSQL 16 como banco único, com migrations SQL próprias |
| 0003 | Serviço de dados separado em Python/Flask (escopo revisado pelo 0019) |
| 0004 | Deploy em VM da Oracle Cloud com Docker Compose e Caddy |
| 0005 | Observabilidade por logs em stdout e healthchecks (ampliada pelo 0017) |
| 0006 | Sessão revogável e proteção do login |
| 0007 | Trilha de auditoria somente inserção |
| 0008 | Exclusão lógica de UEP com confirmação no backend |
| 0009 | Entrada de contas sem autocadastro e registro de atividades pela equipe |
| 0010 | Sessão em cookie HttpOnly |
| 0011 | CSP estrita nos estilos e botão do Google isolado |
| 0012 | Sessão curta renovada pelo uso |
| 0013 | Contas da Diretoria geridas pelo servidor |
| 0014 | Backup criptografado fora da VM |
| 0015 | PDFs com conteúdo ativo recusados no envio |
| 0016 | Cloudflare na frente da VM |
| 0017 | Observabilidade com Grafana Cloud |
| 0018 | Portainer para gerenciar os contêineres |
| 0019 | Escopo do serviço de dados: só saúde, com cobertura que diz o que mede |
| 0020 | Auditoria na mesma transação das ações críticas e migração que recusa senha padrão |
| 0021 | Contas são desativadas, nunca apagadas |

Os textos completos estão em [`docs/adr`](https://github.com/ifpebj-ti/gestao-uep-animais/tree/main/docs/adr).

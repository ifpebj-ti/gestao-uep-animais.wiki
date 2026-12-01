# Arquitetura de Software

Esta página descreve como o SISGEP (Sistema de Gestão Pecuária) é organizado: componentes, módulos, fluxo de dados e como o código chega à produção. Para o modelo do banco, veja [Arquitetura de Dados (MER)](Arquitetura-de-Dados-(MER)). As decisões e seus motivos estão nos [ADRs](https://github.com/ifpebj-ti/gestao-uep-animais/tree/main/docs/adr).

## 1. Visão geral

```mermaid
flowchart LR
    U([Usuário<br/>navegador])
    G([Google OAuth<br/>contas institucionais IFPE])

    subgraph VM["VM Oracle · Docker Compose"]
        C["Caddy<br/>HTTPS Let's Encrypt<br/>proxy reverso"]
        F["Frontend<br/>Nginx + HTML/CSS/JS"]
        B["Backend<br/>Node.js 20 + Express<br/>JWT + RBAC"]
        D["Serviço de dados<br/>Python 3.12 + Flask"]
        DB[("PostgreSQL 16")]
    end

    U -->|"HTTPS<br/>APP_DOMAIN"| C
    U -->|"HTTPS<br/>api.APP_DOMAIN"| C
    C -->|páginas estáticas| F
    C -->|API REST| B
    B -->|SQL| DB
    B -->|valida login| G
    D -.->|relatórios, em evolução| DB
```

O navegador carrega as telas pelo domínio principal e chama a API pelo subdomínio `api.`, ambos atendidos pelo mesmo Caddy. O serviço de dados não é exposto pelo proxy.

## 2. Stack

| Camada | Tecnologia | Por quê |
|---|---|---|
| Frontend | HTML, CSS e JavaScript puro, servido pelo Nginx | Sem build: simples de manter e de auditar |
| Backend | Node.js 20, Express | API REST com JWT e controle de acesso por perfil |
| Dados | Python 3.12, Flask | Relatórios e processamento (ADR 0003) |
| Banco | PostgreSQL 16 | Relacional, volume persistente (ADR 0002) |
| Proxy | Caddy | HTTPS automático (ADR 0004) |
| Empacotamento | Docker e Docker Compose | Mesmo ambiente em desenvolvimento e produção |
| Imagens | GitHub Container Registry (GHCR) | Publicadas pela esteira de CD |

## 3. Módulos

### Backend (`backend/src/modules`)

| Módulo | Responsabilidade |
|---|---|
| `auth` | Login por e-mail e senha e por Google; emissão do JWT |
| `users` | Cadastro, edição, perfil (aluno, técnico, estagiário, professor, diretoria) e acesso por setor |
| `ueps` | Setores (UEPs) e o isolamento das rotas por setor (`/ueps/:uepId/...`) |
| `animais` | Cadastro, edição, exclusão, censo e busca do rebanho |
| `estoque` | Insumos, movimentações de entrada e saída, saldo e alertas |
| `compras` | Registro de compras ligadas ao estoque |
| `atividades` | Calendário de vacinas, vermífugos, gestações e aulas de manejo |
| `documentos` | Notas fiscais e PDFs enviados pelos professores, consultados pela diretoria |
| `relatorios` | Relatórios consolidados |

Cada módulo segue a mesma divisão: `routes` (URLs e permissões), `controller` (entrada e saída HTTP), `service` (regras de negócio) e acesso ao banco. Os middlewares compartilhados (`rbac`, `errorHandler`) ficam em `backend/src/middlewares`.

### Frontend (`frontend/src`)

| Parte | Responsabilidade |
|---|---|
| `index.html` | Telas (login, cadastro, recuperação de senha, seleção de setor e as abas do app) e janelas |
| `css/style.css` | Estilos, incluindo o layout para celular |
| `js/script.js` | Estado da sessão, chamadas à API (`apiFetch` com JWT), rotas por hash (`#/painel`, `#/estoque`...), regras de exibição por perfil, janelas de confirmação |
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
    B-->>U: JWT + dados do usuário
    Note over U: guarda o token no localStorage
    U->>B: GET /api/ueps/:id/animais (Authorization: Bearer JWT)
    B->>B: valida o JWT, o perfil e o acesso ao setor
    B->>DB: consulta filtrada pela UEP
    B-->>U: JSON
    Note over U: token vencido (401) leva ao login
```

Regras principais:

- Toda rota (exceto login, cadastro e recuperação de senha) exige JWT válido.
- **Perfis de escrita:** professor, técnico e administrador criam, editam e excluem. Aluno e estagiário só consultam. A diretoria consulta documentos e relatórios.
- Cada usuário só enxerga as UEPs às quais tem acesso, e as rotas de dentro de um setor passam sempre por `/ueps/:uepId`.
- O frontend esconde o que o perfil não pode usar, mas quem decide é o backend.

## 5. Entrega (CI/CD e segurança)

```mermaid
flowchart LR
    DEV([Dev]) -->|Pull Request| GH[GitHub]
    GH --> CI["ci.yml<br/>lint · SAST Semgrep · testes<br/>migrações · imagens (PR)"]
    GH --> SEC["security.yml<br/>SCA · Gitleaks · ZAP"]
    GH -->|merge na main| CD["cd.yml<br/>Trivy · publicação · release"]
    CD -->|imagens amd64 e arm64| GHCR[(GHCR)]
    GHCR -->|docker compose pull| VM[VM Oracle]
```

Mais detalhes no [Guia de Execução, Configuração, Deploy e Operação](Guia-de-Execução,-Configuração,-Deploy-e-Operação) e no [Guia de Segurança e Privacidade](Guia-de-Segurança-e-Privacidade).

## 6. Decisões de arquitetura

| ADR | Decisão |
|---|---|
| 0001 | Autenticação com JWT |
| 0002 | PostgreSQL como banco |
| 0003 | Serviço de dados em Flask |
| 0004 | Deploy em VM Oracle com Caddy |
| 0005 | Observabilidade |

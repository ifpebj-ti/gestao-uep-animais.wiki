# Guia de Execução, Configuração, Deploy e Operação

**Projeto:** Gestão da UEP – Agropecuária (Animais) · IFPE Campus Belo Jardim

Este guia descreve como executar, configurar, implantar e operar o sistema com **Docker** e **Docker Compose**.

---

## 1. Visão geral

| Serviço | Tecnologia | Porta no container | Porta no host | Imagem no GHCR |
|---|---|---|---|---|
| `frontend` | HTML/CSS/JS servido por Nginx | 80 | `8080` | `ghcr.io/ifpebj-ti/gestao-uep-animais/frontend` |
| `backend` | Node.js 25 (Express) | 3000 | `3000` | `ghcr.io/ifpebj-ti/gestao-uep-animais/backend` |
| `data` | Python 3.12 (Flask) | 5000 | `5000` | `ghcr.io/ifpebj-ti/gestao-uep-animais/data` |
| `db` | PostgreSQL 16 (Alpine) | 5432 | `5432` | imagem oficial `postgres:16-alpine` |

```
 Navegador
   │
   ├─► frontend :8080
   └─► backend  :3000 ──► db :5432
        data    :5000
```

---

## 2. Pré-requisitos

### Ambiente local
- [Docker](https://www.docker.com/products/docker-desktop) com Compose v2 (`docker compose version`).
- Git.
- Windows: WSL2 habilitado e **Docker Desktop aberto** antes de rodar qualquer comando `docker`.
- Opcional, só para rodar lint e testes fora do Docker: Node.js 22 ou mais novo (o CI usa o 22; as imagens, o 25) e Python 3.12.

### Produção (VM em nuvem)

---

## 3. Estrutura do repositório

```
gestao-uep-animais/
├── backend/
│   ├── Dockerfile                  # roda as migrações e depois inicia a API
│   ├── .env.example                # JWT e contas semente
│   ├── src/db/migrations/          # 001..007 (.sql)
│   └── scripts/smoke.js            # smoke test de integração
├── frontend/
│   ├── Dockerfile
│   ├── docker-entrypoint.d/        # gera js/config.js com API_URL e GOOGLE_CLIENT_ID
│   └── .env.example
├── data/
│   └── Dockerfile
├── docker-compose.yml
└── .env.example                    # variáveis globais
```

---

## 4. Variáveis de ambiente

### 4.1 Variáveis necessárias

| Variável | Serviço | Descrição | Padrão |
|---|---|---|---|
| `DB_HOST` | backend | Host do PostgreSQL | `db` |
| `DB_PORT` | backend | Porta do PostgreSQL | `5432` |
| `DB_NAME` | backend, db | Nome do banco | `gestao_uep` |
| `DB_USER` | backend, db | Usuário do banco | `postgres` |
| `DB_PASSWORD` | backend, db | Senha do banco | `changeme` |
| `BACKEND_PORT` | backend | Porta da API | `3000` |
| `FRONTEND_PORT` | frontend | Porta publicada no host | `8080` |
| `API_URL` | frontend | URL da API **vista pelo navegador** | `http://localhost:3000` |
| `GOOGLE_CLIENT_ID` | frontend, backend | Client ID do login com Google (sem Client Secret). Vazio desabilita o botão; e-mail/senha continua funcionando | vazio |
| `DATA_SERVICE_PORT` | data | Porta do serviço de dados | `5000` |
| `JWT_SECRET` | backend | Segredo de assinatura dos tokens JWT | `troque-este-segredo-em-producao` |
| `JWT_EXPIRES_IN` | backend | Validade do token; com metade vencida, a API manda um novo (ADR 0012) | `2h` |
| `SESSAO_MAXIMA_HORAS` | backend | Teto da sessão desde o login, mesmo com renovação | `12` |
| `CORS_ORIGINS` | backend | Origens do frontend aceitas pela API, separadas por vírgula (obrigatória em produção) | `http://localhost:8080` |
| `TRUST_PROXY` | backend | Quantos proxies há na frente da API, para ler o IP real no limite de tentativas | `1` em produção |
| `LOGIN_MAX_FALHAS_CONTA` / `LOGIN_MAX_FALHAS_IP` | backend | Falhas de login em 15 min que bloqueiam a conta / o IP (o do IP é folgado porque a turma sai pelo mesmo IP do campus) | `5` / `200` |
| `LIMITE_GLOBAL_MAXIMO` | backend | Requisições por IP por minuto, acima do que a VM atende para a sala inteira caber (só se muda para o teste de carga) | `3000` |
| `LOG_ACESSO` | backend | `essencial`: o log de acesso só registra erros e escritas; `tudo`: registra toda requisição, para investigar um problema (mude no `.env` e rode `docker compose up -d backend`) | `essencial` em produção, `tudo` fora dela |
| `EXPORTACOES_POR_MINUTO`, `UPLOADS_POR_HORA`, `DOCUMENTOS_COTA_MB` | backend | Relatórios por minuto, envios de PDF por hora e cota de documentos por conta | `10`, `30`, `200` |
| `APP_URL` | backend | Endereço do site, usado no link de recuperação de senha | vazio |
| `SMTP_HOST`, `SMTP_PORT`, `SMTP_SECURE`, `SMTP_USER`, `SMTP_PASS`, `MAIL_FROM` | backend | Envio de e-mail (recuperação de senha e avisos à Diretoria). Sem eles, "Esqueci minha senha" responde 503 | vazio (porta `587`) |
| `SEED_DEMO_USERS` | backend | `false` pula a criação das contas de demonstração | `true` |
| `SEED_<PERFIL>_EMAIL` / `SEED_<PERFIL>_PASSWORD` | backend | E-mail e senha da conta semente de cada perfil (`ADMIN`, `PROFESSOR`, `TECNICO`, `ESTAGIARIO`, `ALUNO`) | ver seção 8 |
| `NODE_ENV` | backend | `production` liga o cookie `Secure` com prefixo `__Host-`, o HSTS, as conferências de segredo e de senha padrão, e o log HTTP no formato `combined` | não definido |
| `APP_DOMAIN` | caddy | Domínio do site; a API fica em `api.` e o Portainer em `painel.` | — |
| `COMPOSE_FILE` | compose | Arquivos do compose usados na VM (produção, proxy e, se ligados, observabilidade e gerenciamento) | `docker-compose.prod.yml:docker-compose.proxy.yml` |
| `BACKUP_REMOTO` | `scripts/backup-db.sh` | Remoto do rclone para a cópia criptografada no Object Storage (ADR 0014) | vazio (só backup local) |
| `GRAFANA_CLOUD_OTLP_ENDPOINT`, `GRAFANA_CLOUD_INSTANCE_ID`, `GRAFANA_CLOUD_API_TOKEN` | alloy | Destino e credenciais do Grafana Cloud (ADR 0017); ficam só no `.env` da VM | vazio |

### 4.2 Como configurar

**Desenvolvimento.** Os valores padrão já funcionam; não é preciso criar nada para subir. Para customizar portas ou banco:

```bash
cp .env.example .env      # o Compose lê o .env da raiz automaticamente
```

Configuração exclusiva de cada serviço (`JWT_SECRET`, contas semente, `API_URL`) fica em `backend/.env.example` e `frontend/.env.example`.

> Hoje o `docker-compose.yml` lê esses arquivos diretamente (`env_file`). Como são versionados, **nunca coloque segredos reais neles**.

**Produção.**

---

## 5. Executando o ambiente local

```bash
git clone https://github.com/ifpebj-ti/gestao-uep-animais.git
cd gestao-uep-animais
docker compose up --build
```

Na primeira subida o backend aplica as migrações e cria as contas de demonstração automaticamente. Quando aparecer `Backend rodando na porta 3000`, os serviços estão disponíveis:

| Serviço | URL |
|---|---|
| Frontend | http://localhost:8080 |
| API | http://localhost:3000/api |
| Health do backend | http://localhost:3000/health |
| Health do serviço de dados | http://localhost:5000/health |

Comandos úteis:

```bash
docker compose up --build -d     # sobe em segundo plano
docker compose down              # para e remove os containers (mantém o banco)
docker compose down -v           # ⚠ também apaga o volume do banco (reset completo)
```

**Verificações locais antes de abrir PR** (as mesmas do pipeline):

```bash
cd backend  && npm install && npx eslint src && npm test
cd data     && pip install -r requirements-dev.txt && flake8 scripts/ --max-line-length=100 && pytest test/
cd frontend && npm install && npm run lint:html && npm run lint:css
```

---

## 6. Executando em produção com Docker Compose

### 6.1 Compose de produção

### 6.2 Login no GHCR

As imagens do repositório podem ser privadas. Para baixá-las:

```bash
echo <SEU_PAT> | docker login ghcr.io -u <SEU_USUARIO_GITHUB> --password-stdin
```

O PAT precisa do escopo `read:packages` ([criar aqui](https://github.com/settings/tokens)). O retorno esperado é `Login Succeeded`.

### 6.3 Tags de imagem publicadas pelo pipeline

O job `publicar` do `cd.yml` publica no GHCR a cada merge na `main` e a cada tag de versão; nos PRs, o job `docker` do `ci.yml` só constrói e escaneia:

| Tag | Quando é gerada | Uso |
|---|---|---|
| `main` | todo push na `main` | último código integrado |
| `sha-<7 caracteres>` | todo push na `main` | versão exata, ideal para **rollback** |
| `0.1.0`, `0.1` | tag Git `v0.1.0` (release) | versão estável |
| `latest` | tag Git `vX.Y.Z` | último release |

> A tag Git de release precisa seguir o formato `vX.Y.Z`. `latest` só existe depois da primeira release.

### 6.4 Subir em produção

---

## 7. Deploy em VM (IaaS)

### 7.1 Provisionar a VM e o firewall

### 7.2 Instalar Docker

### 7.3 Domínio e DNS

### 7.4 Preparar diretório e configuração

### 7.5 Proxy reverso com SSL

### 7.6 Subir a aplicação

### 7.7 Plataforma de gerenciamento

O **Portainer CE** mostra os contêineres da VM com estado, logs e consumo, e reinicia, para e inicia serviços pelo navegador, em `https://painel.uepanimais.me` ([ADR 0018](https://github.com/ifpebj-ti/gestao-uep-animais/blob/main/docs/adr/0018-portainer-para-gerenciar-os-conteineres.md)). Ele não publica porta na VM: o acesso passa pela Cloudflare e pelo Caddy, como o resto do site, e as portas abertas continuam só 80 e 443.

**Ligar** (na VM, pasta `~/gestao-uep-animais`):

1. Na Cloudflare, em **DNS → Records**, crie o registro **A** `painel` com o IP da VM e o proxy ligado (nuvem laranja).
2. Crie a senha do administrador. O arquivo fica só na VM (está no `.gitignore`); guarde a senha no gerenciador de senhas da equipe:
   ```bash
   openssl rand -base64 24 | tr -d '\n' > portainer-admin.txt && chmod 600 portainer-admin.txt
   cat portainer-admin.txt; echo
   ```
3. No `.env`, acrescente `:docker-compose.gerenciamento.yml` ao fim do `COMPOSE_FILE` e suba:
   ```bash
   docker compose up -d && docker compose up -d --force-recreate caddy
   ```
4. Entre em `https://painel.uepanimais.me` com o usuário `admin` e a senha do arquivo.

**Usar:** em **Home**, clique no ambiente **primary** e depois em **Containers**: aparecem todos os serviços (`backend`, `frontend`, `data`, `db`, `caddy`, `alloy`...). Em cada um: **Logs**, **Stats** (CPU e memória) e os botões **Restart**, **Stop** e **Start**.

**Cuidados:** quem entra no Portainer controla o Docker da VM. Não compartilhe a senha fora da equipe. O contêiner tem limite de 128 MB de memória.

**Desligar:** tire o arquivo do `COMPOSE_FILE` e rode `docker compose up -d --remove-orphans`.

> **Evidência:** _inserir a captura da lista de contêineres no Portainer._

### 7.8 Atualizar para uma nova versão

Cada merge na `main` gera imagens novas no GHCR com a tag `main` e uma versão (por exemplo, `0.5.27`, sem o "v"; ver 6.3). A VM usa a tag definida em `IMAGE_TAG` no `.env`, ou `main` se ela não estiver definida.

1. **Espere o CD terminar.** Na aba **Actions**, o workflow **CD** da `main` precisa estar verde (uns 5 minutos depois do merge). Antes disso, a VM baixa a imagem anterior.
2. **Atualize**, na VM, na pasta `~/gestao-uep-animais`:
   ```bash
   grep IMAGE_TAG .env        # vazio ou "main": segue; versão fixa: troque pela nova com nano .env
   git pull                   # arquivos do compose e do Caddy
   docker compose pull        # imagens novas
   docker compose up -d       # recria só o que mudou; o backend roda a migração antes de subir
   ```
3. **Confira:**
   ```bash
   docker compose ps                     # backend, frontend, data e db como "healthy" (o backend leva uns 30 s)
   docker compose logs backend --tail 15 # "Migrações concluídas com sucesso." e "Backend rodando na porta 3000"
   ```
   E, de fora da VM, `https://api.uepanimais.me/api/health` responde 200.
4. **Se o backend não subir**, leia o log. Se ele listar "Conta(s) com a senha padrão de demonstração", veja a seção 14: a migração para de propósito até a senha ser trocada (ADR 0020).

**Voltar para a versão anterior:** no `.env`, defina `IMAGE_TAG` com a versão anterior (aba **Releases**, sem o "v", por exemplo `IMAGE_TAG=0.5.26`) e rode `docker compose pull && docker compose up -d`. Uma versão cuja migração mudou a estrutura do banco pode não rodar com o banco novo; nesse caso, veja o rollback do banco (12.3). Para voltar a acompanhar a `main`, apague a linha `IMAGE_TAG` ou use `IMAGE_TAG=main`.

> **Verificado em 09/12/2026:** atualização para a versão do PR #338 (auditoria transacional) com estes passos; os contêineres da aplicação ficaram `healthy` e a migração terminou sem encontrar conta com senha padrão.

---

## 8. Populando o ambiente

**Migrações (automáticas).** O `CMD` do backend executa `node src/db/migrate.js` antes de iniciar a API. Cada arquivo de `backend/src/db/migrations/` é aplicado uma única vez, dentro de uma transação, e registrado na tabela `schema_migrations`. Rodar de novo é seguro (arquivos já aplicados são ignorados). Para rodar manualmente:

```bash
docker compose exec backend npm run migrate
```

**Dados criados pelas migrações**

| Migração | O que insere |
|---|---|
| `003_seed_ueps.sql` | As UEPs (Bovinocultura, Suinocultura, Avicultura, Cunicultura) |
| `004_seed_animais.sql` | Animais de **exemplo** (`BOV-001`...), rotulados como dados de desenvolvimento/teste |

**Contas de demonstração.** Ao final das migrações são criadas cinco contas, uma por perfil, **somente se o e-mail ainda não existir**:

| Perfil | E-mail | Senha padrão |
|---|---|---|
| ADMIN (Diretoria) | `admin@ifpe.edu.br` | `admin123` |
| PROFESSOR | `professor@ifpe.edu.br` | `professor123` |
| TECNICO | `tecnico@ifpe.edu.br` | `tecnico123` |
| ESTAGIARIO | `estagiario@ifpe.edu.br` | `estagiario123` |
| ALUNO | `aluno@ifpe.edu.br` | `aluno123` |

Os valores podem ser trocados por `SEED_<PERFIL>_EMAIL` e `SEED_<PERFIL>_PASSWORD`.

**Em ambiente real:** defina senhas fortes nas variáveis `SEED_*_PASSWORD` **antes da primeira subida**. A senha só é aplicada quando a conta é criada; mudar a variável depois **não** altera contas existentes.

**Em produção (`NODE_ENV=production`)**, o login com a senha padrão pública é recusado, e a migração **para com erro** se alguma conta semente ainda tiver essa senha, listando as contas. Para corrigir, na VM, na pasta do projeto: `docker compose run --rm backend node src/db/redefinir-senha.js <email>` (ADR 0020).

---

## 9. Verificando se o sistema está funcionando

```bash
docker compose ps                                  # estado de cada serviço
curl http://localhost:3000/health                  # {"status":"ok","service":"gestao-uep-backend"}
curl http://localhost:5000/health                  # {"status":"ok","service":"gestao-uep-data"}
docker compose exec db pg_isready                  # accepting connections
```

- **Frontend:** abra http://localhost:8080. O log do container mostra `config.js gerado com API_URL=...`, confirmando a URL da API que o navegador vai usar.
- **Smoke test de ponta a ponta** (autenticação, RBAC, UEPs e censo de animais; cria e remove os próprios dados; sai com código 1 se algo falhar):

```bash
cd backend
API_BASE=http://localhost:3000/api npm run smoke
```

O smoke test faz login com `SEED_ADMIN_EMAIL` / `SEED_ADMIN_PASSWORD` (padrão de desenvolvimento `admin@ifpe.edu.br` / `admin123`). Se você trocou a senha do admin, exporte as duas variáveis antes de rodar. Em produção a senha padrão é recusada, então o smoke test só roda lá com a senha real exportada.

---

## 10. Logs

```bash
docker compose logs -f                    # todos os serviços, em tempo real
docker compose logs -f backend            # só a API (requisições HTTP e erros SQL)
docker compose logs --tail 100 backend    # últimas 100 linhas
docker compose logs --since 10m backend   # últimos 10 minutos
docker compose logs frontend              # acessos do Nginx + geração do config.js
```

Falhas de migração aparecem no início do log do `backend` (`Falha ao rodar migrações:`).

---

## 11. Reiniciando serviços

```bash
docker compose restart backend                    # reinicia sem recriar
docker compose up -d --force-recreate frontend    # recria (necessário ao mudar API_URL / GOOGLE_CLIENT_ID)
docker compose up -d --build backend              # rebuilda a imagem e recria
docker compose stop backend && docker compose start backend
docker compose down && docker compose up -d       # reinicia a stack inteira (mantém o banco)
```

> `docker compose down -v` **apaga o volume do banco**.

---

## 12. Backup e rollback básico

### 12.1 Backup do banco

```bash
mkdir -p backups
docker compose exec -T db sh -c 'pg_dump -U "$POSTGRES_USER" "$POSTGRES_DB"' > backups/uep_$(date +%F_%H%M).sql
```

### 12.2 Rollback da aplicação

### 12.3 Rollback do banco (restaurar backup)

```bash
docker compose stop backend
docker compose exec -T db sh -c 'psql -U "$POSTGRES_USER" -d postgres -c "DROP DATABASE IF EXISTS \"$POSTGRES_DB\";" -c "CREATE DATABASE \"$POSTGRES_DB\";"'
docker compose exec -T db sh -c 'psql -U "$POSTGRES_USER" -d "$POSTGRES_DB"' < backups/uep_2026-10-01_1030.sql
docker compose start backend
```

As migrações **só andam para frente** (não há "down"): ao restaurar um backup mais antigo, o backend reaplica as migrações que faltarem ao iniciar.

### 12.4 Teste de restauração

O backup diário da produção (README, seção Backup; ADR 0014) só vale se voltar íntegro. Para conferir sem tocar em nenhum banco real, o `scripts/testar-restauracao.sh` roda no computador da equipe, que tem o Docker e a chave privada do age (a chave nunca vai para a VM):

1. Baixar o `.sql.gz.age` mais recente do bucket (console da Oracle: Storage → Buckets → Objects → ⋮ → Download).
2. No Git Bash, na pasta do repositório:

   ```bash
   ./scripts/testar-restauracao.sh ~/Downloads/diario_uep_AAAA-MM-DD_0300.sql.gz.age ~/Documents/chave-backup-uep.txt
   ```

   O script abre o backup numa pasta temporária, restaura num Postgres 16 descartável (parando no primeiro erro), mostra quantas linhas tem cada tabela e apaga o contêiner e o arquivo aberto no fim.
3. Na VM, contar as linhas do banco de produção com a mesma consulta e comparar:

   ```bash
   set -a; . ./.env; set +a; docker compose exec -T db psql -U "$DB_USER" -d "$DB_NAME" -c "SELECT table_name AS tabela, (xpath('/row/c/text()', query_to_xml(format('SELECT count(*) AS c FROM %I', table_name), false, true, '')))[1]::text::int AS linhas FROM information_schema.tables WHERE table_schema='public' AND table_type='BASE TABLE' ORDER BY tabela;"
   ```

4. Apagar o `.age` baixado: o backup tem dados pessoais.

**Resultado de 08/12/2026** (backup `diario_uep_2026-12-08_0300.sql.gz.age`): restaurado sem erros em 36 s, com as 11 tabelas iguais às da produção.

| Tabela | Backup restaurado | Produção |
|---|---|---|
| animais | 15 | 15 |
| atividades | 5 | 5 |
| auditoria | 108 | 108 |
| documentos | 2 | 2 |
| estoque_movimentacoes | 16 | 16 |
| insumos | 5 | 5 |
| professor_ueps | 22 | 22 |
| schema_migrations | 20 | 20 |
| senha_recuperacao | 0 | 0 |
| ueps | 4 | 4 |
| users | 15 | 15 |

---

## 13. Observabilidade

Métricas da VM e dos contêineres, logs de todos os serviços e traces da API, no Grafana Cloud, coletados na VM pelo Grafana Alloy ([ADR 0017](https://github.com/ifpebj-ti/gestao-uep-animais/blob/main/docs/adr/0017-observabilidade-com-grafana-cloud.md)). Como ligar, como consultar e o painel pronto para importar (`grafana/painel-sisgep.json`) estão no README, seção **Observabilidade**.

---

## 14. Problemas comuns e solução básica

| Sintoma | Causa provável | Solução |
|---|---|---|
| `failed to connect to the docker API at npipe:////./pipe/dockerDesktopLinuxEngine` | Docker Desktop não está rodando (Windows) | Abra o Docker Desktop, aguarde "running", confirme com `docker ps` e repita o comando. Se não abrir: `wsl --update` como administrador |
| `Error [ERR_MODULE_NOT_FOUND]: Cannot find package 'google-auth-library'` | `package.json` local sem a dependência ou imagem antiga em cache | `git pull`, confirme que `google-auth-library` está em `backend/package.json` e rode `docker compose build --no-cache backend && docker compose up` |
| Backend cai ao subir, com `ECONNREFUSED` na migração | Postgres ainda iniciando (o compose não espera o banco ficar saudável) | `docker compose restart backend` |
| `port is already allocated` / `address already in use` | Porta do host ocupada | Ajuste `FRONTEND_PORT`, `BACKEND_PORT` ou `DATA_SERVICE_PORT` no `.env` e suba de novo |
| Frontend abre, mas login/listas falham (`Failed to fetch`) | `API_URL` errada ou container do frontend não recriado | Corrija `API_URL` (URL que o **navegador** alcança) e rode `docker compose up -d --force-recreate frontend` |
| Erro de CORS no console do navegador | A origem do frontend não está na lista do backend (hoje só `http://localhost:8080` e `http://127.0.0.1:5500`) | Acesse por `http://localhost:8080` ou veja a seção 15 |
| Botão "Continuar com Google" indisponível ou erro de origem | `GOOGLE_CLIENT_ID` vazio ou origem não autorizada | Defina o Client ID e autorize a URL do frontend no Google Cloud Console; recrie o frontend |
| Login com conta semente falha em banco já existente | A conta já existia com outra senha (a semente só cria contas novas) | Redefina a senha pela receita da seção 8 ou faça reset do banco (`down -v`) |
| Em produção, o backend não sobe e o log mostra "Conta(s) com a senha padrão de demonstração" | Uma conta semente ainda tem a senha pública do repositório; a migração para de propósito (ADR 0020) | Na VM, na pasta do projeto, troque a senha de cada conta listada com `docker compose run --rm backend node src/db/redefinir-senha.js <email>` (pede a senha duas vezes) e depois `docker compose up -d backend`. Use `run`, não `exec`: com a migração falhando, o contêiner não fica de pé |
| Migração falha com erro de SQL | SQL inválido em uma migração nova | A migração é revertida (transação) e o container sai com código 1. Veja `docker compose logs backend`, corrija criando uma nova migração e **nunca edite** uma migração já aplicada |
| `denied` / `unauthorized` ao fazer `docker pull` do GHCR | Sem login ou PAT sem `read:packages` | Refaça o `docker login ghcr.io` (seção 6.2) |
| `manifest unknown` ao fazer `pull` | Tag inexistente (ex.: `latest` antes da 1ª release) | Use `main`, uma tag `sha-...` ou uma versão publicada (seção 6.3) |
| Pipeline falha no Trivy (`CRITICAL`) | Vulnerabilidade crítica na imagem ou dependência | Veja o relatório do job `docker`, atualize a base/dependência e rode de novo |

---

## 15. Pendências conhecidas

1. **E-mail desligado em produção (limitação aceita em 08/12/2026).** A VM roda sem SMTP, porque a equipe não tem uma conta de envio institucional. Sem ele:
   - "Esqueci minha senha" responde 503, e a tela orienta a pedir a redefinição ao professor ou à Diretoria. A redefinição é feita na VM, na pasta do projeto, com `docker compose exec -it backend node src/db/redefinir-senha.js <email>`;
   - não saem o aviso ao titular quando a senha dele é trocada nem os avisos às outras contas da Diretoria em ações de alto impacto.

   As regras de segurança continuam valendo sem o e-mail: reautenticação, encerramento das sessões, exclusão lógica com confirmação e trilha de auditoria.

   **Para ligar depois:** o remetente pode ser qualquer conta, não precisa ser `@ifpe.edu.br` (só as contas de usuário do SISGEP precisam). As opções são uma conta Gmail só do sistema, com "senha de app", ou um serviço de envio (Resend, Brevo) com o domínio `uepanimais.me`, que pede registros SPF e DKIM na Cloudflare. A porta 25 é bloqueada na Oracle: use 465 ou 587. No `.env` da VM:

   ```
   APP_URL=https://uepanimais.me
   SMTP_HOST=smtp.gmail.com
   SMTP_PORT=465
   SMTP_SECURE=true
   SMTP_USER=<conta de envio>
   SMTP_PASS=<senha de app ou chave do serviço>
   MAIL_FROM=SISGEP <conta de envio>
   ```

   Depois, `docker compose up -d backend`. O teste é o "Esqueci minha senha" com uma conta real: a API passa a responder 202 e o e-mail chega.
2. **Animais de exemplo (`004_seed_animais.sql`)** são uma migração comum, então entram em qualquer ambiente, inclusive num real.

As antigas pendências de CORS fixo no backend e de compose sem healthcheck do banco foram resolvidas: as origens vêm de `CORS_ORIGINS` (#254), e o `backend` espera o `db` ficar saudável (`depends_on: condition: service_healthy`).

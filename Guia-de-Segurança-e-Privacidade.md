# Guia de Segurança e Privacidade

**Projeto:** Gestão da UEP – Agropecuária (Animais) · **Versão:** 1.0 · **Data:** 11/11/2026

Este guia descreve **o que o sistema faz hoje** para proteger o acesso, os dados e a infraestrutura, quais dados pessoais são tratados e quais riscos ainda estão abertos. Ele complementa o [Guia de Boas Práticas de Desenvolvimento Seguro](Guia-de-Boas-Praticas-Dev-Seguro) (como desenvolver) e a [Modelagem de Ameaças](Modelagem-de-Ameacas) (o que pode dar errado). Aqui o foco é **como o sistema está protegido e como operá-lo com segurança**.

> Este documento não é parecer jurídico. As decisões de base legal, prazos de retenção e comunicação à ANPD devem ser validadas com o encarregado de dados (DPO) do IFPE.

---

## 1. Escopo

| Componente | Descrição |
|---|---|
| Frontend | HTML/CSS/JS servido por Nginx em contêiner |
| Backend | API REST Node.js 20 + Express (JWT, RBAC) |
| Dados | Serviço Python/Flask (relatórios e processamento) |
| Banco | PostgreSQL 16 (volume Docker, sem porta publicada no host) |
| Proxy | Caddy 2 com HTTPS automático (Let's Encrypt) |
| Infraestrutura | VM na Oracle Cloud (IaaS), região São Paulo (`sa-saopaulo-1`), Docker e Docker Compose |
| Registry e CI/CD | GitHub Actions e GitHub Container Registry (GHCR) |

---

## 2. Dados tratados

| Dado | Onde fica | Pessoal? | Finalidade |
|---|---|---|---|
| Nome e e-mail | Tabela `users` | Sim | Identificar o usuário e controlar acesso |
| Senha | `users.password_hash` (hash bcrypt, nunca em texto) | Sim | Autenticação por e-mail e senha |
| Identificador do Google (`google_id`) | `users` | Sim | Login com conta institucional |
| Perfil (papel), UEP e situação (`ativo`) | `users`, `professor_ueps` | Sim (vínculo funcional) | Autorização e isolamento por UEP |
| Token de sessão (JWT) | Navegador do usuário | Sim | Manter a sessão por até 8 h |
| Logs de acesso (IP, rota, status, navegador) | Logs dos contêineres (Morgan, formato `combined`) | Sim (IP) | Diagnóstico e auditoria |
| Documentos enviados (PDF de notas fiscais e outros) | Banco de dados | Possível (depende do conteúdo) | Prestação de contas à Diretoria |
| Rebanho, estoque, compras e atividades | Banco de dados | Não | Gestão das UEPs |

**Princípio de minimização:** o sistema só coleta nome, e-mail, senha (hash) e perfil. Não coleta CPF, telefone, endereço nem dados sensíveis (art. 5º, II da LGPD).

---

## 3. Privacidade e LGPD

### 3.1 Princípios aplicados
- **Finalidade e necessidade:** os dados pessoais servem apenas para autenticar, autorizar e auditar o uso do sistema.
- **Segurança:** hash de senha, HTTPS, controle de acesso por perfil e isolamento por UEP (seção 4).
- **Transparência:** este guia e a Wiki documentam quais dados existem e para quê.
- **Prevenção:** análise de ameaças (STRIDE/LINDDUN), Dependabot, Trivy e varredura de segredos.

### 3.2 Base legal (proposta a validar)
Tratamento para execução das atividades de ensino e gestão da instituição pública, em linha com o art. 7º, III, e o art. 23 da Lei nº 13.709/2018 (LGPD). **A confirmar com o encarregado de dados do IFPE**, assim como quem é o controlador formal do sistema.

### 3.3 Direitos do titular (art. 18) e como são atendidos hoje

| Direito | Atendimento atual |
|---|---|
| Confirmação e acesso aos dados | Manual, pela Diretoria (contas de Professor) ou pelo Professor (sua equipe) |
| Correção | Edição do cadastro pelo gestor da conta (`PATCH /api/users/:id`) |
| Eliminação ou desativação | Gestor desativa (`ativo = false`) ou remove a conta (`DELETE /api/users/:id`) |
| Informação sobre compartilhamento | Seção 3.4 deste guia |
| Portabilidade | Sob solicitação, por exportação manual |

**Limitação:** não há tela de autoatendimento para o titular (o item "Meu perfil" do menu ainda é um placeholder). Fica como melhoria.

### 3.4 Compartilhamento com terceiros

| Terceiro | O que recebe | Por quê |
|---|---|---|
| Google (Identity Services) | Credencial do login com Google | Autenticar contas institucionais |
| Oracle Cloud | Todos os dados, hospedados em São Paulo | Hospedagem da VM |
| GitHub (Actions, GHCR) | Código e imagens (nunca dados de produção ou segredos reais) | CI/CD |
| Let's Encrypt | Nome do domínio | Emissão de certificado HTTPS |

### 3.5 Retenção
**Ainda não há política formal definida.** Proposta: manter contas enquanto estiverem ativas, preferir **desativar** a apagar (preserva o histórico de movimentações) e eliminar definitivamente sob solicitação do titular. O prazo de guarda dos logs também deve ser definido com o DPO (ver riscos, seção 8).

### 3.6 Incidente com dados pessoais
Se um incidente puder acarretar risco ou dano relevante aos titulares, o controlador deve comunicar a ANPD e os titulares (art. 48 da LGPD). O prazo vigente é definido pela ANPD (Resolução CD/ANPD nº 15/2024, 3 dias úteis; confirmar na norma atual). O procedimento interno está na seção 6.

---

## 4. Controles de segurança implementados

### 4.1 Autenticação e sessão
- Senhas guardadas com **bcrypt** (`bcryptjs`); a senha nunca é armazenada nem devolvida pela API.
- **JWT** assinado com `JWT_SECRET`, com expiração (padrão **8 h**, `JWT_EXPIRES_IN`).
- Em produção o backend **não sobe** se `JWT_SECRET` estiver ausente ou com o valor de exemplo.
- A cada requisição a conta é reconsultada no banco: se foi **desativada ou removida**, a sessão cai na hora, e o **papel vem do banco**, não do token.
- **Login com Google:** o ID token é validado (assinatura e `audience`) e só são aceitos e-mails institucionais (`@ifpe.edu.br` e subdomínios), senão a resposta é 403.
- E-mails são normalizados (maiúsculas e espaços) no login.

### 4.2 Autorização
- **RBAC com 5 perfis:** `ADMIN` (Diretoria), `PROFESSOR`, `TECNICO`, `ESTAGIARIO`, `ALUNO`. Escrita só para ADMIN, PROFESSOR e TECNICO; ESTAGIARIO e ALUNO são somente leitura.
- **Hierarquia de gestão:** a Diretoria gerencia apenas contas de Professor; cada Professor gerencia apenas a própria equipe.
- **Isolamento por UEP:** dados em `/api/ueps/:uepId/*` (animais, estoque, compras) só para quem tem acesso à UEP (Diretoria: todas; Professor: as concedidas; equipe: a própria). Fora disso, 403 ou 404.
- Criar, editar e excluir UEP é exclusivo da Diretoria.
- Relatórios e união de PDFs são exclusivos da Diretoria.

### 4.3 Proteção da API
- Consultas ao banco com **parâmetros** (`$1`, `$2`…), evitando injeção de SQL.
- Validação de entrada (enums, datas, quantidades, formato de id); entrada inválida devolve **400**, não 500.
- **Tratamento central de erros:** mensagens genéricas ao cliente (sem stack trace), erros de banco traduzidos (409 e 400), erros inesperados viram 500 genérico.
- **CORS restrito** às origens definidas em `CORS_ORIGINS`.
- Cabeçalho `X-Powered-By` desabilitado.
- Limites de entrada: corpo JSON limitado (413) e upload de **1 arquivo de até 10 MB**.

### 4.4 Segredos e configuração
- Nenhum segredo no repositório; o `.env` fica **fora do Git** (`.gitignore`) e na VM com `chmod 600`.
- O `docker-compose.prod.yml` **exige** as variáveis críticas (`${VAR:?...}`): sem senha do banco, `JWT_SECRET` ou senhas das contas semente, a stack não sobe.
- **Secret Scanning** do GitHub ativo (já detectou um segredo real, ver seção 6).
- Senhas e `JWT_SECRET` de produção são gerados com `openssl rand`.

### 4.5 Contêineres e imagens
- Imagens base `alpine`/`slim`, com `apk upgrade` na construção das imagens Alpine.
- **Trivy** analisa cada imagem (frontend, backend, data) e **bloqueia o pipeline** se houver vulnerabilidade **CRITICAL**.
- Imagens versionadas no GHCR (`main`, `sha-<commit>`, `X.Y.Z`, `latest`), permitindo **rollback** por tag.
- `healthcheck` e `depends_on: service_healthy` em todos os serviços.
- O banco **não publica porta no host**; só os serviços da rede interna do Compose o acessam.

### 4.6 Infraestrutura e rede
- **HTTPS** com certificado Let's Encrypt emitido e **renovado automaticamente** pelo Caddy, com redirecionamento de HTTP para HTTPS.
- **Firewall em duas camadas:** Security List da VCN (Oracle) e `iptables` na VM. Entrada pública apenas nas portas **22 (SSH), 80 e 443**.
- Acesso SSH **somente por par de chaves**.
- IP público reservado e VM dedicada ao projeto.

### 4.7 Cadeia de suprimentos e CI/CD
- **Dependabot** semanal (npm, pip, Docker e GitHub Actions).
- Pipeline: `lint → build → testes → migrações → imagem + Trivy → publicação`. A publicação só acontece em push, nunca em pull request.
- **Cobertura mínima de 70%** no backend (c8) e no serviço de dados (pytest-cov); o backend está em torno de 97%.
- Branch `main` protegida: alterações entram por **Pull Request**, com checklist de segurança e documentação no template.
- As migrações rodam contra um PostgreSQL real no CI e são verificadas quanto à idempotência.

---

## 5. Gestão de vulnerabilidades

| Fonte | Frequência | Meta |
|---|---|---|
| Dependabot (alertas e PRs) | Semanal | 0 vulnerabilidades **altas e críticas** abertas |
| `npm audit` / `pip-audit` | A cada release | Sem altas e críticas em dependências de produção |
| Trivy (imagens) | A cada build | Nenhuma CRITICAL |
| Secret Scanning | Contínuo | Nenhum alerta aberto |

**Tratamento:** alta ou crítica corrige-se antes do próximo release. Vulnerabilidade só de ferramenta de desenvolvimento (por exemplo, o lint) é registrada e pode ser aceita se não entrar na imagem de produção.

---

## 6. Resposta a incidentes

### 6.1 Procedimento
1. **Detectar e registrar** (alerta do GitHub, relato de usuário, log).
2. **Conter:** invalidar o que vazou (trocar segredo, desativar conta, bloquear acesso).
3. **Corrigir a causa** (remover o arquivo, corrigir o código ou a configuração) por Pull Request.
4. **Avaliar o impacto** nos dados pessoais; se houver risco, acionar o encarregado do IFPE (seção 3.6).
5. **Registrar a lição aprendida** e a prevenção.

### 6.2 Caso real: token JWT exposto em artefato de teste (03/11/2026)

| Item | Registro |
|---|---|
| **Detecção** | Alerta nº 1 do Secret Scanning do GitHub |
| **O que vazou** | Um token JWT de administrador, dentro de `loadtest/resultado.json` |
| **Causa** | O teste de carga (k6) com `--summary-export` grava no arquivo o retorno da função `setup()`, que continha o token. O arquivo foi versionado no PR #106 |
| **Impacto** | Token de validade de 8 h (`JWT_EXPIRES_IN`); sem evidência de uso indevido |
| **Contenção** | Rotação do `JWT_SECRET` de produção (invalida todos os tokens emitidos) |
| **Correção** | Remoção do arquivo (PR de correção), padrão `loadtest/resultado*.json` no `.gitignore` e alerta encerrado como *Revoked* |
| **Prevenção** | Guardar apenas a saída de texto do k6; checar `eyJ` (início de todo JWT) antes de versionar resultados; segredos nunca no retorno de `setup()` salvo em arquivo |
| **Observação** | O token continua no histórico do Git, mas é inútil após a rotação do segredo; não foi necessário reescrever o histórico |

---

## 7. Operação segura

### 7.1 Checklist antes de cada release
- [ ] Pipeline verde (lint, testes, migrações, cobertura ≥ 70%, Trivy sem CRITICAL)
- [ ] Dependabot sem alertas **altos e críticos** abertos
- [ ] Secret Scanning sem alertas abertos
- [ ] `.env` de produção sem valores de exemplo; `JWT_SECRET` forte
- [ ] **Senhas das contas semente trocadas** (não usar `admin123` e similares)
- [ ] Origem do frontend em `CORS_ORIGINS` e no OAuth do Google conferidas
- [ ] `CHANGELOG.md` e tag `vX.Y.Z` atualizados
- [ ] Portas 22, 80 e 443 como únicas abertas ao público

### 7.2 Rotação de segredos (na VM, em `~/gestao-uep-animais`)
```bash
sed -i "s|^JWT_SECRET=.*|JWT_SECRET=$(openssl rand -hex 48)|" .env
docker compose up -d
```
Isso encerra todas as sessões e exige novo login.

---

## 8. Riscos conhecidos e plano de tratamento

| # | Risco | Prioridade | Tratamento proposto |
|---|---|---|---|
| 1 | Contas semente com senhas padrão (`admin123`, `professor123`…) em produção | **Alta** | Trocar as senhas antes de popular o banco de produção; desativar `SEED_DEMO_USERS` depois |
| 2 | Sem limite de tentativas de login (rate limiting) nem bloqueio de conta | **Alta** | Adicionar `express-rate-limit` nas rotas de login e cadastro |
| 3 | Senha mínima de apenas 6 caracteres e sem MFA | Média | Subir o mínimo (por exemplo, 10) e avaliar segundo fator para a Diretoria |
| 4 | Token JWT guardado em `localStorage` (exposto a XSS) e sem cabeçalhos de segurança no Nginx (CSP, X-Frame-Options) | Média | Adicionar cabeçalhos (CSP, `X-Content-Type-Options`, `X-Frame-Options`) e HSTS no Caddy; avaliar cookie `HttpOnly` |
| 5 | Sem `helmet` na API | Baixa | Incluir `helmet` com a configuração padrão |
| 6 | Contêineres executam como `root` | Média | Definir `USER` não privilegiado nos Dockerfiles |
| 7 | Portas 3000, 5000 e 8080 publicadas no host (bloqueadas só pela Security List) | Média | Publicar como `127.0.0.1:porta:porta` no `docker-compose.prod.yml` |
| 8 | **Sem backup automatizado** do banco | **Alta** | `pg_dump` agendado com cópia fora da VM e teste de restauração |
| 9 | Logs sem rotação e sem política de retenção (contêm IP) | Média | Configurar `max-size` e `max-file` no driver de logs e definir a retenção com o DPO |
| 10 | Sem observabilidade (métricas, logs centralizados, traces) | Média | Planejada na Sprint 13 (em atraso) |
| 11 | Sem política formal de retenção e sem autoatendimento do titular | Média | Definir com o DPO e criar a tela "Meu perfil" |

---

## 9. Referências
- LGPD, Lei nº 13.709/2018, e Resolução CD/ANPD nº 15/2024
- OWASP Top 10 e OWASP ASVS
- NIST SSDF (SP 800-218)
- Documentos do projeto: Guia de Boas Práticas de Desenvolvimento Seguro, Modelagem de Ameaças, Guia de Execução/Configuração/Deploy/Operação
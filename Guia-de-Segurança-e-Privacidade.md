# Guia de Segurança e Privacidade

**Projeto:** Gestão da UEP – Agropecuária (Animais) · **Versão:** 2.0 · **Data:** 09/12/2026

Este guia descreve **o que o sistema faz hoje** para proteger o acesso, os dados e a infraestrutura, quais dados pessoais são tratados e quais riscos ainda estão abertos. Ele complementa o [Guia de Boas Práticas de Desenvolvimento Seguro](Guia-de-Boas-Praticas-Dev-Seguro) (como desenvolver) e a [Modelagem de Ameaças](Modelagem-de-Ameacas) (o que pode dar errado). Aqui o foco é **como o sistema está protegido e como operá-lo com segurança**.

> Este documento não é parecer jurídico. As decisões de base legal, prazos de retenção e comunicação à ANPD devem ser validadas com o encarregado de dados (DPO) do IFPE.

---

## 1. Escopo

| Componente | Descrição |
|---|---|
| Frontend | HTML/CSS/JS servido por Nginx em contêiner |
| Backend | API REST Node.js 25 + Express (JWT em cookie HttpOnly, RBAC) |
| Dados | Serviço Python/Flask, só com `GET /health` (ADR 0019) |
| Banco | PostgreSQL 16 (volume Docker, sem porta publicada no host) |
| Proxy | Caddy 2 com HTTPS automático (Let's Encrypt), atrás da Cloudflare (ADR 0016) |
| Infraestrutura | VM na Oracle Cloud (IaaS), região São Paulo (`sa-saopaulo-1`), Docker e Docker Compose |
| Registry e CI/CD | GitHub Actions e GitHub Container Registry (GHCR) |
| Operação | Grafana Cloud com o agente Alloy (ADR 0017), Portainer CE (ADR 0018), backup criptografado no Object Storage da Oracle (ADR 0014) |

---

## 2. Dados tratados

| Dado | Onde fica | Pessoal? | Finalidade |
|---|---|---|---|
| Nome e e-mail | Tabela `users` | Sim | Identificar o usuário e controlar acesso |
| Senha | `users.password_hash` (hash bcrypt, nunca em texto) | Sim | Autenticação por e-mail e senha |
| Identificador do Google (`google_id`) | `users` | Sim | Login com conta institucional |
| Perfil (papel), UEP e situação (`ativo`) | `users`, `professor_ueps` | Sim (vínculo funcional) | Autorização e isolamento por UEP |
| Token de sessão (JWT) | Cookie `HttpOnly` no navegador do usuário | Sim | Manter a sessão: 2 h, renovadas pelo uso, até 12 h (ADR 0012) |
| Logs de acesso (IP, rota, status, navegador) | Logs dos contêineres (Morgan, formato `combined`), com rotação de 3 × 10 MB; cópia no Grafana Cloud por 14 dias, com IP e e-mail trocados por `<ip>` e `<email>` | Sim (IP) | Diagnóstico |
| Trilha de auditoria (quem, o quê, quando, IP) | Tabela `auditoria`, somente inserção | Sim | Responsabilização por logins e escritas (ADR 0007) |
| Pedidos de recuperação de senha | Tabela `senha_recuperacao` (só o hash do token, com validade) | Sim (IP) | Recuperar o acesso por e-mail |
| Backup do banco | `~/backups` na VM (7 diários e 4 semanais) e Object Storage da Oracle, criptografado com age (30 dias) | Sim (todos os acima) | Recuperação de desastre |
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
| Eliminação ou desativação | Contas são desativadas, nunca apagadas (ADR 0021). O gestor desativa e reativa (`PATCH /api/users/:id { ativo }`), e o titular desativa a própria conta em **Meu perfil**, confirmando a senha (`PATCH /api/users/me/desativar`). A desativação derruba as sessões e mantém a autoria dos registros. Pedido de eliminação dos dados pessoais vai à Diretoria, que decide caso a caso |
| Informação sobre compartilhamento | Seção 3.4 deste guia |
| Portabilidade | Sob solicitação, por exportação manual |

**Autoatendimento:** em **Meu perfil** o titular vê os próprios dados, troca a própria senha (`PATCH /api/users/me/senha`, exige a senha atual) e desativa a própria conta (`PATCH /api/users/me/desativar`, confirmando a senha). Exportar os próprios dados ainda passa pelo gestor.

### 3.4 Compartilhamento com terceiros

| Terceiro | O que recebe | Por quê |
|---|---|---|
| Google (Identity Services) | Credencial do login com Google | Autenticar contas institucionais |
| Oracle Cloud | Todos os dados, hospedados em São Paulo | Hospedagem da VM |
| GitHub (Actions, GHCR) | Código e imagens (nunca dados de produção ou segredos reais) | CI/CD |
| Let's Encrypt | Nome do domínio | Emissão de certificado HTTPS |
| Cloudflare | Todo o tráfego do site (DNS e proxy), inclusive o IP de quem acessa | Proteção contra DDoS e DNSSEC (ADR 0016) |
| Grafana Labs (Grafana Cloud) | Métricas, logs sem IP e e-mail, e traces da API | Observabilidade (ADR 0017) |
| Oracle Object Storage | Backups do banco, criptografados com age (a Oracle não tem a chave) | Cópia fora da VM (ADR 0014) |

### 3.5 Retenção
**Ainda não há política formal definida.** Proposta: manter contas enquanto estiverem ativas, preferir **desativar** a apagar (preserva o histórico de movimentações) e eliminar definitivamente sob solicitação do titular. O prazo de guarda dos logs também deve ser definido com o DPO (ver riscos, seção 8).

### 3.6 Incidente com dados pessoais
Se um incidente puder acarretar risco ou dano relevante aos titulares, o controlador deve comunicar a ANPD e os titulares (art. 48 da LGPD). O prazo vigente é definido pela ANPD (Resolução CD/ANPD nº 15/2024, 3 dias úteis; confirmar na norma atual). O procedimento interno está na seção 6.

---

## 4. Controles de segurança implementados

### 4.1 Autenticação e sessão
- Senhas guardadas com **bcrypt** (`bcryptjs`); a senha nunca é armazenada nem devolvida pela API.
- **JWT** HS256 assinado com `JWT_SECRET`, em cookie `HttpOnly`, `Secure`, `SameSite=Strict` e prefixo `__Host-` (ADR 0010): o JavaScript da página não lê o token.
- **Sessão curta renovada pelo uso:** o token vale 2 h (`JWT_EXPIRES_IN`) e é renovado enquanto a pessoa usa o sistema, até 12 h desde o login (`SESSAO_MAXIMA_HORAS`, ADR 0012).
- **Sessão revogável (ADR 0006):** sair, trocar a senha ou ter a conta desativada derruba os tokens antigos (`users.sessao_versao`).
- **Limite de tentativas:** 5 falhas por conta ou 200 por IP em 15 minutos bloqueiam por 15 minutos, dobrando a cada novo bloqueio (429 com `Retry-After`). O login responde com o mesmo tempo e a mesma mensagem para conta inexistente e senha errada.
- **Política de senha:** de 8 a 72 bytes, com letra e número, fora da lista de senhas conhecidas e diferente do e-mail. Mudar a senha de outra pessoa exige a senha atual de quem muda.
- **Recuperação de senha** por link de uso único enviado por e-mail (precisa de SMTP configurado; sem ele a rota responde 503).
- **Senha padrão bloqueada em produção:** a conta semente com senha pública não entra, e a migração para com erro se ainda houver uma (ADR 0020).
- Em produção o backend **não sobe** se `JWT_SECRET` estiver ausente ou com o valor de exemplo.
- A cada requisição a conta é reconsultada no banco: se foi **desativada ou removida**, a sessão cai na hora, e o **papel vem do banco**, não do token.
- **Login com Google:** o ID token é validado (assinatura e `audience`) e só são aceitos e-mails institucionais (`@ifpe.edu.br` e subdomínios), senão a resposta é 403.
- E-mails são normalizados (maiúsculas e espaços) no login.

### 4.2 Autorização
- **RBAC com 5 perfis:** `ADMIN` (Diretoria), `PROFESSOR`, `TECNICO`, `ESTAGIARIO`, `ALUNO`. Escrita só para ADMIN, PROFESSOR e TECNICO; ESTAGIARIO e ALUNO são somente leitura.
- **Hierarquia de gestão:** a Diretoria gerencia apenas contas de Professor; cada Professor gerencia apenas a própria equipe.
- **Isolamento por UEP:** dados em `/api/ueps/:uepId/*` (animais, estoque, compras) só para quem tem acesso à UEP (Diretoria: todas; Professor: as concedidas; equipe: a própria). Fora disso, 403 ou 404.
- Criar, editar e excluir UEP é exclusivo da Diretoria. A exclusão é lógica, exige o nome exato da UEP e um motivo, e pode ser desfeita (ADR 0008).
- Contas da Diretoria só são criadas e desativadas pelo servidor (`conta-diretoria.js`, ADR 0013).
- **Trilha de auditoria** somente inserção para logins e toda escrita da API, consultável pela Diretoria em `GET /api/auditoria`; nas ações críticas o registro entra na mesma transação da ação (ADRs 0007 e 0020).
- Relatórios e união de PDFs são exclusivos da Diretoria.

### 4.3 Proteção da API
- Consultas ao banco com **parâmetros** (`$1`, `$2`…), evitando injeção de SQL.
- Validação de entrada (enums, datas, quantidades, formato de id); entrada inválida devolve **400**, não 500.
- **Tratamento central de erros:** mensagens genéricas ao cliente (sem stack trace), erros de banco traduzidos (409 e 400), erros inesperados viram 500 genérico.
- **CORS restrito** às origens definidas em `CORS_ORIGINS`.
- Cabeçalho `X-Powered-By` desabilitado, e cabeçalhos de segurança na própria API (`X-Frame-Options`, `X-Content-Type-Options`, HSTS em produção).
- **CSP estrita** nas páginas, sem `unsafe-inline` e sem CDN; o botão do Google fica isolado num iframe com CSP própria (ADR 0011).
- Limites de entrada: corpo JSON limitado (413) e upload de **1 arquivo de até 10 MB**, só PDF de verdade e sem conteúdo ativo (ADR 0015), com cota por conta (200 MB) e até 30 envios por hora.
- Limite global de requisições por IP (3000 por minuto, folgado porque a turma inteira sai pelo mesmo IP do campus) e até 10 relatórios ou uniões de PDF por minuto por conta.

### 4.4 Segredos e configuração
- Nenhum segredo no repositório; o `.env` fica **fora do Git** (`.gitignore`) e na VM com `chmod 600`.
- O `docker-compose.prod.yml` **exige** as variáveis críticas (`${VAR:?...}`): sem senha do banco, `JWT_SECRET` ou senhas das contas semente, a stack não sobe.
- **Secret Scanning** do GitHub ativo (já detectou um segredo real, ver seção 6).
- Senhas e `JWT_SECRET` de produção são gerados com `openssl rand`.

### 4.5 Contêineres e imagens
- Imagens base `alpine`/`slim`, com `apk upgrade` na construção das imagens Alpine.
- **Trivy** analisa cada imagem (frontend, backend, data) e **bloqueia o pipeline** se houver vulnerabilidade **CRITICAL**, ou **HIGH** com correção disponível.
- Os três contêineres da aplicação rodam **sem root**.
- Cada imagem é publicada com **SBOM** e **attestation assinada** pelo GitHub (`gh attestation verify`).
- Imagens versionadas no GHCR (`main`, `sha-<commit>`, `X.Y.Z`, `latest`), permitindo **rollback** por tag.
- `healthcheck` e `depends_on: service_healthy` em todos os serviços.
- O banco **não publica porta no host**; só os serviços da rede interna do Compose o acessam.

### 4.6 Infraestrutura e rede
- **HTTPS** com certificado Let's Encrypt emitido e **renovado automaticamente** pelo Caddy, com redirecionamento de HTTP para HTTPS.
- **Cloudflare na frente da VM** (ADR 0016): as portas 80 e 443 aceitam só as faixas de IP da Cloudflare, e o Caddy lê o IP real em `CF-Connecting-IP`.
- **DNSSEC** e registro **CAA** no domínio.
- **Firewall em duas camadas:** Security List da VCN (Oracle) e `iptables` na VM. Entrada pública apenas nas portas **22 (SSH), 80 e 443**.
- Acesso SSH **somente por par de chaves**.
- IP público reservado e VM dedicada ao projeto.

### 4.7 Cadeia de suprimentos e CI/CD
- **Dependabot** semanal (npm, pip, Docker e GitHub Actions).
- Pipeline: `lint → SAST (Semgrep) → build → testes → migrações → imagem + Trivy → publicação`. A publicação só acontece em push, nunca em pull request.
- **CodeQL** (configuração padrão do GitHub), **SCA** (`npm audit`, `pip-audit`, dependency-review), **Gitleaks** e **ZAP** rodam em cada PR.
- GitHub Actions fixadas por SHA de commit, e `GITHUB_TOKEN` só com leitura por padrão em todos os workflows.
- **Cobertura mínima:** 90% no backend (85% de branches), 90% no serviço de dados e 90% de statements no frontend.
- Branch `main` protegida: alterações entram por **Pull Request**, com checklist de segurança e documentação no template.
- As migrações rodam contra um PostgreSQL real no CI e são verificadas quanto à idempotência.

---

## 5. Gestão de vulnerabilidades

| Fonte | Frequência | Meta |
|---|---|---|
| Dependabot (alertas e PRs) | Semanal | 0 vulnerabilidades **altas e críticas** abertas |
| `npm audit` / `pip-audit` | A cada release | Sem altas e críticas em dependências de produção |
| Trivy (imagens) | A cada build | Nenhuma CRITICAL nem HIGH com correção |
| CodeQL (Code scanning) | A cada push e PR | Nenhum alerta alto ou crítico aberto |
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
| **Impacto** | Token com a validade da época, 8 h (`JWT_EXPIRES_IN`); sem evidência de uso indevido |
| **Contenção** | Rotação do `JWT_SECRET` de produção (invalida todos os tokens emitidos) |
| **Correção** | Remoção do arquivo (PR de correção), padrão `loadtest/resultado*.json` no `.gitignore` e alerta encerrado como *Revoked* |
| **Prevenção** | Guardar apenas a saída de texto do k6; checar `eyJ` (início de todo JWT) antes de versionar resultados; segredos nunca no retorno de `setup()` salvo em arquivo |
| **Observação** | O token continua no histórico do Git, mas é inútil após a rotação do segredo; não foi necessário reescrever o histórico |

---

## 7. Operação segura

### 7.1 Checklist antes de cada release
- [ ] Pipeline verde (lint, SAST, testes, migrações, cobertura mínima, Trivy sem CRITICAL)
- [ ] Code scanning (CodeQL) sem alertas altos ou críticos abertos
- [ ] Dependabot sem alertas **altos e críticos** abertos
- [ ] Secret Scanning sem alertas abertos
- [ ] `.env` de produção sem valores de exemplo; `JWT_SECRET` forte
- [ ] Nenhuma conta semente com a senha padrão (a migração para com erro em produção se houver)
- [ ] Origem do frontend em `CORS_ORIGINS` e no OAuth do Google conferidas
- [ ] `CHANGELOG.md` e tag `vX.Y.Z` atualizados
- [ ] Portas 22, 80 e 443 como únicas abertas ao público, com 80 e 443 só para as faixas da Cloudflare
- [ ] Último backup enviado ao Object Storage sem `ERRO` em `~/backups/backup.log`

### 7.2 Rotação de segredos (na VM, em `~/gestao-uep-animais`)
```bash
sed -i "s|^JWT_SECRET=.*|JWT_SECRET=$(openssl rand -hex 48)|" .env
docker compose up -d
```
Isso encerra todas as sessões e exige novo login.

---

## 8. Riscos conhecidos e plano de tratamento

Situação em 09/12/2026 dos riscos levantados na versão 1.0 (11/11/2026):

| # | Risco | Prioridade | Situação |
|---|---|---|---|
| 1 | Contas semente com senhas padrão em produção | Alta | ✅ Tratado: login com a senha padrão é recusado em produção, e a migração para com erro se ainda houver uma (ADR 0020) |
| 2 | Sem limite de tentativas de login nem bloqueio | Alta | ✅ Tratado: 5 falhas por conta ou 200 por IP em 15 min, com bloqueio crescente (ADR 0006) |
| 3 | Senha mínima de 6 caracteres e sem MFA | Média | 🟡 Em parte: política de 8 a 72 bytes com letra, número e lista de senhas conhecidas. **MFA continua aberto** |
| 4 | Token em `localStorage` e sem cabeçalhos de segurança | Média | ✅ Tratado: cookie `HttpOnly` (ADR 0010), CSP estrita (ADR 0011) e cabeçalhos no Caddy e na API |
| 5 | Sem `helmet` na API | Baixa | ✅ Tratado: cabeçalhos de segurança definidos na própria API (`middlewares/seguranca.js`) |
| 6 | Contêineres como `root` | Média | ✅ Tratado: frontend, backend e dados rodam sem root |
| 7 | Portas 3000, 5000 e 8080 publicadas no host | Média | ✅ Tratado: em produção só o Caddy publica portas (80 e 443) |
| 8 | Sem backup automatizado | Alta | ✅ Tratado: backup diário, cópia criptografada fora da VM e teste de restauração (ADR 0014) |
| 9 | Logs sem rotação nem retenção | Média | 🟡 Em parte: rotação de 3 × 10 MB por contêiner e 14 dias no Grafana Cloud. **Prazo formal de retenção a definir com o DPO** |
| 10 | Sem observabilidade | Média | ✅ Tratado: métricas, logs e traces no Grafana Cloud (ADR 0017) |
| 11 | Sem política de retenção nem autoatendimento do titular | Média | 🟡 Em parte: **Meu perfil** mostra os dados, troca a própria senha e apaga a própria conta. **Falta a política de retenção** |

Riscos que continuam abertos ou são limitações aceitas:

| # | Risco | Prioridade | Tratamento proposto |
|---|---|---|---|
| 12 | Sem segundo fator (MFA), nem para a Diretoria | Média | Avaliar TOTP para a Diretoria |
| 13 | SMTP não configurado em produção: "Esqueci minha senha" responde 503 | Média | Usar uma conta de e-mail institucional quando o IFPE liberar; até lá, a senha é redefinida pelo gestor ou pelo `redefinir-senha.js` na VM |
| 14 | Política formal de retenção de dados e de logs | Média | Definir com o DPO do IFPE |

---

## 9. Referências
- LGPD, Lei nº 13.709/2018, e Resolução CD/ANPD nº 15/2024
- OWASP Top 10 e OWASP ASVS
- NIST SSDF (SP 800-218)
- Documentos do projeto: Guia de Boas Práticas de Desenvolvimento Seguro, Modelagem de Ameaças, Guia de Execução/Configuração/Deploy/Operação
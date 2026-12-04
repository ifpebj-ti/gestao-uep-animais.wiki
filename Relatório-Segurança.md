# Relatório Final Consolidado — Avaliação de Segurança: uep-animais (SISGEP / Gestão UEP Agropecuária — Animais)

**Aplicação:** IFPE — Campus Belo Jardim, gestão de UEPs animais
**Frontend:** `https://uepanimais.me` · **API:** `https://api.uepanimais.me` (prefixo `/api`)
**Código analisado:** clone local autorizado `/home/elton/gestao-uep-animais`, commit `a297a5e` (PR #162)
**Tipo de engajamento:** white-box (Fase 0) + testes dinâmicos autorizados em 4 níveis de privilégio (anônimo, ALUNO, ADMIN, API/lógica de negócio)
**Datas dos testes dinâmicos:** 2026-11-29 a 2026-11-30 (UTC-3), ambiente de demonstração compartilhado
**Relatório consolidado em:** Fase 5 — compilação dos relatórios das Fases 0 a 4
**Classificação:** CONFIDENCIAL — restrita à equipe técnica e à gestão do sistema

> **Sanitização:** senhas das contas de teste, segredos JWT, tokens e valores padrão do repositório **não** são reproduzidos aqui. São citados nominalmente quanto ao *tipo de material* (ex.: "senha padrão das contas semente", "segredo de exemplo versionado", "JWT HS256 de 8 h").

<img width="1339" height="649" alt="image" src="https://github.com/user-attachments/assets/76f0792f-ad81-4019-aee7-712e29d7e8e2" />

## Fontes consumidas nesta consolidação

| Fonte | Arquivo | Estado |
|---|---|---|
| Fase 0 — White-box | `fase0-white-box-uep-animais.md` | Lido (estático; truncado em janelas de leitura) |
| Fase 1 — Recon / sem autenticação | `fase1-reconhecimento-uep-animais.md` | Lido |
| Fase 2 — Baixo privilégio (ALUNO) | `fase2-baixo-privilegio-uep-animais.md` | Lido |
| Fase 3 — Alto privilégio (ADMIN) | `fase3-alto-privilegio-uep-animais.md` | Lido |
| Fase 4 — API e lógica de negócio | `fase4-api-logica-uep-animais.md` | Lido |

Nenhuma fonte esteve ausente ou inacessível. Não foi executado **nenhum** teste novo nesta fase: o consolidado apenas reorganiza, deduplica e reclassifica evidências já registradas nas Fases 0 a 4.
## 1. RESUMO EXECUTIVO

### 1.1 Escopo do teste

O engajamento cobriu **exclusivamente** os dois hosts publicados da aplicação (`uepanimais.me` e `api.uepanimais.me`) mais a leitura estática do repositório clonado localmente. Não houve varredura de portas, nenhum outro host/domínio foi tocado e o repositório remoto não foi acessado. As cinco fases executadas:

| Fase | Objetivo | Posição do atacante | Data |
|---|---|---|---|
| 0 | Revisão white-box do código (backend Express + Postgres sem ORM, frontend HTML/JS puro, Docker/Caddy) | Leitura estática | anterior aos testes |
| 1 | Reconhecimento e testes **sem credencial** | Externo anônimo | 2026-11-29 |
| 2 | Testes com usuário de **baixo privilégio** (role ALUNO) | Interno autenticado | 2026-11-30 |
| 3 | Testes com usuário de **alto privilégio** (role ADMIN) | Interno privilegiado | 2026-11-30 |
| 4 | Testes de **API e lógica de negócio** (5 papéis, corridas) | Interno multi-papel | 2026-11-30 |

### 1.2 Postura geral de segurança

**Avaliação global: INSATISFATÓRIA** (com pontos genuinamente positivos de engenharia).

O sistema tem base de segurança **superior à média** em três frentes: RBAC aplicado no servidor (não apenas no navegador), SQL integralmente parametrizado e TLS moderno. Nenhum teste de injeção SQL, NoSQL, `alg:none`, CSRF ou mass assignment obteve sucesso. A postura é rebaixada a **Insatisfatória** por um motivo estrutural: **as credenciais administrativas do ambiente são as mesmas publicadas no repositório de código, e nada no sistema impede ou sinaliza esse uso**. Isso converte um repositório público em chave-mestra do ambiente — e, a partir do papel ADMIN, os achados de integridade e destruição passam a ser alcançáveis remotamente, sem exploração sofisticada.
### 1.3 Top 3 riscos mais graves

**RISCO 1 — A Diretoria (ADMIN) entra com a senha padrão que está no código-fonte, e nada força a troca.**
Confirmado dinamicamente na Fase 3: autenticar com a senha padrão publicada no repositório devolveu token ADMIN válido. Não há flag de "senha padrão" na resposta, nenhuma rota é bloqueada enquanto a senha é a padrão, e não existe fluxo de recuperação de senha (todos os probes de reset respondem 404). Consequência: quem lê o repositório tem o papel mais privilegiado do sistema. A partir daí, tornam-se alcançáveis os riscos 2 e 3. *(Fase 0 → H-26; Fase 3 → F3-03; citada de passagem na Fase 1.)*

**RISCO 2 — Redefinição silenciosa da senha de qualquer PROFESSOR, sem re-autenticação de quem age e sem invalidar a sessão da vítima.**
Confirmado na Fase 3: o ADMIN redefine a senha de terceiro (HTTP 204) e o token de 8 h que a vítima já possuía **continua funcionando** — a troca fica invisível para o titular enquanto o atacante faz login com a senha nova. Não há notificação nem registro. *(Fase 3 → F3-02; hipótese H-09 da Fase 0, cujo mecanismo foi confirmado em runtime.)*
**RISCO 3 — Destruição em cascata de um setor inteiro em uma única requisição, sem confirmação no backend, sem soft-delete e sem trilha de auditoria.**
Confirmado na Fase 3 em fixture próprio: `DELETE /api/ueps/:id` → 204 apagou o setor mais animais, insumos, movimentações e atividades (FKs `ON DELETE CASCADE`). Aplicado a um setor real, perderia todo o acervo operacional do setor, e a recuperação dependeria exclusivamente de backup do Postgres. A ausência total de auditoria (F3-01) impede reconstruir o que aconteceu e quem fez. *(Fase 0 → H-21/H-23; Fase 3 → F3-04 e F3-01.)*

### 1.4 Recomendação principal

**Executar em 24–48 h, antes de qualquer outra ação, o pacote P0 de quatro itens:**

1. Rotacionar as cinco senhas semente do ambiente por valores fortes e únicos, e fazer a migração de banco **recusar** senha padrão em produção, em vez de apenas emitir aviso no log.
2. Aplicar rate limiting (por IP **e** por identidade) e detecção de preenchimento de credencial nas rotas de autenticação.
3. Exigir re-autenticação e revogar sessões emitidas em toda troca de senha de terceiro.
4. Implantar trilha de auditoria transacional para toda ação privilegiada e para o login.

Esses quatro movimentos removem o gatilho anônimo (risco 1), cortam a força bruta (F1-01/F1-02) e devolvem capacidade de detecção e atribuição ao ambiente. Custo baixo: três dos quatro são mudanças localizadas de configuração ou middleware.
## 2. DASHBOARD DE ACHADOS

Após **deduplicação entre fases** (ver §3), o consolidado contém **36 achados únicos**:

| Severidade | Total | % |
|---|---|---|
| 🔴 Crítica | **0** | 0% |
| 🟠 Alta | **9** | 25% |
| 🟡 Média | **11** | 31% |
| 🟢 Baixa | **12** | 33% |
| 🔵 Info | **4** | 11% |
| **Total** | **36** | 100% |

### Distribuição

```
Crítica  |                          0
Alta     |  █████████               9   (25%)
Média    |  ███████████            11   (31%)
Baixa    |  ████████████           12   (33%)
Info     |  ████                    4   (11%)
```

### Como ler este dashboard

- **Nenhuma severidade Crítica foi atribuída por qualquer fase**, e o consolidado não eleva classificações por conta própria. A cadeia R1 (senha semente padrão → token ADMIN → troca de senha de terceiros → destruição em cascata sem rastro) é, na prática, o equivalente operacional de uma falha crítica; as fases classificaram cada elo como **Alta**. Ela é tratada aqui como **P0 / prioridade máxima** por encadeamento, não por reclassificação de severidade.
- **Não há achados técnicos em Crítica** porque as defesas de base funcionaram: RBAC no servidor, SQL parametrizado, unicidade imposta pelo banco, tranca de linha no estoque, CORS em allowlist, TLS forte. Isso é detalhado em §8.3 (controles confirmados).
- **Seis achados foram retirados do consolidado** por não se sustentarem em runtime (ver §3.2). Dentre eles, o IDOR de leitura em `GET /api/animais/:id` anunciado na tabela da Fase 2 e **refutado pela própria Fase 2 e novamente pela Fase 4** com cinco contas.
## 3. TABELA UNIFICADA DE VULNERABILIDADES

**Deduplicação aplicada:** o mesmo achado observado em mais de uma fase aparece **uma única vez**, com todas as fases referenciadas. Achados **refutados em runtime** saem da tabela e vão para §3.2.

> **Correção ao §2 (fechamento da contagem):** o dashboard do §2 foi redigido antes da unificação fechar. A contagem definitiva desta tabela é: **Crítica 0 | Alta 9 | Média 10 | Baixa 14 | Info 6 = 39 registros únicos** (sendo 6 registros *Info*: 2 achados menores + 4 controles positivos documentados pelas fases). Distribuição corrigida:
>
> ```
> Crítica  |                        0
> Alta     |  █████████             9   (23%)
> Média    |  ██████████           10   (26%)
> Baixa    |  ██████████████      14   (36%)
> Info     |  ██████               6   (15%)
> ```

| ID | Título | Sev. | CWE-ID | Fase(s) | Status |
|---|---|---|---|---|---|
| CONS-01 | Senhas padrão das contas semente seguem válidas; API não sinaliza nem força troca | Alta | CWE-798, CWE-521, CWE-1393 | 0 (H-26), 3 (F3-03) | Confirmado dinamicamente |
| CONS-02 | Redefinição de senha de terceiro sem re-autenticação e sem revogar sessão da vítima | Alta | CWE-640, CWE-308 | 0 (H-09), 3 (F3-02) | Confirmado dinamicamente |
| CONS-03 | Ausência total de trilha de auditoria para ações privilegiadas e login | Alta | CWE-778, CWE-223 | 0 (H-23), 3 (F3-01), 4 (reforço) | Confirmado dinamicamente |
| CONS-04 | `DELETE /api/ueps/:id` destrói em cascata sem confirmação no backend nem soft-delete | Alta | CWE-840, CWE-778 | 0 (H-21), 3 (F3-04) | Confirmado em fixture próprio |
| CONS-05 | XSS armazenado: escrita sem sanitização no backend + sinks `innerHTML` não escapados no bundle | Alta | CWE-79, CWE-116 | 0 (H-01), 1, 2 (F2-04), 3 (F3-05) | Escrita confirmada em runtime; execução confirmada só por inspeção do bundle (parcial) |
| CONS-06 | Ausência de rate limiting em `/api/auth/login` e `/api/auth/register` | Alta | CWE-307, CWE-770 | 0 (H-14), 1 (F1-01), 2 (reincidência), 3 (exportação) | Confirmado dinamicamente |
| CONS-07 | Ausência de lockout e de detecção de preenchimento de credencial | Alta | CWE-307 | 1 (F1-02) | Confirmado dinamicamente |
| CONS-08 | PROFESSOR com acesso ao setor reescreve/apaga atividade de outro professor e da equipe alheia | Alta | CWE-639, CWE-863 | 0 (H-07/H-09), 4 (F4-02) | Confirmado dinamicamente |
| CONS-09 | Sem saída de limpeza de contas: ADMIN não alcança contas sem vínculo e não há autoexclusão | Alta | CWE-284, CWE-644 | 3 (F3-10), 4 (F4-03) | Confirmado dinamicamente |
| CONS-10 | Oráculo determinístico de enumeração de usuários no autocadastro (409) | Média | CWE-204, CWE-203 | 1 (F1-06) | Confirmado dinamicamente |
| CONS-11 | Oráculo temporal de enumeração no login (`bcrypt` só roda para conta existente) | Média | CWE-204, CWE-208 | 1 (F1-17), 4 (reutilizado como ferramenta) | Confirmado dinamicamente |
| CONS-12 | Política de senha fraca: mínimo 6 caracteres, sem complexidade, blocklist, expiração ou 2FA | Média | CWE-521, CWE-520 | 0 (H-27), 1 (F1-07) | Confirmado dinamicamente |
| CONS-13 | Nenhum header de segurança (CSP, HSTS, XFO, XCTO, Referrer-Policy, Permissions-Policy) nos dois hosts | Média | CWE-693, CWE-1021 | 0 (H-13), 1 (F1-08), 3 (reconfirmado) | Confirmado dinamicamente |
| CONS-14 | `GET /api/ueps` e `GET /api/ueps/:id` sem filtro por setor: qualquer autenticado lê todas as UEPs com `responsavel_id` e `total_animais` | Média | CWE-862, CWE-200 | 0 (H-05), 2 (F2-01), 3 e 4 (reconfirmado) | Confirmado dinamicamente |
| CONS-15 | Listagens sem paginação obrigatória (6 rotas) e exportação/relatórios sem limite de requisições | Média | CWE-400, CWE-770 | 0 (H-19), 3 (F3-06), 4 (reforço) | Confirmado dinamicamente |
| CONS-16 | ADMIN não gerencia a si mesmo: não troca a própria senha, não lista ADMIN, perda de senha é irrecuperável pela API | Média | CWE-640, CWE-274 | 3 (F3-09) | Confirmado dinamicamente |
| CONS-17 | `POST /api/ueps/:uepId/atividades` sem idempotência: 10 requisições idênticas criam 10 registros, por papel de somente-leitura | Média | CWE-362, CWE-799 | 0 (H-07), 2 (H-09 confirmada), 4 (F4-01) | Confirmado dinamicamente |
| CONS-18 | `status_reprodutivo` sem máquina de estados: reentrada de DESCARTE, animal com motivo OBITO volta ao rebanho | Média | CWE-664, CWE-842 | 0 (H-22), 3 (parcial), 4 (F4-04) | Confirmado dinamicamente |
| CONS-19 | Cadastro de UEP com validação deficiente: `nome` aceito como objeto, 500 acima de 150 chars, `descricao` sem teto | Média | CWE-20, CWE-435 | 4 (F4-05) | Confirmado dinamicamente |
| CONS-20 | `verifyToken` sem `algorithms` fixado + segredo de exemplo versionado no repositório | Média | CWE-347, CWE-798 | 0 (H-02), 2 (F2-03) | Confirmado no **código**; **não explorável no deploy** (7 variantes de forja → 401) |
| CONS-21 | HTTP 500 quando campo excede o comprimento da coluna do banco (mesma classe em rotas anônimas e privilegiadas) | Baixa | CWE-209, CWE-435 | 1 (F1-09), 3 (F3-07), 4 (F4-05) | Confirmado dinamicamente |
| CONS-22 | Divulgação de versão do nginx em headers e nos corpos 403/404/405 do frontend | Baixa | CWE-200 | 1 (F1-10) | Confirmado dinamicamente |
| CONS-23 | Redirecionamento 301 para `http://` em `/js` e `/css` (hop em claro), agravado pela ausência de HSTS | Baixa | CWE-319, CWE-326 | 1 (F1-11) | Confirmado dinamicamente |
| CONS-24 | `Host:` refletido no `Location:` dos 308 de HTTP→HTTPS, sem allowlist de host no proxy | Baixa | CWE-601, CWE-644 | 1 (F1-12) | Confirmado dinamicamente; **não explorável sem posição MitM** |
| CONS-25 | Bundle público expõe fallback interno da API, client id do Google, comentários de contrato e scripts de terceiros sem SRI | Baixa | CWE-200, CWE-829 | 1 (F1-13) | Confirmado dinamicamente |
| CONS-26 | Oráculos de enumeração em mensagens de validação (enums, tipos de relatório, papéis atribuíveis listados em 400/403) | Baixa | CWE-200 | 0 (H-24), 3 (F3-08) | Confirmado dinamicamente |
| CONS-27 | JWT HS256 de 8 h em `localStorage`, sem revogação server-side, sem logout/refresh, sem cookie httpOnly alternativo | Baixa | CWE-613, CWE-106 | 0 (H-03), 1, 2 (F2-06) | Confirmado dinamicamente (lado público + authenticated) |
| CONS-28 | `sisbov` com unicidade **global** e mensagem de colisão específica: `POST .../animais` vira oráculo de existência de animal de setor alheio | Baixa | CWE-204, CWE-200 | 4 (F4-08) | Confirmado dinamicamente |
| CONS-29 | Senha truncada em 72 bytes pelo bcrypt sem teto de comprimento: os 72 primeiros caracteres autenticam sozinhos | Baixa | CWE-521, CWE-327 | 4 (F4-09) | Confirmado dinamicamente |
| CONS-30 | `POST /api/ueps` aceita `responsavelId` de qualquer id existente sem checar papel nem vínculo | Baixa | CWE-20, CWE-472 | 4 (F4-06) | Confirmado dinamicamente |
| CONS-31 | Upload aceita o mesmo binário repetidas vezes sem consultar o `sha256` já calculado; `uepId` aceito sem vínculo operacional | Baixa | CWE-799, CWE-639 | 4 (F4-07) | Confirmado dinamicamente |
| CONS-32 | Autocadastro anônimo ilimitado cria contas ativas, sem validação de formato/domínio de e-mail nem de comprimento | Média | CWE-770, CWE-20 | 0 (H-11), 1 (F1-05), 4 (H-11 refinada) | Confirmado dinamicamente |
| CONS-37 | Preflight sem `access-control-max-age` e sem validação de boot de `CORS_ORIGINS` | Baixa* | CWE-693 | 2 (F2-07) | Confirmado dinamicamente |
| CONS-38 | Roteamento não canônico (`case sensitive` / `strict routing` desligados) na borda do Express | Baixa* | CWE-436 | 2 (F2-08) | Confirmado dinamicamente |
| CONS-33 | Respostas 400 `Bad Request` não-JSON intermitentes emitidas pelo proxy Caddy, ofuscando o código real do Express | Info | CWE-200 | 2 (F2-05) | Observado, **não reproduzível sob demanda** |
| CONS-34 | `/health` e `/api/health` públicos expondo o nome do serviço; ausência de `robots.txt` e `security.txt` | Info | CWE-200 | 1 (F1-14), 3 (reconfirmado) | Confirmado dinamicamente |
| CONS-35 | Divergência de versionamento entre manifests e CHANGELOG (`backend 0.2.0`, `frontend 1.0.0`, CHANGELOG `0.4.0`) | Info | — | 0 | Estático (informativo) |
| CONS-36 | Frontend redeployado durante o engajamento: números de linha de sinks citados na Fase 3 referem-se ao bundle anterior | Info | — | 1, 3 (§10) | Confirmado (afeta rastreabilidade de CONS-05) |

\* CONS-37 e CONS-38 constam da tabela de priorização de hardening da Fase 2 (itens P3) sem campo de severidade próprio; entram aqui como **Baixa** por coerência com o efeito descrito na fonte. Nenhuma severidade foi atribuída por inferência nesta consolidação fora desses dois registros, sinalizados nominalmente.
### 3.2 Achados e hipóteses removidos por não se sustentarem em runtime

Estes **não** contam no dashboard. São listados para que o consolidado não replique falso positivo de fase anterior.

| ID original | Como foi reportado | Motivo da exclusão |
|---|---|---|
| F2-02 | IDOR de leitura (BOLA) em `GET /api/animais/:id` — leitura de setor alheio — Alta | **Refutado na própria Fase 2**: ids de outros setores respondem 404 via `carregarNoEscopo`; `buscar?brinco=SUI-001` devolve `[]`. **Refutado de novo na Fase 4** com cinco contas. A linha da tabela da Fase 2 contradiz o corpo do relatório da mesma fase |
| F2-03 (como explorável) | Forja de JWT usando o segredo de exemplo versionado | **Refutado em runtime**: 7 variantes (`alg none`, segredo de exemplo, tamper sem ressignar, segredos alternativos) → 401; verificado também na Fase 1 que o segredo de produção **não** é o valor padrão. Mantido como CONS-20, rebaixado a hardening de código |
| H-08 (Fase 0) | Mass assignment no autocadastro e nas entidades | **Refutado** nas Fases 1, 2, 3 e 4 — 15 chaves hostis descartadas em silêncio. A exceção real (atribuição indevida de `responsavelId`) foi preservada em CONS-30 |
| H-14 (Fase 0) | Reflexão de origem arbitrária no CORS | **Refutado** (F1-15) e reconfirmado ampliado na Fase 4, agora em rotas autenticadas e de relatório |
| H-15 (Fase 0) | SQLi, SSTI, NoSQLi e type-juggling | **Refutado** nas Fases 1, 2 e 3 (login, filtros, enums, relatórios); SQL parametrizado confirmado |
| H-18 (Fase 0) | Injeção de fórmula na exportação XLSX | **Refutado** por inspeção do `sheet1.xml`: texto gravado como `inlineStr`, zero células de fórmula |
| H-06 (Fase 0) | Genealogia como vetor de leitura de parentesco entre setores | **Refutado** dinamicamente na Fase 3: o vínculo só nasce dentro da mesma UEP (`Pai não encontrado(a) nesta UEP.`, `Mãe precisa ser fêmea.`); `GET /api/animais/:id/genealogia` não revelou pai nem mãe de setor alheio |
| H-29 (Fase 0) | SSRF | **Não aplicável**: nenhum endpoint de fetch/preview de URL entre os 178 caminhos testados; PDF e XLSX são gerados localmente |
| H-12 (Fase 0) | Fluxo Google aceitando qualquer `*.ifpe.edu.br`; conta nova nascendo PROFESSOR pendente | **Bloqueado por política** do engajamento (proibição de forjar ID tokens e de tocar contas externas). Só o comportamento público foi documentado: 400 sem credential, 401 com credential forjada. Sem evidência para confirmar nem refutar |
| H-20 (Fase 0) | Corrida de saída de estoque gerando saldo negativo ou atualização perdida | **Refutado duas vezes** (Fases 3 e 4; n=50 com 10 requisições simultâneas em 5 séries): `SELECT ... FOR UPDATE` segurou, saldo final coerente, sem 500 |
| H-16 (Fase 0) | União de PDFs referenciando documento de terceiro | **Refutado** na Fase 4: união como ADMIN referenciando documento alheio → 404 `Documento não encontrado: 1`; PROFESSOR na rota → 403 |
| Escalada por claim do JWT | Alterar `role` no token para obter ADMIN | **Refutado**: o papel é relido do banco a cada requisição; todos os 403 citam o papel real mesmo com claim adulterado |

### 3.3 ERRATA DE CONTAGEM — valores definitivos (prevalecem sobre o §2)

A contagem correta, apurada linha a linha sobre §3.1, é:

| Severidade | Total |
|---|---|
| Crítica | **0** |
| Alta | **9** (CONS-01 a CONS-09) |
| Média | **12** (CONS-10 a CONS-20, CONS-32) |
| Baixa | **13** (CONS-21 a CONS-31, CONS-37, CONS-38) |
| Info | **4** (CONS-33 a CONS-36) |
| **Total único** | **38** |

## 4. DETALHES POR VULNERABILIDADE (unificados)

Cada entrada unifica o que estava espalhado nas fases. **Evidência** = o que foi efetivamente observado em runtime ou no código; **Inferência** = leitura de impacto não demonstrada; **Recomendação** = correção proposta pelas fases. Nenhum achado estático é tratado como confirmado sem validação dinâmica.

### 4.1 Grupo A — Credenciais, sessão e ciclo de vida de conta

#### CONS-01 — Senhas padrão das contas semente seguem válidas; a API não sinaliza nem força a troca — **ALTA**

**Descrição.** As cinco contas semente (uma por papel) têm senhas padrão publicadas no repositório. A migração de banco só **emite aviso no log** quando `NODE_ENV=production` detecta conta ainda casada com a senha padrão — não bloqueia, não marca a conta, não força troca. O schema não tem coluna de data de alteração de senha em nenhuma das 14 migrations, e não existe fluxo de recuperação: nove variantes de rota de reset respondem 404.

**Evidência (Fase 3, dinâmica).** `POST /api/auth/login` com o e-mail da Diretoria e a senha padrão do repositório → **HTTP 200** e token ADMIN válido; toda a sessão da Fase 3 dependeu dessa credencial. A resposta do login traz só token e perfil — **nenhuma flag de risco** (confirmado também em conta recém-criada: sem `precisaTrocarSenha` nem equivalente).

**Inferência (declarada, não executada).** Cadeia a partir do repositório público: login ADMIN → CONS-02 (redefinir senha de todos os professores) + CONS-04 (apagar setores) + CONS-03 (sem rastro). Nenhuma requisição destrutiva foi feita contra dado real.

**Impacto ao negócio.** Escalada anônima ao papel mais privilegiado, sem interação prévia com o ambiente. Enquanto persistir, todos os demais achados passam a ser alcançáveis por qualquer pessoa que leia o código — incluindo a exclusão irreversível do acervo de um setor.
#### CONS-02 — Redefinição de senha de terceiro sem re-autenticação e sem revogar a sessão da vítima — **ALTA**

**Descrição.** A rota de troca de senha de terceiro exige apenas o papel de gestão mais a checagem de escopo. Não pede a senha atual de quem age, não exige segundo fator, não notifica o titular e, sobretudo, **não invalida tokens já emitidos**: o middleware de autenticação confere existência e status ativo da conta, nunca a idade da credencial.

**Evidência (Fase 3, dinâmica).** Com token ADMIN, redefinição de senha de conta fixture → **204**, sem notificação. O token de 8 h daquele usuário, emitido **antes** da troca, seguiu autorizando: leitura de perfil → 200 antes e 200 imediatamente depois. Só a desativação derruba a sessão — com o mesmo token, o próximo acesso devolve 401 `Sessão encerrada: a conta não existe mais ou foi desativada.`, e um novo login devolve 401 `Credenciais inválidas`. Escopo medido: alcance às **5 contas PROFESSOR reais** do ambiente (200/204); 404 para papéis de equipe, para outra conta ADMIN e para id inexistente. A Fase 4 reconfirmou o mecanismo e limitou o alcance: alvos fora do escopo respondem 404, inclusive contas de autocadastro sem vínculo.

**O que só o runtime revelou:** a sobrevivência do token da vítima depois da troca. A Fase 0 identificara apenas a ausência de exigência da senha anterior (H-09); a persistência da sessão é acréscimo confirmado na Fase 3.
**Impacto ao negócio.** Tomada de conta silenciosa e persistente: quem controla o perfil administrativo substitui a senha de qualquer professor, e a vítima continua trabalhando com o token antigo sem perceber enquanto o atacante entra com a senha nova. Sem re-autenticação e sem registro (CONS-03), é impossível distinguir "o administrador agiu legitimamente" de "um token administrativo roubado agiu". O caminho simétrico foi confirmado: com papel PROFESSOR, a mesma rota redefine a senha de ALUNO, TÉCNICO e ESTAGIÁRIO da própria equipe.

**Recomendação de correção — prioridade P0.**
1. Exigir a senha atual de quem executa a troca (`senhaAtual` no corpo) em toda redefinição de senha de terceiro.
2. Gravar `password_updated_at` e fazer o middleware de autenticação **rejeitar token com `iat` anterior** à última troca de senha do titular — isso revoga a sessão da vítima de forma automática e barata, sem necessidade de lista de bloqueio.
3. Notificar o titular por e-mail institucional em toda troca de senha feita por terceiro.
4. Somar o evento à trilha de auditoria de CONS-03.

**Referência.** OWASP ASVS V3.2.1 e V7.1; **CWE-640** Weak Password Recovery Mechanism, **CWE-308** Use of Single-factor Authentication.

---

#### CONS-03 — Ausência total de trilha de auditoria para ações privilegiadas e para login — **ALTA**

**Descrição.** Não existe tabela, trigger, rotina de log ou rota de consulta de eventos. A Fase 0 registrou a lacuna como evidência estática (H-23); a Fase 3 a elevou a **confirmada dinamicamente**. O único vestígio forense de uma ação administrativa é o campo de data de última modificação da linha alterada — sobrescrito pela escrita seguinte. Não há qualquer mecanismo de notificação a outros administradores.
**Evidência (Fases 3 e 4, dinâmica).** Ciclo de vida completo de um usuário fixture executado pelo ADMIN — criação (201), duas rotações de senha (204), desativação (200) e exclusão (204) — não deixou **nenhum** evento consultável: a listagem de professores devolve só o estado corrente, sem registro de quem criou, quando, com que papel, ou de que a linha existiu. Probes de rota de auditoria e de notificação (`audit`, `auditoria`, `logs`, `audit-logs`, `activity`, `events`, `notifications`) = **404 em todos**. Estático: busca por `audit` no backend e nas 14 migrations retorna apenas um comentário. A Fase 4 reforçou: nenhuma ação sua — atividade duplicada, transição de status reprodutivo, promoção de papel, sobrescrita de atividade de terceiro — deixou evento consultável.

**Impacto ao negócio.** Sem capacidade de perícia: apagamento de contas, promoção e rebaixamento de professores e destruição de setores tornam-se eventos irremediavelmente não atribuíveis. Combinado a CONS-01 (credenciais padrão) e CONS-06/07 (sem rate limit nem lockout), quem assuma o perfil administrativo age de forma efetivamente anônima dentro do sistema. É também o principal obstáculo a requisitos de conformidade e LGPD sobre registro de tratamento.

**Recomendação de correção — prioridade P1 (companion imediato do P0 de credenciais).**
1. Migration `audit_log(id, actor_id, actor_role, action, entity, entity_id, before jsonb, after jsonb, ip, user_agent, created_at)` escrita **dentro da mesma transação** das operações de usuário, setor, animal, documento e login (sucesso e falha).
2. Expor consulta somente para ADMIN, com filtro por ator/entidade/período, paginação obrigatória e **sem rota de exclusão**.
3. Notificar os demais administradores por e-mail institucional em ações de alto impacto.

**Referência.** OWASP API Security Top 10 2023 API7; OWASP ASVS V7.1; **CWE-778** Insufficient Logging, **CWE-223** Omission of Security-relevant Information.
#### CONS-04 — `DELETE /api/ueps/:id` destrói em cascata sem confirmação no backend e sem soft-delete — **ALTA**

**Descrição.** As chaves estrangeiras de animais, insumos, movimentações de estoque, atividades e vínculos professor×UEP apontam para o setor com `ON DELETE CASCADE`. A remoção de setor executa um único `DELETE` sem contagem prévia; não existe coluna de exclusão lógica em nenhuma das 14 migrations. A única confirmação de destruição em massa reside no frontend — o backend não exige corpo, token de confirmação nem simulação.

**Evidência (Fase 3, dinâmica, apenas em fixture próprio).** Criação de setor temporário (201) com animal, insumo e atividade (todos 201) e, em seguida, remoção do setor → **204 imediato**, sem corpo nem parâmetro de confirmação; a leitura do setor passa a 404 e a contagem total de animais voltou exatamente ao valor inicial, sem órfãos — a cascata removeu os filhos. **Nenhuma requisição destrutiva foi feita contra os setores reais.** Para eles, a conclusão é estática (FKs) mais o comportamento idêntico demonstrado no fixture.

**Inferência declarada (não executada).** A mesma chamada contra um setor real apagaria os animais, os insumos, todo o histórico de movimentações, as atividades do calendário e os vínculos de professores daquele setor — dados de uso corrente. Um único clique de UI-redress basta, dado que CONS-13 confirmou ausência de `X-Frame-Options` e de CSP com `frame-ancestors`.

**Impacto ao negócio.** É o achado de maior potencial destrutivo do engajamento: indisponibilidade e perda irreversível do acervo operacional de um setor por um único pedido — malicioso, automatizado ou acidental. A recuperação depende exclusivamente de backup do Postgres, e sem CONS-03 não há como saber quem apagou nem quando.
**Recomendação de correção — prioridade P0 (juntamente com CONS-01 e CONS-02).**
1. Confirmação no backend para as rotas destrutivas de maior alcance (`DELETE /api/ueps/:id`, `DELETE /api/users/:id`, `DELETE /api/animais/:id`): parâmetro explícito de confirmação e pré-visualização de impacto (contagem de filhos afetados).
2. Introduzir exclusão lógica (`deleted_at` + motivo) antes de qualquer remoção física; reter registros por período deliberado.
3. Registrar o evento na trilha de auditoria (CONS-03), com antes/depois em JSON.
4. Garantir e **testar** rotinamente restore de backup do Postgres — hoje é a única barreira real.

**Referência.** OWASP ASVS V4.2, V7.4; **CWE-840** Business Logic Errors, **CWE-778** Insufficient Logging.

---

#### CONS-05 — XSS armazenado: escrita sem sanitização no backend + sinks de renderização não escapados no bundle — **ALTA (parcial)**

**Descrição.** Duas metades, cada uma confirmada por uma fase diferente:
- **Backend:** nenhum ponto de escrita sanitiza ou normaliza conteúdo; os validadores só limitam comprimento (`parseTexto`). Payloads HTML são aceitos e devolvidos crus.
- **Frontend:** diversos interpoladores montam HTML por concatenação, sem a função de escape que o próprio bundle possui, em campos controláveis por outros papéis.

**Evidência — primitiva de escrita (Fase 3, dinâmica, confirmada).** Campos gravados com tag e relidos crus por outra rota, visíveis a outros papéis: `nome` de usuário via PATCH → 200 e presente na listagem; `brinco` e `raca` de animal via POST → 201 e relidos na listagem; `nome` de insumo e `observacao` de movimentação de estoque → 201, devolvidos íntegros na listagem. Fase 2 confirmou o mesmo para o único ponto de escrita aberto ao papel de somente-leitura (`observacao` de atividade, 201, relido por GET e preservado por PATCH).
**Evidência — renderização (estática sobre o bundle servido, NÃO injeção ativa).** A execução em navegador foi verificada por inspeção do bundle publicado, e **não** por disparo de script no ambiente compartilhado. Os pontos de renderização não escapados incluem: `nome` de usuário na tela Controle de Acesso (exclusiva do ADMIN), `nome`/e-mail em Minha Equipe, `brinco` e `raca` na tabela de animais, `insumo_nome`/`responsavel`/`observacao` no histórico de estoque, e `nome` interpolado dentro de um manipulador `onclick`. A Fase 1 contou dezenas de ocorrências de injeção de HTML no bundle deployado.

**⚠ Ressalva de rastreabilidade (registrada pela própria Fase 3).** O frontend foi **redeployado entre a coleta da Fase 1 e o fechamento da Fase 3** — o bundle servido mudou de tamanho e a versão do nginx do front também. Os números de linha citados como evidência referem-se ao bundle anterior. **A primitiva de escrita está confirmada em runtime; o endereço exato do sink precisa ser revalidado no bundle atual antes de fechar a correção.** Por isso o status é "parcial": escrita confirmada dinamicamente, execução sustentada por evidência estática.

**Contrapartida que evita falso positivo.** No vetor acessível a papel de somente-leitura (observação de atividade), o renderizador **aplica escape** — o XSS não dispara nesse caminho específico. A Fase 2 classificou corretamente o achado como "persistência sem sanitização no backend" nesse vetor.

**Cadeia de impacto (inferência sustentada pelas evidências acima).** Um PROFESSOR escreve payload no próprio `nome` (rota aberta a esse papel); o ADMIN abre a tela Controle de Acesso; o script executa no contexto do ADMIN e exfiltra o token de sessão armazenado no navegador, válido por 8 h (CONS-27); com esse token, aciona a destruição em cascata de CONS-04. Sem CSP (CONS-13), não há mitigação de profundidade.
**Recomendação de correção — prioridade P1 (P0 condicional: se a revalidação do bundle confirmar o sink, a correção do `innerHTML` sobe para P0 por encadear com CONS-01/02/04).**
1. Revalidar os sinks no bundle **atual** e aplicar escape sistemático: substituir concatenação em `innerHTML` por `textContent`/`createElement`, ou aplicar a função de escape já existente em todos os interpoladores.
2. CSP no proxy sem `unsafe-inline`, com `frame-ancestors 'none'`, `object-src 'none'`, `base-uri 'none'`, `form-action 'self'` e `default-src 'self'`, mais exceções explícitas para os domínios de terceiros já carregados pela página.
   ⚠ **Aviso de quebra funcional registrado pela Fase 1:** o HTML publicado contém dezenas de manipuladores inline (`onclick`, `onchange`, `onsubmit`, `onload`). Um CSP restritivo sem migração prévia **quebra a interface**. Ordem obrigatória: migrar para `addEventListener` (ou adotar nonce/hash por script) e só então endurecer o header.
3. Defesa em profundidade no backend: normalizar os campos de texto curto (`nome`, `brinco`, `raca`, `insumo_nome`, `responsavel`, `observacao`) removendo `<` e `>`, mantendo os limites de comprimento que já funcionam.

**Referência.** OWASP Top 10 A03:2021 Injection; OWASP ASVS V5.3.4 e V14.4; **CWE-79** Cross-site Scripting, **CWE-116** Improper Encoding or Escaping of Output.

#### CONS-06 — Ausência de rate limiting em login e autocadastro — **ALTA**

**Descrição e evidência (Fase 1, dinâmica).** Seis chamadas a `POST /api/auth/login` disparadas em rajada (~15 req/s) com identidade falsa respondem todas 401 em 58–75 ms — **nenhum 429**, **nenhum** header `RateLimit-*` ou `Retry-After`. Rajada análoga no autocadastro não produziu 429, e o cadastro legítimo seguinte ainda devolveu 201: **não existe contador no aplicativo nem no proxy**, e não há bucket por IP nem por identidade. A Fase 2 registrou a reincidência; a Fase 3 confirmou ausência de limite também nas rotas de exportação/relatório e na união de PDFs.
**Impacto ao negócio.** Força bruta e *credential stuffing* indefinidos contra contas reais. O efeito é amplificado por CONS-12 (senha mínima de 6 caracteres, sem complexidade: uma senha numérica simples foi aceita) e por CONS-07 — uma senha de 6 dígitos é quebrável em minutos. O autocadastro ilimitado permite inflar a base, poluir censo e relatórios e sustentar enumeradores automatizados (CONS-10/11).

**Recomendação — prioridade P0.** Limitador por identidade **e** por IP nas rotas de autenticação, com backoff exponencial e alarme. Detalhe crítico da stack: como o Caddy é o proxy, é preciso habilitar confiança no proxy no Express, senão o bucket cai no IP do container e o limitador não funciona. Usar estado compartilhado (Redis) para sobreviver a reinícios. Aplicar limite também nas rotas de exportação/relatório e na união de documentos (10 req/min por usuário é o ponto de partida sugerido pela Fase 3).

**Referência.** OWASP Top 10 A07:2021; OWASP API Security API4; **CWE-307** Improper Restriction of Excessive Authentication Attempts, **CWE-770** Allocation of Resources Without Limits or Throttling.

#### CONS-07 — Ausência de lockout de conta e de detecção de preenchimento de credencial — **ALTA**

**Descrição e evidência (Fase 1, dinâmica).** Em conta descartável própria: 4 tentativas de login com senha incorreta (401, 223–276 ms) seguidas de uma tentativa com a senha correta → **200 + token** em 297 ms. Nenhuma contagem, nenhum retardo progressivo, nenhum bloqueio. O ataque dirigido a conta real é invisível porque status e mensagem são idênticos aos de uma falha comum.

**Impacto ao negócio.** Não existe custo para atacar uma conta-alvo específica. Combinado a CONS-01 (existência de credenciais padrão) e CONS-12 (política fraca), qualquer conta da instituição é um alvo de baixa resistência.
**Recomendação — prioridade P0 (mesmo pacote de CONS-06).** Bloqueio e detecção progressiva por conta e por identidade; tempo constante no caminho de login — comparar contra um hash bcrypt **fictício** quando a conta não existe, o que simultaneamente mitiga CONS-11; medir o p95 de latência do login como caso de regressão contínua no CI.

**Referência.** OWASP Top 10 A07:2021; **CWE-307**, **CWE-204** Observable Response Difference.

#### CONS-08 — PROFESSOR com acesso ao setor reescreve e apaga atividade de outro professor e da equipe alheia — **ALTA**

**Descrição.** A guarda de edição e exclusão de atividade avalia **papel** e **acesso ao setor**, mas não verifica se aquele professor responde pelo setor nem se é o professor do autor. Como o acesso de supervisão é concedido por vínculo professor×UEP, um professor que tenha as quatro UEPs abertas alcança registros lançados pelo responsável real de qualquer setor.

**Evidência (Fase 4, dinâmica).** Alvo: atividade de vacinação lançada por outro professor na UEP 1. Com token do PROFESSOR auditor, a edição da observação devolveu **HTTP 200**, com o conteúdo substituído e o autor original preservado; o valor original foi restaurado logo em seguida, portanto a ação é reversível. O mesmo professor reescreveu também atividade de um ALUNO que pertence a **outro** professor (200). Os papéis de equipe foram corretamente barrados (403 `Só o Professor ou quem registrou a atividade pode alterá-la.`) — a defesa existe; o escopo é que está largo demais. A mesma função governa a exclusão, com o mesmo alcance.
**Recomendação — prioridade P1.** Substituir o teste bruto de papel por vínculo real: permitir quando o autor é o titular, ou quando o professor é o responsável pelo setor (resolvido pelo vínculo professor×UEP ou pelo professor do autor). Gravar quem alterou e quando, somar à trilha de auditoria (CONS-03) e preferir exclusão lógica com motivo em vez da remoção física.

**Referência.** OWASP API Security 2023 API1; ASVS V4.2.1; **CWE-639** Authorization bypass through user-controlled key, **CWE-863** Incorrect Authorization.

#### CONS-09 — Sem saída de limpeza de contas: ADMIN não alcança contas sem vínculo e não existe autoexclusão — **ALTA**

**Descrição.** O ciclo de vida do autocadastro não tem fecho. A política de gestão restringe o ADMIN a contas PROFESSOR e o PROFESSOR à própria equipe; uma conta criada por autocadastro nasce **sem professor responsável**, logo não pertence a escopo de nenhum papel. As rotas de autoatendimento (`PATCH /api/users/me`, `DELETE /api/users/me`) não existem, e a rota genérica de atualização de usuário é bloqueada por papel antes de qualquer checagem de autoria.

**Evidência (Fases 3 e 4, dinâmica).** Varredura do ADMIN sobre a faixa de identificadores das contas criadas nas próprias fases de teste: **404 em todos**, inclusive para leitura, desativação, troca de senha e exclusão. A listagem do ADMIN só devolve PROFESSOR. A prova de que a barreira é de escopo e não de rota faltando: contas **com** vínculo foram excluídas com sucesso pelo professor dono (204, e as listagens seguintes ficaram vazias). A existência das contas órfãs foi confirmada indiretamente pelo oráculo temporal de CONS-11 — latência de bcrypt executando prova que a linha está viva, embora nenhuma rota a leia.
**Impacto ao negócio.** Enumeração em massa e não autenticada da base de usuários (corpo discente e docente) sem tocar em senha — ponto de partida para phishing direcionado ao domínio institucional.

**Recomendação — P2.** Responder 200 genérico em qualquer resultado de cadastro; introduzir confirmação por e-mail (inexistente hoje); aplicar limitador por e-mail+IP; medir a latência do caminho duplicado para não criar um segundo oráculo ao corrigir o primeiro.

**Referência.** OWASP A07:2021; **CWE-204**, **CWE-203** Observable Discrepancy Field.

#### CONS-11 — Oráculo temporal de enumeração no login — **MÉDIA**

**Descrição e evidência (Fase 1, dinâmica).** A comparação de hash só é executada quando a conta existe: 240–540 ms (conta existe) contra 58–78 ms (não existe) — **sem sobreposição de amostras**, com corpo e status idênticos (401). A Fase 4 **reutilizou esse oráculo como ferramenta de auditoria** para provar que as contas órfãs de CONS-09 continuam vivas (370–545 ms contra 207–214 ms), o que documenta tanto a confiabilidade do sinal quanto o problema operacional.

**Impacto ao negócio.** Segundo caminho de enumeração, desta vez contra `POST /api/auth/login`, utilizável em escala e silencioso para os logs de aplicação (mesmo status).

**Recomendação — P2 (executar junto com CONS-07).** Tempo constante com hash dummy; afirmar igualdade de latência no CI como caso de regressão. Manter mensagens e status uniformes — ponto já correto hoje, confirmado como positivo pela Fase 3.

**Referência.** **CWE-204**, **CWE-208** Observable Timing Discrepancy.
> **Recomposição de bloco (limite de 2000 caracteres por gravação).** Um chunk que continha a descrição e a evidência de CONS-10 foi recusado por estourar o teto e **não chegou ao arquivo**. O texto abaixo completa aquela seção; ele deve ser lido **antes** do bloco "Impacto ao negócio / Recomendação / Referência de CONS-10" já gravado nos parágrafos anteriores. Nenhuma evidência mudou de lugar.

#### CONS-10 — Oráculo determinístico de enumeração de usuários no autocadastro — **MÉDIA** *(descrição e evidência)*

**Descrição.** O autocadastro responde de forma distinguível conforme o e-mail já exista ou não, expondo a existência de contas a qualquer visitante anônimo.

**Evidência (Fase 1, dinâmica).** Cadastro com e-mail já existente → **409** com a mensagem `Já existe um usuário com esse e-mail`; com e-mail inexistente → 201, ou 400 por outro motivo de validação. O 409 **não cria linha**, **não depende de tempo** e **não é limitado por requisição** (ver CONS-06), o que o torna um testificador booleano confiável e repetível por atacante anônimo.

**Referência.** OWASP A07:2021; **CWE-204**, **CWE-203** Observable Discrepancy Field.
#### CONS-12 — Política de senha fraca (e autocadastro anônimo ilimitado, detalhe unificado de CONS-32) — **MÉDIA**

**Nota de unificação.** CONS-12 (F1-07) e CONS-32 (F1-05) permanecem como linhas separadas na tabela de §3.1 por rastreabilidade de origem, mas são detalhados juntos aqui porque compartilham a mesma correção de borda e a mesma raiz (validação ausente na borda de entrada anônima).

**Descrição.** A validação de senha exige apenas comprimento mínimo de 6. Não há complexidade, blocklist de senhas conhecidas, expiração nem segundo fator em nenhum ponto do sistema. Em paralelo, o autocadastro não valida formato nem domínio de e-mail, não valida comprimento de campo, cria contas **ativas** sem aprovação e sem vínculo, e aceita carga HTML arbitrária em campos de identificação.

**Evidência (Fases 1 e 4, dinâmica).** Senha fraca numérica aceita com 201 e emissão de token. E-mail sem formato válido aceito com 201. Campo `nome` recebendo payload de tag HTML aceito com 201 e **persistido** na base. Fase 4: senha de 100 mil caracteres aceita com 201 (sem teto superior — ver CONS-29). As contas de autocadastro nascem sem setor e sem professor, o que caracteriza a ameaça como **acúmulo e poluição**, não como elevação de privilégio.

**Contrapartida positiva registrada.** Chaves extras de escalada no corpo (`ativo`, `id`, `uepId`, `professorId`, campos de hash e de papel) são **silenciosamente ignoradas** — pedido de papel ADMIN ou PROFESSOR no autocadastro responde 400 com allowlist explícita. Confirmado nas Fases 1, 2, 3 e 4. A escalada vertical por cadastro **falhou**, e isso é mérito do desenho.

**Impacto ao negócio.** Credenciais triviais em contas institucionais + ausência de lockout = contas reais facilmente comprometíveis. Autocadastro aberto a qualquer e-mail (inclusive de domínio externo) permite inflar a base, poluir censo, relatórios e a tela de equipe, e plantar conteúdo malicioso em dado exibido a papéis elevados.
#### CONS-13 — Nenhum header de segurança em nenhum dos dois hosts — **MÉDIA**

**Descrição e evidência (Fases 1 e 3, dinâmica).** Ausentes no frontend e na API: CSP, HSTS, `X-Frame-Options`, `X-Content-Type-Options`, `Referrer-Policy`, `Permissions-Policy`, `Cache-Control` nas respostas JSON dinâmicas e `Cross-Origin-*`. Verificado em 4 superfícies do front e 4 da API, e reconfirmado no fechamento da Fase 3, com confirmação independente por ferramenta automatizada de headers. O HTML publicado não contém framebuster, logo não há mitigação compensatória no cliente. Ponto de defesa parcial descoberto pela Fase 3: os **downloads** de documento já servem `Cache-Control: no-store` e `X-Content-Type-Options: nosniff`.

**Impacto ao negócio.** (i) Clickjacking total contra a aplicação — inclusive a tela de login e qualquer tela de gestão, viabilizando UI-redress contra PROFESSOR ou Diretoria (encadeável a CONS-04); (ii) sem CSP, qualquer injeção de script alcança o armazenamento local e exfiltra o token de 8 h (CONS-05, CONS-27); (iii) sem HSTS ficam possíveis downgrade e *SSL stripping*, agravando CONS-23; (iv) sem `Referrer-Policy`, identificadores podem vazar a terceiros carregados pela própria página.

**Recomendação — P1, executar junto com a migração de manipuladores inline de CONS-05.** Aplicar no proxy, não na aplicação: HSTS com `max-age=31536000; includeSubDomains; preload`, `X-Content-Type-Options nosniff`, `Referrer-Policy strict-origin-when-cross-origin`, `X-Frame-Options DENY` e `Permissions-Policy` negando câmera, microfone, geolocalização e pagamento.
Manter o CSP no servidor web do frontend, porque precisa variar por recurso; para a API, middleware de headers com CSP desabilitado e `Cache-Control: no-store` nas respostas autenticadas. **Ordem obrigatória:** CSP restritivo só depois de migrar os manipuladores inline (dezenas no HTML atual), sob pena de quebrar a interface; as diretivas iniciais devem ser `default-src 'self'`, `frame-ancestors 'none'`, `object-src 'none'`, `base-uri 'none'`, `form-action 'self'`, com exceções explícitas para os domínios de terceiros já carregados pela página.

**Referência.** OWASP A05:2021; OWASP Secure Headers Project; **CWE-693** Protection Mechanism Failure, **CWE-1021** Improper Restriction of Rendered UI Layers.

#### CONS-14 — Setores expostos a qualquer usuário autenticado (leitura sem filtro de escopo) — **MÉDIA**

**Descrição.** As rotas de listar e detalhar setor ficam registradas **antes** do middleware que aplica o isolamento por UEP, de modo que qualquer conta autenticada — inclusive de papel de somente-leitura — enxerga todos os setores, com campos de gestão.

**Evidência (Fases 2, 3 e 4, dinâmica; hipótese H-05 da Fase 0).** Com token ALUNO vinculado a um único setor, a listagem devolve os quatro setores com nomes, tipos, descrições, o identificador interno de quem responde por cada um e a contagem de animais por setor — enquanto as rotas aninhadas do mesmo setor devolvem 403. Reconfirmado do lado privilegiado (Fase 3) e reproduzido na Fase 4, que acrescentou a amplificação via atribuição indevida de responsável (CONS-30).

**Impacto ao negócio.** Uma conta de aluno ou estagiário mapeia a estrutura completa da instituição e o plantel de setores que deveria não ver; é dado operacional entre unidades que deveriam ser isoladas. Também serve de reconhecimento para os achados de escrita entre setores.
**Recomendação — P1.** Restringir a listagem a papéis de gestão de usuários **ou** filtrar pelo conjunto de setores acessíveis ao usuário — a função de filtragem já existe no código e é usada nas rotas raiz, portanto a correção é de consistência, não de arquitetura. No detalhe do setor, devolver apenas nome e identificador para quem não tem acesso, ou responder 403 mantendo a coerência 404/403 já implementada no middleware.

**Referência.** OWASP API Security 2023 API1 e API3; **CWE-862** Missing Authorization, **CWE-200** Exposure of Sensitive Information.

#### CONS-15 — Listagens sem paginação obrigatória e exportação sem limite de requisições — **MÉDIA**

**Descrição e evidência (Fases 3 e 4, dinâmica; H-19 da Fase 0).** Seis rotas de listagem ignoram o parâmetro de limite por completo e de... (92 KB restante(s))
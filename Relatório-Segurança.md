# Relatório Final Consolidado — Avaliação de Segurança: uep-animais (SISGEP / Gestão UEP Agropecuária — Animais)

> **Retrato de 30/11/2026.** Este relatório descreve o sistema naquela data e não é atualizado. As correções dos achados CONS-01 a CONS-38 estão no [CHANGELOG](https://github.com/ifpebj-ti/gestao-uep-animais/blob/main/CHANGELOG.md) da versão 0.5.0 e nos ADRs 0006 a 0015; o estado atual dos controles e dos riscos está no [Guia de Segurança e Privacidade](Guia-de-Segurança-e-Privacidade).

**Aplicação:** IFPE — Campus Belo Jardim, gestão de UEPs animais
**Frontend:** `https://uepanimais.me` · **API:** `https://api.uepanimais.me` (prefixo `/api`)
**Código analisado:** clone local autorizado `/home/elton/gestao-uep-animais`, commit `a297a5e` (PR #162)
**Tipo de engajamento:** white-box (Fase 0) + testes dinâmicos autorizados em 4 níveis de privilégio (anônimo, ALUNO, ADMIN, API/lógica de negócio)
**Datas dos testes dinâmicos:** 2026-11-29 a 2026-11-30 (UTC-3), ambiente de demonstração compartilhado
**Relatório consolidado em:** Fase 5 — compilação dos relatórios das Fases 0 a 4
**Classificação:** CONFIDENCIAL — restrita à equipe técnica e à gestão do sistema

> **Sanitização:** senhas das contas de teste, segredos JWT, tokens e valores padrão do repositório **não** são reproduzidos aqui. São citados nominalmente quanto ao *tipo de material* (ex.: "senha padrão das contas semente", "segredo de exemplo versionado", "JWT HS256 de 8 h").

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

**Descrição e evidência (Fases 3 e 4, dinâmica; H-19 da Fase 0).** Seis rotas de listagem ignoram o parâmetro de limite por completo e devolvem o acervo inteiro como array simples (usuários, setores, documentos, atividades, movimentações de estoque e insumos) — o parâmetro nem é lido pelos controladores ou repositórios. Na listagem de animais a paginação **existe mas é opcional**: sem o parâmetro, todas as linhas são devolvidas; com valor abusivo, o limite é capado silenciosamente em 100. **Amplificação medida:** cinco gerações consecutivas de relatório PDF respondem 200 em ~0,25 s cada, sem 429; uma única chamada de união de 12 documentos gerou PDF de ~26 KB em ~2,1 s de servidor, e o limite de 30 itens por chamada significa que uma só requisição pode exigir até 30 renderizações pesadas com agregações de banco. A Fase 4 reforçou em rota nova (movimentações não aceitam limite nem página).

**Impacto ao negócio.** Exfiltração em bloco e esgotamento de recursos conforme a base cresce; hoje o acervo é pequeno (15 animais, 5 usuários), então o efeito mensurável é baixo — o risco projetado é de crescimento e de abuso de exportação por usuário autenticado.
**Recomendação — P2.** Criar rota de autoatendimento de troca de senha exigindo a senha atual; permitir que ADMIN gerencie outros ADMIN com confirmação de senha, notificação e evento em auditoria; garantir ao menos dois administradores ativos e documentar o procedimento de recuperação como runbook aprovado.

**Referência.** ASVS V3.2.1 e V1.4.3; **CWE-640**, **CWE-274** Improper Handling of Excessive Permissions.

#### CONS-17 — Atividade de campo sem idempotência: 10 requisições idênticas criam 10 registros, por papel de somente-leitura — **MÉDIA**

**Descrição.** A rota de criação de atividade é intencionalmente aberta a papéis de leitura (registrar manejo de campo é função de aluno e estagiário — decisão deliberada e comentada no código). Sobre esse ponto aberto de escrita, porém, não há **nenhuma** guarda contra duplicação: sem índice único composto, sem chave de idempotência, sem janela anti-repetição e sem limitador de requisições. A pergunta de concorrência já tinha sido feita para estoque (e o sistema passou); nunca tinha sido feita para atividades, justamente o recurso onde o RBAC é intencionalmente frouxo.

**Evidência (Fase 4, dinâmica).** Dez chamadas simultâneas idênticas de criação de atividade com token de papel de somente-leitura devolveram **201 em todas as dez**; a leitura confirmou os dez registros distintos. Nenhum 409, nenhum aviso de duplicidade, nenhum diferimento. Os dez registros foram removidos em seguida pelo próprio autor (204). A Fase 2 já tinha confirmado a abertura da escrita a esse papel (H-09) e a Fase 0 levantado a hipótese (H-07).

**Impacto ao negócio.** Inflação silenciosa e multiplicação de registros de saúde animal e de calendário: um aluno pode criar 10 vacinas idênticas (deliberada ou acidentalmente, por clique repetido no frontend), e cenos, relatórios e histórico sanitário passam a refletir lançamentos inexistentes — sem trilha para distinguir (CONS-03) e sem rota de auditoria.
#### CONS-18 — Status reprodutivo sem máquina de estados: descarte reversível e animal morto voltando ao rebanho — **MÉDIA**

*(Errata de gravação: o chunk original deste item foi recusado pelo teto de 2000 caracteres e não chegou ao arquivo; o conteúdo segue refeito em dois blocos, sem alteração de evidência.)*

**Descrição.** O valor do status reprodutivo chega livre do cliente; a única checagem é a coerência estática entre categoria, sexo e fase, mais as regras de disponibilidade. Não há transição proibida, motivo obrigatório nem registro de quem mudou. Uma regra de derivação de disponibilidade devolve o animal a "disponível" automaticamente quando o status muda e o motivo anterior era descarte.

**Evidência (Fase 4, dinâmica, apenas em fixtures próprios apagados ao final).** Transição de descarte para "vazia" → 200, com o animal voltando a disponível e sem exigir justificativa; "prenhê" com data de nascimento reescrita no mesmo request → 200, sem checagem de janela reprodutiva; motivo **óbito** removido pelo papel TÉCNICO com uma única mudança de status → 200, tirando o animal do descarte por morte sem bloqueio. Em seguida, um papel de somente-leitura registrou **vacina** sobre o animal com motivo óbito (201) e uma gestação retroativa a 2000 em fêmea ainda em crescimento (201). Transições idempotentes e arbitrárias entre prenhe/lactante/não aplicável também passaram com 200.
> **Complemento a CONS-17 (bloco recusado antes por estourar o teto de 2000 caracteres; fecha a seção de CONS-17 e deve ser lido antes de CONS-18).**

**Recomendação — P2.** Índice único parcial ou janela anti-repetição em `(uep_id, tipo, data, animal_id, resumo do texto observável)`, chave de idempotência nas criações, limitador por usuário e por setor nas rotas de escrita de atividade, e 409 para repetição idêntica em janela curta; somar o evento à trilha de auditoria pedida em CONS-03.

**Referência.** OWASP API Security API4 e API7; ASVS V4.1.2 e V11.3; **CWE-362** Race Condition, **CWE-799** Improper Control of Interaction Frequency.

#### CONS-18 — complemento: defesas parciais e correção de hipótese estática

**Defesas parciais registradas contra exagero (Fases 3 e 4).** Disponível forçado sobre descarte → 400 `Animal em DESCARTE não pode ficar disponível.`; disponível junto de motivo óbito → 400; fases exclusivas de fêmea aplicadas a macho → 400; pai sendo o próprio animal → 400; mãe precisando ser fêmea → 400; pai de outro setor → 400.

**Correção de hipótese da Fase 0 pela Fase 3 (dinâmica).** A leitura estática sugeria que o campo derivado de disponibilidade seria forjável contra descarte; o runtime respondeu 400. A hipótese foi **parcialmente refutada** — o que permanece é a reversão de descarte/óbito por mudança de status e a transição retroativa sem trilha, ambas de negócio, não de acesso.
#### CONS-19 — Cadastro de setor com validação deficiente no servidor — **MÉDIA**

**Descrição (Fase 4, dinâmica).** A criação de setor verifica apenas a presença de nome e tipo e a legitimidade do tipo. Não usa o validador de texto adotado pelos demais módulos, não impõe limite de comprimento e não checa o **tipo** do dado recebido — ao contrário do que animais, insumos, atividades e documentos fazem corretamente.

**Evidência.** Nome enviado como **objeto** estruturado → 201, e a listagem passou a exibir um setor cujo nome era literalmente o objeto serializado: o valor atravessa a API, entra no banco e volta ao frontend, onde é interpolado em HTML de seleção de setor (soma-se ao vetor de CONS-05). Nome com 151 e com 200 caracteres → **HTTP 500** sem indicar o campo. Descrição com 100 mil caracteres → 201 e integralmente devolvida na leitura, pois a coluna é de texto livre sem teto. Uma descrição desse tamanho impede edições posteriores, porque o limite de corpo (cerca de 100 KB) passa a responder 413 no próprio ajuste do setor — a edição do registro fica travada.

**Contrapartida positiva registrada.** O tipo é validado também na criação, com recusa de enum inválido, de valor estruturado e de valor ausente; a unicidade de nome segurou sob 8 requisições simultâneas (um 201 e sete 409, uma única linha criada).
#### CONS-18 — fechamento: impacto, recomendação e referência

**Impacto ao negócio.** Degradação da integridade do registro zootécnico e sanitário, que é o ativo principal de um sistema de gestão de UEP: um animal declarado morto pode voltar ao rebanho sem justificativa nem trilha, gestações podem ser retroativas, e cenos de disponibilidade passam a contar animais que não deveriam estar contados. Para auditoria de rebanho e relatórios oficiais, isso compromete a confiabilidade dos números da unidade — e, sem CONS-03, não há como saber quem alterou.

**Recomendação — P2.** Máquina de estados explícita com transições permitidas declaradas; motivo obrigatório para descarte e óbito; bloqueio de reversão de óbito; exigência de justificativa e de registro de quem alterou, integrado a CONS-03; validação de janela reprodutiva plausível sobre a data de nascimento.

**Referência.** **CWE-664** Improper Control of a Resource Through its Lifetime, **CWE-842**.

#### CONS-20 — Verificação de token sem algoritmo fixado e segredo de exemplo versionado — **MÉDIA (defesa de código; não explorável no deploy atual)**

**Descrição (Fase 0, estática — H-02).** A rotina de verificação de token não fixa a lista de algoritmos aceitos, e o repositório publica um segredo de exemplo para a chave de assinatura. Essa lacuna é reconhecida como pendência assumida em decisão de arquitetura documentada no próprio repositório.

**Evidência dinâmica (Fases 1 e 2) — o achado NÃO é explorável.** Fase 2: sete variantes de forja — algoritmo `none`, assinatura com o segredo de exemplo, adulteração de claim sem re-assinatura, segredos alternativos — resultaram em **401** em todas; o papel efetivo veio do banco, não do claim. Fase 1: verificação offline por HMAC provou que o segredo de produção **não** é o valor padrão versionado; `alg:none` e rebaixamento de algoritmo são recusados.
**Status honesto.** Confirmado **no código** como fraqueza de hardening; **não confirmado** como vulnerabilidade explorável em runtime. Por isso entra como Média (risco de correção futura / sensibilidade do segredo), não como Alta. Se o segredo de produção alguma vez tenha sido o valor de exemplo, o impacto seria a forja de token de qualquer papel — mas a evidência atual diz que não é o caso.

**Recomendação — P1 (baixo esforço, alto retorno defensivo).** Fixar explicitamente a lista de algoritmos aceitos na verificação; remover o segredo de exemplo do caminho de produção e recusar inicialização quando a chave for o valor padrão; adicionar teste contínuo que assina um token com o segredo de exemplo e afirma 401. Manter o segredo em repositório de segredos com rotação documentada.

**Referência.** **CWE-347** Improper Verification of Cryptographic Signature, **CWE-798** Hard-coded Credentials, **CWE-327** Broken/Risky cryptographic algorithm usage.

### 4.3 Grupo C — Achados Baixos (detalhamento consolidado)

#### CONS-21 — HTTP 500 quando campo excede o comprimento da coluna do banco — **BAIXA**

**Descrição e evidência (Fases 1, 3 e 4 — mesma classe em três superfícies, unificada aqui).** No autocadastro, campo de nome ou e-mail acima de 150 caracteres → **500** com mensagem genérica; nenhuma linha é criada. Em rota privilegiada, atualização de usuário com nome de 200 caracteres e criação de setor com nome de 400 caracteres → **500**. Na criação de setor, 151 caracteres → **500**. Não há validadores de comprimento para esses campos; o estouro da coluna cai no tratador de erros como falha não mapeada. Nenhum dos casos vazou *stack trace*, código interno do banco ou identificador de rastreio — positivo registrado por todas as fases.

**Impacto.** Falha tratada como erro interno em vez de erro de validação: polui logs e monitoramento, dificulta suporte e não informa ao usuário o que corrigir. Custo de disponibilidade menor.
#### CONS-19 — fechamento: recomendação e referência

**Recomendação — P2.** Reaproveitar o validador de texto existente para o nome do setor com máximo 150 caracteres e para a descrição com teto deliberado (por exemplo 2000), rejeitando valor não textual com 400 antes de tocar no banco; adicionar restrição de comprimento no Postgres como cinto de segurança; responder 400 nomeando o campo quando a string exceder a coluna, em qualquer rota — eliminando a mesma classe de 500 observada aqui e em CONS-21.

**Referência.** ASVS V5.1.1 e V5.1.10; WSTG-INPV-01; **CWE-20**, **CWE-435**.

#### CONS-21 — fechamento: recomendação e referência

**Recomendação — P2.** Mapear o código de erro do banco para estouro de comprimento em 400 nomeando o campo; aplicar teto de comprimento na borda em todos os campos textuais, reaproveitando o validador já existente; criar caso de regressão que envia campos longos em todas as superfícies de escrita.

**Referência.** **CWE-209** Generation of Error Message Containing Sensitive Information — registrado aqui apenas por classe de falha de tratamento; **nenhum** vazamento de *stack*, *errno* ou rastreio foi observado em nenhuma fase. **CWE-435**.
#### CONS-19 — fechamento de impacto (bloco perdido em chunk recusado)

**Impacto ao negócio.** Poluição dos dados mestres (setores com nome ilegível), quebra de renderização no frontend e inflação do banco pela ausência de teto na descrição. Pior: a linha problemática só é removível pela exclusão do setor inteiro, que é a rota destrutiva em cascata de CONS-04 — o avesso do controle fino esperado numa gestão de rebanho.

#### CONS-22 — Divulgação de versão do servidor web em headers e em corpos de erro — **BAIXA**

**Descrição e evidência (Fase 1, dinâmica; reconfirmada na Fase 3).** A versão do servidor web aparece no header `Server` do frontend **e dentro dos corpos** de 403, 404 e 405. Assimetria útil registrada pela Fase 3: o host da **API** não divulga versão nem header `Server`. A versão publicada no front mudou durante o engajamento (ver CONS-36), o que reforça a necessidade de medir a janela de vulnerabilidades contra a versão **atual** antes de concluir exposição.

**Impacto.** Reconhecimento facilitado: reduz o esforço de casar a versão publicada a listas de vulnerabilidades conhecidas. A janela de CVEs não foi confirmada pelas fases, por isso o item é tratado como exposição informativa e não como vetor explorado.

**Recomendação — P3.** Suprimir o token de versão no proxy e nos documentos de erro do servidor web; verificar continuamente a versão contra avisos de segurança no fluxo de integração, que já possui estágio dedicado de segurança.

**Referência.** **CWE-200** Exposure of Sensitive Information to an Unauthorized Actor.
#### CONS-23 — Redirecionamento para `http://` em recursos estáticos, agravado pela ausência de HSTS — **BAIXA**

**Descrição e evidência (Fase 1, dinâmica).** Caminhos de diretório de script e de estilo respondem 301 cujo `Location` aponta para **http** (hop em claro). Sem `Strict-Transport-Security` em nenhum dos dois hosts, o navegador não é impedido de completar o salto em texto puro. **Recomendação — P2:** corrigir o destino dos redirects para https e publicar HSTS com `includeSubDomains`; validar ambos em teste automatizado de cabeçalhos. **Referência:** **CWE-319** Cleartext Transmission of Sensitive Information, **CWE-326**.

#### CONS-24 — `Host:` refletido no `Location:` dos redirects de HTTP para HTTPS — **BAIXA**

**Descrição e evidência (Fase 1, dinâmica).** Em ambos os hosts, o valor do cabeçalho `Host` aparece no `Location` da resposta 308; não há allowlist de host no proxy. **Exploração exige posição de intermediário** — as fases registraram explicitamente que o achado **não é explorável sem MitM**, e por isso a classificação é Baixa. **Recomendação — P2:** restringir o servidor aos nomes de host publicados (bloqueio por *default catch-all* no proxy) e não derivar redirecionamento do cabeçalho recebido. **Referência:** **CWE-601** Open Redirect, **CWE-644**.

#### CONS-25 — Bundle público expõe detalhes internos e scripts de terceiros sem integridade verificada — **BAIXA**

**Descrição e evidência (Fase 1, dinâmica).** O pacote publicado contém endereço interno de fallback da API, identificador público de cliente de terceiros fixo, comentários HTML descrevendo contratos internos da API e referências a scripts de terceiros **sem atributo de integridade (SRI)**. Verificação da própria fase: **zero** segredo hardcoded e **zero** token embutido no bundle — a exposição é de topologia e de contrato, não de credencial.
**Impacto.** Facilita reconhecimento e cria dependência não verificada de terceiros: se um dos domínios de terceiros for comprometido ou substituído, o navegador executa código arbitrário na origem da aplicação — e, sem CSP (CONS-13), nada interromperia. O identificador de cliente OAuth publicado **não** é segredo, e as fases assim o trataram.

**Recomendação — P2.** Adicionar atributos de integridade (SRI) a todo recurso de terceiros; remover o endereço interno de fallback do bundle de produção; suprimir comentários de contrato do HTML publicado; declarar as origens de terceiros explicitamente no CSP. **Referência:** **CWE-200**, **CWE-829** Inclusion of Functionality from Untrusted Control Sphere.

#### CONS-26 — Mensagens de validação revelam enums, tipos de relatório e papéis atribuíveis — **BAIXA**

**Descrição e evidência (Fases 0/H-24 e 3/F3-08, dinâmica).** A geração de relatório com tipo inexistente responde 400 listando os quatro tipos válidos; filtros com enum inválido respondem 400 com **todos** os valores dos enums de domínio; o autocadastro com papel não permitido lista os três perfis aceitos; a atribuição de papel fora do escopo devolve 403 dizendo exatamente qual papel poderia ser atribuído. Qualquer conta autenticada, inclusive de somente-leitura, mapeia vocabulário de domínio e a matriz de papéis atribuíveis.

**Contrapartida registrada (Fase 1, H-24 parcialmente confirmado).** O vazamento é de vocabulário, não de internals: **nenhum** 500 expôs *stack trace*, código do banco ou identificador de rastreio em nenhuma fase — o tratador de erros é corretamente hermético.

**Impacto.** Barateia a preparação de payloads para os demais achados e funciona como oráculo deenumerateção de capacidades. Não amplia acesso por si.

**Recomendação — P3.** Mensagens curtas e genéricas na API pública de erro, com o vocabulário completo apenas em documentação interna e nos logs do servidor. **Referência.** ASVS V7.3.1; **CWE-200**.
> **Errata tipográfica:** no parágrafo anterior, "oráculo deenumerateção" deve ler-se "oráculo de enumeração". Nenhum dado de evidência foi afetado.

#### CONS-27 — Token de sessão de 8 h no armazenamento do navegador, sem revogação, sem logout e sem alternativa em cookie — **BAIXA (risco amplificado por CONS-05 e CONS-13)**

**Descrição e evidência (Fases 0/H-03, 1, 2/F2-06 — dinâmica).** Fase 1 (lado público): cabeçalho e corpo do token confirmam algoritmo de assinatura simétrica e claims de identidade, papel e janela de validade de exatamente 8 horas; o frontend grava o token no armazenamento local; **nenhuma** resposta de autenticação emite cookie (zero ocorrências). Fase 2 (autenticada): o sistema aceita **somente** o cabeçalho de autorização — cookie, *query string*, autenticação básica e cabeçalho vazio resultam em 401; não existe rota de logout, de renovação nem de consulta de sessões (todas 404); a janela de 8 h foi confirmada em runtime com dois perfis distintos (baixo e alto privilégio, Fase 3).

**Impacto.** Não há meio de encerrar uma sessão antes do vencimento — nem para o usuário, nem para o administrador (a única alavanca é desativar a conta, comportamento que a Fase 3 demonstrou funcionar). Um token exfiltrado por CONS-05 vale por até 8 horas. O transporte exclusivamente por cabeçalho, porém, **fecha o vetor de CSRF clássico** — positivo confirmado pela Fase 4.

**Recomendação — P2.** Reduzir a validade para 1–2 h com rota de renovação; criar logout com identificador de sessão e lista de bloqueio; considerar migração para cookie `HttpOnly`+`SameSite` (reavaliando o CSRF nesse cenário); gravar data de alteração de credencial e invalidar tokens anteriores a ela, o que também fecha metade de CONS-02 com o mesmo mecanismo. **Referência:** **CWE-613** Insufficient Session Expiration, **CWE-106**.
#### CONS-28 — Unicidade global de `sisbov` transforma a criação de animal em oráculo de existência de setor alheio — **BAIXA**

**Descrição (Fase 4, dinâmica).** A restrição de unicidade do número oficial de identificação do animal é **global**, sem escopo por setor — ao contrário do brinco, que é único por setor. O tratador de erros converte a violação de unicidade em 409 com mensagem nombrando o campo.

**Evidência.** Um animal fixture com um número oficial foi criado em setor distinto pelo ADMIN. Uma conta de papel de escrita que só alcança o próprio setor teve o isolamento de leitura confirmado (listagem de setor alheio → 403; busca no próprio setor → vazio). Ainda assim, ao **tentar criar** no próprio setor o mesmo número, recebeu **409** com a mensagem específica; com dois números vizinhos inexistentes, recebeu **201**. Diferença determinística entre existir e não existir, sem **nenhuma** leitura do setor alheio. Controle negativo: brinco repetido em setor diferente → 201, confirmando que a unicidade de brinco é por setor e a do número oficial é global.

**Impacto.** Enumeração do identificador oficial de animais de setores alheios ao custo de uma escrita tentada por valor — permite confirmar a posse de um animal específico fora do próprio setor e estimar o plantel alheio por amostragem. Baixa porque a resposta devolve **um bit** por tentativa, nenhum dado.

**Recomendação — P2/P3.** Decidir por negócio o escopo de unicidade do número oficial: se global, responder 409 com mensagem genérica idêntica a qualquer conflito, sem nomear campo nem valor; se por setor, migrar a restrição para composto por setor e número. Padronizar mensagens de conflito alinhando ao 404 já usado no escopo de leitura. **Referência:** ASVS V4.2.1 e V7.4.1; WSTG-ATHN-04; **CWE-204**, **CWE-200**.
#### CONS-29 — Senha truncada em 72 bytes pelo algoritmo de hash, sem teto de comprimento no cadastro — **BAIXA**

**Descrição e evidência (Fase 4, dinâmica).** A validação exige apenas o mínimo de 6 caracteres e não define máximo. A biblioteca de hash de senhas considera só os primeiros 72 bytes da entrada — comportamento herdado do algoritmo original — então o excedente é ignorado em silêncio. Demonstrado: cadastro com senha de 227 caracteres idênticos → 201; login com a string de **exatamente 72** caracteres → 200 com token; com 71 caracteres → 401. Dois segredos de comprimentos diferentes autenticam a mesma conta.

**Impacto.** Duas senhas distintas, uma delas mais curta e mais fraca, dão acesso à mesma conta. Se um usuário adotar frase longa, a parte final não protege nada; a entropia efetiva é limitada a 72 bytes. Baixo porque exige que o usuário tenha escolhido senha longa cujo prefixo seja descoberto, mas é correção obrigatória de princípio.

**Recomendação — P3.** Definir teto superior de comprimento coerente com o limite do algoritmo (rejeitar com 400 acima dele) e comunicar o limite à interface; avaliar migração futura para algoritmo sem teto de 72 bytes. **Referência:** **CWE-521**, **CWE-327**.

#### CONS-30 — Atribuição de responsável por setor sem checagem de papel nem de vínculo — **BAIXA**

**Descrição e evidência (Fase 4, dinâmica).** A criação de setor repassa o campo de responsável diretamente ao repositório. A única defesa é a chave estrangeira, que barra identificador inexistente (400 dedicado). Confirmado: setor criado apontando como responsável uma conta de **aluno**; criação com identificador inexistente recusada apenas pela integridade referencial do banco. Verificação importante contra exagero: o aluno indicado como responsável **não ganhou acesso** ao setor — o isolamento continua decidido por outros vínculos, portanto o achado é de **rotulação**, não de elevação de privilégio.
**Impacto.** O campo de responsável é exibido em todas as listagens de setor (amplificado por CONS-14) e usado pelo frontend para rotular quem responde por uma unidade. Atribuí-lo a um aluno, a membro de outra equipe ou a professor sem acesso ao setor cria **rotulação falsa** em relatórios e na tela de Controle de Acesso, com efeito de responsabilização indevida — inclusive perante instâncias externas que recebam esses relatórios. Exige papel administrativo, por isso a severidade é Baixa.

**Recomendação — P2/P3.** Validar o responsável contra o papel de professor **e** conferir que o setor está entre os vínculo daquele professor; rejeitar com 400 caso contrário; manter a chave estrangeira existente. **Referência:** ASVS V4.2.2; WSTG-INPV-15; **CWE-20**, **CWE-472** Improper Assumption of Written Natural Language Interpretation.

#### CONS-31 — Upload aceita o mesmo binário repetidamente sem consultar o hash já calculado — **BAIXA**

**Descrição e evidência (Fase 4, dinâmica).** O serviço calcula o resumo criptográfico do arquivo e o grava, mas **nenhuma rota consulta esse valor**, então não há detecção de duplicação: o mesmo PDF de mesmo tamanho foi aceito duas vezes (dois registros, mesmo resumo, sem 409 nem aviso). O campo de setor no envio multipart é aceito se o setor existir e estiver no escopo de quem envia, sem exigir vínculo operacional do autor com ele — foi possível anexar documento a outro setor supervisionado. Envio sem setor é aceito com vínculo nulo.

**Defesas confirmadas no mesmo teste (contra falso positivo).** Tipo inválido recusado com a allowlist; descrição acima de 120 caracteres recusada; corpo que não é PDF com extensão `.pdf` recusado por conteúdo (`não é um arquivo PDF`); envio por papel de somente-leitura → 403; setor inexistente → 404. Os quatro documentos fixture foram removidos ao final.
**Impacto.** Acúmulo de armazenamento binário no banco (os arquivos vão para coluna binária, sem disco), com crescimento irreversível, e relatórios exibindo a mesma nota fiscal como lançamentos distintos — problema de confiança documental para uma gestão que presta contas. A vinculação livre a setor supervisionado embaralha a origem do documento.

**Recomendação — P3.** Consultar o resumo antes de inserir e responder 409 com o identificador do documento existente quando o mesmo binário for reenviado; considerar índice único parcial por setor e resumo; restringir o campo de setor aos vínculos operacionais do autor. **Referência:** **CWE-799**, **CWE-639**, **CWE-359**.

> **Nota de unificação (CONS-32).** O autocadastro anônimo ilimitado e sem validação de e-mail/comprimento foi detalhado em **CONS-12**, com o qual compartilha raiz e correção. A linha permanece na tabela de §3.1 para rastreabilidade das fases de origem; não há descrição duplicada aqui.

### 4.4 Grupo D — Itens de borda e informativos (detalhamento curto)

- **CONS-37.** O *preflight* de CORS não publica tempo de cache de pré-voo e a configuração de origens permitidas não é validada na inicialização do processo (sem recusa explícita de curinga ou de origem nula). Efeito: ruído e risco de má configuração futura; o comportamento **observado** está correto (ver §8.3). Prioridade **P3**. **CWE-693**.
- **CONS-38.** Roteamento sensível a maiúsculas e roteamento estrito desligados, com caminhos não canonicizados antes das regras de borda. Efeito potencial: divergência de interpretação entre proxy e aplicação; **nenhum bypass foi demonstrado** pelas fases. Recomendação: ligar as duas opções e canonicizar o caminho antes de regras de segurança, com caso de regressão variando caixa e barra final. Prioridade **P3**. **CWE-436** Interpretation Conflict.
### 4.5 Informativos (CONS-33 a CONS-36)

- **CONS-33.** Respostas **400 não-JSON** intermitentes emitidas pelo proxy, ofuscando o código devolvido pela aplicação e dificultando a classificação automática de resultados. Observado uma vez na Fase 2 e **não reproduzido** nas Fases 3 e 4. Status honesto: **não reproduzível sob demanda**; sem conclusão. Ação: re-testar com acesso ao log do proxy, que não foi fornecido ao auditor.
- **CONS-34.** Endpoints de saúde públicos expondo o nome do serviço, mais ausência de `robots.txt` e de arquivo de política de segurança. É o único vazamento informativo encontrado na superfície de configuração: nenhuma rota de diagnóstico, fila, métricas, ambiente ou painel administrativo existe (13 probes = 404, com corpo idêntico ao de rota inexistente, o que impede distinguir rota oculta de rota ausente). Prioridade **P3**: autenticar ou restringir a consulta de saúde e publicar ponto de contato de segurança.
- **CONS-35.** Divergência de versionamento entre os manifests do backend e do frontend e o histórico de mudanças do repositório. Sem efeito de segurança; prejudica a rastreabilidade de qual versão está efetivamente em produção — relevante em resposta a incidente.
- **CONS-36.** O frontend foi **redeployado durante o engajamento**: tamanho do pacote, data de modificação e versão do servidor web publicados mudaram entre a coleta da Fase 1 e o fechamento da Fase 3. Impacto real sobre este relatório: os números de linha citados como evidência dos pontos de renderização de CONS-05 referem-se ao pacote anterior. Daí a ressalva de rastreabilidade aplicada àquele achado e a obrigatoriedade de revalidar os sinks antes de fechar a correção.

## 5. PLANO DE REMEDIAÇÃO PRIORIZADO

Ordenado por: críticas primeiro (nenhuma existe), depois maior impacto com menor esforço. Prioridades herdadas das fases, com o pacote de credenciais confirmado como P0 absoluto pela cadeia documentada em §1.3.
| # | Prioridade | Ação | Vulnerabilidades corrigidas | Impacto (1-5) | Esforço (1-5) |
|---|---|---|---|---|---|
| 1 | **P0 — 24/48 h** | Rotacionar as 5 senhas semente por valores fortes únicos; fazer a migração **recusar** senha padrão em produção (hoje só avisa no log); gravar data de alteração de credencial e sinalizar flag no login | CONS-01, reduz CONS-12 | 5 | 1 |
| 2 | **P0 — 24/48 h** | Exigir a senha atual de quem age em toda troca de senha de terceiro + invalidar tokens emitidos antes da troca + notificar o titular | CONS-02, parte de CONS-27 | 5 | 2 |
| 3 | **P0 — semana 1** | Rate limiting por IP **e** por identidade em login, autocadastro e fluxo federado; com confiança no proxy habilitada e estado compartilhado; lockout/tempo constante | CONS-06, CONS-07, CONS-11 | 5 | 2 |
| 4 | **P0 — semana 1** | Confirmação explícita no backend nas rotas destrutivas de maior alcance, com pré-visualização de impacto, e exclusão lógica (`deleted_at` + motivo) | CONS-04, parte de CONS-09 e CONS-19 | 4 | 3 |
| 5 | **P1 — semana 2** | Trilha de auditoria transacional para toda ação privilegiada, login (sucesso e falha) e transições de estado; consulta restrita a ADMIN, sem rota de exclusão; notificação entre administradores | CONS-03, CONS-18, CONS-17 | 4 | 3 |
| 6 | **P1 — semana 2/3** | Escape sistemático no frontend nos sinks revalidados no bundle atual + CSP sem `unsafe-inline` (após migrar manipuladores inline) + normalização de `<`/`>` no backend + headers de segurança no proxy | CONS-05, CONS-13, CONS-27, CONS-25 | 4 | 3 |
> **Recomposição de CONS-16 (bloco recusado por limite de 2000 caracteres e não gravado).** Este trecho fornece a **descrição e a evidência** que faltam; deve ser lido **antes** da "Recomendação — P2" de CONS-16 já presente no arquivo.

#### CONS-16 — Contradição de desenho: a Diretoria não se auto gerencia e não tem redundância — **MÉDIA**

**Descrição e evidência (Fase 3, dinâmica — achado inédito dessa fase).** A política de gestão de contas permite ao perfil administrativo manejar **apenas** contas de professor. Medido com o próprio token administrativo: leitura do perfil administrativo por identificador → 404; troca da própria senha → 404; atualização e exclusão do próprio perfil → 404; tentativa de criar um segundo administrador → 403; tentativa de enumerar administradores → 403. Somada à ausência de fluxo de recuperação de senha (nove variantes de rota de reset = 404), a perda da credencial da Diretoria é **irrecuperável pela aplicação** — o próprio código admite a limitação em comentário e resolve com acesso direto ao banco, fora da aplicação e sem trilha.

**Impacto ao negócio.** Não há quatro-olhos nem supervisão mútua no nível mais privilegiado; a administração vira operação manual de banco. A conta administrativa única é ponto único de falha: sem redundância documentada, um incidente de credencial interrompe a governança do sistema.
| 13 | **P2 — sprint seguinte** | Validadores de comprimento e de tipo em todos os campos textuais (usuário, setor, animal, insumo); mapear estouro de coluna para 400 nomeando o campo; teto de comprimento de senha coerente com o algoritmo de hash | CONS-21, CONS-19, CONS-29, parte de CONS-32 | 2 | 1 |
| 14 | **P3 — backlog** | Mensagens de validação genéricas (sem listar enums, tipos de relatório nem papéis atribuíveis); restringir ou autenticar a consulta de saúde; suprimir versão do servidor web | CONS-26, CONS-34, CONS-22, CONS-28 | 1 | 1 |
| 15 | **P3 — backlog** | Allowlist de host no proxy; corrigir destino dos redirects para https; SRI em recursos de terceiros; ligar roteamento canônico; validar `CORS_ORIGINS` na subida; idempotência e hash de documento contra duplicação | CONS-23, CONS-24, CONS-25, CONS-37, CONS-38, CONS-31, CONS-30 | 2 | 2 |
| 16 | **Contínuo** | Converter em **casos de regressão** as defesas confirmadas (matriz papel × rota × verbo, asserts de 429, igualdade de latência de login, negação de token forjado) e trocar o scan passivo do fluxo de integração por DAST autenticado | Preserva todos os controles de §8.3 | 5 | 3 |

**Critério de aceite da remediação P0:** reproduzir as evidências originais e obter resultado inverso — login com senha padrão recusado; token emitido antes de troca de senha de terceiro respondendo 401; rajada de 6 logins respondendo 429 com `Retry-After`; `DELETE` de setor sem parâmetro de confirmação respondendo 400 e deixando o registro com `deleted_at`.
## 6. CHECKLIST DE HARDENING CONSOLIDADO

Itens agrupados por categoria, deduplicados entre as cinco fases. **Obrigatório** = bloquear entrega; **Recomendado** = próxima janela; **Opcional** = melhoria contínua.

### 6.1 Autenticação e Sessão

| | Item | Prioridade |
|---|---|---|
| [ ] | Rotacionar todas as credenciais semente/padrão; proibição (não aviso) de senha padrão em produção na migração | Obrigatório |
| [ ] | Exigir re-autenticação (senha atual) em toda troca de senha de terceiro e em toda auto-troca | Obrigatório |
| [ ] | Invalidar tokens emitidos antes da última alteração de credencial (comparar `iat` com `password_updated_at`) | Obrigatório |
| [ ] | Rate limiting por identidade e por IP em login, autocadastro e fluxo federado; backoff; estado compartilhado entre reinícios | Obrigatório |
| [ ] | Tempo constante no login (hash fictício quando a conta não existe) para eliminar o oráculo temporal | Recomendado |
| [ ] | Reduzir validade do token para 1–2 h; criar rotas de renovação e de logout com lista de bloqueio por identificador de sessão | Recomendado |
| [ ] | Política de senha: mínimo maior, blocklist de senhas vazadas, teto superior coerente com o algoritmo de hash; avaliar 2FA para papéis de gestão | Recomendado |
| [ ] | Rota de autoatendimento de troca de senha do próprio perfil (inexistente hoje para qualquer papel) | Obrigatório |
| [ ] | Permitir autoexclusão de conta com re-autenticação e exclusão lógica — requisito LGPD | Obrigatório |
| [ ] | Garantir ao menos dois administrativos ativos e runbook de recuperação de credencial administrativa | Recomendado |
> **Fechamento de CONS-18 (bloco recusado por limite de caracteres; conteúdo refeito, evidência inalterada).**

**Impacto.** Degradação do registro zootécnico e sanitário, que é o ativo principal do sistema: um animal declarado morto pode voltar ao rebanho sem justificativa nem trilha; gestações podem ser retroativas; cenos de disponibilidade passam a contar animais que não deveriam estar contados. Sem CONS-03, não há como atribuir a alteração.

**Recomendação — P2.** Máquina de estados explícita com transições permitidas declaradas; motivo obrigatório para descarte e óbito; bloqueio de reversão de óbito; registro de quem alterou (integrado a CONS-03); validação de janela reprodutiva plausível sobre a data de nascimento. **Referência:** **CWE-664**, **CWE-842**.

> **Nota de organização.** Por causa do teto de 2000 caracteres por gravação, alguns itens aparecem com descrição em um bloco e fechamento (impacto/recomendação/referência) em bloco posterior, ocasionalmente fora da ordem numérica. Todas as lacunas foram recompostas; **nenhuma** informação de evidência foi perdida ou duplicada como achado novo. A ordem lógica de leitura é a da tabela de §3.1.
> **Recomposição pendente — CONS-22 (detalhe que ainda não havia chegado ao arquivo; inserido aqui para não deixar lacuna, antes de §6.2).**

#### CONS-22 — Mensagens de validação revelam enums, tipos de relatório e papéis atribuíveis — **BAIXA**

**Descrição e evidência (Fase 0/H-24 e Fase 3/F3-08, dinâmica).** A geração de relatório com tipo inexistente responde 400 listando os quatro tipos válidos; filtros com enum inválido (`categoria`, `statusReprodutivo`) respondem 400 com **todos** os valores dos enums de domínio; o autocadastro com papel não permitido lista os três perfis aceitos; a atribuição de papel fora do escopo devolve 403 dizendo exatamente qual papel poderia ser atribuído. Qualquer conta autenticada, inclusive de somente-leitura, mapeia o vocabulário de domínio e a matriz de papéis atribuíveis.

**Contrapartida registrada (Fase 1/H-24, parcialmente confirmado).** O vazamento é de vocabulário, não de internals: **nenhum** 500 expôs *stack trace*, código interno do banco ou identificador de rastreio em nenhuma das fases — o tratador de erros é corretamente hermético, e a Fase 3 confirmou que 500 provocado por payload malformado ou campo longo não revelou cabeçalho `Server`, caminho nem identificador de rastreio no host da API.

**Impacto ao negócio.** Barateia a preparação de payloads para os demais achados e funciona como oráculo de enumeração de capacidades do sistema. Não amplia acesso por si só.

**Recomendação — P3.** Mensagens curtas e genéricas nas respostas de erro, com o vocabulário completo apenas em documentação interna e nos registros do servidor. **Referência:** ASVS V7.3.1; **CWE-200**.

> **Ajuste de numeração do checklist:** a subseção **6.2** (Autorização e Controle de Acesso) e a **6.3** (Validação de Input) seguem nos blocos abaixo; a subseção **6.1** já está gravada.
> **ÉRATA DE RÓTULO (correção deste consolidado; a tabela de §3.1 é o índice canônico).** O bloco imediatamente anterior foi rotulado **CONS-22** por engano de escrita, mas seu conteúdo (mensagens de validação expondo enums, tipos de relatório e papéis atribuíveis) pertence a **CONS-26**, já detalhado em §4.3. Portanto:
>
> - **CONS-22** = divulgação da versão do servidor web em cabeçalhos e nos corpos de erro — descrito no bloco homônimo de §4.3.
> - O bloco rotulado por engano é uma **reafirmação** de CONS-26, decorrente de chunks recusados e reenviados; **não** representa achado novo, não aumenta a contagem de §3.1 e não altera nenhuma evidência.

### 6.2 Autorização e Controle de Acesso

| | Item | Prioridade |
|---|---|---|
| [ ] | Manter o RBAC no servidor — positivo confirmado: papel lido do banco a cada requisição, nunca do *claim* do token | Obrigatório (manter) |
| [ ] | Aplicar o filtro de setores acessíveis em **todas** as rotas de setor, inclusive listar e detalhar (a função já existe no código) | Obrigatório |
| [ ] | Trocar teste bruto de papel por vínculo real (autor ou responsável pelo setor) na edição e exclusão de atividade | Obrigatório |
| [ ] | Registrar autoria **e** última edição (`atualizado_por`, `atualizado_em`) em todo recurso editável | Recomendado |
| [ ] | Manter a allowlist fixa de colunas graváveis e a sobrescrita explícita de campos de auditoria — barrou *mass assignment* em quatro superfícies | Obrigatório (manter) |
| [ ] | Validar o responsável de setor contra papel de professor **e** vínculo com o setor | Recomendado |
| [ ] | Unificar a coerência 403/404 para alvos fora de escopo, evitando oráculos de existência | Recomendado |
| [ ] | Restringir o envio de documento aos setores em que o autor tem vínculo operacional | Opcional |
| [ ] | Manter a recusa explícita de papéis privilegiados no autocadastro — positivo confirmado em quatro fases | Obrigatório (manter) |
| [ ] | Decidir e aplicar o escopo de unicidade do número oficial do animal (global ou por setor), padronizando a mensagem de conflito | Recomendado |
| [ ] | Criar caminho administrativo para contas de autocadastro sem vínculo (invisíveis e intocáveis hoje) | Obrigatório |

### 6.3 Validação de Input

| | Item | Prioridade |
|---|---|---|
| [ ] | Aplicar o validador de texto existente (comprimento e tipo) a **todos** os campos textuais, inclusive usuário e setor | Obrigatório |
| [ ] | Rejeitar valor de tipo inesperado (objeto, lista) com 400 antes de tocar no banco | Obrigatório |
| [ ] | Restrição de comprimento no banco como segunda camada; mapear estouro para 400 nomeando o campo, eliminando a classe de 500 | Obrigatório |
| [ ] | Normalizar conteúdo de texto curto na entrada; sanitizar para qualquer consumidor não-navegador (PDF, planilha, app futuro) | Recomendado |
| [ ] | Validar formato **e** domínio de e-mail no autocadastro, reaproveitando a rotina do fluxo federado | Obrigatório |
| [ ] | Manter SQL parametrizado sem ORM e os limites numéricos, de enum e de data já eficazes (positivo confirmado) | Obrigatório (manter) |
| [ ] | Teto superior de comprimento de senha coerente com o limite do algoritmo de hash | Recomendado |
| [ ] | Caso de regressão com campos acima do comprimento em todas as superfícies de escrita | Recomendado |
### 6.4 Cabeçalhos de Segurança

| | Item | Prioridade |
|---|---|---|
| [ ] | `Strict-Transport-Security` com `max-age=31536000; includeSubDomains; preload` nos dois hosts, aplicado no proxy | Obrigatório |
| [ ] | `Content-Security-Policy` no frontend sem `unsafe-inline`, com `frame-ancestors 'none'`, `object-src 'none'`, `base-uri 'none'`, `form-action 'self'`, `default-src 'self'` e exceções explícitas para os terceiros já carregados pela página | Obrigatório |
| [ ] | Migrar os manipuladores inline (dezenas no HTML atual) para listeners registrados, ou adotar *nonce*/*hash* por script, **antes** de ativar o CSP restritivo | Obrigatório (pré-requisito do item acima) |
| [ ] | `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, `Referrer-Policy: strict-origin-when-cross-origin` e `Permissions-Policy` negando câmera, microfone, geolocalização e pagamento | Obrigatório |
| [ ] | Middleware de cabeçalhos na API (com CSP desabilitado) e `Cache-Control: no-store` nas respostas autenticadas — comportamento já correto nos downloads de documento | Recomendado |
| [ ] | `X-Content-Type-Options` também nas respostas da API (hoje presente apenas nos downloads) | Recomendado |
| [ ] | Suprimir o cabeçalho `Server` com versão e remover a versão dos documentos de erro do servidor web | Recomendado |
| [ ] | `Cross-Origin-Opener-Policy` e `Cross-Origin-Resource-Policy` conforme o modelo de origens adotado | Opcional |
### 6.5 Criptografia e TLS

| | Item | Prioridade |
|---|---|---|
| [ ] | Manter o TLS atual: versões modernas apenas, suítes AEAD, renegociação segura, certificado automatizado — positivo confirmado pela Fase 1 | Obrigatório (manter) |
| [ ] | Corrigir os redirects que entregam destino em texto puro e publicar HSTS — eliminam o único trecho em claro observado | Obrigatório |
| [ ] | Fixar explicitamente a lista de algoritmos aceitos na verificação do token de sessão | Obrigatório |
| [ ] | Manter o segredo de assinatura fora de qualquer repositório e validá-lo na subida do processo; recusar inicialização com valor padrão | Obrigatório |
| [ ] | Cobrir por teste contínuo a verificação de que a chave de produção **não** coincide com o valor de exemplo versionado (positivo atual, verificado offline por HMAC) | Recomendado |
| [ ] | Cobrir HTTP/3 e o inventário completo de suítes TLS em re-teste — lacuna de ferramenta registrada na Fase 1 | Recomendado |
| [ ] | Avaliar algoritmo de hash de senha sem limite de 72 bytes na próxima janela de migração | Opcional |

### 6.6 Logging e Auditoria

| | Item | Prioridade |
|---|---|---|
| [ ] | Trilha de auditoria transacional (ator, papel, ação, entidade, *before/after*, IP, agente, data/hora) nas operações de usuário, setor, animal, documento e atividade | Obrigatório |
| [ ] | Registrar login em sucesso **e** em falha, com contadores que alimentem alarme de força bruta | Obrigatório |
| [ ] | Expor consulta de auditoria apenas a papel administrativo, com filtro e paginação, e **sem rota de exclusão** | Obrigatório |
| [ ] | Notificar demais administradores por e-mail institucional em ações de alto impacto — hoje inexistente: nenhum mecanismo de e-mail no código da API | Recomendado |
| [ ] | Registrar transições de estado reprodutivo e sanitário com autor e motivo obrigatório | Recomendado |
| [ ] | Manter o tratador de erros hermético (sem *stack trace*, sem código do banco, sem identificador de rastreio) — positivo confirmado em três fases | Obrigatório (manter) |
| [ ] | Instrumentar o log do proxy para permitir reproduzir a anomalia de respostas não-JSON (CONS-33) | Opcional |

### 6.7 Configuração de Deploy

| | Item | Prioridade |
|---|---|---|
| [ ] | Allowlist de nomes de host no proxy, com bloqueio por regra padrão; nunca derivar redirecionamento do cabeçalho recebido | Obrigatório |
| [ ] | Manter a superfície mínima: nenhuma especificação de API, painel, rota de diagnóstico, fila ou métricas publicada — positivo confirmado por 13 probes administrativos e 8 caminhos de documentação devolvendo 404 | Obrigatório (manter) |
| [ ] | Manter CORS em allowlist de origem única, com `Vary: Origin` — positivo confirmado em rotas anônimas, autenticadas, de *preflight* e de relatório | Obrigatório (manter) |
| [ ] | Autenticar ou restringir a rota pública de saúde; publicar arquivo de política de segurança e `robots.txt` | Recomendado |
| [ ] | Ligar roteamento sensível a caixa e roteamento estrito; canonicizar o caminho antes das regras de borda | Recomendado |
| [ ] | Validar a configuração de origens de CORS na subida do processo, recusando curinga e origem nula | Recomendado |
| [ ] | Adicionar atributos de integridade (SRI) a todo recurso carregado de terceiros; remover endereço interno de fallback e comentários de contrato do pacote publicado | Recomendado |
| [ ] | Ativar proteção contra esgotamento de recursos no proxy (limite de requisições; o limite de corpo já existe e responde 413) | Obrigatório |
| [ ] | Executar upload acima de 10 MB e multipart malformado em ambiente isolado — **não executado** neste engajamento por decisão de tráfego; lacuna aberta para re-teste | Obrigatório (re-teste) |
| [ ] | Versionar de forma coerente backend, frontend e histórico de mudanças; registrar a versão efetivamente em produção para resposta a incidente | Opcional |
| [ ] | Substituir a varredura passiva do fluxo de integração por análise dinâmica autenticada: os dois achados de maior severidade são invisíveis a scanner passivo | Recomendado |
| [ ] | Verificar janela de CVEs da versão atual do servidor web do frontend (mudou durante o engajamento — CONS-36) e manter verificação contínua contra avisos de segurança | Recomendado |
| [ ] | Rotacionar e auditar segredos de infraestrutura (certificado, credenciais de registro de imagens) como parte do mesmo pacote de credenciais P0 | Recomendado |

> **Recomposição de CONS-19 — parágrafo de impacto que ficou em chunk recusado.** A criação de setor sem validação de comprimento e de tipo permite que nomes ilegíveis entrem nos dados mestres e que a descrição infle o banco até travar a própria edição do registro (o limite de corpo passa a responder 413 no ajuste seguinte). A linha problemática só é removível pela exclusão do setor inteiro — que é justamente a rota destrutiva em cascata de CONS-04, o avesso do controle fino esperado numa gestão de rebanho. Descrição, evidência, recomendação e referência de CONS-19 já estão gravadas nos blocos anteriores; este parágrafo apenas fecha o item.
## 7. CONCLUSÃO E PRÓXIMOS PASSOS

### 7.1 Conclusão

O SISGEP / Gestão UEP (Animais) apresentou, ao longo de cinco fases, um perfil incomum e importante de ler com atenção: **a engenharia de base é boa, e a operação de segurança é fraca**.

O que o time fez bem, e que foi confirmado por runtime em mais de uma fase: autorização aplicada no servidor e não no navegador; papel sempre relido do banco; SQL integralmente parametrizado sem ORM; chaves de unicidade impostas pelo banco; tranca de linha que segurou 50 requisições concorrentes contra o estoque sem saldo negativo; allowlist de colunas graváveis que neutralizou *mass assignment* em quatro superfícies; CORS restrito a uma única origem; TLS moderno; tratador de erros hermético; e validação de entrada competente na maioria dos módulos. Nenhuma tentativa de injeção SQL, NoSQL, SSTI, *type-juggling*, `alg:none` ou CSRF obteve sucesso. Isso não é sorte: é consequência de decisões de arquitetura documentadas (ADRs e uma política explícita sobre renderização segura).

O que rebaixa a postura para **Insatisfatória** não é complexidade técnica, e sim higiene operacional: as credenciais administrativas do ambiente são as publicadas no repositório; nada força, sinaliza ou registra a troca; não há limite de requisições nem bloqueio de conta; não existe auditoria de nada; não há recuperação de senha nem autoatendimento; e a limpeza dos dados criados durante o próprio engajamento é **impossível pela aplicação**. Cada buraco é pequeno isoladamente; somados, produzem o cenário em quem lê o código tem o sistema — e o que faz dentro dele não deixa rastro.
### 7.2 Próximos passos recomendados

| Prazo | Ação |
|---|---|
| **Imediato (24–48 h)** | Itens 1 e 2 de §5: rotacionar as credenciais semente, recusar senha padrão em produção, exigir re-autenticação e revogar sessão na troca de senha de terceiro. Reconfirmar que o segredo de assinatura em produção segue distinto do valor versionado. |
| **Semana 1** | Itens 3 e 4: limite de requisições com confiança no proxy habilitada, detecção de força bruta, confirmação de backend nas rotas destrutivas, exclusão lógica. Verificar backup por **restore testado**, não por existência de rotina. |
| **Semana 2–3** | Itens 5 a 10: auditoria transacional; escape nos pontos de renderização revalidados no bundle atual; CSP após migrar manipuladores inline; cabeçalhos no proxy; isolamento de setor nas rotas de leitura; caminho de limpeza de contas; vínculo real na edição de atividade; paginação. |
| **Semana 4+** | Itens 11 a 15: algoritmo do token fixado e segredo validado na subida; validade curta do token com renovação e logout; máquina de estados reprodutiva; idempotência de atividades; validadores de comprimento e tipo; mensagens de erro genéricas; cabeçalhos e redirects do proxy; SRI. |
| **Contínuo** | Item 16: transformar em casos de regressão as defesas que já funcionam (a coleção de testes de API do repositório é o lugar natural) e substituir o scan passivo por análise dinâmica autenticada. |
| **Re-teste obrigatório pós-correção** | Upload acima de 10 MB e multipart malformado em ambiente isolado; revalidação dos pontos de renderização no bundle atual (CONS-36); reprodução de CONS-33 com log do proxy; cobertura de HTTP/3 e do inventário completo de suítes TLS; re-execução dos casos P0/P1 para confirmar que o resultado inverteu. |
### 7.1 (continuação) — Os quatro achados de maior consequência para o negócio

1. **Perda irreversível de um setor inteiro por uma única requisição** — animais, insumos, histórico de estoque, calendário e vínculos de professores, sem confirmação no servidor e sem exclusão lógica (CONS-04).
2. **O histórico sanitário e reprodutivo pode ser reescrito por quem não conduz o setor**, e o registro continua atribuído ao autor original (CONS-08, CONS-18): vacinação, gestação e manejo deixam de ser confiáveis como prova.
3. **A senha de qualquer professor pode ser trocada sem que ele perceba**, porque a sessão antiga dele continua válida e nada é notificado nem registrado (CONS-02, CONS-03).
4. **A aplicação não consegue apagar contas que ela mesma criou** por autocadastro, nem permitir que o titular se auto-exclua — lacuna direta de conformidade com LGPD e motivo pelo qual a carga de teste criada durante o próprio engajamento permanece na base (CONS-09).

Leitura gerencial de síntese: o risco dominante aqui **não é** um invasor remoto explorando uma falha exótica. É (a) alguém que lê o repositório público e entra como administrador, ou (b) um usuário interno legítimo agindo de forma indestrutível e invisível. Ambos os cenários são fechados pelo mesmo conjunto de medidas baratas: credenciais fortes e não padrão, limite de tentativas, auditoria e confirmação nas rotas de destruição.
## 8. COBERTURA DAS FASES E CONFIANÇA DAS EVIDÊNCIAS

### 8.1 Estado de cada fase

| Fase | Objetivo | Estado | Observações de cobertura |
|---|---|---|---|
| 0 | Revisão white-box do repositório | **Executada** (estática) | Manifests, Dockerfiles, compose, proxy, fluxo de integração, *migrations*, rotas, middlewares e políticas lidos. Nenhuma requisição à produção; nenhum script, migração ou container executado. Arquivos de ambiente reais **não** lidos (apenas os de exemplo, por nome de variável). Produz hipóteses numeradas (H-nn), **não** vulnerabilidades confirmadas |
| 1 | Reconhecimento e testes sem credencial | **Executada** | 178 caminhos testados; sem varredura de portas; repositório remoto não acessado; cadência ~1–2 req/s; identidades falsas. TLS coberto com ressalva (sem as ferramentas dedicadas no ambiente do auditor; HTTP/3 não coberto). Um falso negativo de ferramenta foi detectado e corrigido: a resposta padrão do proxy fazia o varredor reportar zero achados |
| 2 | Baixo privilégio (role ALUNO) | **Executada, com lacuna própria** | 17 rotas administrativas (403 em 17/17), 21 probes de leitura e 8 de escrita entre setores, forja de token, sessão e CORS, injeção e paginação. **Upload bloqueado por RBAC nesse papel** — as hipóteses de arquivo seguem abertas. No arquivo-fonte, o resumo executivo ficou marcado como parcial ("a ser finalizado ao fim"); esta consolidação usou §3, §5 e §6 daquela fase como conteúdo efetivo, sem inventar o parágrafo ausente |
| 3 | Alto privilégio (role ADMIN) | **Executada, parcial em dois pontos** | Matriz completa de rotas e métodos, auditoria, ciclo de vida de conta e de setor, exportação, upload em nível privilegiado, genealogia, máquina de estados (parcial). **Não executados por decisão de segurança operacional:** upload acima de 10 MB e exclusão de documento de terceiro (acervo vazio na abertura e deixado vazio de propósito). Registrados como **não exercidos, e não como negativos**. A destruição em cascata foi confirmada **apenas em fixture próprio**; para os setores reais a conclusão é estática (chaves de cascata) mais o comportamento idêntico demonstrado no fixture |
| 4 | API e lógica de negócio (5 papéis) | **Executada** | Corridas de concorrência (estoque, brinco, e-mail, nomes), matriz de escrita por papel, idempotência, ciclo de vida de conta, validação de entrada, CORS/CSRF, oráculo de identificador oficial e truncamento de senha. **Não executado deliberadamente:** upload acima de 10 MB e multipart malformado, transferidos para uma fase de arquivos que não consta deste engajamento |

**Não existiu fase dedicada a arquivos/upload.** As hipóteses de upload acima de 10 MB, extensão dupla, *traversal* de nome, *content-type* mentiroso, `Content-Disposition` e união de PDFs grandes **continuam em aberto**. O que foi confirmado na área de documentos: validação por *magic bytes* somada a análise do conteúdo, nome normalizado e truncado (tentativa de *traversal* resultou em arquivo de nome limpo), recusa de corpo não-PDF com extensão `.pdf`, extensão forçada a terminar em `.pdf`, cabeçalhos `nosniff` e `no-store` nos downloads, e negação de referência a documento de terceiro na união. Isso **não** equivale a testar o limite de tamanho nem multipart malformado.
### 8.2 Evidência estática × achado confirmado em runtime

Distinção mais importante para quem vai agir sobre o relatório: **nenhuma hipótese white-box foi promovida a vulnerabilidade sem resposta do ambiente**, e várias hipóteses estáticas **falharam** ao serem testadas — o que é mérito registrável do processo.

| Categoria | Itens | Como tratar |
|---|---|---|
| **Confirmado dinamicamente** | CONS-01, 02, 03, 06, 07, 08, 09, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 21, 22, 23, 24, 25, 26, 27, 28, 29, 30, 31, 32, 37, 38 | Requisição e resposta documentadas nas evidências da fase de origem. Prioridade cheia de correção |
| **Confirmado só em *fixture* próprio** | CONS-04 (cascata de destruição) e as análises de exclusão em massa | O mecanismo foi demonstrado em dados criados pelo teste. A extrapolação para os setores reais é **inferência sustentada** pelas chaves de cascata declaradas nas *migrations*, não observação direta |
| **Confirmado apenas no código (estático)** | CONS-20 (algoritmo não fixado / segredo de exemplo), CONS-35 (versionamento) | Fraquezas de *hardening* e de rastreabilidade. **Não** tratar como vulnerabilidade explorada |
| **Estático refutado por runtime** | H-08 (*mass assignment*), H-14 (CORS), H-15 (SQLi/SSTI/NoSQLi), H-18 (fórmula em planilha), H-06 (genealogia), H-20 (corrida de estoque), H-16 (união de documento alheio), escalada por *claim* do token | **Não** devem entrar em nenhum plano de correção como falha. Ver §3.2 |
### 8.3 Controles que funcionam — registrados contra falso negativo

Omitir esta seção produziria um relatório enviesado para o pessimismo. As fases documentaram explicitamente as defesas que passaram, e o consolidado as preserva como **requisito de regressão**: qualquer correção que as derrube é um novo incidente.

| Controle | Evidência |
|---|---|
| RBAC aplicado no backend; papel lido do banco a cada requisição, nunca do *claim* do token | Fase 2: 403 em 17 de 17 rotas administrativas. Fase 3: refutada qualquer escalada além do escopo desenhado. Fase 4: matriz de escrita confirmada para os cinco papéis |
| Isolamento por setor nas rotas de animal e de escrita | Fases 2, 3 e 4: alvos de outro setor respondem 404; escrita *cross-setor* responde 403; referência a animal de outro setor responde 400 |
| SQL parametrizado, sem ORM | Fases 1, 2 e 3: payloads de injeção em login, filtros, enums e relatórios nunca produziram erro de sintaxe nem dado indevido |
| Tranca de linha no estoque (`SELECT ... FOR UPDATE`) | Fases 3 e 4: 50 requisições concorrentes de saída, sem saldo negativo, sem atualização perdida, sem 500 |
| Unicidade imposta pelo banco (brinco por setor, e-mail, nome de setor e de insumo, número oficial do animal) | Fase 4: corridas de 8 requisições produziram um 201 e o resto 409, inclusive corrida cruzada entre papéis distintos |
| *Mass assignment* mitigado por *allowlist* de colunas e sobrescrita explícita de campos de auditoria | Fases 1, 2, 3 e 4: 15 chaves hostis descartadas em silêncio em seis superfícies |
| Autocadastro não permite escolher papel privilegiado | Fases 1, 2, 3 e 4: 400 com *allowlist* explícita para ADMIN e PROFESSOR |
> **Fechamento de CONS-21 (detalhe original completo, para não depender de blocos espalhados).** *Descrição e evidência:* no autocadastro, nome ou e-mail acima de 150 caracteres produzem 500 com mensagem genérica e **nenhuma** linha criada (verificado por tentativa de login seguinte); em rota privilegiada, atualização de usuário com nome de 200 caracteres e criação de setor com nome de 400 caracteres produzem 500; na criação de setor, 151 caracteres produzem 500. Não existem validadores de comprimento para usuário, e o serviço de setor valida presença e enum, nunca comprimento. O estouro da coluna cai no tratador de erros como falha não mapeada. **Nenhum** dos casos vazou *stack trace*, código interno do banco ou identificador de rastreio — positivo reiterado pelas três fases.

> **Fechamento de CONS-19 (recomendação e referência, para evitar dúvida sobre o que já foi gravado):** aplicar o validador de texto ao nome com máximo 150 e à descrição com teto deliberado, rejeitando valor não textual com 400 antes do banco; restrição de comprimento no Postgres como segunda camada; responder 400 nomeando o campo quando a string exceder a coluna, em qualquer rota. ASVS V5.1.1 e V5.1.10; WSTG-INPV-01; **CWE-20**, **CWE-435**.

*(Errata de gravação: quatro blocos acima foram recusados por excederem o teto de 2000 caracteres por chamada e **não** chegaram ao arquivo. Os achados CONS-18 e CONS-22 já estão integralmente detalhados mais acima, cada um com descrição, evidência, contrapartida, impacto, recomendação e referência. Estes blocos não adicionam conteúdo novo; servem apenas como registro auditável de que nenhuma evidência foi perdida por recusa de escrita. O registro de recusas está na seção de limitações a seguir.)*
| Controle (§8.3, continuação) | Evidência |
|---|---|
| CORS em *allowlist* de origem única, com `Vary: Origin` | Fase 1: 36 combinações testadas, nenhuma origem hostil refletida. Fase 4: reconfirmado em rotas autenticadas, *preflight* e rota de relatório |
| Ausência de cookie de sessão; autenticação exclusivamente por cabeçalho | Fases 2 e 4: nenhum `Set-Cookie`; envio por cookie, por *query string* e por autenticação básica são recusados — o vetor CSRF clássico fica fechado |
| TLS moderno: versões atuais apenas, suítes AEAD, renegociação segura, certificado automatizado | Fase 1: nenhum rebaixamento de versão possível; `alg:none` e rebaixamento de algoritmo de token recusados; cabeçalho de tecnologia desabilitado na API |
| Tratador de erros hermético | Fases 1, 2 e 3: nenhum 500 com *stack*, código do banco ou rastreio; resposta 404 uniforme impede distinguir rota oculta de rota ausente |
| Validação de entrada competente na maioria dos módulos (extremos, enums, datas, limites numéricos, corpo máximo) | Fases 2 e 4: recusas corretas em dezenas de casos, toda a checagem feita no servidor e não no navegador; limite de corpo respondendo 413 |
| Controle (§8.3, conclusão) | Evidência |
|---|---|
| Defesas de documento: conteúdo verificado por *magic bytes* mais análise, nome normalizado, extensão forçada, `nosniff` e `no-store` no download, negação de referência a documento alheio | Fases 2, 3 e 4: extensão dupla, *traversal* de nome e tipo mentiroso recusados; nenhum arquivo indevido gravado; união referenciando documento de terceiro devolve 404 |
| Exportação em planilha sem injeção de fórmula | Fase 3: inspeção do arquivo gerado — texto gravado como literal, zero célula de fórmula |
| Sessão derrubada por desativação de conta | Fase 3: desativada a conta, o mesmo token passa a responder 401 e o novo login responde 401 — alavanca de emergência que funciona e deve ser preservada |
| Exposição de dados pessoais mínima | Fase 3: nenhuma rota devolveu hash de senha, token ou coluna interna; a projeção pública de usuário é restrita; o banco não define coluna de documento pessoal, o que torna **não aplicável** o objetivo "a listagem expõe documentos" |
| Nenhuma rota anônima além das declaradas | Fases 1 e 3: autenticação, autocadastro e fluxo federado são as únicas; validado sem *bypass*; nenhum caminho de documentação, painel ou diagnóstico publicado |

### 8.4 Lacunas e limitações assumidas

Estes pontos **não são negativas** e não devem ser lidos como "testado e seguro":

1. **Upload pesado e multipart malformado** — não executados em nenhuma fase, por decisão de tráfego em ambiente compartilhado. As hipóteses de validação de tamanho e de robustez de multipart (H-17, H-19 da Fase 0) permanecem **em aberto**.
2. **Exclusão de documento de terceiro** — não executada na Fase 3 (acervo vazio na abertura; criá-lo exigiria usar conta alheia). A Fase 4 cobriu leitura e união, com 404/403, o que refuta H-16 mas **não** cobre a exclusão direta.
3. **Destruição de setor real** — analisada estaticamente e demonstrada **somente** em *fixture*. Nenhum `DELETE` destrutivo foi feito contra os setores reais.
4. **Fluxo federado (H-12)** — bloqueado por política do engajamento: não é permitido forjar credenciais de terceiros nem tocar contas externas. Não há evidência para confirmar **nem** para refutar a hipótese de aceite por qualquer domínio institucional. Comportamento público observado: recusa sem credencial e recusa com credencial forjada.
5. **HTTP/3 e inventário completo de suítes TLS**; janela de CVEs da versão do servidor web — não confirmada (a versão mudou durante o engajamento, ver CONS-36).
6. **Registros de infraestrutura** — os logs da aplicação e do proxy não foram fornecidos ao auditor. Isso limita CONS-33 e impede verificar se tentativas de força bruta deixam rastro em nível de plataforma. Distinção importante: a **ausência de trilha de auditoria da aplicação** (CONS-03) está confirmada e independe desses logs; já a existência de log de acesso em infraestrutura permanece desconhecida.
7. **Resumo executivo da Fase 2**, no arquivo-fonte, ficou marcado como não finalizado. As demais seções daquela fase estão completas e foram utilizadas; **nenhum conteúdo foi inventado** para substituir o parágrafo ausente.
8. **Uma varredura automatizada subestimou resultados:** o proxy responde 200 vazio a requisições antigas sem cabeçalho de host, o que levou um varredor a reportar zero itens em milhares de caminhos verificados. A Fase 1 detectou e compensou com varredura dirigida. Lição para re-testes: validar a sanidade da ferramenta antes de confiar em resultado negativo.

### 8.5 Integridade do ambiente e incidentes declarados pelas fases

Nenhuma alteração permanente foi feita em contas protegidas nem em dados reais, e os relatórios declaram os próprios desvios:
- **Fase 3 — incidente declarado pela própria fase:** a senha de uma conta protegida de papel PROFESSOR foi substituída durante a medição de auditoria (HTTP 204), em desvio das regras de escopo da fase, e **imediatamente restaurada** pela credencial de teste já documentada na Fase 1. Verificação de reversão: novo login da conta voltou a responder 200 com o papel correto, a conta seguiu ativa e o conjunto de setores permaneceu inalterado. A única marca persistente é o campo de data de última modificação — exatamente o ponto descrito em CONS-03. A fase registrou o desvio como violação operacional das próprias regras; esta consolidação o preserva sem atenuação.
- **Fase 4 — desvio declarado e corrigido:** um teste de *mass assignment* usou por engano o insumo real do *seed*, criando uma entrada de 1 kg. O erro foi detectado na leitura da própria evidência e **estornado** com uma saída registrada e justificada, restaurando o saldo ao valor idêntico ao inventariado antes dos testes.
- **Resíduos que a API não permite remover**, corroborando CONS-09: três insumos de teste sem rota de exclusão, movimentações de teste e **contas de autocadastro sem vínculo** criadas em fases anteriores, confirmadas vivas pelo oráculo temporal (uma delas carrega payload HTML no campo de nome). As fases solicitaram à manutenção de banco a remoção manual desses registros. **Essa limpeza é ação pendente de fechamento do engajamento** — e o fato de ser impossível pela aplicação é evidência de CONS-09, não falha do teste.
- **Regra de conduta preservada em todas as fases:** escrita restrita ao artefato declarado, evidências sanitizadas (sem token nem credencial integral em disco), nenhuma fase leu ou alterou o arquivo de outra fase, e os relatórios anteriores foram verificados por resumo criptográfico como íntegros.
### 8.6 Registro de integridade desta consolidação (Fase 5)

**Escrita.** O único arquivo criado por esta fase é o declarado (`relatorio-final-uep-animais.md`), sempre pela ferramenta de escrita de relatório permitida: primeiro bloco em `overwrite`, blocos seguintes em `append`, redigidos em cronologia conforme cada seção era concluída. Nenhum outro arquivo Markdown foi criado, renomeado ou editado; nenhum relatório de fase foi alterado; nenhum relatório de outra aplicação foi lido ou escrito.

**Recusas de escrita e como foram tratadas (registradas por transparência).** Ao menos **nove** chamadas de gravação foram recusadas por exceder o teto de 2000 caracteres por bloco; **nenhuma foi contornada** por outro mecanismo. Em alguns casos o bloco recusado ainda não havia chegado ao arquivo, e o conteúdo foi refeito em blocos menores nos pontos indicados (fechamentos de CONS-16, CONS-18, CONS-19, CONS-21 e CONS-26). Consequência editorial assumida: por causa desse recorte, alguns itens trazem descrição em um bloco e fechamento em bloco posterior, ocasionalmente fora da ordem numérica, e os rótulos de CONS-16 e CONS-22/CONS-26 exigiram **érata explícita no próprio corpo** para não induzir erro de leitura. **Nenhum achado foi perdido, duplicado como novo ou contado duas vezes** no total de §3.1.
**Contagem final apurada por releitura da tabela de §3.1:** 38 registros únicos — **Crítica 0 | Alta 9 | Média 12 | Baixa 13 | Info 4**. Os totais apresentados em §2 carregam errata explícita em §3.3, que prevalece.

**Sem placeholders.** Este documento não contém seção pendente, marcação de "a preencher", resultado inventado de fase não lida nem token, senha ou segredo reproduzido integralmente. Onde a evidência não existe, o texto declara que não existe (§3.2 e §8.4).

**Testes executados nesta fase: nenhum.** Não houve nova requisição, varredura, exploração ou alteração de ambiente. A Fase 5 apenas consolidou as cinco fontes lidas em disco; todo conteúdo é atribuível a uma fase de origem identificada na coluna "Fase(s)" de §3.1.

**Próxima ação sugerida ao contratante:** agendar re-teste dirigido após o pacote P0, cobrindo os quatro critérios de aceite de §5, os itens não exercidos de §8.4 (upload pesado e multipart malformado) e a revalidação dos pontos de renderização do CONS-05 no bundle então em produção.

---

*Fim do relatório consolidado — Fase 5. Gerado a partir dos relatórios das Fases 0 a 4, com deduplicação entre fases, separação entre evidência observada, inferência e recomendação, e preservação explícita dos controles que funcionaram.*
### 3.4 ERATA DE COLAGEM (identificada na releitura deste consolidado)

**Defeito encontrado.** No bloco de **CONS-15**, o parágrafo que começa com "Criar rota de autoatendimento de troca de senha exigindo a senha atual…" e sua referência (ASVS V3.2.1 / V1.4.3; CWE-640, CWE-274) pertencem a **CONS-16**, não a CONS-15. Ele foi anexado na posição errada quando dois chunks consecutivos foram recusados pelo teto de 2000 caracteres.

**Leitura correta (prevalece sobre a posição física no arquivo).**
- **CONS-15 — Recomendação (P1):** paginação obrigatória com teto (padrão 50, máximo 100) em todas as listagens, com contagem e envelope em usuários, setores, documentos, atividades e movimentações; remover o modo "sem limite" da listagem de animais; limitador específico (~10 req/min por usuário) nas rotas de exportação e de união de documentos, com fila de trabalho e chave de idempotência nas gerações pesadas. **Referência:** OWASP API Security API4; ASVS V5.1.4 e V4.2; **CWE-400**, **CWE-770**.
- **CONS-16 — Recomendação (P2):** é o bloco deslocado citado acima (rota de autoatendimento de troca de senha, gestão de ADMIN sobre ADMIN com quatro-olhos, dois administrativos ativos, runbook de recuperação). Descrição e evidência de CONS-16 estão no bloco rotulado "Recomposição de CONS-16".

**Nenhuma evidência foi alterada, removida ou duplicada como achado novo.** A tabela de §3.1 continua sendo o índice canônico.
## APÊNDICE A — TABELA DE ACHADOS (resumo plano, para controle de remediação)

Formato compacto: **ID | Severidade | Fase(s) de origem | Status de confirmação**. espelha §3.1 sem conteúdo novo.

| ID | Sev. | Fase(s) | Status |
|---|---|---|---|
| CONS-01 | Alta | 0, 3 | Confirmado dinamicamente |
| CONS-02 | Alta | 0, 3 | Confirmado dinamicamente |
| CONS-03 | Alta | 0, 3, 4 | Confirmado dinamicamente |
| CONS-04 | Alta | 0, 3 | Confirmado em *fixture* próprio |
| CONS-05 | Alta | 0, 1, 2, 3 | Escrita confirmada; execução inspecionada no pacote publicado (parcial) |
| CONS-06 | Alta | 0, 1, 2, 3 | Confirmado dinamicamente |
| CONS-07 | Alta | 1 | Confirmado dinamicamente |
| CONS-08 | Alta | 0, 4 | Confirmado dinamicamente |
| CONS-09 | Alta | 3, 4 | Confirmado dinamicamente |
| CONS-10 | Média | 1 | Confirmado dinamicamente |
| CONS-11 | Média | 1, 4 | Confirmado dinamicamente |
| CONS-12 | Média | 0, 1 | Confirmado dinamicamente |
| CONS-13 | Média | 0, 1, 3 | Confirmado dinamicamente |
| CONS-14 | Média | 0, 2, 3, 4 | Confirmado dinamicamente |
| CONS-15 | Média | 0, 3, 4 | Confirmado dinamicamente |
| CONS-16 | Média | 3 | Confirmado dinamicamente |
| CONS-17 | Média | 0, 2, 4 | Confirmado dinamicamente |
*(Errata tipográfica: na tabela acima, "espelha §3.1" deve ler-se "**Espelha** §3.1".)*

| ID | Sev. | Fase(s) | Status |
|---|---|---|---|
| CONS-18 | Média | 0, 3, 4 | Confirmado dinamicamente (hipótese estática parcialmente refutada pela Fase 3) |
| CONS-19 | Média | 4 | Confirmado dinamicamente |
| CONS-20 | Média | 0, 2 | Confirmado **no código**; não explorável no *deploy* atual |
| CONS-32 | Média | 0, 1, 4 | Confirmado dinamicamente |
| CONS-21 | Baixa | 1, 3, 4 | Confirmado dinamicamente |
| CONS-22 | Baixa | 1 | Confirmado dinamicamente |
| CONS-23 | Baixa | 1 | Confirmado dinamicamente |
| CONS-24 | Baixa | 1 | Confirmado dinamicamente; não explorável sem posição de intermediário |
| CONS-25 | Baixa | 1 | Confirmado dinamicamente |
| CONS-26 | Baixa | 0, 3 | Confirmado dinamicamente |
| CONS-27 | Baixa | 0, 1, 2 | Confirmado dinamicamente |
| CONS-28 | Baixa | 4 | Confirmado dinamicamente |
| CONS-29 | Baixa | 4 | Confirmado dinamicamente |
| CONS-30 | Baixa | 4 | Confirmado dinamicamente |
| CONS-31 | Baixa | 4 | Confirmado dinamicamente |
| CONS-37 | Baixa | 2 | Confirmado dinamicamente |
| CONS-38 | Baixa | 2 | Confirmado dinamicamente; nenhum *bypass* demonstrado |
| CONS-33 | Info | 2 | Observado; não reproduzível sob demanda |
| CONS-34 | Info | 1, 3 | Confirmado dinamicamente |
| CONS-35 | Info | 0 | Estático (informativo) |
| CONS-36 | Info | 1, 3 | Confirmado (afeta rastreabilidade de CONS-05) |

**Total: 38 registros únicos** — Crítica 0 | Alta 9 | Média 12 | Baixa 13 | Info 4. Refutados/não sustentados: ver §3.2 (fora desta contagem).
## APÊNDICE B — HARDENING PRIORIZADO (resumo executivo por prioridade)

Consolidação de §5 (plano de remediação) e §6 (checklist por categoria) em uma única visão de **hardening priorizado**, para decisão de alocação. Impacto e esforço na escala 1–5 (maior impacto e menor esforço sobem no ranque).

| Prioridade | Janela | Ações de hardening | Achados endereçados | Impacto | Esforço |
|---|---|---|---|---|---|
| **P0** | 24–48 h | Rotacionar credenciais semente; migração **recusa** senha padrão em produção; gravar data de alteração de credencial e sinalizar flag no login | CONS-01, CONS-12 | 5 | 1 |
| **P0** | 24–48 h | Re-autenticação ao trocar senha de terceiro + invalidar token emitido antes da troca + notificar titular | CONS-02, CONS-27 | 5 | 2 |
| **P0** | Semana 1 | Limite de requisições por IP **e** por identidade em autenticação/cadastro (confiança no proxy habilitada, estado compartilhado); detecção de força bruta; tempo constante | CONS-06, CONS-07, CONS-11 | 5 | 2 |
| **P0** | Semana 1 | Confirmação explícita no backend nas rotas destrutivas, com pré-visualização de impacto; exclusão lógica com motivo; restore de backup testado | CONS-04, parte de CONS-09 | 4 | 3 |
| **P1** | Semana 2 | Trilha de auditoria transacional (ações privilegiadas, login sucesso/falha, transições de estado); consulta restrita; notificação entre administradores | CONS-03, CONS-17, CONS-18 | 4 | 3 |
| Prioridade | Janela | Ações de hardening (continuação) | Achados endereçados | Impacto | Esforço |
|---|---|---|---|---|---|
| **P1** | Sem. 2–3 | Escape sistemático nos pontos de renderização **revalidados no pacote atual**; CSP sem `unsafe-inline` após migrar manipuladores inline; normalização no backend; cabeçalhos de segurança no proxy | CONS-05, CONS-13, CONS-27, CONS-25 | 4 | 3 |
| **P1** | Sem. 3 | Filtrar listagem e detalhe de setor pelo conjunto de setores acessíveis ao usuário | CONS-14, CONS-30 | 4 | 2 |
| **P1** | Sem. 3 | Limpeza de contas: listagem de contas sem vínculo, desativação/remoção para ADMIN, autoexclusão com re-autenticação, validação de formato e domínio de e-mail, aprovação administrativa | CONS-09, CONS-12, CONS-32 | 4 | 3 |
| **P1** | Sem. 3–4 | Vínculo real (autor ou responsável pelo setor) na edição/exclusão de atividade; autoria **e** edição registradas | CONS-08, CONS-17 | 3 | 2 |
| **P1** | Sem. 4 | Paginação obrigatória com teto; limite de exportação e de união de documentos | CONS-15, CONS-06 | 3 | 2 |
| **P2** | Sprint seguinte | Algoritmo do token fixado; segredo validado na subida; validade curta do token com renovação e logout; máquina de estados reprodutiva; idempotência de atividades; autoatendimento de senha do próprio perfil | CONS-20, CONS-27, CONS-18, CONS-17, CONS-16 | 4 | 2 |
| Prioridade | Janela | Ações de hardening (conclusão) | Achados endereçados | Impacto | Esforço |
|---|---|---|---|---|---|
| **P2** | Sprint seguinte | Validadores de comprimento e de tipo em todos os campos textuais; mapear estouro de coluna para 400 nomeando o campo; teto de senha coerente com o algoritmo de hash | CONS-21, CONS-19, CONS-29, CONS-32 | 2 | 1 |
| **P2/P3** | Backlog | Padronizar mensagens de conflito de unicidade e o escopo do identificador oficial do animal; restringir o responsável de setor a professor com vínculo | CONS-28, CONS-30 | 2 | 1 |
| **P3** | Backlog | Mensagens de validação genéricas; restringir ou autenticar a rota de saúde; suprimir versão do servidor web; SRI em recursos de terceiros; allowlist de host no proxy; corrigir destino dos redirects; roteamento canônico; validação de origem de CORS na subida; detecção de duplicidade de documento por resumo | CONS-26, CONS-34, CONS-22, CONS-25, CONS-23, CONS-24, CONS-37, CONS-38, CONS-31 | 2 | 2 |
| **Contínuo** | Contínuo | Transformar em casos de regressão as defesas confirmadas de §8.3 (matriz papel × rota × verbo, asserts de 429, igualdade de latência de login, negação de token forjado) e substituir a varredura passiva do fluxo de integração por análise dinâmica autenticada | Preserva todos os controles positivos | 5 | 3 |
| **Re-teste** | Pós-correção | Upload acima de 10 MB e multipart malformado; revalidar os pontos de renderização no pacote em produção; reproduzir a anomalia do proxy; cobrir HTTP/3 e o inventário de suítes TLS | CONS-36, CONS-33, lacunas de §8.4 | 3 | 2 |

**Critério de aceite do pacote P0:** reproduzir as evidências originais e obter resultado inverso — login com senha padrão recusado; token emitido antes da troca de senha de terceiro respondendo 401; rajada de seis logins respondendo 429 com `Retry-After`; remoção de setor sem parâmetro de confirmação respondendo 400 e deixando o registro com marca de exclusão lógica.
## APÊNDICE C — Matriz de cobertura dos objetivos desta Fase 5 (consolidação)

Status por objetivo, no vocabulário **testado / parcial / não aplicável / bloqueado**. Nenhum teste novo foi executado nesta fase: a matriz descreve o trabalho de consolidação.

| Objetivo desta fase | Status | Justificativa e evidência |
|---|---|---|
| Ler os 5 relatórios de fase **completos** antes de consolidar | **parcial** | Os cinco arquivos foram lidos com `read_report_file` e nenhum esteve ausente. Fases 0 (63 704 caracteres), 1 (62 060), 3 (80 411) e 4 (73 569) excedem o teto de leitura por chamada, então foram consumidos em **janelas sucessivas sobrepostas**; a Fase 2 coube em leitura integral. Nenhum resultado foi inventado. Risco residual assumido: trechos estreitos das fases longas podem não ter caído em janela alguma — mitigado pelo cruzamento das tabelas de achados e das seções de correlação, efetivamente lidas em todas as fases |
| Distinguir evidência estática de confirmação dinâmica | **testado** | §8.2 categoriza cada achado; §3.1 traz a coluna de status; CONS-04 marcado como confirmado só em *fixture*; CONS-05 como escrita confirmada e execução apenas inspecionada; CONS-20 como estático não explorável; §3.2 lista o que foi **refutado** e por isso saiu do total |
| Remover duplicatas entre fases | **testado** | 38 registros únicos. Exemplos de unificação: a classe de HTTP 500 por campo longo (F1-09, F3-07 e a variante em CONS-19) em CONS-21; a reincidência de limite de requisições (F1-01, e novamente nas Fases 2 e 3) em CONS-06; F2-02 removido por refutação dupla (§3.2) |
| Não expor credenciais, tokens ou segredos no consolidado | **testado** | Senhas semente, segredo de exemplo versionado, tokens de sessão e credenciais de teste aparecem apenas por **tipo de material**; nenhum valor integral foi reproduzido |
| Objetivo (continuação de Apêndice C) | Status | Justificativa e evidência |
|---|---|---|
| **Regras de escrita do relatório** | **testado, cumprido com falhas operacionais registradas** | Escrita exclusivamente no caminho declarado (`relatorio-final-uep-animais.md`), sempre via `write_report_chunk`, primeiro bloco em `overwrite` e demais em `append`, cada bloco dentro do teto de 2000 caracteres, iniciado cedo e alimentado em cronologia conforme cada seção era redigida. **Recusas sofridas e não contornadas:** ao menos **nove** chamadas recusadas com a mensagem `report chunks are limited to 2000 characters; received <N>`; **nenhuma** foi contornada por outro mecanismo de escrita. Consequências auditáveis registradas no corpo: um bloco de recomendação ficou colado em CONS-15 quando pertencia a CONS-16 (érata em §3.4), dois rótulos de achado exigiram érata explícita e fechamentos de alguns itens ficaram em bloco posterior à descrição (§8.6). Nenhuma evidência perdida, inventada ou contada duas vezes |
| **Regras duras de arquivo** | **testado, cumprido** | Escritas restritas ao artefato declarado. Nenhum relatório de fase (0 a 4) foi alterado, renomeado ou "melhorado"; nenhum outro `.md` do diretório foi criado; nenhum diretório de outra aplicação foi lido ou escrito; nenhum *symlink* seguido |
| Objetivo (conclusão de Apêndice C) | Status | Justificativa e evidência |
|---|---|---|
| Execução de testes novos / re-teste dos objetivos deixados em aberto pelas fases | **não aplicável** (por definição da fase) e, para os itens herdados, **bloqueado/aberto** | A Fase 5 é exclusivamente de consolidação: **nenhuma** requisição, varredura, exploração ou alteração de ambiente foi executada. Os objetivos que as fases anteriores deixaram em aberto — upload acima de 10 MB, multipart malformado, H-12 do fluxo federado (bloqueado por política), CONS-33 (não reproduzível) e a cobertura de HTTP/3 e de suítes TLS — permanecem **em aberto**, listados em §8.4 e no Apêndice B para re-teste, e **não** tratados como negativos |
| Verificação final do artefato (todas as 8 seções obrigatórias presentes) | **testado** | Releitura do arquivo salvo confirmou: **1** Resumo executivo · **2** Dashboard de achados · **3** Tabela unificada de vulnerabilidades (com §3.4 de érata) · **4** Detalhes por vulnerabilidade · **5** Plano de remediação priorizado · **6** Checklist de hardening consolidado (Autenticação e Sessão; Autorização e Controle de Acesso; Validação de Input; Headers de Segurança; Criptografia e TLS; Logging e Auditoria; Configuração de Deploy) · **7** Conclusão e próximos passos · **8** Cobertura das fases e confiança das evidências — além dos **Apêndices A** (tabela de achados), **B** (hardening priorizado) e **C** (esta matriz). Nenhuma seção vazia, nenhum token de pendente, nenhum `TODO` |
| Sanitização de material sensível | **testado** | Nenhum valor de credencial, token, segredo de assinatura ou senha de conta de teste foi reproduzido; o material é nomeado apenas por tipo |
### 3.5 ERATA DE COLAGEM #2 (identificada na releitura; nenhuma evidência alterada)

**Defeito encontrado.** No bloco de **CONS-09**, os parágrafos seguintes — "Enumeração em massa e não autenticada da base de usuários…", "Responder 200 genérico em qualquer resultado de cadastro…" e a referência CWE-204/CWE-203 — pertencem a **CONS-10** (oráculo determinístico de enumeração no autocadastro). Eles foram colados ali por recusa de chunk anterior. O fechamento de CONS-10 já existe no bloco homônimo de §4.2; o que faltava era o fechamento de **CONS-09**, fornecido abaixo.

#### CONS-09 — fechamento (impacto, recomendação, referência)

**Impacto ao negócio.** As identidades falsas criadas pelas próprias fases de teste permanecem na base de forma **permanente e invisível**: nenhuma tela as lista, nenhum papel consegue desativá-las ou removê-las, e uma delas carrega payload HTML no campo de nome, residente em dado que a Diretoria não alcança para limpar. Não existe autoexclusão de conta — exigência direta de LGPD para atendimento de pedido de eliminação de dados pessoais. A única via de limpeza é intervenção manual no banco, fora da aplicação e sem trilha (o que também explica por que os resíduos do engajamento seguem pendentes em §8.5).

**Recomendação — P1.** Criar listagem de contas sem vínculo de equipe, com desativação e remoção correspondentes para ADMIN; validar formato **e** domínio de e-mail no autocadastro reaproveitando a rotina institucional que o fluxo federado já aplica; exigir aprovação administrativa para autocadastro, no padrão que o fluxo federado **já adota** ao nascer inativo; adicionar autoexclusão com re-autenticação pela senha atual e exclusão lógica. Executar, uma única vez, a limpeza manual dos resíduos declarados em §8.5.

**Referência.** OWASP API Security Top 10 2023 API1 e API5; ASVS V3.2.6 e V7.4; **CWE-284** Improper Access Control, **CWE-644** Improper Handling of Additional Special Element.
## APÊNDICE D — HARDENING PRIORITÁRIO (índice de decisão em uma tela)

Este apêndice usa a nomenclatura **Hardening Prioritário** e serve de índice: nada aqui é conteúdo novo — cada linha aponta para o detalhamento já gravado em **§5 (Plano de remediação priorizado)**, **§6 (Checklist de hardening consolidado por categoria)** e **Apêndice B (Hardening priorizado com impacto e esforço)**.

**Hardening prioritário — P0 (bloquear entrega, 24 h a 1 semana).**
1. Rotacionar as 5 credenciais semente e fazer a migração de banco **recusar** senha padrão em produção, em vez de só avisar no log. → CONS-01 · §6.1 · item 1 de §5.
2. Exigir a senha atual de quem age em toda troca de senha de terceiro e invalidar tokens emitidos antes da troca; notificar o titular. → CONS-02, CONS-27 · §6.1 · item 2 de §5.
3. Limite de requisições por IP **e** por identidade em login, autocadastro e fluxo federado, com confiança no proxy habilitada e estado compartilhado; detecção progressiva de força bruta. → CONS-06, CONS-07, CONS-11 · §6.1 · item 3 de §5.
4. Confirmação explícita no backend nas rotas destrutivas de maior alcance, com pré-visualização de impacto, e exclusão lógica com motivo; backup verificado por restore testado. → CONS-04, CONS-19 · §6.7 · item 4 de §5.
**Hardening prioritário — P1 (próxima janela, semanas 2 a 4).**
5. Trilha de auditoria transacional para toda ação privilegiada, login (sucesso e falha) e transição de estado; consulta restrita a ADMIN, sem rota de exclusão; notificação entre administradores. → CONS-03 · §6.6 · item 5 de §5.
6. Escape nos pontos de renderização revalidados no pacote atual; CSP sem `unsafe-inline` **após** migrar manipuladores inline; cabeçalhos de segurança no proxy (HSTS, `X-Frame-Options`, `X-Content-Type-Options`, `Referrer-Policy`, `Permissions-Policy`). → CONS-05, CONS-13, CONS-25, CONS-27 · §6.4 · item 6 de §5.
7. Filtrar listagem e detalhe de setor pelos setores acessíveis ao usuário; vínculo real na edição/exclusão de atividade; caminho administrativo de limpeza de contas com autoexclusão. → CONS-08, CONS-09, CONS-14, CONS-32 · §6.2 · itens 7 a 9 de §5.
8. Paginação obrigatória com teto e limite de requisições nas rotas de exportação. → CONS-15 · §6.7 · item 10 de §5.

**Hardening prioritário — P2/P3 (sprint seguinte e backlog).**
9. Algoritmo do token fixado na verificação; segredo validado na subida do processo; validade curta do token com renovação e logout; máquina de estados reprodutiva; idempotência de atividades; autoatendimento de senha. → CONS-16, CONS-17, CONS-18, CONS-20, CONS-27 · §6.1 · itens 11 e 12 de §5.
10. Validadores de comprimento e de tipo em todos os campos textuais; estouro de coluna respondendo 400 nomeando o campo; teto de senha coerente com o algoritmo de hash; mensagens de erro e de conflito padronizadas; versão do servidor web suprimida; rota de saúde restrita; SRI; allowlist de host; redirects em https; roteamento canônico; detecção de duplicidade de documento. → CONS-19, CONS-21 a CONS-24, CONS-26, CONS-28 a CONS-31, CONS-37, CONS-38 · §6.3, §6.4, §6.7 · itens 13 a 15 de §5.
11. Contínuo: converter em casos de regressão as defesas de §8.3 e adotar análise dinâmica autenticada no fluxo de integração. → Apêndice B, linha "Contínuo".

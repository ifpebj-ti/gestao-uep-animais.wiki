# Modelagem de Ameaças

**Projeto:** Gestão da UEP – Agropecuária (Animais)
**Módulos Abrangidos:** Bovinocultura, Suinocultura, Avicultura e Cunicultura (as UEPs
cadastradas hoje; o banco também aceita Caprinocultura, Ovinocultura e Laticínios)
**Instituição:** IFPE Campus Belo Jardim — Projeto Integrador (7º Período)
**Metodologias:** STRIDE (segurança de ativos, infraestrutura e processos de negócio)
e LINDDUN (privacidade de dados pessoais e conformidade com a LGPD), com
referencial OWASP Secure Coding Practices e NIST SSDF (SP 800-218).

A modelagem de ameaças visa mapear sistematicamente os riscos à segurança e à
privacidade do software antes e durante a sua implementação.

## 1. O que precisa ser protegido (Ativos Críticos)

O sistema centraliza fluxos operacionais e estratégicos das UEPs. Os principais ativos
que compõem o perímetro de proteção são:

- **Dados zootécnicos e produtivos:** registros de genealogia, censo do rebanho/lote,
  pesagens, produção de leite diária, histórico de vermifugação/vacinação.
- **Dados de controle reprodutivo e sanitário:** diagnósticos de gestação, datas de
  desmame, coberturas/inseminações, intervenções sanitárias (dentes/ferro em
  leitões), manejo de maternidade/creche.
- **Informações financeiras e processos de compra:** fichas de compras, valores
  depreciados de matrizes/reprodutores, valores de venda por quilo/litro, relatórios
  consolidados de estimativa/aquisição de ração e insumos.
- **Dados pessoais (LGPD):** registros cadastrais de professores, técnicos de campo,
  estagiários, discentes e compradores/fornecedores.
- **Infraestrutura e pipeline:** credenciais do banco de dados, variáveis de ambiente
  (`.env`), tokens de sessão, scripts de automação/dados (`data/scripts/app.py`),
  pipelines de CI/CD e imagens de contêiner.

## 2. Metodologia STRIDE (Segurança Técnica)

### 2.1 Informações do modelo e escopo

- **Aplicação:** Gestão da UEP - Agropecuária (Animais) — sistema web/monorepo para
  centralização de censo animal, controle sanitário/vacinal, ciclo reprodutivo,
  estimativa de consumo de ração e apoio a processos de compra.

**Pontos de entrada (Entry Points):**
| ID | Descrição |
|---|---|
| EP01 | UI Web/App (HTTPS) — inserção de dados zootécnicos e consulta de relatórios |
| EP02 | Endpoints REST da API Backend — autenticação, CRUD de animais, estoque de ração, cálculos |
| EP03 | Scripts de Dados/ETL (Python) — automação e pré-processamento de censo (`data/scripts/app.py`) |

**Pontos de saída (Exit Points):**
| ID | Descrição |
|---|---|
| XP01 | Respostas HTTP/JSON da API — dados de rebanho e relatórios estruturados |
| XP02 | Exportação de arquivos (CSV/documentos) para pedidos de compra |

**Níveis de confiança (Trust Levels):**
| Nível | Perfil | Permissões |
|---|---|---|
| 1 | Anônimo / Internet aberta | Tráfego pré-autenticação, restrito à tela de login |
| 2 | Discente / Estagiário | Leitura e inserção de dados zootécnicos diários |
| 3 | Técnico / Docente responsável pela UEP | Edição, controle sanitário e baixa de lotes |
| 4 | Gestor Geral / Setor de Compras | Aprovação orçamentária e consolidação de compras |
| 5 | Sistema / Service Account | Acesso direto ao banco de dados e segredos de infraestrutura |

### 2.2 Diagrama simplificado de fluxo de dados

```
[Discente/Técnico/Gestor] --HTTPS--> [Frontend HTML/CSS] (EP01)
                                          |
                                    (fetch/API calls)
                                          v
                          [Backend JavaScript - API REST] (EP02)
                               |                    |
                        (auth/authz)          (regras de negócio)
                               |                    |
                               v                    v
                        [Banco de Dados]   [Scripts de Dados Python] (EP03)
                         (animais, estoque,   (relatórios, agregações)
                          usuários)
                               |
                        [Volume Docker / VM em nuvem]
```

**Fronteiras de confiança:** Cliente ↔ Frontend; Frontend ↔ Backend (toda validação
real ocorre aqui); Backend ↔ Banco (só via ORM/parâmetros); Backend ↔ Serviço
Python (payload validado nos dois lados); Ambiente local (dev) ↔ Produção (VM em
nuvem), segredos nunca compartilhados entre os dois.

### 2.3 Identificação de ameaças STRIDE

| ID | Categoria | Elemento/Alvo | Descrição da ameaça (Use/Abuse Case) |
|---|---|---|---|
| THR-01 | Spoofing Identity | Fluxo de Login (EP01 → API) | Atacante intercepta ou forja tokens JWT/credenciais para se passar por Gestor de UEP e emitir requisições de compra fraudulentas |
| THR-02 | Tampering with Data | App Web ↔ API Backend (EP02) | Interceptação em trânsito ou injeção de parâmetros maliciosos (SQL Injection) nos endpoints de contagem de leitões/vacas ou estoque de ração |
| THR-03 | Repudiation | API Backend / DB Animais | Usuário técnico realiza descarte irregular de reprodutores suínos ou baixa indevida de ração e nega a ação por ausência de logs assinados |
| THR-04 | Information Disclosure | DB Relacional / XP01 | Exposição de relatórios com custos de aquisição e dados sensíveis via mensagens de erro de debug ou IDOR em endpoints de consulta |
| THR-05 | Denial of Service | API Backend / Módulo de Dados (app.py) | Submissão massiva de requisições a rotinas de cálculo de ração estimada ou geração de relatórios, esgotando CPU/memória do contêiner |
| THR-06 | Elevation of Privilege | API Backend (Módulo de Autorização) | Discente/estagiário autenticado altera o papel/role via payload JSON e obtém permissões de Gestor Geral |

### 2.4 Contramedidas e mitigação técnica (OWASP)

| Categoria STRIDE | Técnicas OWASP recomendadas | Implementação específica no projeto |
|---|---|---|
| 1. Spoofing Identity | Autenticação apropriada; proteção de segredos; segredos fora da UI | JWT com assinatura forte e expiração curta; cookies `HttpOnly`/`Secure`/`SameSite`; hash de senha com Argon2id/bcrypt |
| 2. Tampering with Data | Autorização apropriada; hashes/MAC; assinaturas digitais; validação server-side | Prepared statements/consultas parametrizadas; validação allowlist no backend; HTTPS com TLS 1.3 |
| 3. Repudiation | Assinaturas digitais; timestamps confiáveis; trilhas de auditoria | Auditoria centralizada com data/hora do servidor; registro imutável de usuário/IP/ação em operações críticas; logs protegidos contra alteração |
| 4. Information Disclosure | Autorização granular (RBAC/ABAC); criptografia em trânsito e repouso; proteção de segredos | Validação de escopo contextual (mitiga IDOR/BOLA); criptografia AES-256 em repouso; supressão de stack traces; segredos isolados em `.env`/cofre |
| 5. Denial of Service | Autenticação/autorização adequadas; rate limiting; cotas de recursos | Rate limiting em endpoints sensíveis e rotinas pesadas; limitação de CPU/memória nos contêineres; paginação obrigatória em listagens extensas |
| 6. Elevation of Privilege | Least privilege; RBAC; secure by default | RBAC validado estritamente no servidor; imutabilidade de nível de privilégio enviado pelo cliente; contêineres/processos sem usuário root |

### 2.5 Priorização (Impacto x Probabilidade)

| Ameaça | Impacto | Probabilidade | Prioridade |
|---|---|---|---|
| THR-02 — SQL Injection / adulteração de dados | Crítico | Média | 🔴 Alta |
| THR-06 — Escalonamento de privilégio via payload | Crítico | Média | 🔴 Alta |
| Segredos versionados no Git (infra) | Crítico | Média | 🔴 Alta |
| THR-04 — IDOR / vazamento de relatórios | Alto | Média | 🔴 Alta |
| Vulnerabilidade em dependência de terceiros | Alto | Alta | 🔴 Alta |
| THR-01 — Spoofing / força bruta no login | Médio | Média | 🟡 Média |
| THR-03 — Repúdio por ausência de log assinado | Médio | Baixa | 🟡 Média |
| THR-05 — DoS em rotinas de cálculo/relatórios | Médio | Baixa | 🟢 Baixa |

## 3. Metodologia LINDDUN (Privacidade e Conformidade LGPD)

Como o sistema armazena dados de colaboradores, docentes, estudantes e
produtores/fornecedores parceiros, o LINDDUN estrutura os riscos voltados aos
titulares dos dados:

| Categoria | Ameaça identificada | Impacto à privacidade | Mitigação adotada |
|---|---|---|---|
| **L**inkability | Cruzamento de logs de pesagem de animais e horários de acesso de discentes, rastreando rotina física dos alunos | Monitoramento comportamental desproporcional, sem base legal | Desvinculação entre identificadores nominais e métricas zootécnicas; registros analíticos pseudonimizados |
| **I**dentifiability | Exposição direta de CPF, nome completo ou matrícula em planilhas exportadas de censo | Identificação direta e vazamento de PII | DTOs restritos, retornando apenas dados estritamente necessários ao processo |
| **N**on-repudiation (do titular) | Registro de notas operacionais de alunos sem política de expiração | Rastreabilidade excessiva sem direito de exclusão/correção após fim do vínculo | Política automatizada de retenção e descarte de dados acadêmicos secundários |
| **D**etectability | Enumeração de usuários na tela de recuperação de senha ("o e-mail informado pertence ao Gestor de Suinocultura") | Mapeamento de contas ativas e estrutura funcional da instituição por terceiros | Respostas padronizadas e genéricas para recuperação de credenciais |
| **D**isclosure of Information | Envio de relatórios consolidados por HTTP ou dados sensíveis em parâmetros GET de URL | Interceptação de dados cadastrais e contratos de compra em tráfego desprotegido | TLS 1.3 obrigatório; `Cache-Control: no-store` em telas com dados sensíveis; parâmetros via POST/JSON |
| **U**nawareness | Alunos/técnicos não são informados sobre quais ações de manejo são auditadas | Violação do princípio de transparência da LGPD | Termo de Uso e Política de Privacidade no primeiro acesso, com registro de aceite |
| **N**on-compliance | Retenção indefinida de cadastros de técnicos/discentes inativos, sem controle do ciclo de vida | Sanções administrativas da ANPD; descumprimento da LGPD (Lei nº 13.709/2018) | Rotinas de expiração/anonimização periódica para registros obsoletos; revogação de acessos inativos |

## 4. Pipeline de Mitigação Integrado (Defesa em Profundidade)

Para garantir o princípio de Defesa em Profundidade e os controles OWASP/NIST SSDF,
toda requisição aos módulos das UEPs passa pela seguinte esteira de validação antes
de qualquer processamento:

```
[Cliente Web / Frontend]
        |
        v
[1. Camada de Transporte: TLS 1.3 / HTTPS compulsório] --> Mitiga: Information Disclosure
        |
        v
[2. Autenticação & Validação de Sessão: JWT / expiração curta] --> Mitiga: Spoofing
        |
        v
[3. Autorização Granular: RBAC / Least Privilege no backend] --> Mitiga: Elevation of Privilege
        |
        v
[4. Validação Estrutural e Sanitização: Allowlist / Tipagem] --> Mitiga: Tampering / Injeção
        |
        v
[5. Execução de Regra de Negócio & Auditoria Estruturada] --> Mitiga: Repudiation / LINDDUN
```

1. **Camada de transporte:** HTTPS forçado, com headers `Strict-Transport-Security`
   (HSTS), `X-Content-Type-Options: nosniff` e `Content-Security-Policy`.
2. **Autenticação:** validação de tokens/chaves no servidor; credenciais com hash
   forte e salt (Argon2id/bcrypt).
3. **Autorização:** verificação contextual de permissão por perfil (ex: discente não
   pode excluir lote zootécnico).
4. **Validação de entrada:** tratamento rigoroso de caracteres perigosos, validação
   de limites numéricos (peso, dias de gestação, dosagens de vacinas), uso exclusivo
   de prepared statements.
5. **Auditoria e logs seguros:** registro de transações críticas com usuário,
   timestamp e ação — sem expor dado confidencial ou segredo nos logs.

## 5. Validação e Rastreabilidade do Modelo

1. **Rastreabilidade no repositório:** cada contramedida está atrelada a uma issue e
   a testes correspondentes (ex: testes unitários de autorização RBAC e de validação
   de inputs).
2. **Defesa em profundidade:** mitigação nunca depende de controle isolado (ex:
   validação ocorre no cliente e, de forma mandatória, no backend via prepared
   statements).
3. **Revisão contínua:** este modelo é versionado na Wiki e revisado a cada sprint,
   com a introdução de novos módulos das UEPs (Capricultura, Avicultura,
   Cunicultura).
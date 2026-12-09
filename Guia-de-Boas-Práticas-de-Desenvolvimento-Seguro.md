# Guia de Boas Práticas de Desenvolvimento Seguro

**Projeto:** Gestão da UEP - Agropecuária (Animais)  
**Módulos Abrangidos:** Bovinocultura, Suinocultura, Avicultura e Cunicultura  
**Instituição:** IFPE Campus Belo Jardim — Projeto Integrador (7º Período)  
**Referencial Normativo:** OWASP Secure Coding Practices, NIST SSDF (SP 800-218), OWASP Top 10 e LGPD (Lei nº 13.709/2018)  

---

## 1. Objetivo e Escopo

Este documento estabelece o conjunto de diretrizes de engenharia e práticas de codificação segura obrigatórias para a equipe de desenvolvimento do sistema Gestão da UEP - Agropecuária (Animais). O objetivo é assegurar a integridade, confidencialidade e disponibilidade dos registros zootécnicos, processos de aquisição de insumos, manejo sanitário e dados cadastrais dos operadores da instituição desde a concepção do código (Security by Design e Shift-Left).

---

## 2. Diretrizes Técnicas de Desenvolvimento Seguro

### 2.1 Autenticação e Gestão de Credenciais
**Riscos alvo:** falsificação de identidade (*spoofing*), força bruta em telas de login, roubo de credenciais em trânsito/repouso.

* **Hashing de senhas:** armazenar senhas exclusivamente com algoritmos modernos com salt (Argon2id ou bcrypt, fator de custo mínimo 10). Proibido MD5 ou SHA-1.
* **Tokens de sessão:** usar JWT assinado com algoritmo robusto (RS256 ou HS256 com chave de alta entropia) e expiração curta (máximo 60 minutos). Refresh token com rotação, quando aplicável.
* **Cookies seguros:** configurar `HttpOnly`, `Secure` e `SameSite=Strict` nos cookies de autenticação.
* **Proteção contra força bruta:** bloqueio temporário ou atraso progressivo após 5 tentativas consecutivas de login inválidas (ex: *express-rate-limit*, 5 tentativas / 15 min por IP).
* **Mensagens de erro genéricas:** nunca indicar se o erro foi no usuário ou na senha — retornar sempre "Usuário ou senha inválidos".
* **Troca/recuperação de senha:** link de recuperação com token de uso único e expiração curta (≤15 min); nunca enviar a senha atual por e-mail; invalidar sessões ativas após troca de senha.

### 2.2 Controle de Acesso e Autorização
**Riscos alvo:** elevação de privilégio, acesso direto a objetos inseguros (IDOR/BOLA), acesso indevido a fluxos de compras.

* **Validação server-side:** todas as decisões de RBAC executadas no backend. Nunca confiar em parâmetros ou flags enviados pelo cliente (ex: `role=admin`).
* **Prevenção a IDOR:** validar se o usuário logado possui permissão explícita sobre o identificador do registro (animal, lote ou ordem de compra) requisitado — não basta estar autenticado, precisa ser dono/responsável pelo recurso.
* **Princípio do menor privilégio:** perfis segregados estritamente:
  * *Discente/Estagiário:* inserção de manejo e leitura;
  * *Técnico/Docente:* gestão sanitária e baixas;
  * *Gestor Geral:* aprovação orçamentária de compras.
* **Mediação completa:** verificar autorização em todas as rotas e métodos da API REST (GET, POST, PUT, DELETE) — nunca assumir que o frontend já filtrou o que o usuário pode ver.

### 2.3 Validação e Sanitização de Entradas (Inputs)
**Riscos alvo:** SQL Injection, Command Injection, XSS, adulteração de dados zootécnicos.

* **Consultas parametrizadas:** uso obrigatório de *Prepared Statements* ou ORM em todas as consultas ao banco relacional. Proibida concatenação de strings em SQL.
* **Validação por allowlist:** validar rigorosamente tipos, formatos e intervalos no backend (ex: brinco alfanumérico, peso positivo, datas de gestação e vermifugação coerentes). Nunca confiar apenas na validação do frontend (`required`, `pattern` do HTML são só UX, não segurança).
* **Encoding de saída:** aplicar codificação contextual de caracteres especiais (`<`, `>`, `"`, `'`, `&`) para renderização segura na UI — nunca usar `innerHTML` com dado dinâmico não sanitizado vindo da API.
* **Canonicalização:** tratar caracteres nulos (`%00`), quebras de linha e conjuntos UTF-8 antes de processar regras de negócio.

### 2.4 Upload de Arquivos
**Riscos alvo:** execução de arquivo malicioso, path traversal, negação de serviço via upload excessivo.

* Restringir tipos aceitos por whitelist de extensão e validação do MIME type real do conteúdo (não confiar só na extensão declarada).
* Definir tamanho máximo de upload (ex: 5 MB) e rejeitar no backend, não só no frontend.
* Armazenar arquivos fora da raiz pública servida diretamente, com nome randomizado/hash — nunca usar o nome original enviado pelo usuário.
* Arquivos enviados ao sistema devem ter o tipo e a estrutura conferidos antes de gravar: hoje só entra PDF de verdade, sem conteúdo ativo (ADR 0015). Se o serviço de dados em Python ganhar rotas que leiam arquivos ou planilhas, vale a mesma regra, com testes de sucesso, erro de entrada e banco indisponível (ADR 0019).

### 2.5 Gestão de Segredos e Configurações
**Riscos alvo:** vazamento de credenciais, exposição de senha de banco no GitHub, acesso não autorizado a contêineres.

* **Proibição de hardcoding:** nenhuma credencial, token ou string de conexão pode ser versionada no código-fonte.
* **Variáveis de ambiente:** centralizar segredos em `.env` (ignorado no `.gitignore`) e prover templates seguros em `.env.example`, sempre com valor placeholder, nunca real.
* **Secret scanning no pipeline:** execução automatizada de verificadores (Gitleaks / GitHub Secret Scanning) no CI para bloquear PRs com segredos expostos.
* Segredos de produção configurados diretamente no ambiente da VM/nuvem ou em GitHub Actions Secrets — nunca versionados.
* Rotacionar segredos (JWT secret, senha do banco) em caso de suspeita de vazamento.

### 2.6 Tratamento de Erros e Logs de Auditoria
**Riscos alvo:** repúdio, vazamento de informações via stack trace, violação de privacidade de operadores (LGPD).

* **Tratamento centralizado de exceções:** bloquear exibição de stack traces e detalhes de infraestrutura em produção — usar middleware central de erro (Express) para padronizar isso e evitar vazamento acidental por endpoint.
* Mensagens de erro ao cliente são genéricas; detalhes técnicos completos vão só para o log interno. Códigos HTTP consistentes (400 validação, 401 não autenticado, 403 não autorizado, 404 não encontrado, 500 erro interno genérico).
* **Logs de auditoria imutáveis:** registrar eventos críticos (exclusão de matrizes, aprovação de compras, descarte e alteração sanitária) com data/hora confiável, ID do operador e IP.
* **Sanitização de logs (no over-logging):** proibido registrar senhas, tokens de autorização e dados pessoais excessivos. Formato estruturado (JSON) recomendado para consumo pela observabilidade no Grafana Cloud (ADR 0017), que já troca IPs e e-mails por `<ip>` e `<email>` antes de enviar.

### 2.7 Segurança em DevSecOps e Contêineres
**Riscos alvo:** vulnerabilidades na cadeia de suprimentos, imagens Docker vulneráveis, quebra de build e contaminação de dependências.

* **Varredura SCA / Dependabot:** manutenção contínua de zero vulnerabilidades críticas e altas nas bibliotecas do `package.json` e `requirements.txt`.
* **Análise de imagens com Trivy:** pipeline de CI/CD escaneando contêineres e publicando imagens no GHCR apenas com 0 falhas críticas.
* **Hardening de Dockerfile:** não executar processos internos do contêiner como usuário `root`; usar imagens base oficiais e minimalistas (Alpine/Distroless).
* **Proteção de branch:** `main` estritamente protegida; alterações inseridas exclusivamente via Pull Requests revisados e aprovados na esteira de CI.

---

## 3. Checklist de Autoverificação Pré-Commit e Pré-PR

Antes de submeter um Pull Request, cada integrante da equipe deve validar:

- [ ] O código foi executado e testado no ambiente conteinerizado local via Docker Compose?
- [ ] As consultas a banco de dados usam parâmetros tipados, sem concatenação dinâmica de strings?
- [ ] Foram aplicadas regras de autorização no backend para impedir que usuários alterem registros de outras UEPs indevidamente?
- [ ] Nenhuma senha, token ou chave de API foi inserida diretamente no código ou em arquivos de teste versionados?
- [ ] As respostas de erro aos clientes são padronizadas e livres de detalhes internos de depuração?
- [ ] O linter e a suíte de testes automatizados da pipeline executaram com sucesso?
- [ ] Uploads de arquivo (quando aplicável) validam tipo, tamanho e MIME real?
- [ ] Nenhum segredo commitado no histórico do repositório?
- [ ] Dependabot sem vulnerabilidades críticas/altas em aberto?
- [ ] Rotas sensíveis exigem autenticação + autorização testadas?
- [ ] Inputs críticos (censo de animais, estoque, upload) validados no backend?
- [ ] Logs revisados quanto a dados sensíveis expostos?
- [ ] Mensagens de erro ao cliente não vazam detalhes internos?
<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🌿 Gestão da UEP — Agropecuária (Animais)</h1>
<p>Bem-vindo à documentação oficial do projeto <strong>Gestão da UEP — Agropecuária (Animais)</strong>. Este sistema foi desenvolvido no âmbito do <strong>Projeto Integrador do 7º Período</strong> do curso de Engenharia de Software do <strong>Instituto Federal de Pernambuco (IFPE) — Campus Belo Jardim</strong>, integrando as disciplinas de Tópicos Avançados em Redes de Computadores, Tópicos Avançados em Engenharia de Software e Segurança de Sistemas</p>
<hr>
<h2>📌 Visão Geral do Projeto</h2>
<p>O objetivo principal é informatizar, centralizar e integrar a gestão zootécnica, controle sanitário, movimentação de insumos (rações) e apoio a processos de compras e vendas das <strong>Unidades de Ensino e Produção (UEPs)</strong> de animais do IFPE Campus Belo Jardim.</p>
<p>A plataforma substitui o uso de fichas de papel afixadas em baias e planilhas manuais dispersas, garantindo integridade de dados e rastreabilidade para atendimento aos gestores, técnicos de campo e discentes.</p>
<h3>Setores Produtivos Atendidos:</h3>
<ul>
<li>🐂 <strong>Bovinocultura:</strong> Controle leiteiro, censo de corte/leite/dupla aptidão, calendário de vacinação/vermifugação e conformidade com o SISBOV.</li>
<li>🐖 <strong>Suinocultura:</strong> Fichas de maternidade, marcação australiana/brinco, manejo de creche/terminação e protocolos sanitários.</li>
<li>🐔 <strong>Avicultura:</strong> Acompanhamento de lotes de postura e corte, controle de mortalidade e estimativa de ração.</li>
<li>🐇 <strong>Cunicultura:</strong> Gestão de matrizes e reprodutores, histórico de partos e desmame.</li>
</ul>
<hr>
<h2>📚 Documentação do Projeto</h2>
<p>Abaixo estão organizados todos os artefatos técnicos, diagramas de arquitetura, guias operacionais e modelagens de segurança elaborados pela equipe conforme as exigências das Unidades 1 e 2:</p>
<h3>🏛️ Planejamento e Engenharia de Software</h3>
<ul>
<li><a href="https://claude.ai/chat/Documento-de-Vis%C3%A3o-do-Projeto">📖 Documento de Visão do Projeto</a>: Problema de negócio, contexto operacional, stakeholders, escopo incluído/excluído e critérios de sucesso.</li>
<li><a href="https://claude.ai/chat/Arquitetura-de-Software">🏗️ Arquitetura de Software</a>: Visão geral dos componentes, stack tecnológica, módulos do backend e do frontend, fluxo de dados, caminho do código até a produção e decisões de arquitetura (ADRs).</li>
<li><a href="https://claude.ai/chat/Arquitetura-de-Dados-(MER)">📐 Arquitetura de Dados (MER)</a>: Esquema relacional do banco de dados PostgreSQL e decisões de acesso a dados.</li>
<li><a href="https://claude.ai/chat/Requisitos-e-Backlog">📋 Requisitos e Backlog</a>: Requisitos do sistema, organização do backlog em issues, épicos e prioridades.</li>
<li><a href="https://claude.ai/chat/Matriz-de-Rastreabilidade">🔗 Matriz de Rastreabilidade</a>: Ligação entre requisitos, issues e entregas.</li>
<li><a href="https://claude.ai/chat/An%C3%A1lise-de-Concorr%C3%AAncia">📊 Análise de Concorrência</a>: Comparativo de mercado entre soluções zootécnicas existentes e os diferenciais pretendidos pelo sistema.</li>
</ul>
<h3>🛡️ Segurança da Informação e Privacidade</h3>
<ul>
<li><a href="https://claude.ai/chat/Modelagem-de-Amea%C3%A7as">🛡️ Modelagem de Ameaças</a>: Decomposição do sistema com análise de riscos arquiteturais via <strong>STRIDE</strong> e avaliação de privacidade sob as diretrizes da <strong>LGPD</strong> via <strong>LINDDUN</strong>.</li>
<li><a href="https://claude.ai/chat/Guia-de-Boas-Pr%C3%A1ticas-de-Desenvolvimento-Seguro">🔒 Guia de Boas Práticas de Desenvolvimento Seguro</a>: Padrões de código seguro (OWASP SCP), prevenção contra injeções, proteção de credenciais e checklist pré-PR.</li>
<li><a href="https://claude.ai/chat/Guia-de-Seguran%C3%A7a-e-Privacidade">🛡️ Guia de Segurança e Privacidade</a>: O que o sistema faz hoje para proteger o acesso, os dados e a infraestrutura, quais dados pessoais são tratados e quais riscos ainda estão abertos.</li>
</ul>
<h3>⚙️ DevOps, Testes e Operação</h3>
<ul>
<li><a href="https://claude.ai/chat/Estrat%C3%A9gia-de-Testes">🧪 Estratégia de Testes</a>: Pirâmide de testes, ferramentas, metas de cobertura, segurança na esteira e como rodar tudo localmente.</li>
<li><a href="https://claude.ai/chat/Guia-de-Execu%C3%A7%C3%A3o,-Configura%C3%A7%C3%A3o,-Deploy-e-Opera%C3%A7%C3%A3o">🚀 Guia de Execução, Configuração, Deploy e Operação</a>: Manual para inicialização local via Docker Compose, variáveis de ambiente e deploy em nuvem com proxy reverso e SSL.</li>
</ul>
<hr>
<h2>🛠️ Stack Tecnológica</h2>
<ul>
<li><strong>Frontend:</strong> Interface Web responsiva, HTML5, CSS3 estruturado e JavaScript nativo.</li>
<li><strong>Backend:</strong> Node.js (Express), modularizado por domínios de negócio com arquitetura em camadas (Controllers, Services, Repositories).</li>
<li><strong>Banco de Dados:</strong> PostgreSQL 16 com scripts de migração estruturados e integridade referencial estrita.</li>
<li><strong>Serviços de Dados:</strong> Python 3.11 para rotinas de processamento tabular e cálculos zootécnicos.</li>
<li><strong>DevSecOps &amp; Infraestrutura:</strong> Docker, Docker Compose, GitHub Actions para CI/CD contínuo, análise de vulnerabilidades com Trivy e Dependabot.</li>
</ul>
<hr>
<h2>👥 Equipe do Projeto</h2>

Nome | Papel | Responsabilidades Principais
-- | -- | --
João Guilherme de Souza Leão Pires | Frontend / UX/UI | Desenvolvimento de interfaces, formulários de manejo, acessibilidade e consumo de endpoints REST.
Lucas Antônio Amancio da Silva | Backend / DB | Lógica de negócio, autorização RBAC, controle transacional de estoque e migrações relacionais.
Jakelyne Cavalcanti Barbosa Nunes | DevSecOps / Infra / QA | Automação de pipelines CI/CD, hardening de contêineres, observabilidade e garantia de qualidade.


<ul>
<li><strong>Clientes / Stakeholders:</strong> Cleber, Arsênio, Paulo e Guilherme.</li>
<li><strong>Professores Orientadores:</strong> Elton Torres, Lucas Sampaio e João Almeida.</li>
</ul>
<hr>
<h2>🔗 Links Úteis e Repositório</h2>
<ul>
<li><a href="https://github.com/ifpebj-ti/gestao-uep-animais">Repositório no GitHub</a></li>
<li><a href="https://github.com/orgs/ifpebj-ti/projects">Quadro do GitHub Projects</a></li>
</ul></body></html><!--EndFragment-->
</body>
</html># 🌿 Gestão da UEP — Agropecuária (Animais)

Bem-vindo à documentação oficial do projeto **Gestão da UEP — Agropecuária (Animais)**. Este sistema foi desenvolvido no âmbito do **Projeto Integrador do 7º Período** do curso de Engenharia de Software do **Instituto Federal de Pernambuco (IFPE) — Campus Belo Jardim**, integrando as disciplinas de Tópicos Avançados em Redes de Computadores, Tópicos Avançados em Engenharia de Software e Segurança de Sistemas

---

## 📌 Visão Geral do Projeto

O objetivo principal é informatizar, centralizar e integrar a gestão zootécnica, controle sanitário, movimentação de insumos (rações) e apoio a processos de compras e vendas das **Unidades de Ensino e Produção (UEPs)** de animais do IFPE Campus Belo Jardim. 

A plataforma substitui o uso de fichas de papel afixadas em baias e planilhas manuais dispersas, garantindo integridade de dados e rastreabilidade para atendimento aos gestores, técnicos de campo e discentes.

### Setores Produtivos Atendidos:
* 🐂 **Bovinocultura:** Controle leiteiro, censo de corte/leite/dupla aptidão, calendário de vacinação/vermifugação e conformidade com o SISBOV.
* 🐖 **Suinocultura:** Fichas de maternidade, marcação australiana/brinco, manejo de creche/terminação e protocolos sanitários.
* 🐔 **Avicultura:** Acompanhamento de lotes de postura e corte, controle de mortalidade e estimativa de ração.
* 🐇 **Cunicultura:** Gestão de matrizes e reprodutores, histórico de partos e desmame.

---

## 📚 Documentação do Projeto

Abaixo estão organizados todos os artefatos técnicos, diagramas de arquitetura, guias operacionais e modelagens de segurança elaborados pela equipe conforme as exigências das Unidades 1 e 2:

### 🏛️ Planejamento e Engenharia de Software
* [[📖 Documento de Visão do Projeto](https://claude.ai/chat/Documento-de-Vis%C3%A3o-do-Projeto)](Documento-de-Visão-do-Projeto): Problema de negócio, contexto operacional, stakeholders, escopo incluído/excluído e critérios de sucesso.
* [[🏗️ Arquitetura de Software](https://claude.ai/chat/Arquitetura-de-Software)](Arquitetura-de-Software): Visão geral dos componentes, stack tecnológica, módulos do backend e do frontend, fluxo de dados, caminho do código até a produção e decisões de arquitetura (ADRs).
* [[📐 Arquitetura de Dados (MER)](https://claude.ai/chat/Arquitetura-de-Dados-(MER))](Arquitetura-de-Dados-(MER)): Esquema relacional do banco de dados PostgreSQL e decisões de acesso a dados.
* [[📋 Requisitos e Backlog](https://claude.ai/chat/Requisitos-e-Backlog)](Requisitos-e-Backlog): Requisitos do sistema, organização do backlog em issues, épicos e prioridades.
* [[🔗 Matriz de Rastreabilidade](https://claude.ai/chat/Matriz-de-Rastreabilidade)](Matriz-de-Rastreabilidade): Ligação entre requisitos, issues e entregas.
* [[📊 Análise de Concorrência](https://claude.ai/chat/An%C3%A1lise-de-Concorr%C3%AAncia)](Análise-de-Concorrência): Comparativo de mercado entre soluções zootécnicas existentes e os diferenciais pretendidos pelo sistema.

### 🛡️ Segurança da Informação e Privacidade
* [[🛡️ Modelagem de Ameaças](https://claude.ai/chat/Modelagem-de-Amea%C3%A7as)](Modelagem-de-Ameaças): Decomposição do sistema com análise de riscos arquiteturais via **STRIDE** e avaliação de privacidade sob as diretrizes da **LGPD** via **LINDDUN**.
* [[🔒 Guia de Boas Práticas de Desenvolvimento Seguro](https://claude.ai/chat/Guia-de-Boas-Pr%C3%A1ticas-de-Desenvolvimento-Seguro)](Guia-de-Boas-Práticas-de-Desenvolvimento-Seguro): Padrões de código seguro (OWASP SCP), prevenção contra injeções, proteção de credenciais e checklist pré-PR.
* [[🛡️ Guia de Segurança e Privacidade](https://claude.ai/chat/Guia-de-Seguran%C3%A7a-e-Privacidade)](Guia-de-Segurança-e-Privacidade): O que o sistema faz hoje para proteger o acesso, os dados e a infraestrutura, quais dados pessoais são tratados e quais riscos ainda estão abertos.

### ⚙️ DevOps, Testes e Operação
* [[🧪 Estratégia de Testes](https://claude.ai/chat/Estrat%C3%A9gia-de-Testes)](Estratégia-de-Testes): Pirâmide de testes, ferramentas, metas de cobertura, segurança na esteira e como rodar tudo localmente.
* [[🚀 Guia de Execução, Configuração, Deploy e Operação](https://claude.ai/chat/Guia-de-Execu%C3%A7%C3%A3o,-Configura%C3%A7%C3%A3o,-Deploy-e-Opera%C3%A7%C3%A3o)](Guia-de-Execução,-Configuração,-Deploy-e-Operação): Manual para inicialização local via Docker Compose, variáveis de ambiente e deploy em nuvem com proxy reverso e SSL.

---

## 🛠️ Stack Tecnológica

* **Frontend:** Interface Web responsiva, HTML5, CSS3 estruturado e JavaScript nativo.
* **Backend:** Node.js (Express), modularizado por domínios de negócio com arquitetura em camadas (Controllers, Services, Repositories).
* **Banco de Dados:** PostgreSQL 16 com scripts de migração estruturados e integridade referencial estrita.
* **Serviços de Dados:** Python 3.11 para rotinas de processamento tabular e cálculos zootécnicos.
* **DevSecOps & Infraestrutura:** Docker, Docker Compose, GitHub Actions para CI/CD contínuo, análise de vulnerabilidades com Trivy e Dependabot.

---

## 👥 Equipe do Projeto

| Nome | Papel | Responsabilidades Principais |
| :--- | :--- | :--- |
| João Guilherme de Souza Leão Pires | **Frontend / UX/UI** | Desenvolvimento de interfaces, formulários de manejo, acessibilidade e consumo de endpoints REST. |
| Lucas Antônio Amancio da Silva | **Backend / DB** | Lógica de negócio, autorização RBAC, controle transacional de estoque e migrações relacionais. |
| Jakelyne Cavalcanti Barbosa Nunes | **DevSecOps / Infra / QA** | Automação de pipelines CI/CD, hardening de contêineres, observabilidade e garantia de qualidade. |

* **Clientes / Stakeholders:** Cleber, Arsênio, Paulo e Guilherme.  
* **Professores Orientadores:** Elton Torres, Lucas Sampaio e João Almeida.

---

## 🔗 Links Úteis e Repositório

* [[Repositório no GitHub](https://github.com/ifpebj-ti/gestao-uep-animais)](https://github.com/ifpebj-ti/gestao-uep-animais)
* [[Quadro do GitHub Projects](https://github.com/orgs/ifpebj-ti/projects)](https://github.com/orgs/ifpebj-ti/projects)
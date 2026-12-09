# 🌿 Gestão da UEP — Agropecuária (Animais)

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
* [📖 Documento de Visão do Projeto](Documento-de-Visão-do-Projeto): Problema de negócio, contexto operacional, stakeholders, escopo incluído/excluído e critérios de sucesso.
* [🏗️ Arquitetura de Software](Arquitetura-de-Software): Visão geral dos componentes, stack tecnológica, módulos do backend e do frontend, fluxo de dados, caminho do código até a produção e decisões de arquitetura (ADRs).
* [📐 Arquitetura de Dados (MER)](Arquitetura-de-Dados-(MER)): Esquema relacional do banco de dados PostgreSQL e decisões de acesso a dados.
* [📋 Requisitos e Backlog](Requisitos-e-Backlog): Requisitos do sistema, organização do backlog em issues, épicos e prioridades.
* [🔗 Matriz de Rastreabilidade](Matriz-de-Rastreabilidade): Ligação entre requisitos, issues e entregas.
* [📘 Manual de Uso do Sistema](Manual-de-Uso-do-Sistema-–-Gestão-UEP): Como cada perfil usa o sistema, passo a passo, e problemas comuns.
* [📊 Análise de Concorrência](Análise-de-Concorrência): Comparativo de mercado entre soluções zootécnicas existentes e os diferenciais pretendidos pelo sistema.

### 🛡️ Segurança da Informação e Privacidade
* [🛡️ Modelagem de Ameaças](Modelagem-de-Ameaças): Decomposição do sistema com análise de riscos arquiteturais via **STRIDE** e avaliação de privacidade sob as diretrizes da **LGPD** via **LINDDUN**.
* [🔒 Guia de Boas Práticas de Desenvolvimento Seguro](Guia-de-Boas-Práticas-de-Desenvolvimento-Seguro): Padrões de código seguro (OWASP SCP), prevenção contra injeções, proteção de credenciais e checklist pré-PR.
* [🧾 Relatório de Segurança](Relatório-Segurança): Avaliação de segurança de 30/11/2026 (CONS-01 a CONS-38), retrato daquela data; as correções estão no CHANGELOG da versão 0.5.0.
* [🛡️ Guia de Segurança e Privacidade](Guia-de-Segurança-e-Privacidade): O que o sistema faz hoje para proteger o acesso, os dados e a infraestrutura, quais dados pessoais são tratados e quais riscos ainda estão abertos.

### ⚙️ DevOps, Testes e Operação
* [🧪 Estratégia de Testes](Estratégia-de-Testes): Pirâmide de testes, ferramentas, metas de cobertura, segurança na esteira e como rodar tudo localmente.
* [📌 Pendências Unidade 1](Pendências-Unidade-1): Relatório do professor ao fim da Unidade 1 e a origem das issues #137 a #149.
* [🚀 Guia de Execução, Configuração, Deploy e Operação](Guia-de-Execução,-Configuração,-Deploy-e-Operação): Manual para inicialização local via Docker Compose, variáveis de ambiente e deploy em nuvem com proxy reverso e SSL.

---

## 🛠️ Stack Tecnológica

* **Frontend:** Interface Web responsiva, HTML5, CSS3 estruturado e JavaScript nativo.
* **Backend:** Node.js 25 (Express), modularizado por domínios de negócio com arquitetura em camadas (Controllers, Services, Repositories).
* **Banco de Dados:** PostgreSQL 16 com scripts de migração estruturados e integridade referencial estrita.
* **Serviço de Dados:** Python 3.12 + Flask, hoje só com a rota de saúde (`GET /health`, ADR 0019); os relatórios saem do backend.
* **DevSecOps & Infraestrutura:** Docker, Docker Compose, GitHub Actions para CI/CD contínuo, VM Oracle com Caddy atrás da Cloudflare, análise com Semgrep, CodeQL, Trivy, Gitleaks, ZAP e Dependabot.
* **Operação:** Grafana Cloud (métricas, logs e traces pelo agente Alloy), Portainer CE e backup diário criptografado fora da VM.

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

* [Repositório no GitHub](https://github.com/ifpebj-ti/gestao-uep-animais)
* [Quadro do GitHub Projects](https://github.com/orgs/ifpebj-ti/projects)
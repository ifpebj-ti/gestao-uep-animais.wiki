# Documento de Visão do Projeto

**Projeto:** Sistema Integrador de Gestão Agropecuária e Controle Zootécnico (Gestão UEP - Suinocultura/Agropecuária)  
**Instituição:** Instituto Federal de Pernambuco (IFPE) - Campus Belo Jardim  
**Clientes/Stakeholders:** Cleber, Arsênio, Paulo e Guilherme  
**Data:** 05 de Agosto de 2026  
**Versão:** 1.0  

---

## 1. Problema

| Elemento | Descrição |
| :--- | :--- |
| **O problema de** | Descentralização e vulnerabilidade no controle dos rebanhos, insumos e vendas nas Unidades de Ensino e Produção (UEPs). |
| **Afeta** | Os gestores de produção (Cleber, Arsênio), técnicos de campo, professores e a administração institucional. |
| **Cujo impacto é** | Perda de histórico zootécnico, preenchimento redundante de planilhas manuais/fichas em papel, inconsistência nos dados de custos de ração, demora na preparação de processos de compras e dificuldade no rastreamento individual e sanitário dos animais. |
| **Uma solução de sucesso seria** | Um sistema web integrado para catalogação do rebanho por identificação (brinco/tatuagem/corte), controle de maternidade/reprodução, gestão de rações e centralização de registros financeiros/vendas. |

---

## 2. Contexto

O IFPE Campus Belo Jardim conta com diversas Unidades de Ensino e Produção (UEPs) no setor de agropecuária, incluindo o setor de Suinocultura. Atualmente, o fluxo operacional depende majoritariamente de:

* Fichas físicas em papel afixadas nas baias ou armazenadas individualmente para cada matriz/reprodutor.
* Identificação física dos animais via brinco e corte australiano (marcação padrão em suínos).
* Fichas de controle de maternidade preenchidas à mão com histórico de cobertura, partos e mortalidade de leitões.
* Planilhas eletrônicas (Excel) preenchidas tardiamente com dados gerais.
* Notas fiscais e comprovantes de venda retidos fisicamente com o gestor sem integração direta com o saldo de animais no setor.

Essa dinâmica fragmentada gera retrabalho, lentidão na tomada de decisões gerenciais e risco iminente de perda de dados históricos vitais para o melhoramento genético e sanitário do plantel.

---

## 3. Stakeholders

| Stakeholder | Papel / Responsabilidade | Interesse no Sistema |
| :--- | :--- | :--- |
| **Cleber / Arsênio** | Clientes Principais / Gestores de UEP | Centralizar dados de produção, vendas (notas fiscais), estoque de rações e eliminar o retrabalho de planilhas. |
| **Técnicos / Tratadores de Campo** | Operadores do Setor | Facilidade na consulta rápida do histórico do animal por ID/brinco e registro de eventos diários (coberturas, nascimentos, pesagens). |
| **Professores e Alunos (IFPE)** | Usuários Acadêmicos / Pesquisadores | Acesso a dados zootécnicos confiáveis para fins didáticos, experimentais e de extensão. |
| **Equipe de Desenvolvimento** | Trio de Desenvolvedores (Frontend, Backend, DevOps) | Construção, entrega contínua, homologação e suporte do software no ambiente de produção. |

---

## 4. Objetivos

* **Objetivo Geral:** Desenvolver e implantar um sistema web integrador que automatize a gestão zootécnica, controle de insumos e movimentação comercial das UEPs de agropecuária do IFPE.
* **Objetivos Específicos:**
  * Permitir a busca ágil e visualização da ficha completa de qualquer animal via ID (brinco/corte australiano).
  * Digitalizar as fichas zootécnicas de maternidade (data de cobertura, pai, mãe, desmame, taxa de natalidade/mortalidade).
  * Controlar o estoque e o consumo financeiro de rações, emitindo alertas de níveis críticos.
  * Consolidar os dados de animais vendidos e notas fiscais para prestação de contas e planejamento de novos processos de compras.
  * Fornecer relatórios consolidados em substituição às antigas planilhas manuais.

---

## 5. Escopo

### 5.1 Escopo Incluído (Dentro do Escopo)

* **Gestão Cadastral e Zootécnica:**
  * Cadastro individual e por lotes de animais com ID no brinco, número de corte australiano, pelagem, data de nascimento e valor estimado.
  * Classificação de categorias (Matrizes, Reprodutores, Leitões em creche, Desmamados, Terminação).
  * Acompanhamento do estado de saúde, tratamentos e vacinações.
  * Busca rápida por ID/Brinco com exibição da ficha zootécnica completa.
* **Módulo de Maternidade e Reprodução:**
  * Registro de datas de cobertura/inseminação, identificação dos pais (mãe e reprodutor).
  * Controle de partos (nascidos vivos, natimortos, data prevista e real de parto, data de desmame).
* **Gestão de Insumos e Ração:**
  * Monitoramento de estoque de ração por setor (entradas, saídas, consumo diário e custos).
  * Cálculo de gastos com alimentação por lote ou setor.
* **Módulo Financeiro / Vendas:**
  * Registro de saída de animais por venda com vinculação aos dados de notas fiscais.
  * Histórico de transações comerciais organizadas por período.
* **Relatórios:**
  * Geração e exportação automática de relatórios em PDF/CSV para suporte a auditorias e compras.

### 5.2 Escopo Não Incluído (Fora do Escopo)

* Integração direta via webservice/API com a Receita Federal ou SEFAZ para emissão eletrônica de NFe em tempo real (as notas serão catalogadas e anexadas no sistema).
* Automação por sensores IoT físicos de pesagem em balanças eletrônicas (a alimentação de peso será manual).
* Módulos de gestão de abate/frigorífico industrial avançado.

---

## 6. Restrições

* **Prazo de Entrega:** O sistema deve estar homologado, conteinerizado e implantado em nuvem até 09 de dezembro de 2026 (com validação parcial do Marco 1 em 30 de setembro de 2026).
* **Tecnologias Obrigatórias:**
  * **Frontend:** Interface web responsiva em HTML5, CSS3 e JavaScript.
  * **Backend:** APIs construídas em Python / Node.js (JavaScript).
  * **DevOps / Infra:** Conteinerização com Docker, orquestração de CI/CD via GitHub Actions, execução em VM na Nuvem Pública com Proxy Reverso e SSL.
* **Arquitetura:** Repositório estruturado em formato Monorepo com branch `main` protegida e deploys via Pull Requests.

---

## 7. Riscos Iniciais e Estratégias de Mitigação

| Risco | Probabilidade | Impacto | Estratégia de Mitigação |
| :--- | :--- | :--- | :--- |
| **Resistência inicial dos operadores de campo ao uso do sistema digital** | Média | Alto | Desenvolver uma interface intuitiva, rápida e otimizada para dispositivos móveis; realizar treinamentos breves durante as sprints. |
| **Complexidade na modelagem genealógica e reprodutiva (fichas zootécnicas)** | Média | Médio | Validações semanais constantes diretamente com os stakeholders (Cleber/Arsênio) durante o ciclo ágil. |
| **Falha ou atraso no ambiente de deploy em Nuvem / CI-CD** | Baixa | Alto | Configuração antecipada da esteira de automação e Dockerfiles logo nas primeiras Sprints sob responsabilidade do DevOps. |
| **Falta de cobertura mínima de testes exigida (70%)** | Média | Alto | Adoção de testes unitários obrigatórios como critério de aceite no Definition of Done (DoD) antes do merge de cada PR. |

---

## 8. Critérios de Sucesso

1. **Substituição de Registros Físicos:** Redução comprovada do uso de anotações soltas de papel e planilhas paralelas no setor de suínos.
2. **Tempo de Busca:** Localização imediata do histórico completo de qualquer animal pelo ID do brinco em menos de 3 segundos.
3. **Controle Efetivo de Ração:** Visibilidade precisa em tempo real do estoque de ração e previsão de compras com antecedência mínima de 15 dias.
4. **Conformidade de Engenharia & Qualidade:**
   * 100% dos requisitos do Marco 1 (30/09) e Marco 2 (09/12) cumpridos.
   * Cobertura de testes unitários superior a 70% nos fluxos críticos.
   * Zero vulnerabilidades altas e críticas no Dependabot do GitHub.
   * Aplicação em funcionamento contínuo em VM na Nuvem com HTTPS/SSL ativo.
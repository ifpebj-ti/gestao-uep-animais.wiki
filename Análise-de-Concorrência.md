# Análise de Concorrência (Benchmarking) — SISGEP
 
> Documento de apoio ao Documento de Visão do projeto. Objetivo: mapear soluções já existentes no mercado de gestão pecuária, identificar o que elas cobrem bem, onde ficam limitadas, e usar isso para justificar e refinar os requisitos do SISGEP.
 
## 1. Objetivo
 
O IFPE Campus Belo Jardim precisa de um sistema que centralize a gestão de várias Unidades de Ensino e Produção (UEPs) — Bovinocultura, Suinocultura, Avicultura e Cunicultura — hoje controladas por fichas de papel e planilhas paralelas, sem comunicação entre si. Antes de desenhar o sistema do zero, esta análise levanta soluções comerciais e gratuitas já usadas no setor pecuário, para entender:
 
- Quais funcionalidades já são "padrão de mercado" e não podem faltar no SISGEP;
- Onde essas soluções deixam lacunas — principalmente no caso de uma instituição de ensino com múltiplas UEPs e múltiplas espécies operando ao mesmo tempo;
- Que diferenciais o SISGEP pode ter em relação ao que já existe.
## 2. Metodologia
 
Foram pesquisadas soluções de gestão pecuária disponíveis publicamente (sites oficiais, lojas de aplicativo e material institucional), avaliadas segundo os seguintes critérios, todos derivados dos requisitos funcionais do SISGEP:
 
1. **Espécies atendidas** — atende só bovinos, ou múltiplas espécies (suínos, aves, coelhos)?
2. **Modelo de acesso** — web/nuvem multiusuário, aplicativo mobile, ou desktop/offline?
3. **Censo e identificação individual** — cadastro por brinco/identificador, raça, categoria etária, fase reprodutiva?
4. **Controle de estoque de insumos/ração** — com alertas de nível crítico?
5. **Relatórios e apoio à decisão** — geração de relatórios, substituindo planilha manual?
6. **Perfis de acesso** — suporta múltiplos tipos de usuário com permissões diferentes (ex.: aluno, técnico, gestor)?
7. **Modelo de custo** — gratuito, pago, ou sob consulta.
## 3. Panorama do mercado
 
O mercado brasileiro de software para pecuária é maduro para **gado de corte e leite**, com várias soluções consolidadas (item 4). Já para **suinocultura e avicultura**, a oferta é mais fragmentada e concentrada em ferramentas específicas de baixo custo, muitas vezes ligadas a programas de integração com agroindústrias (Embrapa, cooperativas). Para **cunicultura**, praticamente não há software dedicado no mercado nacional — a gestão desse tipo de plantel normalmente é feita em planilha genérica ou controle manual.
 
**Achado central desta análise:** não foi identificada nenhuma solução no mercado brasileiro que integre, num único sistema, a gestão de múltiplas espécies/setores produtivos com perfis de acesso diferenciados para um contexto de ensino (aluno, técnico, estagiário, professor, gestor). As soluções existentes são pensadas para uma propriedade rural comercial de espécie única, não para uma instituição com várias UEPs funcionando lado a lado. Essa é a principal lacuna que o SISGEP se propõe a preencher.
 
## 4. Quadro comparativo
 
| Solução | Espécie(s) | Acesso | Censo individual | Estoque de ração | Relatórios | Multiusuário / perfis | Custo |
|---|---|---|---|---|---|---|---|
| **Fazenda 360** | Bovinos (corte) | Desktop, offline | Sim (SISBOV, RFID) | Não é o foco | 8 relatórios em PDF | Não | Gratuito |
| **iRancho** | Bovinos (corte) | Web | Sim, individual | Sim | Sim | Não divulgado | Pago (sob consulta) |
| **MultBovinos (MultSoft)** | Bovinos (corte) | Web + mobile, com opção offline | Sim, por lote ou individual | Sim, com projeção de consumo | Dashboards e relatórios | Não é o foco divulgado | Pago |
| **FARM SIACON** | Bovinos (corte/leite) | Web + mobile | Sim, com balança eletrônica | Não é o foco | Sim | Não divulgado | Pago |
| **Esteio Gestão / BR-Corte** | Bovinos (corte/leite) | Web + mobile (offline) | Sim | Módulo de nutrição/dietas | Sim | Não é o foco | Pago |
| **Procreare** | Bovinos (genérico) | Desktop, offline | Sim | Sim (módulo de estoque geral) | Não detalhado | Não divulgado | Pago |
| **SEMPER (Pecuária Brasil)** | Bovinos (corte/leite) e ovinos | Software + app | Sim, por linha (corte/leite/ovinos) | Módulo de dietas (PRONAN) | Sim | Não divulgado | Pago |
| **Custo Fácil (Embrapa)** | Suínos e frango de corte | App mobile (Android) | Não — foco é custo/rentabilidade da granja, não animal individual | Não é o foco | Relatórios de custo e rentabilidade | Não | Gratuito |
| **SIGA / AGROSUI / AGROFRANGO (Avecom)** | Aves e suínos (módulos separados) | Desktop + mobile | Sim, por lote | Sim, com previsão de consumo | Sim (com Power BI) | Não divulgado | Pago |
| **Avetech** | Aves poedeiras | App mobile (iPad) | Por lote | Não é o foco | Produção diária | Não | Gratuito |
| **SISGEP (proposta)** | **Bovinos, suínos, aves e coelhos — na mesma plataforma** | Web | Sim, com fase reprodutiva e disponibilidade | Sim, com alerta de nível crítico | Sim, em PDF, por setor | **Sim — Aluno, Técnico, Estagiário, Professor e Diretoria, com permissões próprias** | Institucional (sem custo de licença) |
 
## 5. Leitura por concorrente
 
**Fazenda 360** é a referência em custo zero e uso offline, mas é uma ferramenta desktop de propriedade única — não pensada para múltiplos setores nem múltiplos usuários simultâneos, e seu foco é só bovino de corte.
 
**iRancho, MultBovinos, FARM SIACON e Esteio Gestão/BR-Corte** são os concorrentes mais completos do segmento de bovinos, todos pagos, com bom controle de rebanho e nutrição — mas continuam sendo soluções de espécie única, voltadas a fazendas comerciais, sem o conceito de "setor produtivo" isolado dentro da mesma instituição.
 
**Procreare e SEMPER** seguem a mesma lógica de propriedade única, com SEMPER se destacando por atender também ovinos — mostrando que já existe demanda de mercado por sistemas multiespécie, ainda que nenhum deles cubra bovino + suíno + ave + coelho ao mesmo tempo.
 
**Custo Fácil (Embrapa)** e **Avetech** são exemplos do lado suíno/avícola: gratuitos, simples, mas com escopo estreito (custo de granja ou produção diária), sem controle individual de animal nem gestão de estoque robusta.
 
**SIGA/AGROSUI/AGROFRANGO (Avecom)** é o concorrente mais próximo de uma solução "multi-módulo", mas cada módulo (aves, suínos) é vendido e operado separadamente — não há uma visão unificada entre setores, e o público-alvo é a integração agroindustrial, não uma instituição de ensino.
 
## 6. Lacunas identificadas (oportunidades para o SISGEP)
 
1. **Nenhuma solução pesquisada cobre as quatro espécies do IFPE Campus Belo Jardim numa única plataforma.** Isso obrigaria a instituição a comprar/manter três ou quatro sistemas diferentes — exatamente o problema de fragmentação que o SISGEP quer resolver.
2. **Nenhuma solução tem perfis de acesso pensados para ambiente de ensino** (aluno, técnico, estagiário, professor, gestor) — os sistemas comerciais tratam o usuário como o próprio produtor/gestor da fazenda, sem hierarquia de permissões.
3. **Cunicultura é órfã de sistema dedicado** — nenhum concorrente identificado atende essa espécie.
4. **A maioria das soluções robustas é paga** (licença ou assinatura), o que não se aplica ao contexto de um sistema desenvolvido internamente pela própria instituição.
5. **Rastreabilidade de compras (notas fiscais) integrada ao estoque e ao rebanho** não aparece como funcionalidade central em nenhum concorrente pesquisado — a maioria foca em custo agregado, não em documento fiscal individual vinculado à movimentação.
## 7. Diferenciais propostos do SISGEP
 
- Plataforma **única** cobrindo Bovinocultura, Suinocultura, Avicultura e Cunicultura, com dados e telas específicos por setor;
- **Cinco perfis de acesso** com permissões diferentes, adequados à realidade de uma instituição de ensino (não de uma fazenda comercial);
- Controle de estoque de ração com **alerta de nível crítico**, evitando ruptura de suprimento;
- **Vinculação de notas fiscais** a compras de ração e entradas de animais, dando rastreabilidade documental que os concorrentes pesquisados não oferecem de forma integrada;
- Geração de relatórios em PDF pensada para substituir diretamente o fluxo manual de planilhas hoje usado pelos gestores Cleber e Arsênio;
- Custo zero de licenciamento, por ser desenvolvido internamente.
## 8. Conclusão
 
A pesquisa confirma que existe mercado maduro de software pecuário — mas nenhum concorrente atende, ao mesmo tempo, multiespécie, múltiplos perfis de usuário e o contexto específico de uma instituição de ensino com várias UEPs. Isso reforça que o SISGEP não está reinventando uma categoria já resolvida, mas preenchendo uma lacuna real, o que justifica o investimento de desenvolvimento próprio em vez da compra de uma licença de terceiros.
 
## Fontes consultadas
 
- Fazenda 360 — https://www.vetarq.com.br/p/software-gratuito-de-gestao-pecuaria-de.html
- iRancho — https://www.irancho.com.br/
- MultBovinos / MultSoft — https://multsoft.agr.br/
- FARM SIACON — https://www.siacon.com.br/software-gestao-pecuaria/
- Esteio Gestão / BR-Corte — https://esteiogestao.com.br/
- Procreare — https://procreare.com.br/
- Pecuária Brasil (SEMPER Leite/Corte/Ovinos) — https://www.pecuariabrasilassessoria.com.br/
- Custo Fácil (Embrapa Suínos e Aves) — https://www.embrapa.br/suinos-e-aves/cias/ferramentas
- SIGA / AGROSUI / AGROFRANGO (Avecom) — https://avecom.com.br/suinocultura/
- Avetech — https://apps.apple.com/br/app/avetech/id6757650988
---
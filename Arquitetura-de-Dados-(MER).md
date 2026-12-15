# Arquitetura e Modelagem de Dados Relacional (MER)

Esta modelagem reflete o schema atual do banco: as migrations 001 a 022 em `backend/src/db/migrations` (não existe a 008). São 10 tabelas: contas e acesso, setores, rebanho, estoque, documentos, calendário, recuperação de senha e trilha de auditoria.

## Decisões Arquiteturais

* **Hierarquia de acesso (Diretoria → Professor → Equipe):** a Diretoria (`role = ADMIN`) só gerencia contas de Professor; cada Professor gerencia a própria equipe (Aluno/Técnico/Estagiário) através da coluna `users.professor_id`, que aponta pra quem é o professor responsável por aquele integrante. Contas da Diretoria são criadas e desativadas só pelo servidor (ADR 0013).
* **Tabela associativa `professor_ueps` (N:N, só entre Professor e UEP):** em vez de um `uep_id` único acoplado direto no usuário, um Professor pode ter acesso a mais de uma UEP ao mesmo tempo — a Diretoria concede/remove cada UEP individualmente (tela Controle de Acesso). Só Professor entra nessa tabela.
* **Equipe usa `uep_id` único, herdado do professor:** Aluno/Técnico/Estagiário continuam com uma UEP só (`users.uep_id`), escolhida entre as UEPs do próprio professor no momento em que ele cadastra a pessoa em "Minha Equipe" — nunca escolhida livremente pelo integrante.
* **Login com Google:** `password_hash` é opcional (`NULL` pra contas que nasceram por login com Google) e `google_id` guarda o `sub` do token do Google, pra reconhecer a mesma pessoa em logins futuros e linkar com uma conta já existente do mesmo e-mail.
* **Sessão revogável (ADR 0006):** `users.sessao_versao` vai dentro do token. Trocar a senha, sair ou ser desativado sobe a versão, e os tokens antigos deixam de valer. `senha_de_terceiro` marca a senha definida por outra pessoa (Diretoria, professor ou comando da VM).
* **Exclusão lógica de UEP (ADR 0008):** excluir uma UEP preenche `excluida_em`, `excluida_por` e `motivo_exclusao`, sem apagar a linha nem os dados ligados a ela, e a UEP pode ser restaurada. O nome só é único entre as UEPs ativas (`uq_ueps_nome_ativa`). As chaves com `ON DELETE CASCADE` continuam no schema, mas a API não executa mais `DELETE` em `ueps`.
* **Identificação padrão de mercado:** o campo `brinco` (não `numero_brinco`) identifica o animal em campo, único dentro de cada UEP (duas UEPs podem ter um brinco "001" cada, sem conflito). `sisbov` é único no sistema inteiro. `pai_id` e `mae_id` guardam a genealogia dentro da própria tabela.
* **Estoque por insumo:** `insumos` guarda o saldo de cada item da UEP (ração, medicamento etc.), e `estoque_movimentacoes` registra cada entrada e saída. Excluir um insumo também é lógico (migration 022): preenche `excluido_em` e `excluido_por`, e as movimentações dele continuam nos relatórios. O nome só é único entre os insumos não excluídos da UEP (`uq_insumos_uep_nome_ativo`). A sugestão de compra é calculada a partir do saldo, do estoque mínimo e do consumo médio (módulo `compras`), sem tabela própria.
* **Documentos no banco:** os PDFs enviados ficam em `documentos.conteudo` (`BYTEA`, até 10 MB por arquivo), conferidos antes de gravar (ADR 0015).
* **Trilha de auditoria somente inserção (ADRs 0007 e 0020):** `auditoria` não tem chave estrangeira, para o registro sobreviver à remoção de quem agiu, e um trigger recusa `UPDATE` e `DELETE`. Nas ações críticas, o registro entra na mesma transação da ação.
* **Recuperação de senha:** `senha_recuperacao` guarda só o hash SHA-256 do token do link, com validade e uso único.

## Diagrama (DBML)

Cole o bloco abaixo em [dbdiagram.io](https://dbdiagram.io) para ver o diagrama.

```dbml
Table users {
  id                int [pk, increment]
  nome              varchar
  email             varchar [unique]
  password_hash     varchar [note: 'opcional (NULL) — contas criadas via login com Google nao tem senha propria']
  google_id         varchar [unique, note: 'sub do ID token do Google, pra reconhecer login futuro']
  role              user_role [note: 'ADMIN | PROFESSOR | TECNICO | ESTAGIARIO | ALUNO']
  ativo             boolean [default: true, note: 'contas pendentes (login Google institucional) nascem com false']
  uep_id            int [ref: > ueps.id, note: 'UEP unica — so usada por Aluno/Tecnico/Estagiario. Professor usa professor_ueps']
  professor_id      int [ref: > users.id, note: 'professor responsavel, preenchido so pra quem e Aluno/Tecnico/Estagiario']
  sessao_versao     int [default: 0, note: 'vai no token; subir derruba as sessoes abertas (ADR 0006)']
  senha_alterada_em timestamptz
  senha_de_terceiro boolean [default: false, note: 'senha definida por outra pessoa']
  created_at        timestamptz
  updated_at        timestamptz
}

Table ueps {
  id              int [pk, increment]
  nome            varchar [note: 'unico entre as UEPs ativas (uq_ueps_nome_ativa)']
  tipo            uep_tipo [note: 'BOVINOCULTURA | SUINOCULTURA | CAPRINOCULTURA | OVINOCULTURA | AVICULTURA | CUNICULTURA | LATICINIOS | OUTRO']
  descricao       text
  responsavel_id  int [ref: > users.id]
  ativo           boolean [default: true]
  excluida_em     timestamptz [note: 'exclusao logica (ADR 0008); NULL = ativa']
  excluida_por    int
  motivo_exclusao text
  created_at      timestamptz
  updated_at      timestamptz
}

// Tabela associativa N:N — só entre Professor e UEP. Aluno/Técnico/Estagiário
// NÃO entra nesta tabela: eles usam users.uep_id (uma UEP só).
Table professor_ueps {
  professor_id int [ref: > users.id]
  uep_id       int [ref: > ueps.id]
  created_at   timestamptz
  indexes {
    (professor_id, uep_id) [pk]
  }
}

Table animais {
  id                       int [pk, increment]
  uep_id                   int [ref: > ueps.id]
  categoria                animal_categoria [note: 'VACA | NOVILHA | BEZERRO | BEZERRA | TOURO | DESMAMADO | MATRIZ | REPRODUTOR | LEITAO | LEITOA | CACHACO | CORDEIRO | CABRITO | OUTRO']
  sexo                     animal_sexo [note: 'MACHO | FEMEA']
  raca                     varchar
  grau_sangue              varchar
  pai_id                   int [ref: > animais.id]
  mae_id                   int [ref: > animais.id]
  data_nascimento          date
  status_reprodutivo       status_reprodutivo [default: 'NAO_APLICAVEL', note: 'NAO_APLICAVEL | PRENHE | VAZIA | LACTANTE | EM_CRESCIMENTO | DESCARTE']
  brinco                   varchar [note: 'identificacao de campo — unica dentro da mesma UEP (uq_animais_brinco_uep)']
  corte_australiano        varchar
  sisbov                   varchar [unique]
  disponivel               boolean [default: true]
  motivo_indisponibilidade motivo_indisponibilidade [note: 'VENDIDO | OBITO | TRANSFERIDO | EM_TRATAMENTO | QUARENTENA | RESERVADO | DESCARTE | OUTRO']
  indisponivel_desde       date
  observacoes              text
  created_by               int [ref: > users.id]
  created_at               timestamptz
  updated_at               timestamptz
}

Table insumos {
  id                   int [pk, increment]
  uep_id               int [ref: > ueps.id]
  nome                 varchar [note: 'unico entre os insumos nao excluidos da UEP (uq_insumos_uep_nome_ativo)']
  unidade              varchar
  saldo_atual          numeric(14,3) [default: 0, note: '>= 0']
  estoque_minimo       numeric(14,3) [default: 0]
  consumo_medio_diario numeric(14,3) [default: 0, note: 'base da sugestao de compra']
  created_by           int [ref: > users.id]
  created_at           timestamptz
  updated_at           timestamptz
  excluido_em          timestamptz [note: 'exclusao logica (migration 022); NULL = ativo']
  excluido_por         int
}

Table estoque_movimentacoes {
  id         int [pk, increment]
  insumo_id  int [ref: > insumos.id]
  tipo       movimentacao_tipo [note: 'ENTRADA | SAIDA']
  quantidade numeric(14,3) [note: '> 0']
  data       date
  observacao text
  created_by int [ref: > users.id]
  created_at timestamptz
}

Table documentos {
  id            int [pk, increment]
  nome_original varchar
  tipo          documento_tipo [default: 'OUTRO', note: 'NOTA_FISCAL | OUTRO']
  descricao     varchar
  tamanho_bytes int [note: 'ate 10 MB']
  conteudo      bytea [note: 'o PDF, conferido antes de gravar (ADR 0015)']
  uep_id        int [ref: > ueps.id]
  enviado_por   int [ref: > users.id]
  created_at    timestamptz
}

Table atividades {
  id             int [pk, increment]
  uep_id         int [ref: > ueps.id]
  tipo           atividade_tipo [note: 'GESTACAO | VERMIFUGO | VACINA | AULA_MANEJO | OUTRO']
  data           date
  hora           time [note: 'so para AULA_MANEJO']
  animal_id      int [ref: > animais.id]
  observacao     text
  criado_por     int [ref: > users.id]
  atualizado_por int [ref: > users.id]
  created_at     timestamptz
  updated_at     timestamptz
}

Table senha_recuperacao {
  id         int [pk, increment]
  user_id    int [ref: > users.id]
  token_hash char(64) [unique, note: 'SHA-256 do token do link; o token em si nao e guardado']
  expira_em  timestamptz
  usado_em   timestamptz [note: 'uso unico']
  ip         varchar
  criado_em  timestamptz
}

// Sem chaves estrangeiras de propósito: o registro sobrevive à remoção de
// quem agiu. Um trigger recusa UPDATE e DELETE (somente inserção).
Table auditoria {
  id            bigint [pk, increment]
  criado_em     timestamptz
  usuario_id    int
  usuario_email varchar
  usuario_role  varchar
  acao          varchar
  alvo_tipo     varchar
  alvo_id       int
  uep_id        int
  ip            varchar
  status_http   smallint
  detalhes      jsonb [note: 'inclui transacional: true quando gravado na transacao da acao (ADR 0020)']
}
```

> A imagem antiga do diagrama mostrava só as 4 tabelas das migrations 001 a 007 e foi retirada. Para atualizar a imagem, gere o diagrama no dbdiagram.io com o bloco acima e anexe o PNG aqui.

# Arquitetura e Modelagem de Dados Relacional (MER)

Esta modelagem reflete o schema atual do banco (migrations 001 a 007), depois da hierarquia de acesso Diretoria → Professor → Equipe e do suporte a múltiplas UEPs por Professor.

## Decisões Arquiteturais

* **Hierarquia de acesso (Diretoria → Professor → Equipe):** a Diretoria (`role = ADMIN`) só gerencia contas de Professor; cada Professor gerencia a própria equipe (Aluno/Técnico/Estagiário) através da coluna `users.professor_id`, que aponta pra quem é o professor responsável por aquele integrante.
* **Tabela associativa `professor_ueps` (N:N, só entre Professor e UEP):** em vez de um `uep_id` único acoplado direto no usuário, um Professor pode ter acesso a mais de uma UEP ao mesmo tempo — a Diretoria concede/remove cada UEP individualmente (tela Controle de Acesso). Isso substitui o que a versão anterior deste documento já antecipava com `Usuario_UEP`, mas com um recorte mais específico: só Professor entra nessa tabela.
* **Equipe usa `uep_id` único, herdado do professor:** Aluno/Técnico/Estagiário continuam com uma UEP só (`users.uep_id`), escolhida entre as UEPs do próprio professor no momento em que ele cadastra a pessoa em "Minha Equipe" — nunca escolhida livremente pelo integrante.
* **Login com Google:** `password_hash` é opcional (`NULL` pra contas que nasceram por login com Google) e `google_id` guarda o `sub` do token do Google, pra reconhecer a mesma pessoa em logins futuros e linkar com uma conta já existente do mesmo e-mail.
* **Identificação padrão de mercado:** o campo `brinco` (não `numero_brinco`) identifica o animal em campo, único dentro de cada UEP (duas UEPs podem ter um brinco "001" cada, sem conflito). `sisbov` é único no sistema inteiro.
* **Estoque de Ração:** ainda é só um item de backlog — a tabela `Estoque_Racao` do diagrama antigo não existe no banco hoje. Mantida aqui como planejada, não implementada.

## Diagrama (DBML)

<img width="1440" height="806" alt="Untitled (1)" src="https://github.com/user-attachments/assets/3a209082-f7ae-43e4-858c-989e12f8e96a" />


```dbml
Table users {
  id            int [pk, increment]
  nome          varchar
  email         varchar [unique]
  password_hash varchar [note: 'opcional (NULL) — contas criadas via login com Google nao tem senha propria']
  google_id     varchar [unique, note: 'sub do ID token do Google, pra reconhecer login futuro']
  role          user_role [note: 'ADMIN | PROFESSOR | TECNICO | ESTAGIARIO | ALUNO']
  ativo         boolean [default: true, note: 'contas pendentes (login Google institucional) nascem com false']
  uep_id        int [ref: > ueps.id, note: 'UEP unica — so usada por Aluno/Tecnico/Estagiario. Professor usa professor_ueps']
  professor_id  int [ref: > users.id, note: 'professor responsavel, preenchido so pra quem e Aluno/Tecnico/Estagiario']
  created_at    timestamptz
  updated_at    timestamptz
}

Table ueps {
  id             int [pk, increment]
  nome           varchar [unique] // Ex: Bovinocultura, Suinocultura
  tipo           uep_tipo [note: 'BOVINOCULTURA | SUINOCULTURA | CAPRINOCULTURA | OVINOCULTURA | AVICULTURA | CUNICULTURA | LATICINIOS | OUTRO']
  descricao      text
  responsavel_id int [ref: > users.id]
  ativo          boolean [default: true]
  created_at     timestamptz
  updated_at     timestamptz
}

// Tabela associativa N:N — só entre Professor e UEP (não é genérica pra
// qualquer usuário). Um Professor pode ter acesso a mais de uma UEP; a
// Diretoria concede/remove aqui. Aluno/Técnico/Estagiário NÃO entra nesta
// tabela: eles usam users.uep_id (uma UEP só).
Table professor_ueps {
  professor_id int [ref: > users.id]
  uep_id       int [ref: > ueps.id]
  created_at   timestamptz
  indexes {
    (professor_id, uep_id) [pk]
  }
}

Table animais {
  id                 int [pk, increment]
  uep_id             int [ref: > ueps.id]
  categoria          animal_categoria [note: 'VACA | NOVILHA | BEZERRO | BEZERRA | TOURO | DESMAMADO | MATRIZ | REPRODUTOR | LEITAO | LEITOA | CACHACO | CORDEIRO | CABRITO | OUTRO']
  sexo               animal_sexo [note: 'MACHO | FEMEA']
  raca               varchar
  data_nascimento    date
  status_reprodutivo status_reprodutivo [default: 'NAO_APLICAVEL', note: 'NAO_APLICAVEL | PRENHE | VAZIA | LACTANTE | EM_CRESCIMENTO | DESCARTE']
  brinco             varchar [note: 'identificacao de campo — unica dentro da mesma UEP (uq_animais_brinco_uep)']
  corte_australiano  varchar
  sisbov             varchar [unique]
  disponivel         boolean [default: true]
  observacoes        text
  created_by         int [ref: > users.id]
  created_at         timestamptz
  updated_at         timestamptz
}

// Planejada, ainda não implementada no banco:
// Table estoque_racao {
//   id                int [pk, increment]
//   uep_id            int [ref: > ueps.id]
//   quantidade_atual  decimal
//   nivel_critico     decimal
// }
```
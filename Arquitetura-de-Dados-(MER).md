# Arquitetura e Modelagem de Dados Relacional (MER)

Esta modelagem foi construída para atender aos requisitos iniciais de Gestão das UEPs, Animais e Insumos.

## Decisões Arquiteturais
* **Tabela Associativa (Usuario_UEP):** Em vez de acoplar o `uep_id` diretamente na tabela de Usuários, optamos por uma relação `N:N`. Isso garante escalabilidade, permitindo que um mesmo gestor (como Cleber ou Arsênio) administre múltiplas UEPs simultaneamente sem redundância de contas.
* **Identificação Padrão de Mercado:** Inclusão do campo `numero_brinco` na tabela de Animais para refletir a identificação real utilizada no campo (RFID/Brinco visual).

## Diagrama (DBML)
<img width="806" height="756" alt="Untitled" src="https://github.com/user-attachments/assets/08150c64-35a4-40e3-93cc-ebaa6d82d432" />

Utilize o código abaixo no [dbdiagram.io](https://dbdiagram.io) para visualizar o esquema gráfico:

```dbml
Table Usuarios {
  id int [pk, increment]
  nome varchar
  email varchar
  senha_hash varchar
  perfil varchar // Ex: Admin, Gestor_UEP
}

Table UEPs {
  id int [pk, increment]
  nome varchar // Ex: Bovinocultura, Suinocultura
  descricao varchar
}

// Tabela Associativa para N:N
Table Usuario_UEP {
  usuario_id int [ref: > Usuarios.id]
  uep_id int [ref: > UEPs.id]
  indexes { (usuario_id, uep_id) [pk] }
}

Table Animais {
  id int [pk, increment]
  numero_brinco varchar // Identificação real de campo
  uep_id int [ref: > UEPs.id]
  especie varchar 
  raca varchar
  status_reprodutivo varchar
  quantidade int
  disponivel boolean
}

Table Estoque_Racao {
  id int [pk, increment]
  uep_id int [ref: > UEPs.id]
  quantidade_atual decimal
  nivel_critico decimal
}
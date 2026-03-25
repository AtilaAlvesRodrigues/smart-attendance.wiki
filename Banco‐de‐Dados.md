# 🗄️ Banco de Dados — Smart Attendance

> Todas as tabelas utilizam **Surrogate Keys** (IDs numéricos), **AES-256** nas colunas sensíveis e **Blind Index SHA-256** para buscas seguras.

---

## 📊 Diagrama de Relacionamento (ERD)
```mermaid
erDiagram
  ALUNOS {
    bigint id PK
    text nome
    text email
    text ra
    text cpf
    varchar nome_search
    varchar email_search
    varchar ra_search
    varchar cpf_search
    timestamp deleted_at
  }
  PROFESSORES {
    bigint id PK
    text nome
    text email
    text cpf
    varchar nome_search
    varchar email_search
    varchar cpf_search
    timestamp deleted_at
  }
  USUARIO_MASTERS {
    bigint id PK
    text nome
    text email
    varchar nome_search
    varchar email_search
    timestamp deleted_at
  }
  MATERIAS {
    bigint id PK
    string nome
    bigint professor_id FK
  }
  ALUNO_MATERIA {
    bigint id PK
    bigint aluno_id FK
    bigint materia_id FK
    decimal prova1
    decimal trabalho1
    decimal trabalho2
    decimal prova2
  }
  EVENTOS {
    bigint id PK
    string nome
    string email
    timestamp checked_at
  }
  PROFESSORES ||--o{ MATERIAS : "leciona"
  ALUNOS ||--o{ ALUNO_MATERIA : "matriculado em"
  MATERIAS ||--o{ ALUNO_MATERIA : "possui"
```

---

## 🔐 Convenções de Segurança

| Convenção | Descrição |
|---|---|
| Colunas `text` | Dados criptografados com **AES-256** |
| Colunas `_search` | **Blind Index SHA-256** para buscas |
| `deleted_at` | **Soft Delete** — registro nunca é apagado fisicamente |
| `id bigint PK` | **Surrogate Key** — nunca RA ou CPF como chave primária |

---

## 📋 Descrição das Tabelas

### `alunos`
Armazena os dados dos alunos. Todos os campos pessoais são criptografados.

| Coluna | Tipo | Descrição |
|---|---|---|
| `id` | bigint PK | Surrogate Key interna |
| `nome` | text | 🔒 Criptografado (AES-256) |
| `email` | text | 🔒 Criptografado |
| `ra` | text | 🔒 Criptografado |
| `cpf` | text | 🔒 Criptografado |
| `nome_search` | varchar | 🔎 Blind Index SHA-256 |
| `email_search` | varchar | 🔎 Blind Index SHA-256 |
| `ra_search` | varchar | 🔎 Blind Index SHA-256 |
| `cpf_search` | varchar | 🔎 Blind Index SHA-256 |
| `deleted_at` | timestamp | Soft Delete |

---

### `professores`
Dados dos professores com mesmas proteções dos alunos.

| Coluna | Tipo | Descrição |
|---|---|---|
| `id` | bigint PK | Surrogate Key |
| `nome` | text | 🔒 Criptografado |
| `email` | text | 🔒 Criptografado |
| `cpf` | text | 🔒 Criptografado |
| `nome_search` | varchar | 🔎 Blind Index |
| `email_search` | varchar | 🔎 Blind Index |
| `cpf_search` | varchar | 🔎 Blind Index |
| `deleted_at` | timestamp | Soft Delete |

---

### `usuario_masters`
Administradores do sistema.

| Coluna | Tipo | Descrição |
|---|---|---|
| `id` | bigint PK | Surrogate Key |
| `nome` | text | 🔒 Criptografado |
| `email` | text | 🔒 Criptografado |
| `nome_search` | varchar | 🔎 Blind Index |
| `email_search` | varchar | 🔎 Blind Index |
| `deleted_at` | timestamp | Soft Delete |

---

### `materias`
Disciplinas vinculadas a um professor.

| Coluna | Tipo | Descrição |
|---|---|---|
| `id` | bigint PK | — |
| `nome` | string | Nome da disciplina |
| `professor_id` | bigint FK | → professores.id |

---

### `aluno_materia`
Tabela pivot com as notas de cada aluno por matéria.

| Coluna | Tipo | Descrição |
|---|---|---|
| `id` | bigint PK | — |
| `aluno_id` | bigint FK | → alunos.id |
| `materia_id` | bigint FK | → materias.id |
| `prova1` | decimal | Nota da 1ª prova |
| `trabalho1` | decimal | Nota do 1º trabalho |
| `trabalho2` | decimal | Nota do 2º trabalho |
| `prova2` | decimal | Nota da 2ª prova |

---

### `eventos`
Registros de check-in em eventos públicos.

| Coluna | Tipo | Descrição |
|---|---|---|
| `id` | bigint PK | — |
| `nome` | string | Nome do participante |
| `email` | string | E-mail do participante |
| `checked_at` | timestamp | Data/hora do check-in |
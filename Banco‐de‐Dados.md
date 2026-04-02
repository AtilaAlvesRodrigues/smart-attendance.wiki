# 🗄️ Banco de Dados — Smart Attendance

> Todas as tabelas utilizam **Surrogate Keys** (IDs numéricos), **AES-256** nas colunas sensíveis e **Blind Index SHA-256** para buscas seguras. Banco de dados: **PostgreSQL 17+**.

---

## 📊 Diagrama de Relacionamento (ERD)

```mermaid
erDiagram
  ALUNOS {
    bigint id PK
    varchar nome
    text email
    text ra
    text cpf
    varchar nome_search
    varchar email_search
    varchar ra_search
    varchar cpf_search
    string password
    timestamp deleted_at
  }
  PROFESSORES {
    bigint id PK
    varchar nome
    text email
    text cpf
    varchar nome_search
    varchar email_search
    varchar cpf_search
    string password
    timestamp deleted_at
  }
  USUARIO_MASTERS {
    bigint id PK
    text nome
    text email
    varchar nome_search
    varchar email_search
    string password
    timestamp deleted_at
  }
  MATERIAS {
    bigint id PK
    string nome
    string sala
    integer carga_horaria
    integer total_aulas
    string horario_matutino
    string horario_vespertino
    string horario_noturno
    timestamp deleted_at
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
  MATERIA_PROFESSOR {
    bigint id PK
    bigint materia_id FK
    bigint professor_id FK
  }
  PRESENCAS {
    bigint id PK
    bigint aluno_id FK
    bigint professor_id FK
    bigint materia_id FK
    date data_aula
    string semestre
    string horario
    string codigo_aula
  }
  SOLICITACOES_ACESSO {
    bigint id PK
    string tipo
    text nome
    text email
    text cpf
    text ra
    varchar nome_search
    varchar email_search
    varchar cpf_search
    varchar ra_search
    string status
    bigint aprovado_por FK
  }

  ALUNOS ||--o{ ALUNO_MATERIA : "matriculado em"
  MATERIAS ||--o{ ALUNO_MATERIA : "possui alunos"
  PROFESSORES ||--o{ MATERIA_PROFESSOR : "leciona"
  MATERIAS ||--o{ MATERIA_PROFESSOR : "tem professores"
  ALUNOS ||--o{ PRESENCAS : "registra"
  PROFESSORES ||--o{ PRESENCAS : "gera"
  MATERIAS ||--o{ PRESENCAS : "contém"
  USUARIO_MASTERS ||--o{ SOLICITACOES_ACESSO : "aprova"
```

---

## 🔐 Convenções de Segurança

| Convenção | Descrição |
|---|---|
| Colunas `text` | Dados criptografados com **AES-256** (Laravel `encrypted` cast) |
| Colunas `*_search` | **Blind Index SHA-256** com pepper (APP_KEY) para buscas |
| `deleted_at` | **Soft Delete** — registro nunca é apagado fisicamente |
| `id bigint PK` | **Surrogate Key** — nunca RA ou CPF como chave primária |

---

## 📋 Descrição das Tabelas

### `alunos`
Dados dos estudantes. Campos PII criptografados; `nome` em texto plano para exibição.

| Coluna | Tipo | Descrição |
|---|---|---|
| `id` | bigint PK | Surrogate Key interna |
| `nome` | varchar | Nome (texto plano) |
| `email` | text | 🔒 Criptografado (AES-256) |
| `ra` | text | 🔒 Criptografado |
| `cpf` | text | 🔒 Criptografado |
| `remember_token` | text | 🔒 Criptografado (token de primeiro acesso) |
| `nome_search` | varchar | 🔎 Blind Index SHA-256 |
| `email_search` | varchar | 🔎 Blind Index (unique) |
| `ra_search` | varchar | 🔎 Blind Index (unique) |
| `cpf_search` | varchar | 🔎 Blind Index (unique) |
| `password` | varchar | Hash Bcrypt (rounds: 12) |
| `role` | varchar | `'aluno'` (padrão) |
| `deleted_at` | timestamp | Soft Delete |

---

### `professores`

| Coluna | Tipo | Descrição |
|---|---|---|
| `id` | bigint PK | Surrogate Key |
| `nome` | varchar | Nome (texto plano) |
| `email` | text | 🔒 Criptografado |
| `cpf` | text | 🔒 Criptografado |
| `remember_token` | text | 🔒 Criptografado |
| `nome_search` | varchar | 🔎 Blind Index |
| `email_search` | varchar | 🔎 Blind Index (unique) |
| `cpf_search` | varchar | 🔎 Blind Index (unique) |
| `password` | varchar | Hash Bcrypt |
| `role` | varchar | `'professor'` (padrão) |
| `deleted_at` | timestamp | Soft Delete |

---

### `usuario_masters`
`nome` também é criptografado neste model.

| Coluna | Tipo | Descrição |
|---|---|---|
| `id` | bigint PK | Surrogate Key |
| `nome` | text | 🔒 Criptografado |
| `email` | text | 🔒 Criptografado |
| `remember_token` | text | 🔒 Criptografado |
| `nome_search` | varchar | 🔎 Blind Index |
| `email_search` | varchar | 🔎 Blind Index (unique) |
| `password` | varchar | Hash Bcrypt |
| `role` | varchar | `'master'` (padrão) |
| `deleted_at` | timestamp | Soft Delete |

---

### `materias`
Sem criptografia — dados não-pessoais.

| Coluna | Tipo | Descrição |
|---|---|---|
| `id` | bigint PK | — |
| `nome` | varchar | Nome da disciplina (unique) |
| `sala` | varchar | Identificador da sala |
| `carga_horaria` | integer | Total de horas do curso |
| `total_aulas` | integer | Total de aulas previstas (base para cálculo de faltas: limite = 25%) |
| `horario_matutino` | varchar | Horário do turno matutino |
| `horario_vespertino` | varchar | Horário do turno vespertino |
| `horario_noturno` | varchar | Horário do turno noturno |
| `deleted_at` | timestamp | Soft Delete |

---

### `aluno_materia` (pivot)
Matrícula do aluno em uma disciplina + notas.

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

### `materia_professor` (pivot)
Vínculo entre professor e disciplina.

| Coluna | Tipo | Descrição |
|---|---|---|
| `id` | bigint PK | — |
| `materia_id` | bigint FK | → materias.id |
| `professor_id` | bigint FK | → professores.id |

---

### `presencas`
Registro de cada check-in realizado via QR Code de disciplina.

| Coluna | Tipo | Descrição |
|---|---|---|
| `id` | bigint PK | — |
| `aluno_id` | bigint FK | → alunos.id |
| `professor_id` | bigint FK | → professores.id |
| `materia_id` | bigint FK | → materias.id |
| `data_aula` | date | Data da aula (derivada do timestamp do QR Code) |
| `semestre` | varchar | Formato `"1/2026"` |
| `horario` | varchar | `'M'` Matutino · `'V'` Vespertino · `'N'` Noturno |
| `codigo_aula` | varchar | Código único do QR — garante idempotência (1 presença/aluno/código) |

> **Cálculo de faltas:** `faltas = distinct(codigo_aula) na matéria − presenças do aluno`. Limite = 25% de `total_aulas`.

---

### `solicitacoes_acesso`
Pedidos públicos de cadastro, revisados pelo Master.

| Coluna | Tipo | Descrição |
|---|---|---|
| `id` | bigint PK | — |
| `tipo` | varchar | `'aluno'` ou `'professor'` |
| `nome` | text | 🔒 Criptografado |
| `email` | text | 🔒 Criptografado |
| `cpf` | text | 🔒 Criptografado |
| `ra` | text | 🔒 Criptografado (somente alunos) |
| `nome_search` | varchar | 🔎 Blind Index |
| `email_search` | varchar | 🔎 Blind Index |
| `cpf_search` | varchar | 🔎 Blind Index |
| `ra_search` | varchar | 🔎 Blind Index |
| `status` | varchar | `'pendente'` · `'aprovado'` · `'rejeitado'` |
| `motivo_rejeicao` | varchar | Motivo da rejeição (opcional) |
| `aprovado_por` | bigint FK | → usuario_masters.id |

---

### `cache` (sistema)
Cache do Laravel. Armazena entre outros:

| Chave | TTL | Conteúdo |
|---|---|---|
| `aula_materia_{id}_{data}` | 2 horas | QR Code ativo da disciplina |
| `professor_evento_{id}` | 8 horas | Token da sessão de evento do professor |
| `evento_checkin_{token}` | 8 horas | Lista de check-ins do evento |

> ⚠️ Eventos/palestras **não têm tabela própria** — os check-ins ficam apenas no cache. Se o servidor reiniciar antes do encerramento da sessão, os dados são perdidos.

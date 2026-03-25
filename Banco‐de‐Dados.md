# 🗄️ Banco de Dados — Smart Attendance

## Tabelas Principais

### `alunos`
| Coluna | Tipo | Descrição |
|---|---|---|
| `id` | bigint PK | Surrogate Key interna |
| `nome` | text | Criptografado (AES-256) |
| `email` | text | Criptografado |
| `ra` | text | Criptografado |
| `cpf` | text | Criptografado |
| `nome_search` | varchar | Blind Index SHA-256 |
| `email_search` | varchar | Blind Index SHA-256 |
| `ra_search` | varchar | Blind Index SHA-256 |
| `cpf_search` | varchar | Blind Index SHA-256 |
| `deleted_at` | timestamp | Soft Delete |
| `created_at` | timestamp | — |
| `updated_at` | timestamp | — |

---

### `professores`
| Coluna | Tipo | Descrição |
|---|---|---|
| `id` | bigint PK | Surrogate Key |
| `nome` | text | Criptografado |
| `email` | text | Criptografado |
| `cpf` | text | Criptografado |
| `nome_search` | varchar | Blind Index |
| `email_search` | varchar | Blind Index |
| `cpf_search` | varchar | Blind Index |
| `deleted_at` | timestamp | Soft Delete |

---

### `usuario_masters`
| Coluna | Tipo | Descrição |
|---|---|---|
| `id` | bigint PK | Surrogate Key |
| `nome` | text | Criptografado |
| `email` | text | Criptografado |
| `nome_search` | varchar | Blind Index |
| `email_search` | varchar | Blind Index |
| `deleted_at` | timestamp | Soft Delete |

---

### `aluno_materia`
| Coluna | Tipo | Descrição |
|---|---|---|
| `id` | bigint PK | — |
| `aluno_id` | bigint FK | → alunos.id |
| `materia_id` | bigint FK | → materias.id |
| `prova1` | decimal | Nota |
| `trabalho1` | decimal | Nota |
| `trabalho2` | decimal | Nota |
| `prova2` | decimal | Nota |

---

## Boas Práticas Aplicadas
- Nenhum dado sensível em texto puro
- Chaves primárias numéricas (nunca RA/CPF)
- Soft Deletes em todas as entidades de usuário
- Colunas `_search` separadas para buscas seguras
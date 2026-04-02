# 🔐 Segurança — Smart Attendance

> O sistema adota padrões de segurança equivalentes ao uso comercial, com 12 camadas de proteção baseadas no **OWASP Top 10** e conformidade com a **LGPD**.

---

## 1. 🔒 Criptografia AES-256

Dados pessoais (PII) são armazenados com o cast `encrypted` do Laravel (AES-256-CBC).

| Model | Campos criptografados |
|---|---|
| `AlunoModel` | `email`, `ra`, `cpf`, `remember_token` |
| `ProfessorModel` | `email`, `cpf`, `remember_token` |
| `UsuarioMaster` | `nome`, `email`, `remember_token` |
| `SolicitacaoAcesso` | `nome`, `email`, `cpf`, `ra` |

> ⚠️ O campo `nome` do Aluno e do Professor é armazenado em **texto plano** — apenas o `nome_search` (hash) é indexado para buscas.

**Arquivos:** `app/Models/AlunoModel.php`, `ProfessorModel.php`, `UsuarioMaster.php`

---

## 2. 🔎 Blind Index (SHA-256)

O trait `HasBlindIndex` gera um hash SHA-256 determinístico com **pepper** (APP_KEY) para cada campo criptografado, armazenado em colunas `*_search`.

| Campo real | Campo de busca |
|---|---|
| `email` | `email_search` |
| `cpf` | `cpf_search` |
| `ra` | `ra_search` |
| `nome` | `nome_search` |

```php
// Buscar aluno por e-mail sem descriptografar o banco
$hash = AlunoModel::generateBlindIndex($email);
$aluno = AlunoModel::where('email_search', $hash)->first();
```

**Arquivo:** `app/Traits/HasBlindIndex.php`

---

## 3. 🔑 Surrogate Keys

IDs numéricos internos como chave primária — CPF e RA **nunca aparecem nas URLs ou como PK**.

---

## 4. 👥 Autenticação Multi-Guard

Três guards completamente independentes:

| Guard | Model | Tabela |
|---|---|---|
| `auth:alunos` | `AlunoModel` | `alunos` |
| `auth:professores` | `ProfessorModel` | `professores` |
| `auth:masters` | `UsuarioMaster` | `usuario_masters` |

Um aluno autenticado **jamais herda permissões** de professor, mesmo manipulando cookies ou tokens.

---

## 5. 🚦 Rate Limiting (Anti-Força Bruta)

| Endpoint | Limite |
|---|---|
| `POST /login/aluno` e `/login/professor` | 10 tentativas / 3 min por IP |
| `POST /esqueci-senha/{tipo}` | 3 tentativas / 10 min por IP |
| Buscas no painel Master | 30 buscas / 1 min por IP |
| Check-in de evento (público) | 5 envios / 1 min por IP |

---

## 6. 🛡️ Column Injection Prevention

Allowlist explícita em `GerenciarMateriaController@salvarNotas`:
```php
$allowedFields = ['prova1', 'trabalho1', 'trabalho2', 'prova2'];
```

---

## 7. ✅ Validação de Entradas

Regras de validação em todos os controllers via `$request->validate()` + escaping automático do Blade em `{{ $var }}`.

---

## 8. 🤖 Honeypot Anti-Bot

Campo oculto `hp_field` com regra `prohibited` no check-in público. Bots que preenchem campos invisíveis são bloqueados silenciosamente — sem CAPTCHA.

---

## 9. 🌐 Security Headers HTTP

Injetados em **todas as respostas** pelo `SecurityHeaders` middleware:

| Header | Proteção |
|---|---|
| `X-Frame-Options: DENY` | Anti-Clickjacking |
| `X-Content-Type-Options: nosniff` | Anti-MIME sniffing |
| `X-XSS-Protection: 1; mode=block` | Filtro XSS em browsers legados |
| `Referrer-Policy: strict-origin-when-cross-origin` | Controle do cabeçalho Referer |
| `Content-Security-Policy` | Fontes confiáveis para scripts, estilos e fontes |
| `Permissions-Policy: camera=(), microphone=(), geolocation=()` | Bloqueia acesso a hardware |

**Arquivo:** `app/Http/Middleware/SecurityHeaders.php`

---

## 10. 🗑️ Soft Deletes

Usuários e matérias **nunca são removidos fisicamente** — `deleted_at` preserva histórico completo para auditoria (LGPD).

---

## 11. 🔒 CSRF

Token `@csrf` em todos os formulários + meta tag no `<head>` para AJAX.

---

## 12. 🔏 Primeiro Acesso Seguro

Novos usuários **nunca recebem senha em texto plano**:
1. Master cadastra → token aleatório de 40 chars salvo criptografado em `remember_token`
2. E-mail enviado com link de ativação
3. Usuário acessa `/criar-senha` (protegido por `PrimeiroAcessoMiddleware`)
4. Define senha → token invalidado via `lockForUpdate()`

---

## Resumo das Ameaças Mitigadas

| Ataque | Mitigação |
|---|---|
| Vazamento de banco | AES-256 nos campos PII + Blind Index com pepper |
| Força bruta de login | Rate Limiting por IP |
| SQL Injection | Eloquent ORM (queries parametrizadas) |
| Column Injection | Allowlist explícita em salvarNotas() |
| XSS | Blade escaping automático + CSP |
| CSRF | Token em todos os forms e AJAX |
| Bots / Spam | Honeypot no check-in público |
| Clickjacking | X-Frame-Options: DENY |
| Escalação de privilégio | Guards isolados + CheckRole middleware |
| Senha temporária exposta | Primeiro acesso com token criptografado |
| Enumeração de usuários | Mensagem genérica no "Esqueci minha senha" |

# 🔐 Segurança — Smart Attendance

> O sistema adota padrões de segurança utilizados em ambientes bancários e governamentais.

---

## 1. 🔒 Criptografia AES-256
Todos os dados pessoais (PII) são criptografados no banco com **AES-256-CBC**.

**Campos protegidos:**
- Aluno: `nome`, `e-mail`, `RA`, `CPF`
- Professor: `nome`, `e-mail`, `CPF`
- Master: `nome`, `e-mail`

**Arquivos:** `AlunoModel.php`, `ProfessorModel.php`, `UsuarioMaster.php`

---

## 2. 🔎 Blind Index
Hash **SHA-256** para buscas seguras em dados criptografados.

**Colunas criadas:** `ra_search`, `cpf_search`, `email_search`, `nome_search`

**Arquivo:** `app/Traits/HasBlindIndex.php`

---

## 3. 🔑 Surrogate Keys
IDs numéricos internos como chave primária — nunca RA ou CPF.

---

## 4. 👥 Autenticação Multi-Guard
Três guardas independentes: `alunos`, `professores`, `masters`.
```php
middleware(['auth:professores', 'role:professor'])
middleware(['auth:alunos'])
middleware(['auth:masters'])
```

---

## 5. 🚦 Rate Limiting
| Endpoint | Limite |
|---|---|
| Login aluno/professor/master | 10 tentativas / 3 min |
| Busca painel Master | 30 buscas / 1 min |
| Check-in público | 10 por minuto |

---

## 6. 🛡️ Column Injection
Allowlist explícita em `salvarNotas()`:
```php
$allowedFields = ['prova1', 'trabalho1', 'trabalho2', 'prova2'];
```

---

## 7. ✅ Validação de Entradas
Regras de validação em todos os controllers + escaping automático do Blade via `{{ $var }}`.

---

## 8. 🤖 Honeypot Anti-Bot
Campo oculto `hp_field` nos formulários de check-in para bloquear bots.

---

## 9. 🌐 Headers HTTP de Segurança
| Header | Proteção |
|---|---|
| `X-Frame-Options: DENY` | Anti-Clickjacking |
| `X-Content-Type-Options: nosniff` | Anti-MIME sniffing |
| `X-XSS-Protection` | Filtro XSS em browsers antigos |
| `Content-Security-Policy` | Controle de origens de scripts |
| `Permissions-Policy` | Desabilita câmera, microfone, GPS |

**Arquivo:** `app/Http/Middleware/SecurityHeaders.php`

---

## 10. 🗑️ Soft Deletes
Usuários nunca removidos fisicamente — coluna `deleted_at` para auditoria.

---

## 11. 🔒 CSRF
Token `@csrf` em todos os formulários + meta tag no `<head>` para AJAX.

---

## 12. 📋 Logging de Segurança
Tentativas de login falhas registradas com IP em `storage/logs/laravel.log`.
```
[WARNING] Login failed (aluno) {"ip":"192.168.1.100","input":"12345678900"}
```

---

## Resumo das Ameaças Mitigadas
| Ataque | Mitigação |
|---|---|
| Vazamento de banco | AES-256 em todos os PII |
| Força bruta | Rate Limiting + Logging |
| SQL Injection | Eloquent ORM |
| Column Injection | Allowlist explícita |
| XSS | Blade escaping + CSP |
| CSRF | Token em todos os forms |
| Bots | Honeypot |
| Clickjacking | X-Frame-Options |
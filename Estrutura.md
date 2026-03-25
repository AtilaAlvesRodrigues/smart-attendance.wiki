# 📁 Estrutura — Smart Attendance

## Organização de Pastas
```
smart-attendance/
│
├── app/
│   ├── Http/
│   │   ├── Controllers/
│   │   │   ├── AlunoLoginController.php
│   │   │   ├── ProfessorLoginController.php
│   │   │   ├── EventoController.php
│   │   │   ├── GerenciarMateriaController.php
│   │   │   └── MasterSearchController.php
│   │   └── Middleware/
│   │       ├── SecurityHeaders.php
│   │       └── CheckRole.php
│   ├── Models/
│   │   ├── AlunoModel.php
│   │   ├── ProfessorModel.php
│   │   └── UsuarioMaster.php
│   └── Traits/
│       └── HasBlindIndex.php
│
├── config/
│   └── auth.php          ← Guards multi-perfil
│
├── database/
│   └── migrations/       ← Estrutura das tabelas
│
├── resources/
│   └── views/
│       ├── layouts/
│       │   └── theme.blade.php
│       └── pages/
│           └── evento-checkin.blade.php
│
├── routes/
│   └── web.php           ← Rotas com throttle e guards
│
├── storage/
│   └── logs/
│       └── laravel.log   ← Logs de segurança
│
└── .env                  ← Configurações do ambiente
```

---

## Principais Arquivos

| Arquivo | Responsabilidade |
|---|---|
| `auth.php` | Configuração dos guards de autenticação |
| `web.php` | Rotas protegidas por guard e rate limit |
| `HasBlindIndex.php` | Trait de hash SHA-256 para buscas |
| `SecurityHeaders.php` | Middleware de headers HTTP |
| `CheckRole.php` | Validação de role após autenticação |
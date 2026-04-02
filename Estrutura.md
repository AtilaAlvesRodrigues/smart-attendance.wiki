# 📁 Estrutura — Smart Attendance

## Organização de Pastas

```
smart-attendance/
├── app/
│   ├── Console/Commands/
│   │   └── SecureExistingData.php      # Re-encripta dados legados
│   ├── Http/
│   │   ├── Controllers/
│   │   │   ├── AlunoLoginController.php        # Login do aluno (RA, e-mail ou CPF)
│   │   │   ├── ProfessorLoginController.php    # Login do professor e do master
│   │   │   ├── LoginRouterController.php       # Roteador de login por guard
│   │   │   ├── DashboardController.php         # Painéis por perfil
│   │   │   ├── PresencaController.php          # QR Code de chamada em disciplinas
│   │   │   ├── EventoController.php            # Check-in público para eventos/palestras
│   │   │   ├── GerenciarMateriaController.php  # Notas e relatórios por matéria
│   │   │   ├── MasterCadastroController.php    # Cadastro direto pelo master
│   │   │   ├── MasterSearchController.php      # Busca com Blind Index
│   │   │   ├── SolicitacaoAcessoController.php # Solicitação pública de acesso
│   │   │   ├── CriarSenhaController.php        # Criação de senha no primeiro acesso
│   │   │   └── EsqueciSenhaController.php      # Recuperação de senha via e-mail
│   │   ├── Middleware/
│   │   │   ├── CheckRole.php               # Valida role após autenticação
│   │   │   ├── PrimeiroAcessoMiddleware.php # Protege /criar-senha
│   │   │   └── SecurityHeaders.php         # Injeta headers HTTP de segurança
│   │   └── View/Composers/
│   │       └── SidebarComposer.php
│   ├── Mail/
│   │   └── PrimeiroAcessoMail.php          # E-mail de boas-vindas com token
│   ├── Models/
│   │   ├── AlunoModel.php          # AES-256 + Blind Index + SoftDeletes
│   │   ├── ProfessorModel.php      # AES-256 + Blind Index + SoftDeletes
│   │   ├── UsuarioMaster.php       # AES-256 + Blind Index + SoftDeletes
│   │   ├── Materia.php             # SoftDeletes
│   │   ├── Presenca.php            # Registro de presença via QR Code
│   │   └── SolicitacaoAcesso.php   # Solicitação pública de cadastro
│   ├── Providers/
│   │   └── ViewServiceProvider.php
│   └── Traits/
│       └── HasBlindIndex.php       # SHA-256 + pepper para buscas em campos cifrados
│
├── config/
│   ├── auth.php        # Guards: alunos, professores, masters
│   └── mail.php
│
├── database/
│   ├── migrations/     # 14 migrations
│   ├── seeders/        # 5 seeders com dados de demonstração
│   └── factories/
│
├── public/
│   └── js/pages/
│       ├── evento-checkin.js   # Check-in de eventos
│       └── evento-presenca.js  # Painel do professor (polling 30s)
│
├── resources/views/
│   ├── aluno/
│   │   ├── home.blade.php          # Dashboard com faltas por matéria
│   │   └── presenca/               # Telas de sucesso/erro no check-in
│   ├── professor/
│   │   ├── home.blade.php
│   │   └── presenca/               # QR Code e lista em tempo real
│   ├── master/
│   │   ├── home.blade.php
│   │   ├── cadastrar.blade.php
│   │   └── solicitacoes.blade.php  # Aprovação de solicitações
│   ├── pages/
│   │   ├── evento-checkin.blade.php
│   │   └── evento-presenca.blade.php
│   ├── emails/
│   │   └── primeiro-acesso.blade.php
│   └── layouts/
│       └── theme.blade.php
│
├── routes/
│   └── web.php     # ~40 rotas com guards, throttle e role middleware
│
├── docs/           # Relatórios e documentação
└── .env
```

---

## Principais Arquivos

| Arquivo | Responsabilidade |
|---|---|
| `config/auth.php` | Configuração dos 3 guards independentes |
| `routes/web.php` | Rotas com throttle, guards e role middleware |
| `Traits/HasBlindIndex.php` | Blind Index SHA-256 com pepper |
| `Middleware/SecurityHeaders.php` | Headers HTTP: CSP, X-Frame-Options, Permissions-Policy |
| `Middleware/CheckRole.php` | Segunda camada de validação de role |
| `Middleware/PrimeiroAcessoMiddleware.php` | Protege `/criar-senha` |
| `Controllers/PresencaController.php` | Geração e validação do QR Code |
| `Controllers/EventoController.php` | Check-in público para eventos (cache-based) |
| `Controllers/SolicitacaoAcessoController.php` | Fluxo de solicitação de acesso |
| `Mail/PrimeiroAcessoMail.php` | E-mail de boas-vindas com token provisório |

---

## Rotas Principais

| Rota | Guard | Descrição |
|---|---|---|
| `GET /login/aluno` | público | Login do aluno |
| `GET /login/professor` | público | Login do professor / master |
| `GET /solicitar-acesso/{tipo}` | público | Formulário de cadastro |
| `GET /evento/checkin` | público | Check-in de evento sem login |
| `GET /dashboard/aluno` | `auth:alunos` | Painel do aluno |
| `GET /dashboard/professor` | `auth:professores` | Painel do professor |
| `GET /dashboard/master` | `auth:masters` | Painel do master |
| `GET /professor/presenca/gerar/{id}` | `auth:professores` | Gera QR Code da aula |
| `GET /presenca/confirmar/{codigo}` | `auth:alunos` | Confirma presença via QR |
| `GET /dashboard/master/cadastrar` | `auth:masters` | Cadastro direto de usuários |

# 📄 Documentação — Smart Attendance

> Documentos técnicos e referências do projeto.

---

## 📥 Documentos Disponíveis

| Documento | Descrição | Link |
|---|---|---|
| 📋 Relatório de Segurança | Camadas de proteção, AES-256, headers HTTP e ameaças mitigadas | [Baixar .docx](https://github.com/AtilaAlvesRodrigues/smart-attendance/raw/PHP/docs/Relatorio_Seguranca_SmartAttendance.docx) |
| 🔐 Wiki — Segurança | 12 camadas de proteção detalhadas | [Wiki · Segurança](Seguranca) |
| 📁 Wiki — Estrutura | Organização de pastas e arquivos | [Wiki · Estrutura](Estrutura) |
| 🗄️ Wiki — Banco de Dados | Diagrama ERD e tabelas | [Wiki · Banco de Dados](Banco-de-Dados) |
| ⚙️ Wiki — Instalação | Passo a passo local | [Wiki · Instalação](Instalacao) |

---

## 📂 Pasta `docs/` no Repositório

```
smart-attendance/
└── docs/
    └── Relatorio_Seguranca_SmartAttendance.docx
```

🔗 [Acessar pasta docs/ no GitHub](https://github.com/AtilaAlvesRodrigues/smart-attendance/tree/PHP/docs)

---

## 📌 Notas Técnicas Importantes

| Tema | Detalhe |
|---|---|
| Banco de dados | **PostgreSQL 17+** (não MySQL) |
| Framework PHP | **Laravel 12** com PHP 8.2+ |
| Frontend | **Blade + TailwindCSS** (sem Livewire ou React) |
| QR Code TTL | **2 horas** no cache do servidor |
| Eventos/Palestras | Check-ins no **cache** (não em tabela) — perdidos se o servidor reiniciar antes do encerramento |
| Primeiro acesso | Apenas **token de ativação** por e-mail — nunca senha em texto plano |
| Perfil admin | No código: **Master** (`UsuarioMaster`) |

---

## ➕ Documentos Futuros Planejados

| Documento | Status |
|---|---|
| 📐 Diagrama de Arquitetura (C4) | 📋 Pendente |
| 🧪 Relatório de Testes Automatizados | 📋 Pendente |
| 🚀 Manual de Deploy em Produção | 📋 Pendente |
| 📱 Guia de Uso para Alunos e Professores | 📋 Pendente |

---

*Para contribuir, abra uma [issue](https://github.com/AtilaAlvesRodrigues/smart-attendance/issues) ou envie um Pull Request.*

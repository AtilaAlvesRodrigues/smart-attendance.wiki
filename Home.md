# 📋 Smart Attendance
> Sistema web de controle de presença inteligente — rápido, preciso e seguro.
> Desenvolvido como **Projeto Integrador** com PHP/Laravel.

---

## 🗺️ Navegação

| Página | Descrição |
|---|---|
| [🏠 Home](Home) | Visão geral do projeto |
| [⚙️ Instalação](Instalacao) | Como rodar o projeto localmente |
| [🔐 Segurança](Seguranca) | Camadas de proteção implementadas |
| [📁 Estrutura](Estrutura) | Organização de pastas e arquivos |
| [🗄️ Banco de Dados](Banco-de-Dados) | Diagrama e descrição das tabelas |
| [📄 Documentação](Documentacao) | Relatórios e documentos técnicos |

---

## 📌 Sobre o Projeto

O **Smart Attendance** substitui listas de chamada manuais por um processo digital ágil e seguro. Professores geram um **QR Code dinâmico** em sala; alunos escaneiam com o celular e a presença é registrada automaticamente em menos de 3 segundos.

**Stack:** PHP 8.2+ · Laravel 12 · PostgreSQL 17 · Blade · TailwindCSS

---

## 👤 Equipe

| Aluno | Função |
|---|---|
| **João Vitor Leonardi Nascimento** | Product Owner |
| **Atila Alves Rodrigues** | Scrum Master · Dev (Front/Back) |
| **Alex Hirth Bastos** | QA — Equipe de Testes |
| **Matheus de Sousa Evangelista** | QA — Equipe de Testes |
| **Pedro Cavalcanti** | Analista de Negócios |

---

## 👤 Tipos de Usuário

| Perfil | Guard | Acesso |
|---|---|---|
| 🎓 **Aluno** | `auth:alunos` | Visualiza presenças, frequência e notas por matéria |
| 👨‍🏫 **Professor** | `auth:professores` | Gera QR Code, monitora chamadas, lança notas e gerencia eventos |
| 🛠️ **Master** | `auth:masters` | Painel administrativo completo — cadastra usuários e matérias, aprova solicitações |

---

## 🔐 Segurança (resumo)

- 🔒 Criptografia **AES-256** nos campos PII (e-mail, CPF, RA, remember_token)
- 🔍 **Blind Index SHA-256** para buscas seguras em campos cifrados
- 👥 Autenticação **Multi-Guard** isolada por perfil (alunos / professores / masters)
- 🚦 **Rate Limiting** contra força bruta em login e recuperação de senha
- 🤖 **Honeypot** anti-bot no check-in público de eventos
- 🛡️ **Security Headers HTTP** em todas as respostas (CSP, X-Frame-Options, Permissions-Policy)
- 🔑 **CSRF** em todos os formulários e requisições AJAX
- 🗑️ **Soft Deletes** — dados nunca são apagados fisicamente (audit trail / LGPD)

→ Veja o [relatório completo de segurança](Seguranca)

---

## 📊 Status do Projeto

| Módulo | Status |
|---|---|
| Autenticação Multi-Guard | ✅ Concluído |
| Controle de Presença (QR Code) | ✅ Concluído |
| Gerenciamento de Notas | ✅ Concluído |
| Painel Master | ✅ Concluído |
| Cadastro Direto pelo Master | ✅ Concluído |
| Solicitação de Acesso (fluxo público) | ✅ Concluído |
| E-mail de Primeiro Acesso | ✅ Concluído |
| Eventos / Palestras com Check-in Público | ✅ Concluído |
| Testes Automatizados | 📋 Pendente |
| Deploy em Produção | 📋 Pendente |

---

*Última atualização: Abril 2026*

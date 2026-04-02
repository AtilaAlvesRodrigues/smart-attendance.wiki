# ⚙️ Instalação — Smart Attendance

## Pré-requisitos

| Ferramenta | Versão mínima |
|---|---|
| PHP | 8.2+ |
| Composer | 2.x |
| PostgreSQL | 17+ |
| Node.js | 18+ |
| Git | qualquer |

---

## Passo a Passo

### 1. Clonar o repositório e entrar no branch PHP
```bash
git clone https://github.com/AtilaAlvesRodrigues/smart-attendance.git
cd smart-attendance
git checkout PHP
```

### 2. Instalar dependências PHP e JS
```bash
composer install
npm install && npm run build
```

### 3. Configurar o ambiente
```bash
cp .env.example .env
php artisan key:generate
```

### 4. Configurar o banco de dados (PostgreSQL)
Edite o `.env` com suas credenciais:
```env
DB_CONNECTION=pgsql
DB_HOST=127.0.0.1
DB_PORT=5432
DB_DATABASE=smart_attendance
DB_USERNAME=postgres
DB_PASSWORD=sua_senha_aqui
```

### 5. Configurar e-mail SMTP (Gmail)
```env
MAIL_MAILER=smtp
MAIL_HOST=smtp.gmail.com
MAIL_PORT=587
MAIL_ENCRYPTION=tls
MAIL_USERNAME=seu@gmail.com
MAIL_PASSWORD=xxxx xxxx xxxx xxxx
MAIL_FROM_ADDRESS="seu@gmail.com"
MAIL_FROM_NAME="Smart Attendance"
```

> **Como obter App Password:** acesse [myaccount.google.com/apppasswords](https://myaccount.google.com/apppasswords), ative a verificação em 2 etapas e crie uma senha para "Smart Attendance".

### 6. Rodar migrações e popular o banco
```bash
php artisan migrate --seed
```

> Os seeders usam `firstOrCreate` — rodar múltiplas vezes não duplica dados.

### 7. Iniciar o servidor
```bash
php artisan serve
```

Acesse: `http://localhost:8000`

---

## 💾 Usuários de Teste (criados pelos Seeders)

| Perfil | E-mail | Senha |
|---|---|---|
| **Master (Admin)** | `master@admin.com` | `senha123` |
| **Professor** | `professor@teste.com` | `senha123` |
| **Aluno** | `aluno.teste@site.com` | `senha123` |

---

## 📱 Teste pelo Celular (QR Code)

### Opção 1 — Rede Local (mesma WiFi)
```bash
ipconfig   # Windows — anote o "IPv4 Address"

php artisan serve --host=0.0.0.0 --port=8000

# Acesse pelo IP (não por localhost)
http://123.456.x.x:8000
```

> O professor deve acessar pelo IP para que a URL gerada no QR seja acessível pelos alunos.

### Opção 2 — Cloudflare Tunnel (redes diferentes / 4G)
```bash
cloudflared tunnel --url http://localhost:8000
# Copie a URL pública e atualize o .env:
APP_URL=https://xyz-example.trycloudflare.com
php artisan config:clear
```

---

## 🔄 Fluxo de Teste Completo

### Presença em Disciplina (QR Code)
```
1. Login como Professor  →  /login/professor
2. Sidebar → Presença    →  selecionar matéria → Gerar QR
3. Celular do aluno escaneia o QR Code
4. Aluno faz login (ou usa token de primeiro acesso)
5. Presença registrada   →  aparece na lista em tempo real
```

### Evento / Palestra (Check-in Público)
```
1. Login como Professor  →  Sidebar → Eventos → Gestão de Palestra
2. QR Code e link são exibidos automaticamente
3. Participante acessa o link, informa nome e e-mail
4. Lista atualiza no painel a cada 30 segundos
5. Professor clica "Encerrar Palestra" para fechar o acesso
```

### Primeiro Acesso (novo usuário)
```
1. Master cadastra usuário em /dashboard/master/cadastrar
2. Sistema envia e-mail com link de ativação
3. Usuário clica no link e define sua senha em /criar-senha
4. Login liberado normalmente
```

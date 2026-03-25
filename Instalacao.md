# ⚙️ Instalação — Smart Attendance

## Pré-requisitos

| Ferramenta | Versão mínima |
|---|---|
| PHP | 8.1+ |
| Composer | 2.x |
| MySQL | 8.0+ |
| Node.js | 18+ |
| Git | qualquer |

---

## Passo a Passo

### 1. Clonar o repositório
```bash
git clone https://github.com/AtilaAlvesRodrigues/smart-attendance.git
cd smart-attendance
git checkout PHP
```

### 2. Instalar dependências PHP
```bash
composer update 
```

```bash
composer install
```

### 3. Instalar dependências JS
```bash
npm install && npm run build
```

### 4. Configurar o ambiente
```bash
cp .env.example .env
php artisan key:generate
```

### 5. Configurar o banco de dados
Edite o `.env` com suas credenciais:
```env
DB_DATABASE=smart_attendance
DB_USERNAME=root
DB_PASSWORD=sua_senha
```

### 6. Rodar as migrations
```bash
php artisan migrate
```

### 7. Iniciar o servidor
```bash
php artisan serve
```

Acesse: `http://localhost:8000`

---

## Credenciais padrão

| Perfil | Acesso |
|---|---|
| Master | Criado via seeder ou painel |
| Professor | Cadastrado pelo Master |
| Aluno | Cadastrado pelo Master |
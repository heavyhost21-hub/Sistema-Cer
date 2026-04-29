# 🏥 Sistema CER - Centro Especializado em Reabilitação

Plataforma completa para gestão de pacientes, profissionais, agendamentos e fila de espera.

**Stack:**
- Backend: Node.js + Express + Sequelize + MySQL + JWT
- Frontend: Next.js + React + Tailwind + React Query + Zod

---

## 🚀 Quick Start

### 1. **Banco de Dados** (MySQL)
```sql
CREATE DATABASE sistemaCer;
```

### 2. **Backend** (Terminal 1)
```powershell
cd c:\Users\usuario\Desktop\sistemaCer

# Instalar dependências
npm install

# Criar admin padrão
npm run seed
# CPF: 00000000000 | Senha: admin123

# Rodar server
npm run dev
# → http://localhost:5000
```

### 3. **Frontend** (Terminal 2)
```powershell
cd c:\Users\usuario\Desktop\sistemaCer\frontend

# Instalar dependências
npm install

# Rodar dev server
npm run dev
# → http://localhost:3000
```

### 4. **Acessar**
- URL: `http://localhost:3000/login`
- CPF: `00000000000`
- Senha: `admin123`

---

## 📁 Estrutura

```
sistemaCer/
│
├── src/                        # Backend
│   ├── config/database.js      # Sequelize
│   ├── models/index.js         # Paciente, Profissional, Agenda, FilaEspera
│   ├── controllers/            # Lógica de requisição
│   ├── services/               # Regras de negócio
│   ├── routes/                 # Rotas públicas e privadas
│   ├── middlewares/            # Auth JWT
│   ├── app.js                  # Express app
│   └── server.js               # Inicialização
│
├── frontend/                   # Frontend
│   ├── src/
│   │   ├── pages/              # Rotas Next.js (login, dashboard, pacientes, etc)
│   │   ├── components/         # Button, Input, Card, Table, Skeleton
│   │   ├── hooks/              # React Query (usePacientes, useAgenda, etc)
│   │   ├── api/                # Serviços Axios
│   │   ├── contexts/           # AuthContext
│   │   └── styles/             # CSS global
│   ├── .env.local              # Config frontend
│   └── package.json
│
├── .env                        # Config backend
├── package.json                # Backend dependencies
├── SETUP.md                    # Guia completo de configuração
└── test-setup.ps1             # Script de validação
```

---

## 🔑 Rotas da API

### Públicas
- `POST /public/login` — Autenticação

### Privadas (requer JWT)

**Pacientes**
- `GET /pacientes` — Listar todos
- `GET /pacientes/tipo/:tipo` — Filtrar por tipo (fisico/intelectual)
- `GET /pacientes/search?nome=...` — Buscar por nome
- `POST /pacientes` — Criar
- `PUT /pacientes/:id` — Editar
- `DELETE /pacientes/:id` — Deletar

**Profissionais**
- `GET /profissionais` — Listar
- `GET /profissionais/filter?especialidade=...` — Filtrar

**Agenda**
- `POST /agenda` — Criar agendamento
- `GET /agenda/daily?profissionalId=...&data=YYYY-MM-DD` — Agenda diária
- `GET /agenda/weekly?profissionalId=...&start=...&end=...` — Agenda semanal

**Fila de Espera**
- `POST /fila` — Adicionar à fila
- `GET /fila?profissionalId=...` — Listar fila
- `DELETE /fila/:id` — Remover da fila

---

## 🧪 Validar Instalação

```powershell
# Na raiz do projeto
.\test-setup.ps1
```

---

## 📚 Documentação Completa

Ver `SETUP.md` para:
- ✅ Configuração passo a passo
- ✅ Exemplos de requisições (cURL / PowerShell)
- ✅ Troubleshooting
- ✅ Próximos passos

---

## ✨ Recursos

✅ Autenticação JWT com persistência de token  
✅ CRUD completo para Pacientes, Profissionais  
✅ Sistema de Agenda com validação de conflitos  
✅ Fila de espera com priorização  
✅ Interface moderna em Tailwind  
✅ Validação de formulários com Zod  
✅ Cache e sincronização com React Query  
✅ Componentes reutilizáveis  

---

## 🔧 Variáveis de Ambiente

**.env (Backend)**
```
DB_HOST=localhost
DB_NAME=sistemaCer
DB_USER=root
DB_PASS=
JWT_SECRET=SEGREDO_SUPER_SEGURO_MUDAR_EM_PRODUCAO
PORT=5000
```

**frontend/.env.local**
```
NEXT_PUBLIC_API_URL=http://localhost:5000
```

---

## 📞 Suporte

Consulte `SETUP.md` para mais detalhes e troubleshooting.

---

**Desenvolvido para CER - Centro Especializado em Reabilitação** 🏥
# Sistema-Cer

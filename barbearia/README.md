# Sistema de Agendamento — Barbearia

Projeto full stack: cliente escolhe serviço, data e horário disponível; barbeiro
gerencia a agenda em um painel próprio.

## Stack

- **Front-end:** React + TypeScript + Vite + Tailwind CSS, React Router, Axios
- **Back-end:** Node.js + Express + TypeScript, Prisma ORM, PostgreSQL, JWT

## Estrutura

```
barbearia/
├── backend/     # API REST
└── frontend/    # Aplicação React
```

## Como rodar

### 1. Banco de dados (Neon — grátis, sem instalar nada)

1. Crie uma conta em [neon.com](https://neon.com) (dá pra entrar com GitHub ou Google)
2. Ao criar o projeto, escolha um nome (ex: `barbearia`) e a região mais próxima de você
3. Na página do projeto, clique em **Connect** / **Connection string** e copie a
   URL que aparece — algo como:
   ```
   postgresql://usuario:senha@ep-xxxxx.sa-east-1.aws.neon.tech/neondb?sslmode=require
   ```
4. Cole essa URL como `DATABASE_URL` no `.env` do back-end (próximo passo)

Pronto — não precisa instalar Postgres nem Docker na sua máquina.

*(Se preferir, Supabase e Railway também têm plano gratuito com o mesmo fluxo:
criar projeto → copiar a connection string → colar no `.env`.)*

### 2. Back-end

```bash
cd backend
cp .env.example .env
# edite o .env com a DATABASE_URL do seu banco e um JWT_SECRET próprio
npm install
npm run prisma:migrate   # cria as tabelas
npm run seed              # cria serviços de exemplo e horário de funcionamento
npm run dev                # inicia em http://localhost:3333
```

### 3. Front-end

Em outro terminal:

```bash
cd frontend
cp .env.example .env
npm install
npm run dev   # inicia em http://localhost:5173
```

## Fluxo do sistema

- **Cliente:** cria conta → escolhe serviço → escolhe data → vê horários livres
  (já descontando agendamentos existentes e bloqueios) → confirma → acompanha em
  "Meus horários" (pode cancelar).
- **Barbeiro:** acessa `/admin` e `/admin/configuracoes` direto pelo link — **sem
  login**, só quem tem o endereço acessa. Lá dá pra ver quem marcou horário em
  cada dia, marcar atendimentos como concluído/cancelado/"não compareceu", e
  cadastrar serviços e horário de funcionamento.

> ⚠️ Como o painel não exige login, o link não fica visível em nenhum menu — só
> quem souber o endereço (`/admin`) acessa. Pra mais segurança no futuro, dá pra
> trocar por uma senha simples fixa ou por login de verdade.

## Próximos passos sugeridos

- Notificação por WhatsApp/e-mail na confirmação e um lembrete X horas antes
- Deploy: back-end em Railway/Render, banco em Neon/Supabase, front-end na Vercel

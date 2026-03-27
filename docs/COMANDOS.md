# Comandos de Desenvolvimento

## Pré-requisitos

- Node.js 18+ 
- npm, yarn ou pnpm
- Conta no Supabase
- Conta no Stripe (sandbox)
- Conta na Vercel (deploy)

## Instalação

```bash
# Clonar repositório
git clone <repo-url>
cd age-balance

# Instalar dependências
npm install
```

## Desenvolvimento Local

```bash
# Rodar servidor de desenvolvimento
npm run dev

# Acessar aplicação
# http://localhost:3000
```

## Build e Produção

```bash
# Build de produção
npm run build

# Rodar em produção (local)
npm run start

# Lint
npm run lint
```

## Stripe (Testes Locais)

```bash
# Iniciar webhook local (Stripe CLI)
stripe listen --forward-to localhost:3000/api/stripe/webhook

# Disparar evento de teste
stripe trigger checkout.session.completed
```

## Supabase

### Criar Projeto

1. Acesse [Supabase Dashboard](https://supabase.com/dashboard)
2. **New Project**
3. Preencha dados do projeto
4. Aguarde provisionamento

### Configurar Auth

1. Vá em **Authentication** → **Providers**
2. Habilite **Email/Password**
3. (Opcional) Habilite **Google OAuth**
   - Configure no Google Cloud Console
   - Copie Client ID e Secret

### Rodar Schema

1. Vá em **SQL Editor**
2. Cole o schema (ver [MODELO_DADOS.md](./MODELO_DADOS.md))
3. Execute

### Obter Chaves

1. Vá em **Settings** → **API**
2. Copie:
   - Project URL → `NEXT_PUBLIC_SUPABASE_URL`
   - Anon Public Key → `NEXT_PUBLIC_SUPABASE_ANON_KEY`
   - Service Role Key → `SUPABASE_SERVICE_ROLE_KEY`

## Deploy (Vercel)

### Primeiro Deploy

```bash
# Instale a Vercel CLI
npm install -g vercel

# Login
vercel login

# Deploy
vercel --prod
```

### Configurar Variáveis

1. Acesse projeto na Vercel
2. **Settings** → **Environment Variables**
3. Adicione todas as variáveis de `.env.local`
4. **Deploy** para aplicar

### Configurar Domínio

1. **Settings** → **Domains**
2. Adicione seu domínio (ex: `carteiracerta.com.br`)
3. Configure DNS conforme instruções da Vercel

### Atualizar Redirects

**Stripe Dashboard:**
1. Vá em **Developers** → **Webhooks**
2. Atualize endpoint para `https://seu-domínio.com/api/stripe/webhook`

**Supabase Auth:**
1. Vá em **Authentication** → **URL Configuration**
2. Adicione URLs de redirect:
   - `https://seu-domínio.com/auth/callback`
   - `https://seu-domínio.com/app/home`

## Scripts Disponíveis

| Comando | Descrição |
|---------|-----------|
| `npm run dev` | Servidor de desenvolvimento |
| `npm run build` | Build de produção |
| `npm run start` | Servidor de produção |
| `npm run lint` | Lint do código |

## Estrutura de Comandos Git

```bash
# Ver status
git status

# Adicionar mudanças
git add .

# Commit
git commit -m "Descrição das mudanças"

# Push
git push origin main
```

## Troubleshooting

### Erro: Variáveis de ambiente não encontradas

```bash
# Verifique se .env.local existe
ls -la .env.local

# Verifique conteúdo
cat .env.local
```

### Erro: Webhook do Stripe não funciona

```bash
# Verifique se Stripe CLI está rodando
# Verifique se STRIPE_WEBHOOK_SECRET está atualizado
# Teste com stripe trigger checkout.session.completed
```

### Erro: Auth do Supabase falha

```bash
# Verifique se URLs de redirect estão configuradas
# Verifique se chaves estão corretas
# Verifique se RLS está habilitado nas tabelas
```

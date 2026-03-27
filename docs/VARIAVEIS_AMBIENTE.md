# Variáveis de Ambiente

## Visão Geral

O projeto utiliza variáveis de ambiente para configurar serviços externos. Todas as variáveis devem estar no arquivo `.env.local` na raiz do projeto.

## Arquivos

| Arquivo | Descrição |
|---------|-----------|
| `.env.local` | Variáveis locais (não versionado) |
| `.env.example` | Template para documentação (versionado) |

## Variáveis Necessárias

### Supabase

```bash
# URL do projeto Supabase
NEXT_PUBLIC_SUPABASE_URL=https://xxxxx.supabase.co

# Chave anônima (uso no browser)
NEXT_PUBLIC_SUPABASE_ANON_KEY=eyJhbGc...

# Chave de serviço (uso no server)
SUPABASE_SERVICE_ROLE_KEY=eyJhbGc...
```

**Onde obter:**
1. Acesse [Supabase Dashboard](https://supabase.com/dashboard)
2. Selecione seu projeto
3. Vá em **Settings** → **API**
4. Copie as chaves

### Stripe

```bash
# Chave pública (frontend)
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=pk_test_...

# Chave secreta (backend)
STRIPE_SECRET_KEY=sk_test_...

# Segredo do webhook (testes locais)
STRIPE_WEBHOOK_SECRET=whsec_...

# Price ID do plano mensal
STRIPE_MONTHLY_PRICE_ID=price_...

# Price ID do plano vitalício
STRIPE_LIFETIME_PRICE_ID=price_...
```

**Onde obter:**
1. Acesse [Stripe Dashboard](https://dashboard.stripe.com/)
2. Vá em **Developers** → **API keys**
3. Para webhooks: **Developers** → **Webhooks** → Adicionar endpoint

### PostHog (Analytics)

```bash
# Chave do projeto PostHog
NEXT_PUBLIC_POSTHOG_KEY=phc_...
```

**Onde obter:**
1. Acesse [PostHog](https://posthog.com/)
2. Vá em **Project settings** → **API Key**

### Resend (Email)

```bash
# API key do Resend
RESEND_API_KEY=re_...
```

**Onde obter:**
1. Acesse [Resend](https://resend.com/)
2. Vá em **API Keys**
3. Crie uma nova chave

### URL da Aplicação

```bash
# URL pública da aplicação (produção)
NEXT_PUBLIC_APP_URL=https://carteiracerta.com.br
```

## Template `.env.example`

```bash
# Supabase
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
SUPABASE_SERVICE_ROLE_KEY=

# Stripe
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=
STRIPE_SECRET_KEY=
STRIPE_WEBHOOK_SECRET=
STRIPE_MONTHLY_PRICE_ID=
STRIPE_LIFETIME_PRICE_ID=

# PostHog
NEXT_PUBLIC_POSTHOG_KEY=

# Resend
RESEND_API_KEY=

# App
NEXT_PUBLIC_APP_URL=http://localhost:3000
```

## Configuração por Ambiente

### Desenvolvimento Local

```bash
# .env.local
NEXT_PUBLIC_SUPABASE_URL=https://seu-projeto.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=...
SUPABASE_SERVICE_ROLE_KEY=...

NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=pk_test_...
STRIPE_SECRET_KEY=sk_test_...
STRIPE_WEBHOOK_SECRET=whsec_...

NEXT_PUBLIC_APP_URL=http://localhost:3000
```

### Produção (Vercel)

Configure as variáveis no dashboard da Vercel:

1. Acesse seu projeto na Vercel
2. Vá em **Settings** → **Environment Variables**
3. Adicione todas as variáveis
4. Faça redeploy para aplicar

**Importante:**
- Atualize `NEXT_PUBLIC_APP_URL` para o domínio de produção
- Atualize URLs de redirect no Stripe Dashboard
- Atualize URLs de redirect no Supabase Auth
- Configure webhook do Stripe para o endpoint de produção

## Stripe Webhook Local

Para testar webhooks localmente, use o Stripe CLI:

```bash
# Instale o Stripe CLI
# https://stripe.com/docs/stripe-cli

# Login
stripe login

# Forward para localhost
stripe listen --forward-to localhost:3000/api/stripe/webhook
```

O comando retornará um `STRIPE_WEBHOOK_SECRET` temporário. Atualize no `.env.local`.

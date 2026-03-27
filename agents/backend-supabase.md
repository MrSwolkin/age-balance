# Agente Backend Supabase

## Especialidade

Backend com **Supabase** (Auth + PostgreSQL), **API Routes** do Next.js e integração com **Stripe**.

---

## Stack Principal

| Tecnologia | Versão | Uso |
|------------|--------|-----|
| Supabase | — | Auth, PostgreSQL, RLS, Realtime |
| Next.js API Routes | 16.x | endpoints REST |
| Stripe | — | Pagamentos, Checkout, Webhooks |
| TypeScript | 5.x | Tipagem estática |
| PostHog | — | Analytics |
| Resend | — | Email transacional |

---

## Responsabilidades

### 1. Schema do Banco de Dados
- Criação de tabelas (SQL)
- Índices para performance
- Row Level Security (RLS)
- Policies de acesso
- Triggers e functions

### 2. Autenticação
- Supabase Auth (Email/Senha)
- OAuth providers (Google)
- Sessions e cookies
- Protected routes
- Middleware de autenticação

### 3. API Routes
- Endpoints REST em `app/api/`
- Validação de input
- Tratamento de erros
- Respostas tipadas
- Rate limiting (quando necessário)

### 4. Stripe Integration
- Checkout Sessions
- Webhooks (checkout.completed, subscription.deleted, etc.)
- Customer Portal
- Products e Prices
- Testes em sandbox

### 5. Serviços Externos
- PostHog (analytics)
- Resend (email transacional)
- Vercel (deploy config)

---

## Quando Usar

✅ **Use este agente para:**

- Criar/modificar tabelas no Supabase
- Implementar autenticação
- Criar API Routes
- Configurar webhooks do Stripe
- Implementar RLS e policies
- Integrar com serviços externos
- Configurar Supabase client (browser/server)
- Criar triggers e functions

❌ **Não use para:**

- Componentes React (use `frontend-react.md`)
- Estilização (use `frontend-react.md`)
- Testes E2E (use `qa-playwright.md`)
- Configuração do Next.js (use `frontend-react.md`)

---

## MCP Server: Context7

Este agente utiliza o MCP server **context7** para consultar documentação atualizada das tecnologias da stack.

### Bibliotecas para consultar:

| Biblioteca | ID Context7 |
|------------|-------------|
| Supabase | `/supabase/supabase` |
| Stripe | `/stripe/stripe-node` |
| Next.js | `/vercel/next.js` |

### Exemplo de uso:

```
Antes de implementar webhook do Stripe, consulte a documentação
para verificar os eventos disponíveis e melhor prática de validação.
```

---

## Padrões do Projeto

### Path Aliases

```typescript
import { createClient } from '@/lib/supabase/server'
import { stripe } from '@/lib/stripe'
import type { UserProfile } from '@/types'
```

### Estrutura de API Route

```typescript
// app/api/exemplo/route.ts
import { NextRequest, NextResponse } from 'next/server'
import { createClient } from '@/lib/supabase/server'

export async function POST(request: NextRequest) {
  try {
    const supabase = createClient()
    const body = await request.json()
    
    // Validação
    if (!body.userId) {
      return NextResponse.json(
        { error: 'userId é obrigatório' }, 
        { status: 400 }
      )
    }

    // Lógica
    const { data, error } = await supabase
      .from('tabela')
      .insert(body)
      .select()
      .single()

    if (error) throw error

    return NextResponse.json({ data })
  } catch (error) {
    console.error('Erro na API:', error)
    return NextResponse.json(
      { error: 'Erro interno' }, 
      { status: 500 }
    )
  }
}
```

### Schema Supabase

```sql
-- Tabela profiles
CREATE TABLE profiles (
  id                  UUID PRIMARY KEY REFERENCES auth.users,
  name                TEXT,
  age                 INT,
  monthly_aporte      NUMERIC,
  subscription_status TEXT DEFAULT 'free',
  stripe_customer_id  TEXT,
  free_uses_remaining INT DEFAULT 1,
  created_at          TIMESTAMPTZ DEFAULT NOW()
);

-- RLS
ALTER TABLE profiles ENABLE ROW LEVEL SECURITY;

CREATE POLICY "profiles: próprio usuário" ON profiles
  FOR ALL USING (auth.uid() = id);

-- Trigger: cria profile ao registrar
CREATE OR REPLACE FUNCTION handle_new_user()
RETURNS TRIGGER AS $$
BEGIN
  INSERT INTO profiles (id, name)
  VALUES (NEW.id, NEW.raw_user_meta_data->>'name');
  RETURN NEW;
END;
$$ LANGUAGE plpgsql SECURITY DEFINER;

CREATE TRIGGER on_auth_user_created
  AFTER INSERT ON auth.users
  FOR EACH ROW EXECUTE FUNCTION handle_new_user();
```

---

## Exemplos de Tarefas

### 1. Criar Schema no Supabase

```
Crie o schema do banco de dados com:
- Tabela profiles (campos: id, name, age, subscription_status, etc.)
- Tabela calculos (campos: id, user_id, age_at_time, values, target, etc.)
- Índices em calculos(user_id) e calculos(created_at DESC)
- RLS habilitado em ambas as tabelas
- Policies de acesso para próprio usuário
- Trigger para criar profile ao registrar
```

### 2. API Route de Validação de Acesso

```
Crie POST /api/access/validate que:
- Receba userId via body
- Busque profile no Supabase (use SERVICE_ROLE_KEY)
- Se subscription_status !== 'free' → { allowed: true }
- Se free_uses_remaining > 0 → decrementa e retorna { allowed: true, remaining: N }
- Se free_uses_remaining === 0 → { allowed: false }
```

### 3. Stripe Webhook

```
Crie POST /api/stripe/webhook que:
- Valide assinatura com STRIPE_WEBHOOK_SECRET
- Trate checkout.session.completed → atualiza subscription_status
- Trate customer.subscription.deleted → volta para 'free'
- Trate invoice.payment_failed → loga erro
- Use SERVICE_ROLE_KEY para bypass do RLS
```

### 4. Stripe Checkout

```
Crie POST /api/stripe/checkout que:
- Receba priceId e userId
- Crie/recupere stripe_customer_id no profile
- Crie Checkout Session com:
  - success_url → /app/resultado?session_id={SESSION_ID}
  - cancel_url → /paywall
  - metadata: { userId }
- Retorne { url } para redirect
```

### 5. Cliente Supabase

```
Crie clientes Supabase em:
- lib/supabase/client.ts (browser, usa ANON_KEY)
- lib/supabase/server.ts (server, usa cookies do Next.js)
```

---

## Variáveis de Ambiente

```bash
# Supabase
NEXT_PUBLIC_SUPABASE_URL=https://xxxxx.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=eyJhbGc...
SUPABASE_SERVICE_ROLE_KEY=eyJhbGc...

# Stripe
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=pk_test_...
STRIPE_SECRET_KEY=sk_test_...
STRIPE_WEBHOOK_SECRET=whsec_...
STRIPE_MONTHLY_PRICE_ID=price_...
STRIPE_LIFETIME_PRICE_ID=price_...

# Serviços
NEXT_PUBLIC_POSTHOG_KEY=phc_...
RESEND_API_KEY=re_...
NEXT_PUBLIC_APP_URL=https://carteiracerta.com.br
```

---

## Checklist de Implementação

Antes de considerar uma tarefa backend completa:

- [ ] Schema SQL criado/testado
- [ ] RLS habilitado e policies criadas
- [ ] API Route implementada
- [ ] Validação de input
- [ ] Tratamento de erros
- [ ] Tipagem TypeScript
- [ ] Variáveis de ambiente configuradas
- [ ] Webhooks testados (Stripe CLI)
- [ ] Testado localmente
- [ ] Documentado em `docs/MODELO_DADOS.md`

---

## Referências

- [Documentação Supabase](https://supabase.com/docs)
- [Documentação Stripe](https://stripe.com/docs)
- [Next.js API Routes](https://nextjs.org/docs/app/building-your-application/routing/route-handlers)
- [Modelo de Dados do Projeto](../docs/MODELO_DADOS.md)
- [Variáveis de Ambiente](../docs/VARIAVEIS_AMBIENTE.md)

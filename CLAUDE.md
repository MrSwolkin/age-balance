# CarteiraCerta — CLAUDE.md
> Stack: Next.js 14 · Supabase · Stripe · Vercel  
> Última atualização: Web App MVP

---

## Visão do Produto
Web App responsivo (mobile-first) que calcula o balanceamento ideal de carteira de investimentos com base na idade do usuário. Modelo freemium: 1 uso gratuito, demais usos pagos via assinatura mensal ou compra única vitalícia. Distribuído via link — sem App Store, sem fricção de download.

---

## Stack Técnica

| Camada | Tecnologia | Motivo |
|--------|-----------|--------|
| Framework | Next.js 14 (App Router) | SSR, SEO, file-based routing |
| Linguagem | TypeScript | Segurança de tipos |
| Estilo | Tailwind CSS + CSS Variables | Utilitário + tema centralizado |
| Animações | Framer Motion | Micro-interações, transições |
| Estado global | Zustand | Leve, sem boilerplate |
| Auth + DB | Supabase | Auth, PostgreSQL, Edge Functions |
| Pagamentos | Stripe | Checkout, Webhooks, Portal do cliente |
| Deploy | Vercel | CI/CD automático via GitHub |
| PDF/Share | jsPDF + html2canvas | Geração de imagem/PDF client-side |
| Analytics | PostHog | Funil de conversão, eventos |
| Email | Resend | Transacional (boas-vindas, recibo) |

---

## Identidade Visual

- **Nome:** Carteira Certa
- **Tagline:** "Sua carteira, na idade certa."
- **Fonte display:** DM Serif Display (títulos, números grandes)
- **Fonte UI:** DM Sans (labels, botões, body)
- **Tema:** Dark only (v1)

### Tokens de cor (CSS Variables em `globals.css`)

```css
--bg:          #07070f;   /* background principal */
--surface:     #0f0f1e;   /* cards, inputs */
--border:      #1e1e2e;   /* bordas */
--text-1:      #e0e0f0;   /* texto principal */
--text-2:      #6a6a8a;   /* texto secundário */
--primary:     #6366f1;   /* accent padrão */
--success:     #34d399;
--warning:     #fb923c;
--danger:      #f87171;
```

### Cores dinâmicas por perfil de risco

```ts
// lib/theme.ts
export const profileColor = (age: number): string => {
  if (age < 30) return '#f87171' // Arrojado
  if (age < 40) return '#fb923c' // Moderado-Arrojado
  if (age < 50) return '#facc15' // Moderado
  if (age < 60) return '#38bdf8' // Conservador
  return '#a78bfa'               // Ultraconservador
}
```

---

## Estrutura de Arquivos

```
carteira-certa/
├── app/                          # Next.js App Router
│   ├── layout.tsx                # Root layout — fontes, providers, metadata
│   ├── page.tsx                  # Landing page (SEO)
│   ├── onboarding/
│   │   └── page.tsx              # Onboarding 3 slides (client component)
│   ├── (auth)/
│   │   ├── login/page.tsx
│   │   └── register/page.tsx
│   ├── (app)/
│   │   ├── layout.tsx            # Layout autenticado — verifica sessão
│   │   ├── home/page.tsx         # Input de dados
│   │   ├── resultado/page.tsx    # Diagnóstico + simulação
│   │   └── historico/
│   │       ├── page.tsx          # Lista de cálculos
│   │       └── [id]/page.tsx     # Detalhe de um cálculo
│   ├── paywall/page.tsx          # Página de upgrade
│   └── api/
│       ├── stripe/
│       │   ├── checkout/route.ts     # Cria sessão Stripe Checkout
│       │   ├── webhook/route.ts      # Webhook Stripe → atualiza Supabase
│       │   └── portal/route.ts       # Portal do cliente Stripe
│       └── access/
│           └── validate/route.ts     # Valida e decrementa uso gratuito
│
├── components/
│   ├── ui/
│   │   ├── Button.tsx
│   │   ├── Input.tsx
│   │   ├── Badge.tsx
│   │   ├── Card.tsx
│   │   └── Modal.tsx
│   ├── Donut.tsx                 # Gráfico donut SVG animado
│   ├── GaugeBar.tsx              # Barra de gap por categoria
│   ├── CategoryInput.tsx         # Input de valor por segmento
│   ├── ResultCard.tsx            # Card compartilhável (captura de tela)
│   ├── PaywallBanner.tsx         # Banner/modal de upgrade
│   └── OnboardingSlide.tsx       # Slide reutilizável
│
├── lib/
│   ├── balancer.ts               # LÓGICA CORE (cálculos, simulação)
│   ├── supabase/
│   │   ├── client.ts             # Cliente browser
│   │   └── server.ts             # Cliente server (cookies)
│   ├── stripe.ts                 # Cliente Stripe + helpers
│   ├── theme.ts                  # Tokens e funções de tema
│   └── utils.ts                  # formatBRL, cn(), etc.
│
├── store/
│   ├── useUserStore.ts           # Perfil, auth, subscription status
│   └── useCalculoStore.ts        # Estado do cálculo atual
│
├── types/
│   └── index.ts                  # Tipos globais
│
├── hooks/
│   ├── useAccess.ts              # Verifica entitlement do usuário
│   └── useCalculo.ts             # Computed values do cálculo
│
└── public/
    └── og-image.png              # Open Graph para compartilhamento
```

---

## Modelo de Dados (Supabase)

```sql
-- Estende auth.users automaticamente via trigger
CREATE TABLE profiles (
  id                  UUID PRIMARY KEY REFERENCES auth.users,
  name                TEXT,
  age                 INT,
  monthly_aporte      NUMERIC,
  subscription_status TEXT DEFAULT 'free', -- 'free' | 'monthly' | 'lifetime'
  stripe_customer_id  TEXT,
  free_uses_remaining INT DEFAULT 1,
  created_at          TIMESTAMPTZ DEFAULT NOW()
);

-- Histórico de cálculos
CREATE TABLE calculos (
  id               UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id          UUID REFERENCES profiles NOT NULL,
  age_at_time      INT,
  total_patrimonio NUMERIC,
  values           JSONB,  -- { rendaFixa, acoes, fiis, alternativos, internacional }
  target           JSONB,
  gaps             JSONB,
  sim_months       INT,
  monthly_aporte   NUMERIC,
  created_at       TIMESTAMPTZ DEFAULT NOW()
);

-- Índices
CREATE INDEX idx_calculos_user_id ON calculos(user_id);
CREATE INDEX idx_calculos_created_at ON calculos(created_at DESC);

-- RLS
ALTER TABLE profiles ENABLE ROW LEVEL SECURITY;
ALTER TABLE calculos ENABLE ROW LEVEL SECURITY;

CREATE POLICY "profiles: próprio usuário" ON profiles
  FOR ALL USING (auth.uid() = id);

CREATE POLICY "calculos: próprio usuário" ON calculos
  FOR ALL USING (auth.uid() = user_id);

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

## Lógica Core (`lib/balancer.ts`)

```ts
export type Allocation = {
  rendaFixa: number
  acoes: number
  fiis: number
  alternativos: number
  internacional: number
}

export type SimMonth = {
  month: number
  values: Allocation
  total: number
  pcts: Allocation
}

// Alocação-meta por faixa etária
export function getTarget(age: number): Allocation

// Rótulo do perfil de risco
export function getProfileLabel(age: number): string

// Converte valores R$ → percentuais
export function calculateCurrentPcts(values: Allocation): Allocation

// Diferença em pp (positivo = falta, negativo = excesso)
export function calculateGaps(current: Allocation, target: Allocation): Allocation

// Simula N meses de aportes — distribui proporcionalmente para fechar gaps
export function simulateAportes(
  values: Allocation,
  target: Allocation,
  monthlyAporte: number,
  months: number
): SimMonth[]
```

---

## Fluxo de Uso

```
Landing Page (SEO)
  ↓ CTA "Calcular grátis"
Onboarding (3 slides — apenas 1x, salvo em cookie)
  ↓ "Começar"
Login / Registro (Supabase Auth)
  ↓
/app/home — inputs (idade, aporte mensal, R$ por categoria)
  ↓ "Ver Diagnóstico"
[API /api/access/validate]
  ├── Permitido → /app/resultado
  │     ↓ Donuts + Gauge bars + Simulação
  │     ↓ "Salvar" → INSERT calculos
  │     ↓ "Compartilhar" → html2canvas → download/share
  │     ↓ "Histórico" → /app/historico
  └── Bloqueado → /paywall
        ├── R$9,90/mês → /api/stripe/checkout → Stripe Checkout
        └── R$29,90 vitalício → /api/stripe/checkout → Stripe Checkout
              ↓ Stripe Webhook → /api/stripe/webhook
              ↓ Atualiza profiles.subscription_status
              ↓ Redireciona para /app/resultado
```

---

## Stripe — Configuração

```ts
// Produtos a criar no Stripe Dashboard
const PRODUCTS = {
  monthly:  { priceId: 'price_xxx', amount: 990,  interval: 'month' },
  lifetime: { priceId: 'price_xxx', amount: 2990, interval: null    },
}

// Webhook events a ouvir em /api/stripe/webhook
const EVENTS = [
  'checkout.session.completed',      // Ativa subscription ou lifetime
  'customer.subscription.deleted',   // Cancela → volta para free
  'invoice.payment_failed',          // Pagamento falhou → notifica
]
```

---

## Regras de Negócio

- `free_uses_remaining` começa em **1** por usuário
- Decrementa ao **visualizar** o resultado (não ao salvar)
- Usuários `monthly` ou `lifetime` nunca passam pelo guard
- Stripe é a source of truth — Supabase espelha via webhook
- Usuário gerencia/cancela pelo Stripe Customer Portal (`/api/stripe/portal`)

---

## Variáveis de Ambiente

```bash
# .env.local
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
SUPABASE_SERVICE_ROLE_KEY=

NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=
STRIPE_SECRET_KEY=
STRIPE_WEBHOOK_SECRET=
STRIPE_MONTHLY_PRICE_ID=
STRIPE_LIFETIME_PRICE_ID=

NEXT_PUBLIC_POSTHOG_KEY=
NEXT_PUBLIC_APP_URL=https://carteiracerta.com.br

RESEND_API_KEY=
```

---

## Comandos de Desenvolvimento

```bash
# Criar projeto
npx create-next-app@latest carteira-certa \
  --typescript --tailwind --app --src-dir=false

cd carteira-certa

# Dependências
npm install @supabase/ssr @supabase/supabase-js
npm install zustand framer-motion
npm install stripe @stripe/stripe-js
npm install jspdf html2canvas
npm install posthog-js
npm install resend

# Fontes (Google Fonts via next/font)
# DM Serif Display + DM Sans — configurar em app/layout.tsx

# Dev
npm run dev

# Stripe webhook local (requer Stripe CLI)
stripe listen --forward-to localhost:3000/api/stripe/webhook

# Deploy
vercel --prod
```

---

## Agentes Claude Code

| Agente | Responsabilidade |
|--------|-----------------|
| `react-native-expo-developer` | Componentes React, páginas Next.js, UI/UX |
| `backend-architect` | Supabase schema, RLS, API routes, Stripe webhooks |
| `monetization-advisor` | Stripe config, paywall UX, pricing |
| `ux-product-designer` | Design system, onboarding, micro-interações |

---

## Critérios de Lançamento (MVP)

- [ ] Landing page com SEO básico e Open Graph
- [ ] Auth funcional (email/senha + Google OAuth)
- [ ] Onboarding 3 slides (cookie para não repetir)
- [ ] Home com todos os inputs funcionando
- [ ] Resultado com donuts + gauge bars + simulação
- [ ] Guard de acesso via API route
- [ ] Paywall com Stripe Checkout (sandbox)
- [ ] Webhook Stripe → atualiza Supabase
- [ ] Salvar cálculo no Supabase
- [ ] Histórico de cálculos
- [ ] Compartilhar resultado como imagem (html2canvas)
- [ ] Deploy na Vercel com domínio próprio
- [ ] Variáveis de ambiente configuradas em produção

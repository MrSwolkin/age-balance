# Estrutura de Arquivos

## Visão Geral

```
age-balance/
├── app/                          # Next.js App Router
│   ├── layout.tsx                # Root layout
│   ├── page.tsx                  # Landing page
│   ├── globals.css               # Estilos globais
│   │
│   ├── onboarding/
│   │   └── page.tsx              # Onboarding (3 slides)
│   │
│   ├── (auth)/                   # Rotas de autenticação
│   │   ├── login/page.tsx
│   │   └── register/page.tsx
│   │
│   ├── (app)/                    # Rotas autenticadas
│   │   ├── layout.tsx            # Layout com proteção
│   │   ├── home/page.tsx         # Input de dados
│   │   ├── resultado/page.tsx    # Diagnóstico + simulação
│   │   └── historico/
│   │       ├── page.tsx          # Lista de cálculos
│   │       └── [id]/page.tsx     # Detalhe do cálculo
│   │
│   ├── paywall/page.tsx          # Página de upgrade
│   │
│   └── api/                      # API Routes
│       ├── stripe/
│       │   ├── checkout/route.ts
│       │   ├── webhook/route.ts
│       │   └── portal/route.ts
│       └── access/
│           └── validate/route.ts
│
├── components/
│   ├── ui/                       # Componentes base
│   │   ├── Button.tsx
│   │   ├── Input.tsx
│   │   ├── Badge.tsx
│   │   ├── Card.tsx
│   │   └── Modal.tsx
│   │
│   ├── Donut.tsx                 # Gráfico donut SVG
│   ├── GaugeBar.tsx              # Barra de gap
│   ├── CategoryInput.tsx         # Input por categoria
│   ├── ResultCard.tsx            # Card compartilhável
│   ├── PaywallBanner.tsx         # Banner de upgrade
│   └── OnboardingSlide.tsx       # Slide do onboarding
│
├── lib/
│   ├── balancer.ts               # Lógica core de cálculo
│   ├── supabase/
│   │   ├── client.ts             # Cliente browser
│   │   └── server.ts             # Cliente server
│   ├── stripe.ts                 # Stripe helpers
│   ├── theme.ts                  # Tokens de tema
│   ├── utils.ts                  # Utilitários
│   └── posthog.ts                # Analytics
│
├── store/
│   ├── useUserStore.ts           # Estado do usuário
│   └── useCalculoStore.ts        # Estado do cálculo
│
├── types/
│   └── index.ts                  # Tipos TypeScript
│
├── hooks/
│   ├── useAccess.ts              # Hook de acesso
│   └── useCalculo.ts             # Computed values
│
├── public/
│   └── og-image.png              # Open Graph image
│
├── docs/                         # Esta documentação
│   └── README.md
│
└── [config files]
    ├── package.json
    ├── tsconfig.json
    ├── next.config.ts
    ├── tailwind.config.ts
    └── .env.local
```

## Descrições

### `app/`
Diretório principal do Next.js App Router. Contém todas as rotas da aplicação.

### `components/`
Componentes React reutilizáveis. Subdividido em:
- `ui/` — Componentes base (Button, Input, etc.)
- Raiz — Componentes específicos do domínio

### `lib/`
Funções utilitárias e configurações de bibliotecas externas.

### `store/`
Stores do Zustand para gerenciamento de estado global.

### `types/`
Definições de tipos TypeScript compartilhados.

### `hooks/`
Custom React hooks.

### `public/`
Assets estáticos servidos publicamente.

## Convenções de Nomes

| Tipo | Convenção | Exemplo |
|------|-----------|---------|
| Componentes | PascalCase | `Button.tsx`, `CategoryInput.tsx` |
| Hooks | `use` + PascalCase | `useAccess.ts`, `useCalculo.ts` |
| Utils | camelCase | `formatBRL.ts`, `utils.ts` |
| Stores | `use` + Nome + `Store` | `useUserStore.ts` |
| Types | PascalCase | `Allocation.ts`, `UserProfile.ts` |

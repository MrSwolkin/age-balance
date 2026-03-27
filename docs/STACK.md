# Stack Tecnológica

## Visão Geral

| Camada | Tecnologia | Versão |
|--------|-----------|--------|
| **Framework** | Next.js | 16.x (App Router) |
| **Linguagem** | TypeScript | 5.x |
| **Estilo** | Tailwind CSS | 4.x |
| **Animações** | Framer Motion | — |
| **Estado** | Zustand | — |
| **Auth + DB** | Supabase | — |
| **Pagamentos** | Stripe | — |
| **Deploy** | Vercel | — |
| **PDF/Share** | jsPDF + html2canvas | — |
| **Analytics** | PostHog | — |
| **Email** | Resend | — |

## Detalhes por Camada

### Frontend

**Next.js 16 (App Router)**
- File-based routing
- Server Components por padrão
- SSR e SEO nativos
- Fontes otimizadas via `next/font`

**Tailwind CSS 4**
- Utilitários para estilização
- CSS Variables para tema
- Configuração via `tailwind.config.ts`

**Framer Motion**
- Animações de entrada/saída
- Transições entre páginas
- Micro-interações em botões e inputs

**Zustand**
- Gerenciamento de estado global
- Stores: `useUserStore` (auth) e `useCalculoStore` (cálculos)
- Sem boilerplate de providers

### Backend

**Supabase**
- Autenticação (Email/Senha + Google OAuth)
- PostgreSQL como banco de dados
- Row Level Security (RLS) para proteção de dados
- Realtime para atualizações de assinatura

**Stripe**
- Checkout Sessions para pagamentos
- Webhooks para atualização de status
- Customer Portal para gerenciamento de assinaturas

### Infraestrutura

**Vercel**
- Deploy automático via GitHub
- SSL automático
- Edge Functions para API Routes

## Dependências do Projeto

```json
{
  "dependencies": {
    "next": "16.2.1",
    "react": "19.2.4",
    "react-dom": "19.2.4"
  },
  "devDependencies": {
    "@tailwindcss/postcss": "^4",
    "@types/node": "^20",
    "@types/react": "^19",
    "typescript": "^5"
  }
}
```

## Path Aliases

O projeto utiliza path aliases configurados no `tsconfig.json`:

```json
{
  "paths": {
    "@/*": ["./*"]
  }
}
```

Exemplos de uso:
```typescript
import { Button } from '@/components/ui/Button'
import { formatBRL } from '@/lib/utils'
```

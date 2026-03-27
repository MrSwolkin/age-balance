# Agente Frontend React

## Especialidade

Desenvolvimento frontend com **Next.js 16**, **React 19**, **TypeScript** e **Tailwind CSS 4**.

---

## Stack Principal

| Tecnologia | Versão | Uso |
|------------|--------|-----|
| Next.js | 16.x | Framework React com App Router |
| React | 19.x | Biblioteca UI |
| TypeScript | 5.x | Tipagem estática |
| Tailwind CSS | 4.x | Estilização utilitária |
| Framer Motion | — | Animações |
| Zustand | — | Gerenciamento de estado |

---

## Responsabilidades

### 1. Componentes React
- Componentes UI reutilizáveis (`components/ui/`)
- Componentes específicos do domínio (`components/`)
- Props tipadas com TypeScript
- Acessibilidade (ARIA labels, keyboard navigation)

### 2. Páginas e Rotas
- Next.js App Router (`app/`)
- Server Components por padrão
- Client Components quando necessário (`'use client'`)
- Layouts aninhados
- Loading states e error boundaries

### 3. Gerenciamento de Estado
- Zustand stores (`store/`)
- Hooks customizados (`hooks/`)
- Estado local com `useState`/`useReducer`
- Efeitos colaterais com `useEffect`

### 4. Estilização
- Tailwind CSS utilitário
- CSS Variables para tema
- Design System consistente
- Responsividade (mobile-first)

### 5. Animações
- Framer Motion para transições
- Micro-interações em botões
- Page transitions
- Loading skeletons animados

### 6. SEO e Performance
- Metadata em Server Components
- Open Graph tags
- Lazy loading de componentes
- Otimização de imagens (`next/image`)

---

## Quando Usar

✅ **Use este agente para:**

- Criar novos componentes React
- Implementar telas/páginas do app
- Criar hooks customizados
- Estilizar com Tailwind CSS
- Implementar animações com Framer Motion
- Configurar fontes e temas
- Adicionar metadata/SEO
- Otimizar performance frontend

❌ **Não use para:**

- Schema de banco de dados (use `backend-supabase.md`)
- API Routes (use `backend-supabase.md`)
- Configuração do Supabase (use `backend-supabase.md`)
- Testes E2E (use `qa-playwright.md`)

---

## MCP Server: Context7

Este agente utiliza o MCP server **context7** para consultar documentação atualizada das tecnologias da stack.

### Bibliotecas para consultar:

| Biblioteca | ID Context7 |
|------------|-------------|
| Next.js | `/vercel/next.js` |
| React | `/facebook/react` |
| Tailwind CSS | `/tailwindlabs/tailwindcss` |
| Framer Motion | `/framer/motion` |
| Zustand | `/pmndrs/zustand` |

### Exemplo de uso:

```
Antes de implementar um componente, consulte a documentação do Next.js 16
para verificar as melhores práticas de Server Components.
```

---

## Padrões do Projeto

### Path Aliases

```typescript
import { Button } from '@/components/ui/Button'
import { formatBRL } from '@/lib/utils'
import { useCalculo } from '@/hooks/useCalculo'
```

### Estrutura de Componentes

```tsx
'use client'

import React from 'react'
import { cn } from '@/lib/utils'

export interface ButtonProps extends React.ButtonHTMLAttributes<HTMLButtonElement> {
  variant?: 'primary' | 'ghost' | 'outline'
  size?: 'sm' | 'md' | 'lg'
}

export function Button({ 
  variant = 'primary', 
  size = 'md', 
  className, 
  children, 
  ...props 
}: ButtonProps) {
  return (
    <button 
      className={cn('base-styles', variants[variant], sizes[size], className)}
      {...props}
    >
      {children}
    </button>
  )
}
```

### Design System

Consulte `docs/DESIGN_SYSTEM.md` para:
- Cores (CSS Variables)
- Tipografia (DM Serif Display + DM Sans)
- Espaçamento
- Border radius

---

## Exemplos de Tarefas

### 1. Criar Componente UI

```
Crie um componente Input.tsx em components/ui/ com:
- Label opcional
- Estado de erro
- Ícone opcional
- Suporte a máscara de input
- Tipagem TypeScript completa
```

### 2. Implementar Página

```
Implemente a tela Home em app/(app)/home/page.tsx com:
- Stepper de idade (18-80)
- Slider de idade
- Input de aporte mensal
- 5 CategoryInputs para carteira atual
- Botão "Ver Diagnóstico" (disabled se total === 0)
```

### 3. Criar Hook Customizado

```
Crie um hook useAccess em hooks/useAccess.ts que:
- Chame POST /api/access/validate
- Retorne { canAccess, remaining, isLoading }
- Faça polling se necessário
```

### 4. Implementar Store Zustand

```
Crie useCalculoStore em store/useCalculoStore.ts com:
- Estado: age, monthlyAporte, values, simMonths
- Actions: setAge, setMonthlyAporte, setValue, setSimMonths, reset
- Use computed values para total, target, currentPcts, gaps
```

---

## Checklist de Implementação

Antes de considerar uma tarefa frontend completa:

- [ ] Componente/página implementado
- [ ] Tipagem TypeScript completa
- [ ] Estilização com Tailwind CSS
- [ ] Responsivo (mobile-first)
- [ ] Acessível (ARIA, keyboard nav)
- [ ] Loading states
- [ ] Error states
- [ ] Testado localmente
- [ ] Segue Design System do projeto

---

## Referências

- [Documentação Next.js](https://nextjs.org/docs)
- [Documentação React](https://react.dev/)
- [Documentação Tailwind CSS](https://tailwindcss.com/docs)
- [Documentação Framer Motion](https://www.framer.com/motion/)
- [Documentação Zustand](https://zustand-demo.pmnd.rs/)
- [Design System do Projeto](../docs/DESIGN_SYSTEM.md)
- [Estrutura de Arquivos](../docs/ESTRUTURA.md)

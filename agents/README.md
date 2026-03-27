# Agentes de IA — CarteiraCerta

Bem-vindo ao diretório de agentes de IA do projeto **CarteiraCerta**. Cada agente é especializado em uma área específica da stack e do desenvolvimento de software.

## 🤖 Agentes Disponíveis

| Agente | Arquivo | Especialidade | Quando Usar |
|--------|---------|---------------|-------------|
| **Frontend React** | `frontend-react.md` | Next.js, React, TypeScript, Tailwind CSS | Componentes, páginas, hooks, UI |
| **Backend Supabase** | `backend-supabase.md` | Supabase, PostgreSQL, API Routes, Stripe | Auth, banco de dados, webhooks, pagamentos |
| **QA Playwright** | `qa-playwright.md` | Playwright, Testes E2E, Validação Visual | Testes automatizados, validação de fluxo |

---

## 📋 Descrição dos Agentes

### Frontend React (`frontend-react.md`)

**Especialidade:** Desenvolvimento frontend com Next.js 16, React 19, TypeScript e Tailwind CSS 4.

**Responsabilidades:**
- Componentes React reutilizáveis
- Páginas e rotas no App Router
- Gerenciamento de estado com Zustand
- Animações com Framer Motion
- Implementação do Design System
- SEO e metadata

**Quando usar:**
- Criar novos componentes UI
- Implementar telas/páginas
- Criar hooks customizados
- Estilizar com Tailwind CSS
- Configurar fontes e temas

**MCP Server:** Utiliza `context7` para consultar documentação atualizada de Next.js, React, Tailwind CSS e Framer Motion.

---

### Backend Supabase (`backend-supabase.md`)

**Especialidade:** Backend com Supabase (Auth + PostgreSQL), API Routes do Next.js e integração com Stripe.

**Responsabilidades:**
- Schema do banco de dados
- Row Level Security (RLS)
- Autenticação (Email/Senha + OAuth)
- API Routes (REST)
- Stripe Checkout e Webhooks
- Integração com serviços externos (Resend, PostHog)

**Quando usar:**
- Criar/modificar tabelas no Supabase
- Implementar autenticação
- Criar API Routes
- Configurar webhooks do Stripe
- Integrar com serviços de email/analytics

**MCP Server:** Utiliza `context7` para consultar documentação atualizada de Supabase, Stripe e APIs relacionadas.

---

### QA Playwright (`qa-playwright.md`)

**Especialidade:** Testes automatizados E2E com Playwright, validação de fluxos e verificação visual.

**Responsabilidades:**
- Testes de fluxo completo (login → cálculo → resultado)
- Validação de elementos UI
- Screenshots e comparação visual
- Testes em múltiplos dispositivos
- Verificação de acessibilidade

**Quando usar:**
- Testar fluxos críticos após implementação
- Validar mudanças visuais
- Verificar responsividade
- Testar autenticação e paywall
- Validar integração com Stripe (sandbox)

**MCP Server:** Utiliza `playwright` para navegar, interagir e capturar o estado da aplicação.

---

## 🔄 Fluxo de Trabalho Recomendado

1. **Novo recurso:** Comece com `frontend-react.md` ou `backend-supabase.md`
2. **Após implementação:** Use `qa-playwright.md` para validar
3. **Bugs visuais:** `qa-playwright.md` para identificar, `frontend-react.md` para corrigir
4. **Bugs de backend:** `backend-supabase.md` para investigar e corrigir

---

## 📁 Estrutura do Projeto

```
age-balance/
├── agents/              # Este diretório
│   ├── README.md
│   ├── frontend-react.md
│   ├── backend-supabase.md
│   └── qa-playwright.md
├── app/                 # Next.js App Router
├── components/          # Componentes React
├── lib/                 # Utilitários e configurações
├── store/               # Zustand stores
├── types/               # Tipos TypeScript
└── docs/                # Documentação do projeto
```

---

## 🚀 Como Invocar os Agentes

Ao iniciar uma tarefa, especifique qual agente deve ser utilizado:

**Exemplos:**

```
"Use o agente frontend-react para criar um componente Button com variantes"
```

```
"Use o agente backend-supabase para criar a tabela de profiles no Supabase"
```

```
"Use o agente qa-playwright para testar o fluxo de login → home → resultado"
```

---

## 📚 Referências

- [Documentação do Projeto](../docs/README.md)
- [PRD](../PRD.md)
- [CLAUDE.md](../CLAUDE.md)
- [Stack Tecnológica](../docs/STACK.md)

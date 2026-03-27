# CarteiraCerta — PRD (Product Requirements Document)
> Web App · Next.js 14 · Supabase · Stripe · Vercel

> **Como usar este arquivo:**
> - Marque `[x]` conforme concluir cada subtarefa
> - Ao iniciar uma sessão no Claude Code, informe o sprint e a tarefa atual
> - Exemplo: *"Estou no Sprint 1, Tarefa 1.3. Leia o CLAUDE.md e o PRD.md e implemente o schema do Supabase."*

---

## Resumo do Produto

| Campo | Detalhe |
|-------|---------|
| **Produto** | Carteira Certa |
| **Tagline** | "Sua carteira, na idade certa." |
| **Plataforma** | Web App responsivo (mobile-first) |
| **Stack** | Next.js 14 + Supabase + Stripe + Vercel |
| **Modelo** | Freemium — 1 uso grátis, pagos via Stripe |
| **Preços** | R$9,90/mês ou R$29,90 vitalício |
| **Meta de lançamento** | 3–4 semanas |

---

## Sprints

---

### 🏗️ SPRINT 0 — Setup & Fundação
> **Objetivo:** Projeto rodando localmente com estrutura completa, tema e lógica core testada.
> **Agente:** `react-native-expo-developer`
> **Estimativa:** 2 dias

#### Tarefa 0.1 — Inicialização do Projeto
- [ ] Criar projeto: `npx create-next-app@latest carteira-certa --typescript --tailwind --app`
- [ ] Instalar dependências:
  - [ ] `@supabase/ssr` e `@supabase/supabase-js`
  - [ ] `zustand`
  - [ ] `framer-motion`
  - [ ] `stripe` e `@stripe/stripe-js`
  - [ ] `jspdf` e `html2canvas`
  - [ ] `posthog-js`
  - [ ] `resend`
- [ ] Configurar path aliases no `tsconfig.json` (`@/components`, `@/lib`, `@/store`, etc.)
- [ ] Criar `.env.local` com todas as keys vazias
- [ ] Criar `.env.example` para documentação
- [ ] Adicionar `.env.local` ao `.gitignore`
- [ ] Criar repositório no GitHub e fazer primeiro commit

#### Tarefa 0.2 — Estrutura de Pastas
- [ ] Criar estrutura completa de diretórios conforme `CLAUDE.md`
- [ ] Criar arquivos `index.ts` de barrel export em cada pasta
- [ ] Criar arquivos placeholder com comentário de responsabilidade

#### Tarefa 0.3 — Design System
- [ ] Configurar CSS Variables em `app/globals.css`:
  - [ ] `--bg`, `--surface`, `--border`
  - [ ] `--text-1`, `--text-2`
  - [ ] `--primary`, `--success`, `--warning`, `--danger`
- [ ] Configurar fontes em `app/layout.tsx`:
  - [ ] DM Serif Display (display/títulos)
  - [ ] DM Sans (UI/body)
  - [ ] Aplicar via `next/font/google`
- [ ] Criar `lib/theme.ts`:
  - [ ] Exportar `profileColor(age)` com cores por faixa etária
  - [ ] Exportar constantes de espaçamento e border radius
- [ ] Criar `lib/utils.ts`:
  - [ ] `formatBRL(value)` — formata número como R$
  - [ ] `cn(...classes)` — merge de classes Tailwind
  - [ ] `parseNumeric(str)` — converte string de input para número
- [ ] Criar componentes UI base em `components/ui/`:
  - [ ] `Button.tsx` (variantes: primary, ghost, outline)
  - [ ] `Input.tsx` (com label, erro, ícone)
  - [ ] `Badge.tsx` (com cor dinâmica)
  - [ ] `Card.tsx` (surface + border padrão)
  - [ ] `Modal.tsx` (overlay + fechar)

#### Tarefa 0.4 — Tipos Globais (`types/index.ts`)
- [ ] `Allocation` — `{ rendaFixa, acoes, fiis, alternativos, internacional: number }`
- [ ] `Gaps` — mesmos campos, valores em pp
- [ ] `SimMonth` — `{ month, values, total, pcts }`
- [ ] `Calculo` — objeto completo salvo no banco
- [ ] `UserProfile` — dados do usuário + subscription
- [ ] `SubscriptionStatus` — `'free' | 'monthly' | 'lifetime'`
- [ ] `Category` — `{ key, label, icon, desc, color }`

#### Tarefa 0.5 — Lógica Core (`lib/balancer.ts`)
- [ ] `getTarget(age)` — alocação-meta por faixa etária:
  - [ ] < 25 — Arrojado (RF 12%, Ações 52%, FIIs 14%, Alt 14%, Int 8%)
  - [ ] 25–29 — Arrojado
  - [ ] 30–34 — Moderado-Arrojado
  - [ ] 35–39 — Moderado-Arrojado
  - [ ] 40–44 — Moderado
  - [ ] 45–49 — Moderado
  - [ ] 50–54 — Moderado-Conservador
  - [ ] 55–59 — Conservador
  - [ ] 60–64 — Conservador
  - [ ] 65+ — Ultraconservador (RF 78%, Ações 6%)
- [ ] `getProfileLabel(age)` — retorna string do perfil
- [ ] `calculateCurrentPcts(values)` — R$ → percentuais
- [ ] `calculateGaps(current, target)` — diferença em pp
- [ ] `simulateAportes(values, target, monthlyAporte, months)` — simulação mês a mês
  - [ ] Distribuição proporcional à necessidade por categoria
  - [ ] Retorna array de `SimMonth`
- [ ] Escrever testes unitários (`balancer.test.ts`) para todas as funções

---

### 🔐 SPRINT 1 — Autenticação & Banco de Dados
> **Objetivo:** Usuário consegue criar conta, fazer login e ter perfil persistido no Supabase.
> **Agente:** `backend-architect`
> **Estimativa:** 2–3 dias

#### Tarefa 1.1 — Setup Supabase
- [ ] Criar projeto no Supabase dashboard
- [ ] Habilitar Auth providers:
  - [ ] Email/Senha
  - [ ] Google OAuth (configurar no Google Cloud Console)
- [ ] Preencher `NEXT_PUBLIC_SUPABASE_URL` e `NEXT_PUBLIC_SUPABASE_ANON_KEY`
- [ ] Preencher `SUPABASE_SERVICE_ROLE_KEY`
- [ ] Configurar cliente browser em `lib/supabase/client.ts`
- [ ] Configurar cliente server em `lib/supabase/server.ts` (com cookies do Next.js)

#### Tarefa 1.2 — Schema do Banco
- [ ] Criar tabela `profiles` com todos os campos
- [ ] Criar tabela `calculos` com todos os campos
- [ ] Criar índices em `calculos(user_id)` e `calculos(created_at DESC)`
- [ ] Habilitar RLS em ambas as tabelas
- [ ] Criar policies de acesso (próprio usuário apenas)
- [ ] Criar trigger `on_auth_user_created` → insere em `profiles`
- [ ] Testar trigger criando um usuário de teste

#### Tarefa 1.3 — API Route: Validar Acesso (`/api/access/validate`)
- [ ] Recebe `user_id` via POST
- [ ] Busca `profiles` pelo `user_id`
- [ ] Se `subscription_status !== 'free'` → retorna `{ allowed: true }`
- [ ] Se `free_uses_remaining > 0` → decrementa e retorna `{ allowed: true, remaining: N }`
- [ ] Se `free_uses_remaining === 0` → retorna `{ allowed: false }`
- [ ] Usar `SUPABASE_SERVICE_ROLE_KEY` (bypass RLS)
- [ ] Testar via Thunder Client / Postman

#### Tarefa 1.4 — Store de Usuário (`store/useUserStore.ts`)
- [ ] Estado: `user`, `profile`, `isLoading`, `isAuthenticated`
- [ ] Actions: `signIn()`, `signUp()`, `signInWithGoogle()`, `signOut()`, `loadProfile()`
- [ ] Hook `useAccess()` em `hooks/useAccess.ts`:
  - [ ] Chama `/api/access/validate`
  - [ ] Retorna `{ canAccess, remaining, isLoading }`

#### Tarefa 1.5 — Telas de Auth
- [ ] `app/(auth)/login/page.tsx`:
  - [ ] Campo email + senha
  - [ ] Botão "Entrar com Google"
  - [ ] Link para cadastro
  - [ ] Redirect para `/app/home` após login
  - [ ] Tratamento de erros com mensagem amigável
- [ ] `app/(auth)/register/page.tsx`:
  - [ ] Campos: nome, email, senha, confirmação
  - [ ] Validação client-side
  - [ ] Redirect para onboarding após registro
- [ ] `app/(app)/layout.tsx`:
  - [ ] Middleware: verifica sessão Supabase via cookies
  - [ ] Redireciona para `/login` se não autenticado
- [ ] `app/page.tsx` (index):
  - [ ] Se autenticado → `/app/home`
  - [ ] Se onboarding não visto (cookie) → `/onboarding`
  - [ ] Caso contrário → `/login`

---

### 🎬 SPRINT 2 — Landing Page & Onboarding
> **Objetivo:** Primeira impressão forte. Usuário entende o produto antes de criar conta.
> **Agente:** `ux-product-designer` + `react-native-expo-developer`
> **Estimativa:** 2 dias

#### Tarefa 2.1 — Landing Page (`app/page.tsx`)
- [ ] Hero section:
  - [ ] Headline: "Sua carteira está certa para sua idade?"
  - [ ] Subheadline: proposta de valor em 1 frase
  - [ ] CTA primário: "Calcular grátis" → `/onboarding`
  - [ ] Preview animado do app (donut + gauge bars)
- [ ] Seção "Como funciona" (3 passos ilustrados)
- [ ] Seção "Para quem é" (3 perfis: jovem investidor, 40 anos, pré-aposentadoria)
- [ ] Seção de preços (free vs pago)
- [ ] Footer com links básicos
- [ ] Meta tags SEO: title, description, og:image
- [ ] Arquivo `public/og-image.png` (1200x630px)

#### Tarefa 2.2 — Componente `OnboardingSlide.tsx`
- [ ] Props: `step`, `totalSteps`, `title`, `subtitle`, `body`, `illustration`, `isLast`
- [ ] Indicador de progresso (dots animados)
- [ ] Animação de entrada por slide (Framer Motion)
- [ ] Botões: "Próximo" / "Começar" no último slide

#### Tarefa 2.3 — Onboarding (`app/onboarding/page.tsx`)
- [ ] Slide 1: "Sua carteira está certa para sua idade?"
  - [ ] Ilustração: pessoa em 3 fases da vida com carteiras diferentes
  - [ ] Corpo: problema da alocação errada
- [ ] Slide 2: "O método da idade"
  - [ ] Explicação visual: 100 − idade = % em risco
  - [ ] Comparação side-by-side: 30 anos vs 60 anos
- [ ] Slide 3: "3 passos para balancear"
  - [ ] Informe os valores → Diagnosticamos os gaps → Saiba onde aportar
  - [ ] CTA: "Começar grátis"
- [ ] Salvar `onboarding_completed=true` em cookie ao concluir
- [ ] Redirect para `/register` ao clicar em "Começar"

---

### 🏠 SPRINT 3 — Telas Core (Home + Resultado)
> **Objetivo:** Fluxo principal funcionando end-to-end — input → diagnóstico → simulação.
> **Agente:** `react-native-expo-developer`
> **Estimativa:** 3–4 dias

#### Tarefa 3.1 — Componentes Visuais

**`components/Donut.tsx`**
- [ ] Props: `slices: [{pct, color}]`, `size`, `thickness`, `centerLabel`
- [ ] Renderização SVG pura (sem biblioteca externa)
- [ ] Animação de transição ao mudar valores (Framer Motion)
- [ ] Label central customizável

**`components/GaugeBar.tsx`**
- [ ] Props: `current`, `target`, `color`, `label`
- [ ] Barra de progresso com marcador vertical do target
- [ ] Badge de status: ✓ OK / ▲ Excesso / ▼ Falta
- [ ] Valores numéricos atual% vs meta%

**`components/CategoryInput.tsx`**
- [ ] Props: `category`, `value`, `onChange`, `currentPct`, `color`
- [ ] Ícone + label + descrição da categoria
- [ ] Input formatado em R$ (máscara numérica)
- [ ] Badge de % calculado em tempo real
- [ ] Borda colorida quando campo preenchido

#### Tarefa 3.2 — Store de Cálculo (`store/useCalculoStore.ts`)
- [ ] Estado: `age`, `monthlyAporte`, `values`, `simMonths`
- [ ] Computed (via `useCalculo` hook):
  - [ ] `total` — soma dos valores
  - [ ] `target` — resultado de `getTarget(age)`
  - [ ] `currentPcts` — resultado de `calculateCurrentPcts(values)`
  - [ ] `gaps` — resultado de `calculateGaps(currentPcts, target)`
  - [ ] `simHistory` — resultado de `simulateAportes(...)`
  - [ ] `isValid` — total > 0
- [ ] Actions: `setAge()`, `setMonthlyAporte()`, `setValue(key, value)`, `setSimMonths()`, `reset()`

#### Tarefa 3.3 — Tela Home (`app/(app)/home/page.tsx`)
- [ ] Seção Perfil:
  - [ ] Stepper de idade (botões − / + com valor central grande)
  - [ ] Slider de idade (18–80)
  - [ ] Badge dinâmico de perfil com cor por faixa etária
  - [ ] Preview da alocação-meta em pills coloridos
- [ ] Campo aporte mensal (R$)
- [ ] Seção Carteira Atual:
  - [ ] 5x `CategoryInput` (uma por categoria)
  - [ ] Total calculado em tempo real no rodapé
- [ ] Botão "Ver Diagnóstico":
  - [ ] Disabled se total === 0
  - [ ] Ao clicar: chama `useAccess()` → navega ou abre paywall
- [ ] Loading state durante validação de acesso

#### Tarefa 3.4 — Tela Resultado (`app/(app)/resultado/page.tsx`)
- [ ] Redireciona para `/app/home` se sem dados no store
- [ ] Row de 3 donuts (Hoje / Meta / Após N meses) com labels
- [ ] Legenda de categorias com cores
- [ ] Seção "Diagnóstico":
  - [ ] `GaugeBar` para cada categoria
  - [ ] Badge de status por linha
- [ ] Seletor de meses (6 / 12 / 24 / 36):
  - [ ] Tabs clicáveis, atualiza simulação em tempo real
- [ ] Seção "Simulação de Aportes":
  - [ ] Projeção de % por categoria após N meses
  - [ ] Patrimônio final projetado em destaque
- [ ] Card "Sugestão de Próximo Aporte":
  - [ ] Categorias para concentrar (gap positivo > 2pp)
  - [ ] Categorias para evitar (gap negativo > 2pp)
  - [ ] Mensagem de parabéns se carteira bem balanceada
- [ ] Botão "Salvar Resultado" → POST para Supabase
- [ ] Botão "Compartilhar" → abre modal com `ResultCard`
- [ ] Link "Recalcular" → volta para home

---

### 💰 SPRINT 4 — Monetização (Stripe + Paywall)
> **Objetivo:** Paywall funcional em sandbox — usuário assina e desbloqueia acesso ilimitado.
> **Agente:** `monetization-advisor` + `backend-architect`
> **Estimativa:** 2–3 dias

#### Tarefa 4.1 — Setup Stripe
- [ ] Criar conta Stripe e projeto
- [ ] Criar produto "Carteira Certa Premium" no dashboard
- [ ] Criar preço recorrente: R$9,90/mês → copiar `price_id`
- [ ] Criar preço único: R$29,90 vitalício → copiar `price_id`
- [ ] Preencher variáveis de ambiente do Stripe no `.env.local`
- [ ] Instalar Stripe CLI para testes locais

#### Tarefa 4.2 — API Routes Stripe

**`/api/stripe/checkout/route.ts`**
- [ ] Recebe `priceId` e `userId` via POST
- [ ] Cria/recupera `stripe_customer_id` no `profiles`
- [ ] Cria Stripe Checkout Session com:
  - [ ] `success_url` → `/app/resultado?session_id={CHECKOUT_SESSION_ID}`
  - [ ] `cancel_url` → `/paywall`
  - [ ] Metadata: `{ userId }`
- [ ] Retorna `{ url }` para redirect

**`/api/stripe/webhook/route.ts`**
- [ ] Valida assinatura do webhook com `STRIPE_WEBHOOK_SECRET`
- [ ] Trata `checkout.session.completed`:
  - [ ] Extrai `userId` do metadata
  - [ ] Atualiza `profiles.subscription_status` para `'monthly'` ou `'lifetime'`
  - [ ] Zera `free_uses_remaining` (não mais relevante)
- [ ] Trata `customer.subscription.deleted`:
  - [ ] Atualiza `subscription_status` para `'free'`
  - [ ] Reseta `free_uses_remaining` para 0
- [ ] Trata `invoice.payment_failed`: loga erro

**`/api/stripe/portal/route.ts`**
- [ ] Cria Stripe Billing Portal Session para o customer
- [ ] Retorna URL para redirect (gerenciar/cancelar assinatura)

#### Tarefa 4.3 — Componente `PaywallBanner.tsx`
- [ ] Modal com overlay escuro (Framer Motion)
- [ ] Header: ícone de cadeado + "Seu uso gratuito foi utilizado"
- [ ] Lista de benefícios do plano pago:
  - [ ] ✓ Diagnósticos ilimitados
  - [ ] ✓ Histórico completo de cálculos
  - [ ] ✓ Compartilhar resultado como imagem
  - [ ] ✓ Simulações avançadas
- [ ] Card opção mensal: R$9,90/mês com CTA destacado
- [ ] Card opção vitalícia: R$29,90 com badge "Melhor custo-benefício"
- [ ] Botão fechar (X) — volta para home
- [ ] Loading state durante criação do checkout
- [ ] Tratamento de erro

#### Tarefa 4.4 — Integração do Paywall no Fluxo
- [ ] `PaywallBanner` abre quando `useAccess()` retorna `{ allowed: false }`
- [ ] Após compra confirmada, Supabase atualiza subscription em tempo real (Realtime ou polling)
- [ ] Usuários premium nunca passam pelo guard
- [ ] Link "Gerenciar assinatura" na página de perfil → `/api/stripe/portal`

---

### 📋 SPRINT 5 — Histórico & Compartilhar
> **Objetivo:** Usuário salva cálculos, consulta histórico e compartilha resultado.
> **Agente:** `react-native-expo-developer`
> **Estimativa:** 2 dias

#### Tarefa 5.1 — Salvar Cálculo
- [ ] Função `saveCalculo(calculo)` em `lib/supabase/client.ts`
- [ ] Chamar ao pressionar "Salvar" na tela Resultado
- [ ] Toast de confirmação (sucesso / erro)
- [ ] Desabilitar botão após salvar (evitar duplicata)
- [ ] Tratar erro de conexão com retry

#### Tarefa 5.2 — Tela Histórico (`app/(app)/historico/page.tsx`)
- [ ] Buscar cálculos do usuário (`ORDER BY created_at DESC`)
- [ ] Skeleton loading durante fetch
- [ ] Card por cálculo:
  - [ ] Data formatada (ex: "15 de março de 2025")
  - [ ] Idade na época + patrimônio total
  - [ ] Mini donut (80px) do estado da carteira
  - [ ] Badge de perfil de risco na época
- [ ] Estado vazio: ilustração + CTA "Fazer meu primeiro diagnóstico"
- [ ] Pull-to-refresh (scroll para cima no mobile)
- [ ] Tap no card → navega para `/historico/[id]`

#### Tarefa 5.3 — Tela Detalhe (`app/(app)/historico/[id]/page.tsx`)
- [ ] Buscar cálculo por ID (verificar que pertence ao usuário logado)
- [ ] Exibir resultado completo em modo read-only
- [ ] Botão "Compartilhar" disponível
- [ ] Botão "Usar como base" → preenche store e navega para Home
- [ ] Botão voltar para histórico

#### Tarefa 5.4 — Compartilhar Resultado

**`components/ResultCard.tsx`**
- [ ] Card visual rico para captura:
  - [ ] Logo "Carteira Certa" no topo
  - [ ] Donut grande centralizado (estado atual vs meta)
  - [ ] Nome do perfil + idade do investidor
  - [ ] 3 maiores gaps em destaque
  - [ ] Data do cálculo
  - [ ] URL do app no rodapé
- [ ] Fundo dark com gradiente sutil
- [ ] Dimensões: 1080x1080px (quadrado para Instagram)

**Fluxo de compartilhamento**
- [ ] Usar `html2canvas` para capturar `ResultCard` como PNG
- [ ] Tentar Web Share API (`navigator.share`) com o arquivo
- [ ] Fallback: download direto do PNG
- [ ] Fallback 2: gerar PDF com `jsPDF`
- [ ] Testar em Chrome mobile, Safari iOS, Android

---

### 🚀 SPRINT 6 — Polish, SEO & Deploy
> **Objetivo:** App estável, bem ranqueado no Google e no ar em produção.
> **Agente:** `react-native-expo-developer` + `ux-product-designer`
> **Estimativa:** 2–3 dias

#### Tarefa 6.1 — Analytics (PostHog)
- [ ] Setup PostHog em `lib/posthog.ts`
- [ ] Wrapper `PostHogProvider` no layout root
- [ ] Eventos a rastrear:
  - [ ] `onboarding_completed`
  - [ ] `calculo_iniciado` (clicou em "Ver Diagnóstico")
  - [ ] `resultado_visualizado`
  - [ ] `paywall_exibido`
  - [ ] `checkout_iniciado` (qual plano)
  - [ ] `compra_concluida` (webhook confirmado)
  - [ ] `calculo_salvo`
  - [ ] `resultado_compartilhado`
  - [ ] `historico_acessado`

#### Tarefa 6.2 — Email Transacional (Resend)
- [ ] Configurar conta Resend + domínio verificado
- [ ] Email de boas-vindas após registro:
  - [ ] Assunto: "Bem-vindo ao Carteira Certa 👋"
  - [ ] Corpo: próximos passos + CTA para calcular
- [ ] Email de confirmação após compra:
  - [ ] Recibo simples com plano adquirido

#### Tarefa 6.3 — SEO & Performance
- [ ] Metadata completo em `app/layout.tsx`:
  - [ ] title, description, keywords
  - [ ] og:title, og:description, og:image, og:url
  - [ ] twitter:card
- [ ] `sitemap.xml` gerado automaticamente (`app/sitemap.ts`)
- [ ] `robots.txt` (`app/robots.ts`)
- [ ] Testar Core Web Vitals no PageSpeed Insights
- [ ] Lazy loading em componentes pesados (donuts, simulação)

#### Tarefa 6.4 — Polish de UX
- [ ] Animações de page transition (Framer Motion)
- [ ] Skeleton em todas as telas com fetch assíncrono
- [ ] Estados de loading em todos os botões de ação
- [ ] Tratamento de erro global (boundary)
- [ ] Mensagens de erro amigáveis (sem jargão técnico)
- [ ] Testar em iPhone SE (375px) — menor tela comum
- [ ] Testar em desktop 1440px
- [ ] Testar sem JavaScript (SSR fallback)

#### Tarefa 6.5 — Deploy & Produção
- [ ] Criar repositório privado no GitHub
- [ ] Conectar repositório à Vercel
- [ ] Configurar variáveis de ambiente na Vercel (todas do `.env.local`)
- [ ] Configurar domínio `carteiracerta.com.br` na Vercel
- [ ] Configurar SSL (automático pela Vercel)
- [ ] Atualizar `NEXT_PUBLIC_APP_URL` para o domínio real
- [ ] Atualizar URLs de redirect no Stripe (checkout + webhook)
- [ ] Atualizar URLs de redirect no Supabase Auth
- [ ] Configurar Stripe webhook em produção (novo endpoint)
- [ ] Testar fluxo completo em produção (novo usuário → compra → resultado)
- [ ] Monitorar logs da Vercel nas primeiras 24h

---

## Backlog (Pós-MVP)

> Funcionalidades mapeadas para versões futuras. Não bloqueia lançamento.

### V1.1 — Retenção
- [ ] Notificação por email: lembrete mensal de rebalanceamento
- [ ] Comparativo temporal: gráfico de evolução da carteira mês a mês
- [ ] "Usar como base" disponível na tela de resultado (além do histórico)

### V1.2 — Crescimento
- [ ] Programa de indicação: 1 mês grátis por amigo que assinar
- [ ] Modo assessor: ver carteiras de múltiplos clientes (B2B)
- [ ] Exportar histórico como CSV

### V2.0 — Produto 2 (SaaS)
- [ ] Registro de compras e vendas de ativos
- [ ] Consolidação de portfólio com custo médio
- [ ] Open Finance: leitura automática via API do banco
- [ ] Dashboard de evolução patrimonial
- [ ] Relatório mensal em PDF

---

## Métricas de Sucesso (30 dias pós-lançamento)

| Métrica | Meta |
|---------|------|
| Visitantes únicos | 1.000+ |
| Cadastros | 200+ |
| Uso do cálculo gratuito | >60% dos cadastros |
| Conversão free → pago | >5% |
| MRR inicial | R$500+ |
| NPS (pesquisa após 7 dias) | ≥ 8 |

---

## Referências

- `CLAUDE.md` — stack completa, arquitetura e lógica core
- Protótipo validado — `agebalance-prototype.jsx`
- Conceito inicial — `portfolio-balance-concept.jsx`

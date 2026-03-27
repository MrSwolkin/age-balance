# Fluxo de Uso

## Visão Geral do Fluxo

```
Landing Page (SEO)
       ↓
    [CTA "Calcular grátis"]
       ↓
Onboarding (3 slides)
       ↓ (cookie: onboarding_completed=true)
    [Começar]
       ↓
Login / Registro (Supabase Auth)
       ↓
/app/home — Input de dados
       ↓
    [Ver Diagnóstico]
       ↓
[API /api/access/validate]
       │
       ├── Permitido → /app/resultado
       │       ↓
       │   • Donuts (Hoje / Meta / Após N meses)
       │   • Gauge bars por categoria
       │   • Simulação de aportes
       │   • Sugestão de próximo aporte
       │       ↓
       │   [Salvar] → INSERT em calculos
       │       ↓
       │   [Compartilhar] → html2canvas → PNG/PDF
       │       ↓
       │   [Histórico] → /app/historico
       │
       └── Bloqueado → /paywall
               ↓
           [R$9,90/mês ou R$29,90 vitalício]
               ↓
           Stripe Checkout
               ↓
           Pagamento aprovado
               ↓
           Webhook → Atualiza subscription_status
               ↓
           Redirect → /app/resultado
```

## Etapas Detalhadas

### 1. Landing Page

**Rota:** `/` (página inicial)

**Objetivo:** Apresentar o produto e converter visitantes.

**Elementos:**
- Headline: "Sua carteira está certa para sua idade?"
- Subheadline: proposta de valor
- CTA primário: "Calcular grátis" → `/onboarding`
- Preview animado (donut + gauge bars)
- Seção "Como funciona" (3 passos)
- Seção "Para quem é" (3 perfis)
- Seção de preços (free vs pago)
- Footer com links

### 2. Onboarding

**Rota:** `/onboarding`

**Objetivo:** Educar o usuário sobre o método.

**Slides:**
1. **"Sua carteira está certa para sua idade?"**
   - Ilustração: pessoa em 3 fases da vida
   - Problema: alocação errada por idade

2. **"O método da idade"**
   - Fórmula: 100 − idade = % em risco
   - Comparação: 30 anos vs 60 anos

3. **"3 passos para balancear"**
   - Informe os valores
   - Diagnosticamos os gaps
   - Saiba onde aportar
   - CTA: "Começar grátis" → `/register`

**Persistência:** Cookie `onboarding_completed=true`

### 3. Autenticação

**Rotas:** `/login`, `/register`

**Providers:**
- Email/Senha (Supabase Auth)
- Google OAuth

**Fluxo:**
1. Usuário preenche formulário
2. Supabase Auth valida credenciais
3. Trigger cria registro em `profiles`
4. Redirect para `/app/home`

### 4. Home (Input de Dados)

**Rota:** `/app/home`

**Objetivo:** Coletar dados para o diagnóstico.

**Seções:**

**Perfil:**
- Stepper de idade (− / +)
- Slider (18–80 anos)
- Badge de perfil (cor dinâmica)
- Preview da alocação-meta

**Aporte Mensal:**
- Input em R$

**Carteira Atual:**
- 5 inputs (um por categoria):
  - Renda Fixa
  - Ações
  - FIIs
  - Alternativos
  - Internacional
- Total calculado em tempo real

**Botão "Ver Diagnóstico":**
- Disabled se total === 0
- Ao clicar: chama `/api/access/validate`

### 5. Validação de Acesso

**Endpoint:** `POST /api/access/validate`

**Lógica:**
```typescript
if (subscription_status !== 'free') {
  return { allowed: true }  // Premium
}

if (free_uses_remaining > 0) {
  decrement free_uses_remaining
  return { allowed: true, remaining: N }
}

return { allowed: false }  // Bloqueado
```

### 6. Resultado

**Rota:** `/app/resultado`

**Elementos:**

**Donuts:**
- 3 gráficos: Hoje / Meta / Após N meses
- Center label com patrimônio

**Legenda:**
- 5 categorias com cores

**Diagnóstico:**
- 5 GaugeBars (um por categoria)
- Badge de status: ✓ OK / ▲ Excesso / ▼ Falta

**Simulação:**
- Seletor de meses: 6 / 12 / 24 / 36
- Projeção de % por categoria
- Patrimônio final em destaque

**Sugestão de Próximo Aporte:**
- Categorias para concentrar (gap > 2pp)
- Categorias para evitar (gap < -2pp)

**Ações:**
- "Salvar Resultado" → POST para Supabase
- "Compartilhar" → Modal com ResultCard
- "Recalcular" → Volta para home

### 7. Paywall

**Rota:** `/paywall`

**Gatilho:** `useAccess()` retorna `{ allowed: false }`

**Elementos:**
- Header: "Seu uso gratuito foi utilizado"
- Benefícios do plano pago
- Opção mensal: R$9,90/mês
- Opção vitalícia: R$29,90
- Botão fechar (X)

**Fluxo de Compra:**
1. Usuário seleciona plano
2. Chama `/api/stripe/checkout`
3. Redirect para Stripe Checkout
4. Pagamento aprovado
5. Stripe Webhook → `/api/stripe/webhook`
6. Atualiza `subscription_status` em `profiles`
7. Redirect para `/app/resultado`

### 8. Histórico

**Rota:** `/app/historico`

**Elementos:**
- Lista de cálculos (ORDER BY created_at DESC)
- Card por cálculo:
  - Data formatada
  - Idade + patrimônio
  - Mini donut
  - Badge de perfil
- Estado vazio: ilustração + CTA

**Detalhe:** `/app/historico/[id]`
- Resultado completo (read-only)
- Botão "Compartilhar"
- Botão "Usar como base" → preenche store

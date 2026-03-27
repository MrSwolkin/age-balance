# Visão Geral do Produto

## CarteiraCerta

**Tagline:** "Sua carteira, na idade certa."

## Resumo

O **CarteiraCerta** é um web app responsivo (mobile-first) que ajuda investidores a balancear suas carteiras de acordo com a idade. O produto utiliza o conceito de que a exposição ao risco deve diminuir conforme o investidor envelhece.

## Modelo de Negócio

| Campo | Detalhe |
|-------|---------|
| **Modelo** | Freemium |
| **Uso gratuito** | 1 diagnóstico por usuário |
| **Plano mensal** | R$9,90/mês — acesso ilimitado |
| **Plano vitalício** | R$29,90 — acesso ilimitado para sempre |
| **Pagamentos** | Stripe (Checkout + Webhooks) |

## Funcionalidades Principais

### 1. Diagnóstico de Carteira
- Input dos valores investidos por categoria
- Cálculo dos percentuais atuais
- Comparação com a alocação-meta baseada na idade
- Visualização de gaps (falta/excesso por categoria)

### 2. Simulação de Aportes
- Projeção mês a mês da evolução da carteira
- Distribuição proporcional dos aportes para fechar gaps
- Seleção de horizonte temporal (6/12/24/36 meses)

### 3. Histórico
- Salvamento de cálculos no banco de dados
- Consulta de diagnósticos anteriores
- Comparativo temporal da evolução patrimonial

### 4. Compartilhamento
- Geração de card visual para redes sociais
- Export como PNG ou PDF
- Open Graph image para compartilhamento web

## Público-Alvo

1. **Jovem investidor (18-29 anos)** — perfil arrojado, busca orientação inicial
2. **Investidor 40+ (40-54 anos)** — rebalanceamento para perfil moderado
3. **Pré-aposentadoria (55+ anos)** — conservação de patrimônio

## Metas de Lançamento (MVP)

- [x] Landing page com SEO básico
- [x] Autenticação (email/senha + Google OAuth)
- [x] Onboarding de 3 slides
- [x] Home com inputs de idade, aporte e valores
- [x] Tela de resultado com donuts e gauge bars
- [x] Guard de acesso (1 uso grátis)
- [x] Paywall com Stripe Checkout
- [x] Webhook Stripe → Supabase
- [x] Salvamento de cálculos
- [x] Histórico de cálculos
- [x] Compartilhamento como imagem
- [x] Deploy na Vercel

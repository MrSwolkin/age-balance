# Modelo de Dados

## Visão Geral

O projeto utiliza **Supabase** (PostgreSQL) como banco de dados. O schema consiste em duas tabelas principais: `profiles` e `calculos`.

## Tabelas

### `profiles`

Extende a tabela `auth.users` do Supabase. Armazena informações do usuário e status de assinatura.

| Coluna | Tipo | Descrição |
|--------|------|-----------|
| `id` | UUID | Chave primária (referencia `auth.users`) |
| `name` | TEXT | Nome do usuário |
| `age` | INT | Idade do usuário |
| `monthly_aporte` | NUMERIC | Valor do aporte mensal |
| `subscription_status` | TEXT | `'free'`, `'monthly'`, `'lifetime'` |
| `stripe_customer_id` | TEXT | ID do cliente no Stripe |
| `free_uses_remaining` | INT | Usos gratuitos restantes (inicia em 1) |
| `created_at` | TIMESTAMPTZ | Data de criação |

### `calculos`

Histórico de cálculos de balanceamento realizados pelo usuário.

| Coluna | Tipo | Descrição |
|--------|------|-----------|
| `id` | UUID | Chave primária |
| `user_id` | UUID | FK para `profiles` |
| `age_at_time` | INT | Idade do usuário no momento do cálculo |
| `total_patrimonio` | NUMERIC | Patrimônio total calculado |
| `values` | JSONB | Valores por categoria |
| `target` | JSONB | Alocação-meta por categoria |
| `gaps` | JSONB | Diferença em pontos percentuais |
| `sim_months` | INT | Meses de simulação |
| `monthly_aporte` | NUMERIC | Aporte mensal usado na simulação |
| `created_at` | TIMESTAMPTZ | Data do cálculo |

## Estrutura dos JSONBs

### `values`
```json
{
  "rendaFixa": 10000,
  "acoes": 25000,
  "fiis": 5000,
  "alternativos": 3000,
  "internacional": 7000
}
```

### `target`
```json
{
  "rendaFixa": 12,
  "acoes": 52,
  "fiis": 14,
  "alternativos": 14,
  "internacional": 8
}
```

### `gaps`
```json
{
  "rendaFixa": -5.2,
  "acoes": 10.5,
  "fiis": -2.1,
  "alternativos": 3.0,
  "internacional": -1.8
}
```

*Valores positivos = falta investir | Valores negativos = excesso investido*

## Índices

```sql
CREATE INDEX idx_calculos_user_id ON calculos(user_id);
CREATE INDEX idx_calculos_created_at ON calculos(created_at DESC);
```

## Row Level Security (RLS)

RLS habilitado em ambas as tabelas para garantir que usuários acessem apenas seus próprios dados.

```sql
-- Profiles
CREATE POLICY "profiles: próprio usuário" ON profiles
  FOR ALL USING (auth.uid() = id);

-- Calculos
CREATE POLICY "calculos: próprio usuário" ON calculos
  FOR ALL USING (auth.uid() = user_id);
```

## Trigger de Criação de Profile

Automaticamente cria um registro em `profiles` quando um novo usuário é registrado.

```sql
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

## Relacionamentos

```
auth.users (1) ──┬── (1) profiles
                 │
                 └── (N) calculos
```

# Lógica Core

## Visão Geral

A lógica de cálculo e balanceamento está centralizada em `lib/balancer.ts`. Este módulo contém todas as funções necessárias para calcular alocação-meta, gaps e simulações de aportes.

## Tipos

```typescript
// Alocação por categoria (valores em R$ ou percentual)
export type Allocation = {
  rendaFixa: number
  acoes: number
  fiis: number
  alternativos: number
  internacional: number
}

// Mês da simulação
export type SimMonth = {
  month: number
  values: Allocation
  total: number
  pcts: Allocation
}
```

## Funções

### `getTarget(age: number): Allocation`

Retorna a alocação-meta baseada na idade do usuário.

| Faixa Etária | Perfil | Renda Fixa | Ações | FIIs | Alternativos | Internacional |
|--------------|--------|------------|-------|------|--------------|---------------|
| < 25 | Arrojado | 12% | 52% | 14% | 14% | 8% |
| 25-29 | Arrojado | 12% | 52% | 14% | 14% | 8% |
| 30-34 | Moderado-Arrojado | — | — | — | — | — |
| 35-39 | Moderado-Arrojado | — | — | — | — | — |
| 40-44 | Moderado | — | — | — | — | — |
| 45-49 | Moderado | — | — | — | — | — |
| 50-54 | Moderado-Conservador | — | — | — | — | — |
| 55-59 | Conservador | — | — | — | — | — |
| 60-64 | Conservador | — | — | — | — | — |
| 65+ | Ultraconservador | 78% | 6% | — | — | — |

### `getProfileLabel(age: number): string`

Retorna o rótulo do perfil de risco baseado na idade.

Exemplos:
- `getProfileLabel(25)` → "Arrojado"
- `getProfileLabel(45)` → "Moderado"
- `getProfileLabel(65)` → "Ultraconservador"

### `calculateCurrentPcts(values: Allocation): Allocation`

Converte valores em reais para percentuais.

```typescript
const values = {
  rendaFixa: 12000,
  acoes: 52000,
  fiis: 14000,
  alternativos: 14000,
  internacional: 8000
}

calculateCurrentPcts(values)
// Retorna: { rendaFixa: 12, acoes: 52, fiis: 14, alternativos: 14, internacional: 8 }
```

### `calculateGaps(current: Allocation, target: Allocation): Allocation`

Calcula a diferença em pontos percentuais entre alocação atual e meta.

```typescript
const current = { rendaFixa: 10, acoes: 60, fiis: 12, alternativos: 10, internacional: 8 }
const target = { rendaFixa: 12, acoes: 52, fiis: 14, alternativos: 14, internacional: 8 }

calculateGaps(current, target)
// Retorna: { rendaFixa: 2, acoes: -8, fiis: 2, alternativos: 4, internacional: 0 }
```

*Positivo = falta investir | Negativo = excesso investido*

### `simulateAportes(...): SimMonth[]`

Simula a evolução da carteira ao longo de N meses com aportes mensais.

```typescript
simulateAportes(
  values: Allocation,      // Valores atuais
  target: Allocation,      // Alocação-meta
  monthlyAporte: number,   // Valor do aporte mensal
  months: number           // Número de meses para simular
): SimMonth[]
```

**Lógica de distribuição:**
1. Calcula os gaps atuais
2. Distribui o aporte proporcionalmente para categorias com gap positivo
3. Atualiza valores e percentuais
4. Repete para cada mês

**Retorno:**
```typescript
[
  {
    month: 1,
    values: { rendaFixa: 12100, acoes: 52500, ... },
    total: 101000,
    pcts: { rendaFixa: 12.1, acoes: 51.9, ... }
  },
  // ... meses seguintes
]
```

## Exemplo de Uso Completo

```typescript
import { 
  getTarget, 
  calculateCurrentPcts, 
  calculateGaps, 
  simulateAportes 
} from '@/lib/balancer'

const age = 35
const monthlyAporte = 1000

const values = {
  rendaFixa: 10000,
  acoes: 30000,
  fiis: 5000,
  alternativos: 3000,
  internacional: 2000
}

// 1. Obter alocação-meta
const target = getTarget(age)

// 2. Calcular percentuais atuais
const currentPcts = calculateCurrentPcts(values)

// 3. Calcular gaps
const gaps = calculateGaps(currentPcts, target)

// 4. Simular 12 meses de aportes
const simHistory = simulateAportes(values, target, monthlyAporte, 12)

// Resultado final após 12 meses
const finalMonth = simHistory[simHistory.length - 1]
console.log(`Patrimônio após 12 meses: R$ ${finalMonth.total}`)
```

# Design System

## Identidade Visual

### Tipografia

| Uso | Fonte | Peso |
|-----|-------|------|
| Títulos / Display | DM Serif Display | 400 |
| UI / Body | DM Sans | 400, 500, 700 |

### Cores (CSS Variables)

As cores são definidas como CSS Variables em `globals.css` para facilitar a manutenção do tema dark.

```css
:root {
  /* Backgrounds */
  --bg:          #07070f;   /* background principal */
  --surface:     #0f0f1e;   /* cards, inputs */
  --border:      #1e1e2e;   /* bordas */

  /* Texto */
  --text-1:      #e0e0f0;   /* texto principal */
  --text-2:      #6a6a8a;   /* texto secundário */

  /* Accent */
  --primary:     #6366f1;   /* cor de destaque */

  /* Status */
  --success:     #34d399;   /* gap positivo / OK */
  --warning:     #fb923c;   /* atenção */
  --danger:      #f87171;   /* gap negativo / erro */
}
```

### Cores Dinâmicas por Perfil de Risco

A cor de destaque varia conforme a faixa etária do usuário:

| Idade | Perfil | Cor |
|-------|--------|-----|
| < 30 | Arrojado | `#f87171` (vermelho) |
| 30-39 | Moderado-Arrojado | `#fb923c` (laranja) |
| 40-49 | Moderado | `#facc15` (amarelo) |
| 50-59 | Conservador | `#38bdf8` (azul) |
| 60+ | Ultraconservador | `#a78bfa` (roxo) |

Implementação em `lib/theme.ts`:

```typescript
export const profileColor = (age: number): string => {
  if (age < 30) return '#f87171'
  if (age < 40) return '#fb923c'
  if (age < 50) return '#facc15'
  if (age < 60) return '#38bdf8'
  return '#a78bfa'
}
```

## Componentes UI

### Button

Variações: `primary`, `ghost`, `outline`

```tsx
<Button variant="primary">Ação</Button>
```

### Input

Com label, estado de erro e ícone opcional.

```tsx
<Input 
  label="Valor" 
  error="Campo obrigatório" 
  icon={<DollarIcon />} 
/>
```

### Badge

Com cor dinâmica baseada no status.

```tsx
<Badge status="success">OK</Badge>
<Badge status="warning">Atenção</Badge>
<Badge status="danger">Falha</Badge>
```

### Card

Surface com borda padrão do tema.

```tsx
<Card>
  <h3>Título</h3>
  <p>Conteúdo</p>
</Card>
```

### Modal

Overlay escuro com conteúdo centralizado.

```tsx
<Modal isOpen={true} onClose={() => setIsOpen(false)}>
  <h2>Título</h2>
  <p>Conteúdo do modal</p>
</Modal>
```

## Espaçamento

Padrão de espaçamento baseado em múltiplos de 4px.

| Token | Valor |
|-------|-------|
| `xs` | 4px |
| `sm` | 8px |
| `md` | 16px |
| `lg` | 24px |
| `xl` | 32px |

## Border Radius

| Token | Valor |
|-------|-------|
| `sm` | 4px |
| `md` | 8px |
| `lg` | 12px |
| `xl` | 16px |
| `full` | 9999px |

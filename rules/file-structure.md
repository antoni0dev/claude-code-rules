---
paths:
  - 'src/**'
---

# File Structure Rules

## Feature-based organization

Organize by feature/functionality — **never** use generic `components/`, `hooks/`, or `utils/` folders at the feature level.

```
// Good
orders/portfolio/
├── stats/card.tsx
├── pnl-chart/chart.tsx
└── tables/tables.tsx

// Bad
orders/portfolio/components/stats-card/orders-stats-card.tsx
```

## Module structure convention

```
modules/{feature}/
├── config.ts         — Feature configuration (camelCase constants)
├── core.ts           — Const arrays, derived types, labels, mappings
├── types.ts          — Pure type definitions (zero runtime code)
├── data/             — Data fetching hooks and transformers
│   ├── mappers/      — API response → domain model mappers (entity-based: token.ts, order.ts)
│   └── hooks.ts      — useXxxQuery (raw query) vs useXxx (resolved data)
├── {sub-feature}/    — Feature-organized UI (NOT components/ folder)
│   ├── index.tsx     — Barrel export
│   └── *.tsx         — One component per file
└── styles.ts         — Shared styled components (only if multi-file usage)
```

## data/ folder convention

- `data/hooks.ts` — query hooks and resolved data hooks
- `data/mappers/` — pure transformation functions, entity-based file names
- `useXxxQuery` — returns React Query object (with loading state)
- `useXxx` — returns resolved data (uses `ensurePresent`, assumes parent renders via MatchQuery)

```typescript
// data/hooks.ts
export const useTokenQuery = () => useQuery({ ... })
export const useToken = () => {
  const { data } = useTokenQuery()
  return ensurePresent(data, 'token data')
}
```

## No redundant folder prefixes in file names

```
// Good: share-pnl/dialog.tsx
// Bad:  share-pnl/share-pnl-dialog.tsx
```

## config.ts at module root

- camelCase for configuration constants (not UPPER_CASE)

```typescript
// Good
export const defaultPageSize = 25
export const maxRetries = 3

// Bad
export const DEFAULT_PAGE_SIZE = 25
```

## core.ts for domain logic

- Const arrays, derived types, labels/mappings
- Not just type definitions — use when file contains runtime values

```typescript
// core.ts — has runtime values
const sorts = ['trending', 'newest', 'volume'] as const
type Sort = (typeof sorts)[number]
const sortLabels: Record<Sort, string> = { trending: 'Trending', ... }

// types.ts — pure types only
type TokenPosition = { tokenId: string; size: number; entryPrice: number }
```

## Barrel exports

- `index.ts` exports only the public API surface
- Internal hooks used by one file → import via relative path, not re-exported
- Promote to barrel only when a real second consumer appears — no speculative exports

## Styled components placement

- Keep in same file as consuming component
- Extract to separate file only if used by multiple components in the same feature
- Never use generic `styles.ts` or `styled.ts` — name after the feature

## ESLint-enforced naming

- **Files/folders**: kebab-case
- **Types**: PascalCase
- **Variables/functions**: camelCase
- **Constants**: camelCase (not UPPER_CASE)

## Where to put new code

| What | Where |
|------|-------|
| New feature UI | `modules/{feature}/{sub-feature}/` |
| Feature query hook | `modules/{feature}/data/hooks.ts` |
| API mapper | `modules/{feature}/data/mappers/{entity}.ts` |
| Feature types | `modules/{feature}/types.ts` (pure) or `core.ts` (with runtime) |
| Reusable UI component | `shared/components/{category}/` |
| Shared hook | `shared/hooks/{category}/` |
| Utility function | `shared/utils/{category}/` |
| Global type | `types/` |

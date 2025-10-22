# Financial Study Starter (Next 14 + TanStack Query + Virtualização + SSR Hydrate)

Treino focado em frontend no ramo financeiro: listagem performática, cache, revalidação, optimistic update, SSR/hydrate.

## Quickstart
```bash
npm i
npm run dev
```

Abra http://localhost:3000

## Objetivos
- Lista grande com paginação infinita (cursor)
- Virtualização (react-window) para manter INP baixo
- Cache e revalidação (TanStack Query, stale-while-revalidate)
- Optimistic update + rollback
- SSR + HydrationBoundary para primeira renderização sem flash
- A11y e estados de erro/loading claros

## Loops de prática (30–45 min cada)
1) Lista infinita fluida
- Critérios: scroll carrega sem piscadas; loading discreto; erro separado de loading; filtro com `useDeferredValue`.

2) Optimistic update + rollback
- Critérios: `onMutate` com snapshot; rollback em `onError`; `invalidate` em `onSettled`.

3) Virtualização e INP
- Critérios: `react-window` com `overscan` adequado; `Row` estável/memo; sem jank no scroll.

4) SSR + Hydrate + política de cache
- Critérios: primeira carga sem flash; `staleTime` por domínio; revalidação suave.

5) Resiliência e UX de erro
- Critérios: retry condicional; mensagens úteis; nada de loops infinitos.

## Scripts
- `npm run dev` — desenvolvimento
- `npm run build && npm start` — produção

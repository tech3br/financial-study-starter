# Training Tasks — Financial Study Starter

Checklist prático (cada loop 30–45 min). Marque os itens ao concluir.

## Loop A — Lista infinita fluida

- [ ] useInfiniteQuery com cursor e `getNextPageParam`
- [ ] `keepPreviousData` e loading discreto (sem “piscadas”)
- [ ] Filtro com `useDeferredValue`
- [ ] Erro != loading (mensagens distintas)
- [ ] Critério: scroll carrega suave; atualizações sem travar

## Loop B — Optimistic update + rollback

- [ ] Mutation com `onMutate` (snapshot) e `setQueriesData`
- [ ] `onError` faz rollback do snapshot
- [ ] `onSettled` invalida queries relevantes
- [ ] Critério: resposta imediata ao clicar; em erro, estado volta

## Loop C — Virtualização e INP

- [ ] `react-window` (`FixedSizeList`) com `overscanCount`
- [ ] Item `Row` estável; use memo se necessário
- [ ] Critério: sem jank no scroll; INP baixo no DevTools

## Loop D — Performance de bundle

- [ ] `dynamic import()` para algo “pesado” (ex.: gráfico fictício)
- [ ] Verifique redução no route chunk (bundle analyzer)
- [ ] Critério: LCP/INP melhor ou igual; sem regressão UX

## Loop E — SSR + Hydrate + política de cache

- [ ] Prefetch no servidor + `HydrationBoundary`
- [ ] `staleTime` por domínio (ex.: 60s em listagem)
- [ ] Critério: primeira carga sem flash; revalidate suave

## Loop F — Resiliência e UX de erro

- [ ] Retry condicional (ex.: não em 401)
- [ ] ErrorBoundary com mensagem útil
- [ ] Cancelamento de requests em navegação/filtro (Query já ajuda)
- [ ] Critério: sem loops infinitos; erros claros

## Loop G — Segurança essencial (narração e checklist)

- [ ] Tokens em cookies httpOnly + `SameSite=strict` (explicar)
- [ ] CSRF token para mutations; CSP com nonce (explicar)
- [ ] Sanitização contra XSS; não logar PII
- [ ] Critério: você consegue explicar decisões e trade-offs

## Loop H — Quadro branco + pitch (90s)

- [ ] Requisitos não-funcionais (latência, sensibilidade, auditabilidade)
- [ ] Camadas: routing/SSR, dados/cache, UI/design system, observabilidade, segurança
- [ ] Métricas e trade-offs
- [ ] Critério: narrativa clara, direta e mensurável

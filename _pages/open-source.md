---
ref: opensource
permalink: /open-source/
title: "Open source"
---

## markovchain (R, CRAN)

Contribuidor (`ctb`) de [markovchain](https://github.com/spedygiorgio/markovchain), el paquete de R para cadenas de Markov discretas y continuas.  
Las funciones nuevas vienen de problemas que trabajo en clase (inventarios, colas, epidemiología, transporte) y el mantenedor las integró al paquete en diciembre de 2026 con los PR [#310](https://github.com/spedygiorgio/markovchain/pull/310), [#312](https://github.com/spedygiorgio/markovchain/pull/312) y [#320](https://github.com/spedygiorgio/markovchain/pull/320) ✅  
La viñeta *Inventories, queues and decision processes* aplica estas funciones a ejemplos publicados (Hillier & Lieberman, Gross et al.) y verifica cada resultado contra la fuente.  

| Función | Qué hace | PR |
|---|---|---|
| `occupationTime()` | Tiempos de ocupación esperados en CTMC (exponencial de matriz por bloques de Van Loan) | [#304](https://github.com/spedygiorgio/markovchain/pull/304) |
| `finiteHorizonMDP()` | Procesos de decisión de Markov de horizonte finito, no homogéneos, max/min | [#305](https://github.com/spedygiorgio/markovchain/pull/305) |
| `birthDeathCTMC()` | Procesos de nacimiento y muerte con estado estable en forma cerrada | [#306](https://github.com/spedygiorgio/markovchain/pull/306) |
| `boundedRandomWalk()` | Caminatas aleatorias con dos barreras | [#307](https://github.com/spedygiorgio/markovchain/pull/307) |
| `ctmcFromEvents()` | CTMC multidimensionales construidas a partir de eventos | [#308](https://github.com/spedygiorgio/markovchain/pull/308) |
| `thinningChain()` | Cadenas de adelgazamiento binomial / INAR(1) | [#309](https://github.com/spedygiorgio/markovchain/pull/309) |
| `steadyStates()` | Corrección: estado estable real (no complejo) para CTMC | [#311](https://github.com/spedygiorgio/markovchain/pull/311), vía [#312](https://github.com/spedygiorgio/markovchain/pull/312) |
| `occupationTime(discount=)` | Tiempos de ocupación descontados, también en horizonte infinito (resolvente) | [#313](https://github.com/spedygiorgio/markovchain/pull/313) |
| `meanAbsorptionTime()`, `absorptionProbabilities()`, `expectedAbsorptionReward()` | Tiempos, probabilidades y recompensas hasta la absorción en CTMC; `ExpectedTime()` a conjuntos de estados | [#314](https://github.com/spedygiorgio/markovchain/pull/314) |
| `infiniteHorizonMDP()`, `inducedChain()` | MDP de horizonte infinito (descontado y costo promedio) por iteración de políticas o de valores | [#315](https://github.com/spedygiorgio/markovchain/pull/315) |
| `dtmcFromEvents()` | Cadenas de Markov discretas multidimensionales construidas a partir de eventos | [#316](https://github.com/spedygiorgio/markovchain/pull/316) |
| `embeddedQueueChain()` | Cadenas embebidas de colas M/G/1/K y GI/M/1/K | [#317](https://github.com/spedygiorgio/markovchain/pull/317) |
| `probabilityatT(method="uniformization")`, `is.CTMCergodic()` | Probabilidades transitorias por uniformización y prueba de ergodicidad para CTMC | [#319](https://github.com/spedygiorgio/markovchain/pull/319) |

**En revisión:** distribuciones *phase-type* (con ajuste EM), distribuciones cuasi-estacionarias e intervalos por el método delta — [#321](https://github.com/spedygiorgio/markovchain/pull/321).

## Proyectos propios

- **[pasoapaso](https://github.com/mauricio1308/pasoapaso)** — ANOVA y regresión desde resúmenes e información incompleta, explicadas paso a paso (salida en español). *Enviado a CRAN.*
- **[tiemposOcupacionCMTC](https://github.com/mauricio1308/tiemposOcupacionCMTC)** — Matriz de ocupación de una CMTC vía la cadena embebida.

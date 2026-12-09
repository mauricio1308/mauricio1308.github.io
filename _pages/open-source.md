---
ref: opensource
permalink: /open-source/
title: "Open source"
---

## markovchain (R, CRAN)

Contribuidor (`ctb`) de [markovchain](https://github.com/spedygiorgio/markovchain), el paquete de R para cadenas de Markov discretas y continuas.  
Las funciones nuevas vienen de problemas que trabajo en clase (inventarios, colas, epidemiología, transporte) y el mantenedor las integró al paquete en diciembre de 2026 con el PR [#310](https://github.com/spedygiorgio/markovchain/pull/310) ✅  

| Función | Qué hace | PR |
|---|---|---|
| `occupationTime()` | Tiempos de ocupación esperados en CTMC (exponencial de matriz por bloques de Van Loan) | [#304](https://github.com/spedygiorgio/markovchain/pull/304) |
| `finiteHorizonMDP()` | Procesos de decisión de Markov de horizonte finito, no homogéneos, max/min | [#305](https://github.com/spedygiorgio/markovchain/pull/305) |
| `birthDeathCTMC()` | Procesos de nacimiento y muerte con estado estable en forma cerrada | [#306](https://github.com/spedygiorgio/markovchain/pull/306) |
| `boundedRandomWalk()` | Caminatas aleatorias con dos barreras | [#307](https://github.com/spedygiorgio/markovchain/pull/307) |
| `ctmcFromEvents()` | CTMC multidimensionales construidas a partir de eventos | [#308](https://github.com/spedygiorgio/markovchain/pull/308) |
| `thinningChain()` | Cadenas de adelgazamiento binomial / INAR(1) | [#309](https://github.com/spedygiorgio/markovchain/pull/309) |
| `steadyStates()` | Corrección: estado estable real (no complejo) para CTMC | [#311](https://github.com/spedygiorgio/markovchain/pull/311) (en revisión) |

## Proyectos propios

- **[pasoapaso](https://github.com/mauricio1308/pasoapaso)** — ANOVA y regresión desde resúmenes e información incompleta, explicadas paso a paso (salida en español). *Enviado a CRAN.*
- **[tiemposOcupacionCMTC](https://github.com/mauricio1308/tiemposOcupacionCMTC)** — Matriz de ocupación de una CMTC vía la cadena embebida.

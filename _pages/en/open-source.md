---
ref: opensource
permalink: /en/open-source/
title: "Open source"
description: "Open-source contributions by Mauricio Delgado Quintero, including new functions for the markovchain R package on CRAN."
---

## markovchain (R, CRAN)

Contributor (`ctb`) to [markovchain](https://github.com/spedygiorgio/markovchain), the R package for discrete- and continuous-time Markov chains.  
The new functions come from problems I work on in class (inventory, queues, epidemiology, transportation), and the maintainer merged them into the package in December 2026 via PRs [#310](https://github.com/spedygiorgio/markovchain/pull/310), [#312](https://github.com/spedygiorgio/markovchain/pull/312) and [#320](https://github.com/spedygiorgio/markovchain/pull/320) ✅  
The vignette *Inventories, queues and decision processes* applies these functions to published examples (Hillier & Lieberman, Gross et al.) and checks every result against the source.  

| Function | What it does | PR |
|---|---|---|
| `occupationTime()` | Expected occupation times in CTMCs (Van Loan block-matrix exponential) | [#304](https://github.com/spedygiorgio/markovchain/pull/304) |
| `finiteHorizonMDP()` | Finite-horizon, non-homogeneous Markov decision processes (max/min) | [#305](https://github.com/spedygiorgio/markovchain/pull/305) |
| `birthDeathCTMC()` | Birth–death processes with closed-form steady state | [#306](https://github.com/spedygiorgio/markovchain/pull/306) |
| `boundedRandomWalk()` | Random walks between two barriers | [#307](https://github.com/spedygiorgio/markovchain/pull/307) |
| `ctmcFromEvents()` | Multidimensional CTMCs built from events | [#308](https://github.com/spedygiorgio/markovchain/pull/308) |
| `thinningChain()` | Binomial thinning / INAR(1) chains | [#309](https://github.com/spedygiorgio/markovchain/pull/309) |
| `steadyStates()` | Fix: real-valued (not complex) steady state for CTMCs | [#311](https://github.com/spedygiorgio/markovchain/pull/311), via [#312](https://github.com/spedygiorgio/markovchain/pull/312) |
| `occupationTime(discount=)` | Discounted occupation times, including the infinite horizon (resolvent) | [#313](https://github.com/spedygiorgio/markovchain/pull/313) |
| `meanAbsorptionTime()`, `absorptionProbabilities()`, `expectedAbsorptionReward()` | Times, probabilities and rewards until absorption in CTMCs; `ExpectedTime()` to sets of states | [#314](https://github.com/spedygiorgio/markovchain/pull/314) |
| `infiniteHorizonMDP()`, `inducedChain()` | Infinite-horizon MDPs (discounted and average reward) by policy or value iteration | [#315](https://github.com/spedygiorgio/markovchain/pull/315) |
| `dtmcFromEvents()` | Multidimensional discrete-time chains built from events | [#316](https://github.com/spedygiorgio/markovchain/pull/316) |
| `embeddedQueueChain()` | Embedded chains of M/G/1/K and GI/M/1/K queues | [#317](https://github.com/spedygiorgio/markovchain/pull/317) |
| `probabilityatT(method="uniformization")`, `is.CTMCergodic()` | Transient probabilities by uniformization and an ergodicity check for CTMCs | [#319](https://github.com/spedygiorgio/markovchain/pull/319) |

**Under review:** phase-type distributions (with EM fitting), quasi-stationary distributions and delta-method intervals — [#321](https://github.com/spedygiorgio/markovchain/pull/321).

## Personal projects

- **[pasoapaso](https://github.com/mauricio1308/pasoapaso)** — ANOVA and regression from summary statistics and incomplete information, explained step by step (output in Spanish). *Submitted to CRAN.*
- **[tiemposOcupacionCMTC](https://github.com/mauricio1308/tiemposOcupacionCMTC)** — Occupation-time matrix of a CTMC via its embedded chain.

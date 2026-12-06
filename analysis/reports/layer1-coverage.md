# Layer 1: who gets covered, by whom

Snapshot 2026-12-06T19:44:19+00:00 · articles published 2026-05-15 → 2026-12-06 · 31,471 articles · 11,407 mention a tracked politician · 15,274 (article, politician) pairs · 14 outlets.

Interactive version: [`layer1-coverage.html`](./layer1-coverage.html). Method: [`../PLAN.md`](../PLAN.md).

## Key findings

- **Where an outlet's attention sits says nothing about its declared lean** (Spearman −0.18 across the 11 outlets with a lean on the left–right axis, i.e. no relationship). The outlets most tilted toward left-bloc candidates are Le Parisien (−0.54, largely because it barely covers Marine Le Pen) and Marianne (−0.40); the most tilted to the right are Mediapart (+0.82), RFI (+0.40) and France Info (+0.32). Coverage measures attention, not sympathy, which is exactly why layer 2 (tone) is needed.
- **Over-coverage follows two patterns.** *Own family*: Le Figaro → LR (Wauquiez 3.15×, Retailleau 2.13×), L'Obs → Glucksmann 1.61×, L'Humanité and Marianne → Ruffin 2.64× and 2.38×. *Watching the other side*: Mediapart → Darmanin 2.42×, Bardella 1.80×, Le Pen 1.65×; Libération → Wauquiez 2.26×, Zemmour 1.63×; Le Point → Zemmour 2.22×. Which of these is criticism and which is promotion is a layer-2 question; these are hypotheses for now.
- **Mélenchon gets less attention than average from L'Humanité (0.66×) and Mediapart (0.69×)**, average attention from Libération (0.97×), and more from L'Obs (1.26×), Marianne (1.28×), Le Point (1.33×) and L'Express (1.38×).
- **Marine Le Pen splits outlets** more than any other figure: 1.5–2.0× at France Info, RFI, Mediapart and L'Express, but 0.35× at 20 Minutes and 0.13× at Le Parisien (14 headlines in six months). As one of the two largest names in the hard-right bloc, she alone moves several outlets' coverage position.
- **BFM TV spreads its attention most evenly** (effective 9.8 of 13 candidates) and is the outlet that most over-covers the smaller left leaders (Tondelier 1.78×, Faure 1.60×). L'Express (6.1) and Mediapart (6.7) concentrate on a few names.
- **Co-mentions trace the coalition questions**: Philippe + Wauquiez 3.8× what independence predicts, Glucksmann + Faure 3.2×, Philippe + Attal 2.5× (the race for the centre); Bardella + Le Pen is the most frequent pair (365 articles).
- **The patterns are robust to text length**: lifts recomputed on headlines only correlate at 0.92 with the main lifts, so the outlets without summaries (Le Parisien, L'Express) are not distorting the picture.

## How to read

- **Lift** = an outlet's share of its political coverage going to X, divided by the average share across outlets (each outlet weighted equally). 1.00 = typical; 2.00 = twice the typical attention. **Bold** = the 90% bootstrap interval excludes 1.00. (Parentheses) = fewer than 5 pairs expected at baseline: too thin to assess.
- Coverage measures **attention, not sympathy**: an outlet can cover someone a lot because it investigates them. Tone comes in layer 2.
- † = tracked but not a candidate (Macron: cannot run); excluded from blocs, position and concentration.

## Corpus by outlet

| Outlet | Declared lean | Articles | Mention a politician | Rate | Pairs |
|---|---|---|---|---|---|
| L'Humanité | hard-left | 1,478 | 335 | 23% | 422 |
| Le Nouvel Obs | left | 1,026 | 429 | 42% | 573 |
| Libération | left | 2,400 | 1,011 | 42% | 1,335 |
| Mediapart | left | 2,556 | 235 | 9% | 288 |
| Le Monde | centre-left | 3,449 | 937 | 27% | 1,300 |
| 20 Minutes | centre | 1,315 | 528 | 40% | 723 |
| L'Express ‡ | centre | 355 | 173 | 49% | 218 |
| Le Parisien ‡ | centre | 3,135 | 1,088 | 35% | 1,290 |
| France Info | public | 3,688 | 1,499 | 41% | 1,976 |
| RFI | public | 519 | 191 | 37% | 292 |
| BFM TV | centre-right | 8,156 | 3,988 | 49% | 5,522 |
| Le Figaro | centre-right | 594 | 303 | 51% | 407 |
| Le Point | centre-right | 661 | 346 | 52% | 479 |
| Marianne | sovereigntist | 2,139 | 344 | 16% | 449 |

‡ no summaries in the feed (headline only), so fewer mentions are detectable.

## Coverage position (where each outlet's attention sits, left ↔ right)

Mean lean of the candidates an outlet covers (hard-left −3 … hard-right +3), minus the average outlet. Negative = attention tilted toward left-bloc candidates.

| Outlet | Declared lean | Position | 90% interval |
|---|---|---|---|
| Le Parisien | centre | -0.43 | [-0.54, -0.33] |
| Marianne | sovereigntist | -0.37 | [-0.54, -0.17] |
| 20 Minutes | centre | -0.35 | [-0.49, -0.21] |
| Le Nouvel Obs | left | -0.33 | [-0.52, -0.15] |
| Le Point | centre-right | -0.24 | [-0.42, -0.06] |
| Libération | left | -0.16 | [-0.27, -0.06] |
| Le Monde | centre-left | -0.07 | [-0.18, +0.04] |
| L'Humanité | hard-left | +0.10 | [-0.12, +0.33] |
| Le Figaro | centre-right | +0.11 | [-0.08, +0.32] |
| BFM TV | centre-right | +0.11 | [+0.05, +0.16] |
| France Info | public | +0.26 | [+0.16, +0.35] |
| L'Express | centre | +0.29 | [-0.00, +0.56] |
| RFI | public | +0.32 | [+0.07, +0.57] |
| Mediapart | left | +0.74 | [+0.50, +0.99] |

## Bloc lift (eligible candidates grouped by lean)

| Outlet | hard-left | left | centre-left | centre | centre-right | right | hard-right |
|---|---|---|---|---|---|---|---|
| L'Humanité | **0.77** | **1.90** | 0.90 | **0.71** | 1.05 | 0.87 | 1.15 |
| Le Nouvel Obs | **1.26** | 0.89 | **1.40** | **0.81** | **0.80** | **0.64** | 0.98 |
| Libération | 0.99 | **1.31** | 1.13 | **1.17** | **0.83** | **1.15** | **0.83** |
| Mediapart | **0.74** | 0.64 | **0.58** | 0.80 | 1.17 | **0.60** | **1.65** |
| Le Monde | 0.94 | 0.95 | 1.01 | 1.15 | **1.23** | 0.95 | **0.89** |
| 20 Minutes | 1.06 | 1.05 | **1.28** | 1.19 | 1.07 | 1.09 | **0.65** |
| L'Express | 1.20 | **0.37** | **0.75** | **0.63** | 0.84 | 0.82 | **1.43** |
| Le Parisien | **1.16** | 1.11 | 1.13 | 1.09 | 1.10 | **1.27** | **0.57** |
| France Info | **0.82** | 1.07 | 0.91 | 1.10 | 1.04 | **0.71** | **1.25** |
| RFI | 0.84 | **0.62** | 0.95 | 1.11 | 1.10 | 0.90 | **1.18** |
| BFM TV | **0.68** | **1.41** | 1.03 | **1.20** | **1.18** | 1.00 | **0.96** |
| Le Figaro | 1.02 | **0.68** | **0.75** | 0.99 | 0.94 | **1.86** | **0.82** |
| Le Point | **1.27** | 0.79 | 1.07 | 1.02 | 0.88 | **1.36** | **0.71** |
| Marianne | **1.25** | 1.22 | 1.12 | 1.04 | **0.77** | **0.78** | 0.93 |

Baseline share per bloc (equal-weight mean of outlets): hard-left 19%, left 6%, centre-left 14%, centre 9%, centre-right 15%, right 12%, hard-right 26%.

## Politician lift

| Outlet | Jean-Luc Mélenchon | François Ruffin | Marine Tondelier | Olivier Faure | Raphaël Glucksmann | Gabriel Attal | Gérald Darmanin | Édouard Philippe | Bruno Retailleau | David Lisnard | Laurent Wauquiez | Jordan Bardella | Marine Le Pen | Éric Zemmour | Emmanuel Macron† |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| L'Humanité | **0.74** | **2.58** | 1.42 | 1.37 | 0.82 | **0.68** | **1.77** | **0.70** | 0.85 | 0.83 | (0.32) | **1.44** | **0.73** | 1.27 | **1.25** |
| Le Nouvel Obs | **1.29** | 1.19 | 0.77 | 1.23 | **1.54** | 0.84 | 0.94 | **0.75** | **0.68** | **0.70** | (0.23) | 0.99 | 1.06 | 0.75 | 0.84 |
| Libération | 1.01 | **1.43** | **1.32** | 1.24 | **1.13** | **1.20** | **0.52** | 0.97 | **1.33** | 1.04 | **2.19** | 0.94 | **0.65** | 1.32 | **0.84** |
| Mediapart | **0.70** | (0.47) | 0.66 | 0.57 | **0.55** | 0.76 | **2.50** | **0.55** | **0.57** | **0.33** | (1.39) | **1.81** | **1.68** | 1.30 | 1.07 |
| Le Monde | **0.86** | **0.63** | 1.04 | **1.53** | **0.87** | 1.05 | 0.99 | **1.20** | 0.93 | **0.72** | 1.02 | **0.65** | 0.92 | 0.95 | **1.45** |
| 20 Minutes | 1.12 | 1.13 | 1.09 | 1.20 | **1.32** | **1.27** | 0.75 | **1.32** | 1.06 | 1.30 | 0.92 | 0.94 | **0.36** | 0.81 | **0.79** |
| L'Express | **1.30** | (0.62) | **0.29** | **0.19** | 0.87 | **0.69** | 0.69 | 1.04 | 0.75 | 1.08 | (0.00) | 1.30 | **2.02** | (0.00) | **0.57** |
| Le Parisien | **1.19** | 0.79 | 1.27 | 1.06 | 1.08 | 1.12 | 1.04 | 1.11 | 0.96 | **1.80** | **0.52** | **0.84** | **0.13** | 1.20 | **1.15** |
| France Info | **0.80** | **0.72** | **1.23** | 1.07 | **0.83** | 1.07 | 0.95 | 1.03 | **0.62** | **0.78** | 0.67 | 1.06 | **1.52** | 0.79 | 1.06 |
| RFI | **0.81** | (0.23) | 0.76 | 0.99 | 0.97 | 1.08 | 0.92 | 1.12 | 1.12 | 0.80 | (0.00) | 0.94 | **1.56** | 0.92 | 0.92 |
| BFM TV | **0.68** | **1.20** | **1.53** | **1.70** | **0.88** | **1.21** | 0.95 | **1.27** | 1.06 | **0.82** | 1.18 | **0.88** | **1.12** | **0.68** | 0.95 |
| Le Figaro | 0.96 | **0.17** | 0.85 | 0.71 | **0.75** | 0.94 | 0.81 | 1.03 | **2.01** | 1.32 | (3.27) | 0.89 | **0.56** | 0.92 | 1.22 |
| Le Point | **1.31** | 0.57 | 0.92 | 0.95 | 1.14 | 1.06 | **0.44** | 1.09 | **1.33** | **1.81** | (1.39) | **0.63** | **0.70** | **1.90** | **0.69** |
| Marianne | **1.25** | **2.27** | 0.84 | **0.18** | **1.24** | 1.04 | 0.73 | 0.83 | 0.73 | 0.68 | (0.89) | **0.68** | 1.00 | 1.19 | 1.19 |

Baseline share of voice: Jean-Luc Mélenchon 14.8%, François Ruffin 1.5%, Marine Tondelier 3.2%, Olivier Faure 2.4%, Raphaël Glucksmann 9.5%, Gabriel Attal 7.3%, Gérald Darmanin 3.3%, Édouard Philippe 8.8%, Bruno Retailleau 6.1%, David Lisnard 4.3%, Laurent Wauquiez 0.8%, Jordan Bardella 10.2%, Marine Le Pen 11.4%, Éric Zemmour 1.9%, Emmanuel Macron† 14.5%.

Robustness: recomputing lifts on headline-only mentions gives a Spearman correlation of 0.92 with the main lifts across all outlet × politician cells.

## Prominence and concentration

| Outlet | Name in headline | Effective nb of candidates | Top-3 share |
|---|---|---|---|
| L'Humanité | 68% | 10.2 | 41% |
| Le Nouvel Obs | 68% | 8.0 | 52% |
| Libération | 71% | 10.1 | 40% |
| Mediapart | 48% | 7.2 | 57% |
| Le Monde | 64% | 9.8 | 43% |
| 20 Minutes | 78% | 9.0 | 46% |
| L'Express | 100% ‡ | 6.5 | 61% |
| Le Parisien | 100% ‡ | 8.8 | 45% |
| France Info | 70% | 8.7 | 47% |
| RFI | 46% | 8.5 | 46% |
| BFM TV | 74% | 10.2 | 39% |
| Le Figaro | 71% | 9.5 | 43% |
| Le Point | 59% | 8.9 | 44% |
| Marianne | 69% | 8.3 | 50% |

Effective number of candidates = 1 / Σ share² over eligible candidates (14 = perfectly even attention; lower = attention concentrated on a few).

## Most frequent co-mentions (all outlets)

| Pair | Articles | Observed / expected |
|---|---|---|
| Édouard Philippe + Gabriel Attal | 410 | 2.5× |
| Jordan Bardella + Marine Le Pen | 388 | 1.8× |
| Bruno Retailleau + Gabriel Attal | 277 | 2.7× |
| Édouard Philippe + Bruno Retailleau | 253 | 2.0× |
| Jean-Luc Mélenchon + Raphaël Glucksmann | 248 | 1.0× |
| Jean-Luc Mélenchon + Édouard Philippe | 233 | 0.9× |
| Jean-Luc Mélenchon + Marine Le Pen | 214 | 0.7× |
| Raphaël Glucksmann + Olivier Faure | 191 | 3.2× |
| Jean-Luc Mélenchon + Marine Tondelier | 169 | 1.6× |
| Bruno Retailleau + David Lisnard | 154 | 3.0× |
| Édouard Philippe + David Lisnard | 153 | 1.9× |
| Jean-Luc Mélenchon + Gabriel Attal | 144 | 0.7× |
| Marine Le Pen + Édouard Philippe | 128 | 0.6× |
| Gabriel Attal + David Lisnard | 114 | 1.7× |
| Raphaël Glucksmann + Gabriel Attal | 93 | 0.6× |
| Édouard Philippe + Gérald Darmanin | 92 | 1.5× |
| Marine Le Pen + Gabriel Attal | 88 | 0.5× |
| Marine Le Pen + Emmanuel Macron | 83 | 0.2× |
| Gabriel Attal + Emmanuel Macron | 81 | 0.3× |
| Édouard Philippe + Emmanuel Macron | 79 | 0.3× |

## Caveats

- Feeds are samples of each outlet's output, not the full output, and section feeds vs front-page feeds differ (Marianne, Mediapart). All measures are within-outlet shares, which removes volume but not editorial scope.
- Keyword matching misses indirect references ("le leader insoumis", "le chef de l'État"), and the miss rate differs by politician.
- Bootstrap intervals hold the baseline fixed and ignore week-to-week dependence, so they are somewhat optimistic.

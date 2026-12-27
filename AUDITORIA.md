# Auditoria · 2026-12-27 17:20 UTC

**0 de severidad alta · 2 media · 2 baja**

## 🟡 Media

- **[liquidacion]** 11 picks de Premier League sin liquidar tras 29 h (un nombre de equipo que no coincide, o la estadistica que el mercado necesita que la fuente nunca publico)
  - `Aston Villa v Leeds (2026-12-26T12:30)`
  - `Aston Villa v Leeds (2026-12-26T12:30)`
  - `Aston Villa v Leeds (2026-12-26T12:30)`
  - `Everton v Sunderland (2026-12-26T15:00)`
  - `Fulham v Brighton (2026-12-26T15:00)`
  - `Ipswich v Brentford (2026-12-26T15:00)`
- **[cobertura]** sin ODDS_API_KEY no se generan picks de Conference League: football-data solo publica ligas domesticas

## ⚪ Baja

- **[calibracion]** estadisticas/tiros: 68.9% real contra 86.7% predicho sobre 45 (z=-3.52), ya corregido con factor 0.515
- **[valor]** ninguno de los 4 picks con precio supera la cuota justa: valor medio -5.56%. Es lo esperable, pero conviene no apostarlos

## Calibracion

| Corte | n | Predicho | Real | z |
| --- | ---: | ---: | ---: | ---: |
| Todo | 1407 | 80.9% | 81.5% | +0.56 |
| estadisticas/corners-tarjetas | 282 | 86.5% | 88.6% | +1.06 |
| estadisticas/tiros | 45 | 86.7% | 68.9% | -3.52 |
| goles | 496 | 79.2% | 80.8% | +0.92 |
| resultado | 584 | 79.3% | 79.6% | +0.18 |
| banda 0.70-0.75 | 226 | 73.4% | 71.7% | -0.59 |
| banda 0.75-0.80 | 413 | 77.3% | 80.2% | +1.39 |
| banda 0.80-0.85 | 295 | 82.5% | 83.4% | +0.40 |
| banda 0.85-0.90 | 465 | 87.1% | 86.5% | -0.40 |

`z` compara los aciertos contra los que el propio modelo esperaba, con la varianza Poisson-binomial. Entre -2 y +2 es ruido.

## Valor contra bet365

- 4 de 54 picks pendientes traen precio de la casa
- 0 superan la cuota justa · valor medio -5.56%


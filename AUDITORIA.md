# Auditoria · 2026-12-28 21:17 UTC

**1 de severidad alta · 1 media · 3 baja**

## 🔴 Alta

- **[liquidacion]** 14 picks de Premier League sin liquidar tras 57 h (un nombre de equipo que no coincide, o la estadistica que el mercado necesita que la fuente nunca publico)
  - `Aston Villa v Leeds (2026-12-26T12:30)`
  - `Aston Villa v Leeds (2026-12-26T12:30)`
  - `Aston Villa v Leeds (2026-12-26T12:30)`
  - `Everton v Sunderland (2026-12-26T15:00)`
  - `Fulham v Brighton (2026-12-26T15:00)`
  - `Ipswich v Brentford (2026-12-26T15:00)`

## 🟡 Media

- **[cobertura]** sin ODDS_API_KEY no se generan picks de Conference League: football-data solo publica ligas domesticas

## ⚪ Baja

- **[calibracion]** estadisticas/tiros: 68.9% real contra 86.7% predicho sobre 45 (z=-3.52), ya corregido con factor 0.515
- **[valor]** ninguno de los 2 picks con precio supera la cuota justa: valor medio -5.82%. Es lo esperable, pero conviene no apostarlos
- **[cobertura]** ningun pick para hoy (2026-12-28)

## Calibracion

| Corte | n | Predicho | Real | z |
| --- | ---: | ---: | ---: | ---: |
| Todo | 1411 | 80.9% | 81.6% | +0.61 |
| estadisticas/corners-tarjetas | 282 | 86.5% | 88.6% | +1.06 |
| estadisticas/tiros | 45 | 86.7% | 68.9% | -3.52 |
| goles | 498 | 79.2% | 80.9% | +0.97 |
| resultado | 586 | 79.3% | 79.7% | +0.22 |
| banda 0.70-0.75 | 227 | 73.4% | 71.8% | -0.55 |
| banda 0.75-0.80 | 414 | 77.3% | 80.2% | +1.42 |
| banda 0.80-0.85 | 296 | 82.5% | 83.5% | +0.43 |
| banda 0.85-0.90 | 466 | 87.1% | 86.5% | -0.38 |

`z` compara los aciertos contra los que el propio modelo esperaba, con la varianza Poisson-binomial. Entre -2 y +2 es ruido.

## Valor contra bet365

- 2 de 50 picks pendientes traen precio de la casa
- 0 superan la cuota justa · valor medio -5.82%


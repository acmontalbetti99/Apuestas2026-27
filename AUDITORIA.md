# Auditoria · 2026-12-30 18:12 UTC

**0 de severidad alta · 2 media · 2 baja**

## 🟡 Media

- **[liquidacion]** 3 picks de Premier League sin liquidar tras 23 h (un nombre de equipo que no coincide, o la estadistica que el mercado necesita que la fuente nunca publico)
  - `Tottenham v Brighton (2026-12-29T19:30)`
  - `Hull v Leeds (2026-12-29T19:30)`
  - `Everton v Manchester City (2026-12-29T20:15)`
- **[cobertura]** sin ODDS_API_KEY no se generan picks de Conference League: football-data solo publica ligas domesticas

## ⚪ Baja

- **[calibracion]** estadisticas/tiros: 68.9% real contra 86.7% predicho sobre 45 (z=-3.52), ya corregido con factor 0.515
- **[valor]** ninguno de los 7 picks con precio supera la cuota justa: valor medio -4.91%. Es lo esperable, pero conviene no apostarlos

## Calibracion

| Corte | n | Predicho | Real | z |
| --- | ---: | ---: | ---: | ---: |
| Todo | 1431 | 81.0% | 81.5% | +0.58 |
| estadisticas/corners-tarjetas | 292 | 86.5% | 88.7% | +1.10 |
| estadisticas/tiros | 45 | 86.7% | 68.9% | -3.52 |
| goles | 503 | 79.2% | 80.7% | +0.86 |
| resultado | 591 | 79.3% | 79.7% | +0.24 |
| banda 0.70-0.75 | 230 | 73.4% | 71.7% | -0.58 |
| banda 0.75-0.80 | 419 | 77.3% | 80.2% | +1.42 |
| banda 0.80-0.85 | 299 | 82.5% | 83.3% | +0.36 |
| banda 0.85-0.90 | 475 | 87.1% | 86.5% | -0.35 |

`z` compara los aciertos contra los que el propio modelo esperaba, con la varianza Poisson-binomial. Entre -2 y +2 es ruido.

## Valor contra bet365

- 7 de 60 picks pendientes traen precio de la casa
- 0 superan la cuota justa · valor medio -4.91%


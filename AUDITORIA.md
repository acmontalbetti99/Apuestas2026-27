# Auditoria · 2026-12-29 18:27 UTC

**0 de severidad alta · 1 media · 2 baja**

## 🟡 Media

- **[cobertura]** sin ODDS_API_KEY no se generan picks de Conference League: football-data solo publica ligas domesticas

## ⚪ Baja

- **[calibracion]** estadisticas/tiros: 68.9% real contra 86.7% predicho sobre 45 (z=-3.52), ya corregido con factor 0.515
- **[valor]** ninguno de los 10 picks con precio supera la cuota justa: valor medio -5.02%. Es lo esperable, pero conviene no apostarlos

## Calibracion

| Corte | n | Predicho | Real | z |
| --- | ---: | ---: | ---: | ---: |
| Todo | 1425 | 81.0% | 81.6% | +0.63 |
| estadisticas/corners-tarjetas | 292 | 86.5% | 88.7% | +1.10 |
| estadisticas/tiros | 45 | 86.7% | 68.9% | -3.52 |
| goles | 500 | 79.2% | 80.8% | +0.90 |
| resultado | 588 | 79.3% | 79.8% | +0.28 |
| banda 0.70-0.75 | 229 | 73.4% | 72.0% | -0.47 |
| banda 0.75-0.80 | 416 | 77.3% | 80.0% | +1.35 |
| banda 0.80-0.85 | 297 | 82.5% | 83.5% | +0.45 |
| banda 0.85-0.90 | 475 | 87.1% | 86.5% | -0.35 |

`z` compara los aciertos contra los que el propio modelo esperaba, con la varianza Poisson-binomial. Entre -2 y +2 es ruido.

## Valor contra bet365

- 10 de 66 picks pendientes traen precio de la casa
- 0 superan la cuota justa · valor medio -5.02%


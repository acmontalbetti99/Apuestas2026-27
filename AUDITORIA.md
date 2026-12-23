# Auditoria · 2026-12-23 17:45 UTC

**0 de severidad alta · 1 media · 3 baja**

## 🟡 Media

- **[cobertura]** sin ODDS_API_KEY no se generan picks de Conference League: football-data solo publica ligas domesticas

## ⚪ Baja

- **[calibracion]** estadisticas/tiros: 68.9% real contra 86.7% predicho sobre 45 (z=-3.52), ya corregido con factor 0.515
- **[valor]** ningun pick pendiente trae precio de bet365: sin eso no se puede saber cual tiene valor de verdad
- **[cobertura]** ningun pick para hoy (2026-12-23)

## Calibracion

| Corte | n | Predicho | Real | z |
| --- | ---: | ---: | ---: | ---: |
| Todo | 1395 | 81.0% | 81.5% | +0.52 |
| estadisticas/corners-tarjetas | 282 | 86.5% | 88.6% | +1.06 |
| estadisticas/tiros | 45 | 86.7% | 68.9% | -3.52 |
| goles | 490 | 79.2% | 80.8% | +0.90 |
| resultado | 578 | 79.3% | 79.6% | +0.15 |
| banda 0.70-0.75 | 226 | 73.4% | 71.7% | -0.59 |
| banda 0.75-0.80 | 405 | 77.2% | 80.0% | +1.32 |
| banda 0.80-0.85 | 291 | 82.5% | 83.5% | +0.44 |
| banda 0.85-0.90 | 465 | 87.1% | 86.5% | -0.40 |

`z` compara los aciertos contra los que el propio modelo esperaba, con la varianza Poisson-binomial. Entre -2 y +2 es ruido.

## Valor contra bet365

- 0 de 36 picks pendientes traen precio de la casa


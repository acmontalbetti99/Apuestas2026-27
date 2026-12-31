# Auditoria · 2026-12-31 18:22 UTC

**0 de severidad alta · 1 media · 3 baja**

## 🟡 Media

- **[cobertura]** sin ODDS_API_KEY no se generan picks de Conference League: football-data solo publica ligas domesticas

## ⚪ Baja

- **[calibracion]** estadisticas/tiros: 68.9% real contra 86.7% predicho sobre 45 (z=-3.52), ya corregido con factor 0.515
- **[valor]** ningun pick pendiente trae precio de bet365: sin eso no se puede saber cual tiene valor de verdad
- **[cobertura]** ningun pick para hoy (2026-12-31)

## Calibracion

| Corte | n | Predicho | Real | z |
| --- | ---: | ---: | ---: | ---: |
| Todo | 1455 | 81.0% | 81.6% | +0.60 |
| estadisticas/corners-tarjetas | 302 | 86.5% | 88.1% | +0.79 |
| estadisticas/tiros | 45 | 86.7% | 68.9% | -3.52 |
| goles | 510 | 79.2% | 81.0% | +1.02 |
| resultado | 598 | 79.3% | 79.8% | +0.29 |
| banda 0.70-0.75 | 233 | 73.4% | 71.7% | -0.61 |
| banda 0.75-0.80 | 424 | 77.3% | 80.4% | +1.55 |
| banda 0.80-0.85 | 304 | 82.5% | 83.5% | +0.49 |
| banda 0.85-0.90 | 486 | 87.1% | 86.2% | -0.56 |

`z` compara los aciertos contra los que el propio modelo esperaba, con la varianza Poisson-binomial. Entre -2 y +2 es ruido.

## Valor contra bet365

- 0 de 36 picks pendientes traen precio de la casa


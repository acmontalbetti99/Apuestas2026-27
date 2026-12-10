# Auditoria · 2026-12-10 01:14 UTC

**0 de severidad alta · 1 media · 2 baja**

## 🟡 Media

- **[cobertura]** sin ODDS_API_KEY no se generan picks de Champions League: football-data solo publica ligas domesticas

## ⚪ Baja

- **[calibracion]** estadisticas/tiros: 68.9% real contra 86.7% predicho sobre 45 (z=-3.52), ya corregido con factor 0.515
- **[valor]** ningun pick pendiente trae precio de bet365: sin eso no se puede saber cual tiene valor de verdad

## Calibracion

| Corte | n | Predicho | Real | z |
| --- | ---: | ---: | ---: | ---: |
| Todo | 1069 | 81.0% | 80.2% | -0.69 |
| estadisticas/corners-tarjetas | 207 | 86.5% | 87.4% | +0.41 |
| estadisticas/tiros | 45 | 86.7% | 68.9% | -3.52 |
| goles | 364 | 79.1% | 79.4% | +0.14 |
| resultado | 453 | 79.5% | 78.6% | -0.46 |
| banda 0.70-0.75 | 171 | 73.5% | 70.2% | -0.97 |
| banda 0.75-0.80 | 310 | 77.2% | 79.3% | +0.90 |
| banda 0.80-0.85 | 220 | 82.6% | 81.8% | -0.29 |
| banda 0.85-0.90 | 360 | 87.1% | 84.7% | -1.35 |

`z` compara los aciertos contra los que el propio modelo esperaba, con la varianza Poisson-binomial. Entre -2 y +2 es ruido.

## Valor contra bet365

- 0 de 72 picks pendientes traen precio de la casa


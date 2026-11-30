# Auditoria · 2026-11-30 23:46 UTC

**0 de severidad alta · 0 media · 2 baja**

## ⚪ Baja

- **[calibracion]** estadisticas/tiros: 68.9% real contra 86.7% predicho sobre 45 (z=-3.52), ya corregido con factor 0.515
- **[valor]** ningun pick pendiente trae precio de bet365: sin eso no se puede saber cual tiene valor de verdad

## Calibracion

| Corte | n | Predicho | Real | z |
| --- | ---: | ---: | ---: | ---: |
| Todo | 880 | 80.9% | 80.5% | -0.31 |
| estadisticas/corners-tarjetas | 154 | 86.5% | 86.4% | -0.03 |
| estadisticas/tiros | 45 | 86.7% | 68.9% | -3.52 |
| goles | 296 | 78.9% | 79.4% | +0.23 |
| resultado | 385 | 79.5% | 80.3% | +0.38 |
| banda 0.70-0.75 | 153 | 73.5% | 72.5% | -0.25 |
| banda 0.75-0.80 | 252 | 77.3% | 80.6% | +1.25 |
| banda 0.80-0.85 | 172 | 82.6% | 80.8% | -0.61 |
| banda 0.85-0.90 | 295 | 87.1% | 84.4% | -1.37 |

`z` compara los aciertos contra los que el propio modelo esperaba, con la varianza Poisson-binomial. Entre -2 y +2 es ruido.

## Valor contra bet365

- 0 de 57 picks pendientes traen precio de la casa


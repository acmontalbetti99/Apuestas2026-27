# Auditoria · 2026-12-08 00:12 UTC

**0 de severidad alta · 0 media · 2 baja**

## ⚪ Baja

- **[calibracion]** estadisticas/tiros: 68.9% real contra 86.7% predicho sobre 45 (z=-3.52), ya corregido con factor 0.515
- **[valor]** ningun pick pendiente trae precio de bet365: sin eso no se puede saber cual tiene valor de verdad

## Calibracion

| Corte | n | Predicho | Real | z |
| --- | ---: | ---: | ---: | ---: |
| Todo | 1033 | 81.0% | 80.5% | -0.45 |
| estadisticas/corners-tarjetas | 207 | 86.5% | 87.4% | +0.41 |
| estadisticas/tiros | 45 | 86.7% | 68.9% | -3.52 |
| goles | 346 | 78.8% | 79.2% | +0.16 |
| resultado | 435 | 79.5% | 79.3% | -0.09 |
| banda 0.70-0.75 | 167 | 73.4% | 71.3% | -0.64 |
| banda 0.75-0.80 | 300 | 77.2% | 79.7% | +1.00 |
| banda 0.80-0.85 | 204 | 82.5% | 82.3% | -0.07 |
| banda 0.85-0.90 | 354 | 87.1% | 84.5% | -1.47 |

`z` compara los aciertos contra los que el propio modelo esperaba, con la varianza Poisson-binomial. Entre -2 y +2 es ruido.

## Valor contra bet365

- 0 de 108 picks pendientes traen precio de la casa


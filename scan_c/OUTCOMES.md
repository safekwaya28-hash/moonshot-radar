# OUTCOMES — qué pasó después de cada decisión (incluidas las descartadas)
**2026-12-01 03:15 UTC** · 2552 monedas seguidas · la decisión original nunca se cambia

| Escáner | Decisión | Monedas | con 24h | Mediana MC 24h / inicial | Muertas a 24h (≤ −50%) | Máx. ≥2x | ≥5x | ≥10x | 2x antes de −30% | 5x antes de −50% | 10x antes de −70% |
|---|---|---|---|---|---|---|---|---|---|---|---|
| A | NO | 1 | 1 | 1.00x | 0% | 0% | 0% | 0% | 0% (n=1) | 0% (n=1) | — |
| B | DESCARTAR | 1409 | 842 | 0.32x | 74% | 23% | 5% | 2% | 4% (n=1313) | 3% (n=1302) | 2% (n=954) |
| B | FUERA | 173 | 134 | 0.43x | 80% | 47% | 9% | 2% | 8% (n=137) | 8% (n=131) | 17% (n=18) |
| B | WATCH | 655 | 496 | 0.25x | 90% | 37% | 11% | 5% | 11% (n=500) | 8% (n=496) | 6% (n=385) |
| C-meta | 🟡 META ACTIVÁNDOSE | 313 | 180 | 0.86x | 28% | 24% | 7% | 2% | 41% (n=99) | 25% (n=65) | 10% (n=39) |
| C-meta | 🟢 CANDIDATA | 1 | 1 | 0.03x | 100% | 0% | 0% | 0% | 0% (n=1) | 0% (n=1) | 0% (n=1) |

## ¿Qué filtro mata ganadoras? (descartadas por motivo)

| Motivo del descarte | Monedas | con 24h | Mediana 24h | Muertas a 24h | Máx. ≥5x | ≥10x | 2x antes de −30% | 5x antes de −50% | 10x antes de −70% |
|---|---|---|---|---|---|---|---|---|---|
| concentración | 908 | 381 | 0.47x | 52% | 4% | 1% | 2% (n=839) | 1% (n=833) | 1% (n=646) |
| dev vendió | 276 | 251 | 0.27x | 92% | 8% | 3% | 8% (n=257) | 4% (n=253) | 5% (n=164) |
| compras en el bloque de creación | 211 | 196 | 0.27x | 91% | 7% | 3% | 9% (n=203) | 5% (n=202) | 4% (n=136) |
| volumen en bucle | 12 | 12 | 0.34x | 92% | 8% | 8% | 17% (n=12) | 0% (n=12) | 0% (n=6) |
| impuesto modificable | 7 | 7 | 0.64x | 29% | 0% | 0% | 14% (n=7) | 0% (n=5) | 0% (n=5) |
| snipers | 2 | 2 | 0.16x | 100% | 0% | 0% | 0% (n=2) | 0% (n=2) | 0% (n=2) |
| puede crear tokens | 2 | 2 | 0.98x | 0% | 0% | 0% | — | — | — |
| extensión peligrosa | 1 | 1 | 1.00x | 0% | 0% | 0% | 0% (n=1) | 0% (n=1) | — |

Lectura: un filtro es bueno si sus descartadas mueren mucho y casi nunca hacen ≥5x. Si un motivo tiene muchas ≥5x, ese filtro está matando ganadoras y hay que revisarlo. Con < 30 monedas por fila, todavía es ruido.
Máximo = velas de 1 h desde la decisión cuando hay; si no, el máximo observado en las pasadas (puede quedarse corto).
**"2x antes de −30%"** es la métrica operable: de las que ya se resolvieron, % que llegó al objetivo ANTES de caer al stop (si ambos ocurren en la misma vela de 1 h, cuenta como stop). Un 10x que antes cayó −80% no cuenta como operable.

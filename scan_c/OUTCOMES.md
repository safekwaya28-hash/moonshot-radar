# OUTCOMES — qué pasó después de cada decisión (incluidas las descartadas)
**2026-12-24 03:24 UTC** · 2852 monedas seguidas · la decisión original nunca se cambia

| Escáner | Decisión | Monedas | con 24h | Mediana MC 24h / inicial | Muertas a 24h (≤ −50%) | Máx. ≥2x | ≥5x | ≥10x | 2x antes de −30% | 5x antes de −50% | 10x antes de −70% |
|---|---|---|---|---|---|---|---|---|---|---|---|
| A | NO | 1 | 1 | 1.00x | 0% | 0% | 0% | 0% | 0% (n=1) | 0% (n=1) | — |
| B | DESCARTAR | 1634 | 923 | 0.32x | 74% | 22% | 5% | 2% | 5% (n=1524) | 2% (n=1513) | 2% (n=1164) |
| B | FUERA | 193 | 153 | 0.42x | 82% | 47% | 10% | 2% | 8% (n=156) | 8% (n=150) | 8% (n=37) |
| B | WATCH | 701 | 533 | 0.24x | 90% | 37% | 11% | 5% | 11% (n=538) | 8% (n=534) | 6% (n=423) |
| C-meta | 🟡 META ACTIVÁNDOSE | 322 | 186 | 0.85x | 30% | 25% | 7% | 2% | 42% (n=105) | 24% (n=70) | 12% (n=43) |
| C-meta | 🟢 CANDIDATA | 1 | 1 | 0.03x | 100% | 0% | 0% | 0% | 0% (n=1) | 0% (n=1) | 0% (n=1) |

## ¿Qué filtro mata ganadoras? (descartadas por motivo)

| Motivo del descarte | Monedas | con 24h | Mediana 24h | Muertas a 24h | Máx. ≥5x | ≥10x | 2x antes de −30% | 5x antes de −50% | 10x antes de −70% |
|---|---|---|---|---|---|---|---|---|---|
| concentración | 1098 | 434 | 0.45x | 53% | 4% | 1% | 2% (n=1021) | 1% (n=1015) | 1% (n=827) |
| dev vendió | 305 | 275 | 0.26x | 92% | 7% | 3% | 8% (n=282) | 4% (n=278) | 5% (n=189) |
| compras en el bloque de creación | 217 | 200 | 0.26x | 92% | 8% | 3% | 9% (n=207) | 5% (n=206) | 4% (n=140) |
| volumen en bucle | 12 | 12 | 0.34x | 92% | 8% | 8% | 17% (n=12) | 0% (n=12) | 0% (n=6) |
| impuesto modificable | 8 | 8 | 0.58x | 38% | 0% | 0% | 12% (n=8) | 0% (n=6) | 0% (n=6) |
| snipers | 2 | 2 | 0.16x | 100% | 0% | 0% | 0% (n=2) | 0% (n=2) | 0% (n=2) |
| puede crear tokens | 2 | 2 | 0.98x | 0% | 0% | 0% | — | — | — |
| extensión peligrosa | 1 | 1 | 1.00x | 0% | 0% | 0% | 0% (n=1) | 0% (n=1) | — |

Lectura: un filtro es bueno si sus descartadas mueren mucho y casi nunca hacen ≥5x. Si un motivo tiene muchas ≥5x, ese filtro está matando ganadoras y hay que revisarlo. Con < 30 monedas por fila, todavía es ruido.
Máximo = velas de 1 h desde la decisión cuando hay; si no, el máximo observado en las pasadas (puede quedarse corto).
**"2x antes de −30%"** es la métrica operable: de las que ya se resolvieron, % que llegó al objetivo ANTES de caer al stop (si ambos ocurren en la misma vela de 1 h, cuenta como stop). Un 10x que antes cayó −80% no cuenta como operable.

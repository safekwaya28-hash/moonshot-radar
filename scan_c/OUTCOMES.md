# OUTCOMES — qué pasó después de cada decisión (incluidas las descartadas)
**2026-12-26 15:23 UTC** · 2896 monedas seguidas · la decisión original nunca se cambia

| Escáner | Decisión | Monedas | con 24h | Mediana MC 24h / inicial | Muertas a 24h (≤ −50%) | Máx. ≥2x | ≥5x | ≥10x | 2x antes de −30% | 5x antes de −50% | 10x antes de −70% |
|---|---|---|---|---|---|---|---|---|---|---|---|
| A | NO | 1 | 1 | 1.00x | 0% | 0% | 0% | 0% | 0% (n=1) | 0% (n=1) | — |
| B | DESCARTAR | 1672 | 937 | 0.32x | 73% | 22% | 5% | 2% | 5% (n=1560) | 2% (n=1549) | 2% (n=1200) |
| B | FUERA | 193 | 154 | 0.42x | 82% | 47% | 10% | 2% | 8% (n=156) | 8% (n=150) | 8% (n=37) |
| B | WATCH | 707 | 538 | 0.24x | 90% | 37% | 11% | 5% | 11% (n=543) | 8% (n=539) | 6% (n=428) |
| C-meta | 🟡 META ACTIVÁNDOSE | 322 | 186 | 0.85x | 30% | 25% | 7% | 2% | 42% (n=105) | 24% (n=70) | 12% (n=43) |
| C-meta | 🟢 CANDIDATA | 1 | 1 | 0.03x | 100% | 0% | 0% | 0% | 0% (n=1) | 0% (n=1) | 0% (n=1) |

## ¿Qué filtro mata ganadoras? (descartadas por motivo)

| Motivo del descarte | Monedas | con 24h | Mediana 24h | Muertas a 24h | Máx. ≥5x | ≥10x | 2x antes de −30% | 5x antes de −50% | 10x antes de −70% |
|---|---|---|---|---|---|---|---|---|---|
| concentración | 1132 | 444 | 0.45x | 52% | 4% | 1% | 3% (n=1054) | 1% (n=1048) | 1% (n=860) |
| dev vendió | 309 | 279 | 0.26x | 92% | 8% | 3% | 8% (n=285) | 4% (n=281) | 5% (n=192) |
| compras en el bloque de creación | 217 | 200 | 0.26x | 92% | 8% | 3% | 9% (n=207) | 5% (n=206) | 4% (n=140) |
| volumen en bucle | 12 | 12 | 0.34x | 92% | 8% | 8% | 17% (n=12) | 0% (n=12) | 0% (n=6) |
| impuesto modificable | 8 | 8 | 0.58x | 38% | 0% | 0% | 12% (n=8) | 0% (n=6) | 0% (n=6) |
| snipers | 2 | 2 | 0.16x | 100% | 0% | 0% | 0% (n=2) | 0% (n=2) | 0% (n=2) |
| puede crear tokens | 2 | 2 | 0.98x | 0% | 0% | 0% | — | — | — |
| extensión peligrosa | 1 | 1 | 1.00x | 0% | 0% | 0% | 0% (n=1) | 0% (n=1) | — |

Lectura: un filtro es bueno si sus descartadas mueren mucho y casi nunca hacen ≥5x. Si un motivo tiene muchas ≥5x, ese filtro está matando ganadoras y hay que revisarlo. Con < 30 monedas por fila, todavía es ruido.
Máximo = velas de 1 h desde la decisión cuando hay; si no, el máximo observado en las pasadas (puede quedarse corto).
**"2x antes de −30%"** es la métrica operable: de las que ya se resolvieron, % que llegó al objetivo ANTES de caer al stop (si ambos ocurren en la misma vela de 1 h, cuenta como stop). Un 10x que antes cayó −80% no cuenta como operable.

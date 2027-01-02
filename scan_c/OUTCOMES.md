# OUTCOMES — qué pasó después de cada decisión (incluidas las descartadas)
**2027-01-02 14:06 UTC** · 3022 monedas seguidas · la decisión original nunca se cambia

| Escáner | Decisión | Monedas | con 24h | Mediana MC 24h / inicial | Muertas a 24h (≤ −50%) | Máx. ≥2x | ≥5x | ≥10x | 2x antes de −30% | 5x antes de −50% | 10x antes de −70% |
|---|---|---|---|---|---|---|---|---|---|---|---|
| A | NO | 1 | 1 | 1.00x | 0% | 0% | 0% | 0% | 0% (n=1) | 0% (n=1) | — |
| B | DESCARTAR | 1769 | 966 | 0.31x | 73% | 22% | 5% | 2% | 4% (n=1652) | 2% (n=1641) | 2% (n=1292) |
| B | FUERA | 200 | 160 | 0.42x | 83% | 47% | 10% | 2% | 8% (n=163) | 8% (n=157) | 7% (n=44) |
| B | WATCH | 725 | 548 | 0.24x | 90% | 38% | 11% | 5% | 11% (n=555) | 8% (n=551) | 6% (n=439) |
| C-meta | 🟡 META ACTIVÁNDOSE | 326 | 186 | 0.85x | 30% | 25% | 7% | 2% | 42% (n=106) | 24% (n=70) | 12% (n=43) |
| C-meta | 🟢 CANDIDATA | 1 | 1 | 0.03x | 100% | 0% | 0% | 0% | 0% (n=1) | 0% (n=1) | 0% (n=1) |

## ¿Qué filtro mata ganadoras? (descartadas por motivo)

| Motivo del descarte | Monedas | con 24h | Mediana 24h | Muertas a 24h | Máx. ≥5x | ≥10x | 2x antes de −30% | 5x antes de −50% | 10x antes de −70% |
|---|---|---|---|---|---|---|---|---|---|
| concentración | 1215 | 465 | 0.44x | 53% | 3% | 1% | 2% (n=1135) | 1% (n=1129) | 1% (n=941) |
| dev vendió | 323 | 287 | 0.25x | 93% | 8% | 3% | 8% (n=296) | 4% (n=292) | 4% (n=203) |
| compras en el bloque de creación | 217 | 200 | 0.26x | 92% | 8% | 3% | 9% (n=207) | 5% (n=206) | 4% (n=140) |
| volumen en bucle | 12 | 12 | 0.34x | 92% | 8% | 8% | 17% (n=12) | 0% (n=12) | 0% (n=6) |
| impuesto modificable | 8 | 8 | 0.58x | 38% | 0% | 0% | 12% (n=8) | 0% (n=6) | 0% (n=6) |
| snipers | 2 | 2 | 0.16x | 100% | 0% | 0% | 0% (n=2) | 0% (n=2) | 0% (n=2) |
| puede crear tokens | 2 | 2 | 0.98x | 0% | 0% | 0% | — | — | — |
| extensión peligrosa | 1 | 1 | 1.00x | 0% | 0% | 0% | 0% (n=1) | 0% (n=1) | — |

Lectura: un filtro es bueno si sus descartadas mueren mucho y casi nunca hacen ≥5x. Si un motivo tiene muchas ≥5x, ese filtro está matando ganadoras y hay que revisarlo. Con < 30 monedas por fila, todavía es ruido.
Máximo = velas de 1 h desde la decisión cuando hay; si no, el máximo observado en las pasadas (puede quedarse corto).
**"2x antes de −30%"** es la métrica operable: de las que ya se resolvieron, % que llegó al objetivo ANTES de caer al stop (si ambos ocurren en la misma vela de 1 h, cuenta como stop). Un 10x que antes cayó −80% no cuenta como operable.

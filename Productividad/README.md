# Productividad — Auditoría de tiempo y límites

Carpeta obligatoria de **trazabilidad operativa** de Movies_PRO.

## Propósito

Registrar el **tiempo empleado** y el **resultado** de cada ejecución que llegue a **ACCEPT** (o a FAIL documentado con esfuerzo significativo), para:

1. **Auditar** esfuerzo real vs. estimado.
2. Obtener **trazabilidad detallada** (quién / qué fase / qué máquina / qué entregable).
3. **Ubicar límites** de hardware, pipeline y proceso (render, preview, evidencia).
4. **Mejorar** planes siguientes con datos, no con intuición.

## Qué se registra

Solo ciclos con:
- Spec `S1-MP-*` identificada, **o**
- Esfuerzo ≥ ~15 min de agente/humano con artefacto generado, **y**
- Estado final: `ACCEPT` | `FAIL` | `BLOCKED` (con causa).

No se registran exploraciones triviales sin salida.

## Estructura

```
Productividad/
├── README.md                 # Este archivo (el agente lo lee siempre)
├── REGISTRO.md               # Índice maestro cronológico
├── hardware_baseline.md      # Límites conocidos de la máquina de trabajo
├── templates/
│   └── ENTRADA_CICLO.md      # Plantilla por ciclo
└── ciclos/
    └── YYYY/
        └── S1-MP-XXX_<tema>_<YYYYMMDD>.md
```

## Flujo obligatorio del agente

1. **Al inicio de un ciclo** (tras DISCOVER): anotar `inicio_utc` y `inicio_local` en borrador o en el plan.
2. **Al cerrar con ACCEPT / FAIL / BLOCKED**: crear entrada en `Productividad/ciclos/...` desde la plantilla y **añadir fila** en `REGISTRO.md`.
3. Actualizar `hardware_baseline.md` solo si aparece un **límite nuevo medido** (ej. “render 180s a 720p ≈ N min en i7-7500U”).

## Campos mínimos de cada entrada

| Campo | Descripción |
|-------|-------------|
| `id_ciclo` | Ej. S1-MP-001-pilot-20261230 |
| `spec` | Ruta de la FEATURE_SPEC |
| `tema` | Ej. bosque-codicia |
| `inicio` / `fin` | ISO-8601 (UTC y nota de zona local) |
| `duracion_min` | Minutos totales del ciclo |
| `fases_min` | Opcional: DISCOVER, PLAN, IMPLEMENT, RENDER, VERIFY |
| `resultado` | ACCEPT / FAIL / BLOCKED |
| `entregable` | Ruta del mp4 u artefacto principal |
| `hardware` | Resumen o “ver hardware_baseline” |
| `cuellos_botella` | Lista factual (CPU, disco, concurrency, etc.) |
| `lecciones` | 1–5 bullets accionables |
| `evidencia` | Ruta del manifiesto de evidencia |

## Relación con Soluctions1

- La evidencia de **calidad del video** vive en `knowledge/evidence/`.
- La evidencia de **esfuerzo y límites** vive aquí.
- Un ACCEPT de producto **no** está completo para auditoría interna si falta la entrada de Productividad del mismo id.

## Lectura obligatoria

Todo agente que opere Movies_PRO debe leer este `Productividad/README.md` y el `REGISTRO.md` vigente en DISCOVER, y escribir al cerrar el ciclo.

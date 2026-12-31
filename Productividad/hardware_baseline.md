# Hardware baseline — máquina de trabajo del operador

Fuente: inventario declarado 2026-12-30. Actualizar solo con **mediciones** nuevas.

## FACT (inventario)

| Componente | Valor |
|------------|--------|
| CPU | Intel Core i7-7500U @ 2.70 GHz — 2 núcleos / 4 hilos |
| GPU | AMD Radeon R7 M440 + Intel HD Graphics 620 |
| RAM | *(no reportada en inventario; OPEN si falta)* |
| Disco C: libre | ~24.2 GB (de ~223 GB) |
| OS | Windows (VS Code 1.151.1) |
| Node | v24.21.0 |
| npm | 11.19.0 |
| ffmpeg / ffprobe | 9.1-essentials (gyan) |
| Blender | 5.3.0 — `C:\Program Files\Blender Foundation\Blender 5.3` |
| Git | 2.54.0.windows.1 |
| Remotion | 4.0.553 (disponible vía npm) |

## Encode

- **Preferido en esta máquina**: `libx264` (CPU).
- Encoders listados en ffmpeg incluyen nvenc/amf/qsv; **no asumir NVENC usable** con esta GPU.
- Concurrency de render Remotion recomendada: **1** (evitar thrashing en 2C/4T).

## Límites medidos (rellenar tras ciclos)

| Escenario | Resolución / fps | Duración video | Tiempo wall-clock | Notas |
|-----------|------------------|----------------|-------------------|-------|
| *(pendiente S1-MP-001 pilot)* | | | | |

## Reglas derivadas (DECISION hasta nueva medición)

1. Pilot máximo orientativo: **90–180 s** antes del primer ACCEPT.
2. Preferir **1280×720 @ 24 fps** si preview 1080p es inestable.
3. No acumular EXR ni frames de evidencia ilimitados; borrar intermedios tras manifiesto.
4. Espacio libre objetivo antes de render largo: **≥ 15 GB** en el disco de salida.

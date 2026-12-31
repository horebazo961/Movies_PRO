# FEATURE_SPEC — S1-MP-001 bosque-codicia (SAVIA)

## Metadatos
- **Identificador**: S1-MP-001
- **Título**: SAVIA — cortometraje bosque-codicia
- **Versión**: 0.1.0
- **Fecha**: 2026-12-30
- **Riesgo**: R2
- **Prioridad**: P0 (primer cortometraje del pipeline)
- **Guion fuente**: `scripts/bosque-codicia/guion.md` (humano — única fuente narrativa)
- **Framework**: Soluctions1 S1-0.1.0

## 1. Descripción
Producir el **primer cortometraje de prueba** del pipeline Movies_PRO a partir del guion SAVIA, en fases:
1. **Pilot vertical slice** (90–180 s) que demuestre: intro + primer corte de savia + primer olvido de palabra (escenas 1 + 6 condensadas o equivalentes semánticos).
2. Luego expansión hacia el metraje completo 10–12 min solo si el pilot pasa VERIFY.

## 2. Justificación
Validar el pipeline Remotion (+ ffmpeg evidencia) en hardware modest (i7-7500U, Radeon R7 M440 / HD 620, ~24 GB libres) antes de comprometer un render largo.

## 3. Constraints de hardware (FACT de inventario)
- CPU: Intel i7-7500U (2C/4T)
- GPU: AMD Radeon R7 M440 + Intel HD Graphics 620
- Disco libre C: ~24 GB
- Node 24 / npm 11, ffmpeg 9.1, Blender 5.3, Git, Remotion 4.x disponible vía npm
- **Encode preferido**: `libx264` (CPU). No asumir NVENC usable en esta máquina.
- **Resolución pilot**: 1080×1920 (vertical) o 1280×720 (horizontal) — elegir una y fijarla en plan; preferir 1280×720 si preview es inestable.
- **FPS pilot**: 24
- No almacenar EXR masivos; limpiar `renders/` intermedios.

## 4. Criterios de aceptación (pilot)

| ID | Criterio | Método | Evidencia |
|----|----------|--------|-----------|
| S1-MP-001-CA1 | Guion no inventado: todo diálogo/plot del pilot deriva de `guion.md` | Revisión cruzada | evidence markdown |
| S1-MP-001-CA2 | Venas fosforescentes leídas como *pulso* (no solo glow genérico) en ≥1 plano | Frames | frames PNG |
| S1-MP-001-CA3 | Primer olvido de palabra de Ramiro visible (pausa + frase incompleta) | Reproducción + frames | |
| S1-MP-001-CA4 | MP4 reproduce; duración 90–180 s; 24 fps; codec h264 | ffprobe | log ffprobe |
| S1-MP-001-CA5 | Sin capas de texto solapadas / residuales | Inspección frames | |
| S1-MP-001-CA6 | Silencio de fauna respetado o bed mínimo documentado | ffprobe streams / escucha | |

## 5. Clasificación de afirmaciones
| Afirmación | Tipo | Fuente |
|------------|------|--------|
| Narrativa y diálogos del cortometraje | FACT | guion.md humano |
| Que Remotion + libx264 completa 12 min en esta laptop en tiempo razonable | HYPOTHESIS | inventario |
| Que el pilot 90–180 s es viable | ASSUMPTION | calibración hardware |

## 6. Fuera de alcance del pilot
- Actores reales / mocap
- Render Cycles full quality de bosque completo en Blender para todo el metraje
- Publicación / ads
- Inventar escenas no presentes en el guion

## 7. Historia
| Fecha | Versión | Cambio |
|-------|---------|--------|
| 2026-12-30 | 0.1.0 | Creación Foundation + pilot |

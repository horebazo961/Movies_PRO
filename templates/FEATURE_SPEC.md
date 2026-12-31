# TEMPLATE: FEATURE_SPEC — Movies_PRO

## Metadatos
- **Identificador**: S1-MP-<NUMBER>
- **Título**: <Cortometraje / tema>
- **Versión**: 0.1.0
- **Autor**: <agente o humano>
- **Fecha**: YYYY-MM-DD
- **Riesgo**: R1 / R2 / R3
- **Prioridad**: P0 / P1 / P2 / P3
- **Guion fuente**: `scripts/<tema>/...`

## 1. Descripción
Qué pieza visual se produce y qué debe comprender el espectador al final.

## 2. Justificación
Objetivo de aprendizaje / comprensión. Por qué formato video.

## 3. Criterios de Aceptación
| ID | Criterio | Prueba/Método | Evidencia |
|----|----------|---------------|-----------|
| S1-MP-XXX-CA1 | Elementos semánticos del storyboard visibles en frames clave | Extracción de frames + inspección | `knowledge/evidence/...` |
| S1-MP-XXX-CA2 | MP4 cumple resolución/FPS/duración/audio definidos | `ffprobe` + reproducción | ... |
| S1-MP-XXX-CA3 | Assets de terceros con licencia documentada | Manifiesto de assets | ... |
| S1-MP-XXX-CA4 | Contenido alineado al guion humano (sin invención factual) | Revisión cruzada guion↔video | ... |

## 4. Clasificación de afirmaciones del contenido
| Afirmación | Tipo (FACT/ASSUMPTION/HYPOTHESIS/...) | Fuente |
|------------|----------------------------------------|--------|
| ... | ... | ... |

## 5. Specs técnicas de salida
- Resolución:
- FPS:
- Duración objetivo:
- Formato / codec:
- Aspecto (16:9, 9:16, ...):
- Audio:

## 6. Dependencias
- Guion:
- Assets:
- Herramientas (Blender, ffmpeg, versiones):

## 7. Historia de cambios
| Fecha | Versión | Cambio | Autor |
|-------|---------|--------|-------|
| YYYY-MM-DD | 0.1.0 | Creación | ... |

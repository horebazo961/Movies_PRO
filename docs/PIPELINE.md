# PIPELINE — Movies_PRO

Flujo canónico de **guion humano → video `.mp4` profesional**, alineado con Soluctions1 y con el patrón LANDING-PROMO-ENGINE (escena → animación → render → video).

## Diagrama lógico

```
Guion (humano)
    → SPECIFY (S1-MP-* requisitos verificables)
    → Storyboard semántico (qué representa cada plano)
    → Assets (modelos PBR, rigs, audio, con licencia)
    → Escena (Blender / glTF)
    → Animación + Cámara + Iluminación
    → Render (secuencia de frames o video intermedio)
    → Post (edición, color, audio, encode)
    → VERIFY (inspección de frames + specs técnicas)
    → EVIDENCE + ACCEPT
    → deliverables/*.mp4
```

## Fases y artefactos

| Fase | Artefacto | Ubicación típica |
|------|-----------|------------------|
| Guion | Texto fuente | `scripts/<tema>/` |
| Spec | FEATURE_SPEC | `specs/S1-MP-<id>_<tema>.md` |
| Plan | IMPLEMENTATION_PLAN | junto a la spec o `specs/plans/` |
| Storyboard | Descripción de planos + intención semántica | `storyboards/<tema>/` |
| Escena | `.blend`, glTF, configs | `scenes/<tema>/` |
| Assets | modelos, texturas, SFX, VO | `assets/` (+ licencia) |
| Render | frames / EXR / MP4 intermedio | `renders/<tema>/` |
| Deliverable | MP4 final | `deliverables/<tema>/` |
| Evidencia | manifiestos, capturas de frames | `knowledge/evidence/` |

## Criterios técnicos mínimos de salida (base)

Definir por spec; valores por defecto recomendados (ajustables):

- Contenedor: `.mp4` (H.264 o H.265 según necesidad)
- Resolución: al menos 1920×1080 (horizontal) o 1080×1920 (vertical) si el formato lo exige
- FPS: 24 o 30 (constante)
- Audio: sincronizado, nivel inteligible, sin clipping grave
- Duración: la declarada en la spec (± tolerancia documentada)

## Verificación obligatoria antes de ACCEPT

1. **Estática**: archivos presentes, tamaños no nulos, codecs legibles (`ffprobe`).
2. **Visual**: muestreo de frames de cada escena clave; confirmar que los elementos semánticos del storyboard son visibles.
3. **Temporal**: duración y ritmo acordes a la spec.
4. **Audio**: presencia y sincronía si aplica.
5. **Licencias**: assets de terceros documentados.
6. **Reproducibilidad**: comando + versión Blender/ffmpeg + commit registrados en evidencia.

Lección LANDING-PROMO: un MP4 “válido” no es automáticamente un video **comercialmente / pedagógicamente** aceptable.

## Herramientas preferidas (free / local)

- Modelado / escena / render: **Blender**
- Intercambio: **glTF / GLB**
- Post y encode: **ffmpeg**
- Trabajo agente: **VS Code + OpenCode + modelos gratuitos**

No se exige un motor concreto de “IA video” cerrado; el pipeline prioriza control y evidencia.

## Relación con GTA3-PILOT

Assets, rigs y animaciones validadas en GTA3-PILOT pueden reutilizarse si:

- la licencia lo permite,
- se documenta el origen en evidencia,
- la intención semántica del plano en Movies_PRO queda explícita (no “porque el modelo existe”).

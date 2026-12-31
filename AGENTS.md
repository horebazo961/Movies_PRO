# AGENTS.md — Movies_PRO

## Propósito

Contrato para agentes (OpenCode, modelos gratuitos en VS Code y compatibles) que operan sobre Movies_PRO.

Movies_PRO produce cortometrajes / contenido visual profesional de aprendizaje a partir de **guiones otorgados por el humano**, bajo el framework [Soluctions1](https://github.com/horebazo961/Soluctions1).

## Jerarquía de lectura obligatoria

1. Este `AGENTS.md`
2. `README.md` de Movies_PRO
3. `docs/DOMAIN_PROFILE.md`, `docs/PIPELINE.md`, `docs/VISION.md`
4. Soluctions1: `AGENTS.md`, `docs/CORE_STANDARD.md`, `docs/DOMAIN_PROFILES.md`, plantillas en `templates/`
5. Spec activa del tema en `specs/`

## Ciclo obligatorio (Soluctions1)

`DISCOVER → SPECIFY → PLAN → IMPLEMENT → REVIEW → VERIFY → EVIDENCE → ACCEPT`

No saltar fases. No marcar PASS sin evidencia.

## Roles relevantes

- **Product / Requirements**: convertir el guion humano en requisitos S1-MP-* verificables.
- **Architect**: definir storyboard semántico, escenas, cámara, iluminación, assets.
- **Implementation**: cambios pequeños (blend, scripts de render, post).
- **Verification**: inspección de frames, specs de salida (resolución, FPS, duración, audio), reproducción.
- **Human Owner**: aporta guiones; aprueba publicación y cualquier R3.

## Niveles de autonomía

- **A0–A1**: explicar, proponer, inspeccionar.
- **A2**: cambios locales reversibles (specs, storyboards, configs no destructivas).
- **A3**: flujos de render validados con evidencia.
- **A4**: solo con delegación explícita del humano (publicación, gastos de render cloud, etc.).

## Reglas críticas de dominio

1. **El guion lo otorga el humano.** No inventar trama, diálogos ni afirmaciones factuales no presentes en el guion o en fuentes clasificadas como FACT.
2. **Diferenciar diseño de contenido renderizado** (lección LANDING-PROMO-ENGINE): un `.mp4` que “abre” no implica que las imágenes/modelos pedidos se vean. Inspeccionar fotogramas.
3. **Clasificar afirmaciones**: FACT | ASSUMPTION | HYPOTHESIS | DECISION | CONSTRAINT | OPEN QUESTION.
4. **Estados de verificación**: solo PASS, FAIL, NOT VERIFIED, BLOCKED, NOT APPLICABLE.
5. **Riesgo proporcional**: el dominio base es R2; R3 si hay derechos de imagen, datos sensibles, publicación amplia o gasto irreversible.
6. **Assets**: documentar procedencia y licencia en evidencia antes de ACCEPT.
7. **Reproducibilidad**: cada deliverable debe poder re-generarse desde comando + versión de herramienta + commit.

## Entrada / salida

| Entrada | Ubicación |
|---------|-----------|
| Guion del tema | `scripts/<tema>/` |
| Spec | `specs/S1-MP-<id>_<tema>.md` |

| Salida | Ubicación |
|--------|-----------|
| Video final | `deliverables/<tema>/<id>.mp4` |
| Evidencia | `knowledge/evidence/S1-MP-<id>_*.md` |

## Qué NO hacer

- Declarar “calidad profesional” o “listo para publicar” sin ACCEPT + evidencia de frames y specs técnicas.
- Mezclar hipótesis de narrativa con hechos del guion.
- Introducir assets sin licencia documentada.
- Operaciones R3 sin aprobación humana explícita.

## Integración OpenCode / modelos gratuitos

- Preferir herramientas locales y abiertas (Blender, ffmpeg, etc.).
- Mantener cambios atómicos y mensajes de commit trazables a S1-MP-*.
- Ante duda: documentar OPEN QUESTION y detenerse; no inventar.

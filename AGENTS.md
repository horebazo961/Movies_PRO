# AGENTS.md — Movies_PRO

## Propósito

Contrato para agentes (OpenCode, modelos gratuitos en VS Code y compatibles) que operan sobre Movies_PRO.

Movies_PRO produce cortometrajes / contenido visual profesional de aprendizaje a partir de **guiones otorgados por el humano**, bajo el framework [Soluctions1](https://github.com/horebazo961/Soluctions1).

## Jerarquía de lectura obligatoria

1. Este `AGENTS.md`
2. `README.md` de Movies_PRO
3. **`Productividad/README.md`**, **`Productividad/REGISTRO.md`**, **`Productividad/hardware_baseline.md`**
4. `docs/DOMAIN_PROFILE.md`, `docs/PIPELINE.md`, `docs/VISION.md`
5. Soluctions1: `AGENTS.md`, `docs/CORE_STANDARD.md`, `docs/DOMAIN_PROFILES.md`, plantillas en `templates/`
6. Spec activa del tema en `specs/`
7. Guion activo en `scripts/<tema>/`

En **DISCOVER**, el agente debe leer Productividad para conocer límites de hardware y duración histórica de ciclos similares.

## Ciclo obligatorio (Soluctions1)

`DISCOVER → SPECIFY → PLAN → IMPLEMENT → REVIEW → VERIFY → EVIDENCE → ACCEPT`

No saltar fases. No marcar PASS sin evidencia.

### Cierre de ciclo (obligatorio)

Cuando el resultado sea **ACCEPT**, **FAIL** o **BLOCKED** (con esfuerzo significativo ≥ ~15 min o artefacto generado):

1. Crear `Productividad/ciclos/YYYY/S1-MP-XXX_<tema>_<YYYYMMDD>.md` desde `Productividad/templates/ENTRADA_CICLO.md`.
2. Añadir **una fila** en `Productividad/REGISTRO.md`.
3. Si hubo medición nueva de rendimiento, actualizar la tabla de límites en `Productividad/hardware_baseline.md`.

Un ACCEPT de producto **sin** entrada de Productividad se considera **incompleto para auditoría interna**.

## Roles relevantes

- **Product / Requirements**: convertir el guion humano en requisitos S1-MP-* verificables.
- **Architect**: definir storyboard semántico, escenas, cámara, iluminación, assets.
- **Implementation**: cambios pequeños (blend, scripts de render, post).
- **Verification**: inspección de frames, specs de salida (resolución, FPS, duración, audio), reproducción.
- **Productividad / Audit**: registrar tiempos, cuellos de botella y lecciones al cierre.
- **Human Owner**: aporta guiones; aprueba publicación y cualquier R3; puede corregir tiempos reales.

## Niveles de autonomía

- **A0–A1**: explicar, proponer, inspeccionar.
- **A2**: cambios locales reversibles (specs, storyboards, configs no destructivas, entradas Productividad).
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
8. **Productividad**: no inventar minutos; si el humano no dio reloj exacto, registrar estimación marcada como ASSUMPTION o pedir confirmación.
9. **Hardware**: respetar `Productividad/hardware_baseline.md` (encode preferido libx264, concurrency 1 en CPU débil, pilot corto antes de metraje largo).

## Entrada / salida

| Entrada | Ubicación |
|---------|-----------|
| Guion del tema | `scripts/<tema>/` |
| Spec | `specs/S1-MP-<id>_<tema>.md` |
| Límites y historial de esfuerzo | `Productividad/` |

| Salida | Ubicación |
|--------|-----------|
| Video final | `deliverables/<tema>/<id>.mp4` |
| Evidencia de producto | `knowledge/evidence/S1-MP-<id>_*.md` |
| Evidencia de esfuerzo / límites | `Productividad/ciclos/...` + `REGISTRO.md` |

## Qué NO hacer

- Declarar “calidad profesional” o “listo para publicar” sin ACCEPT + evidencia de frames y specs técnicas.
- Mezclar hipótesis de narrativa con hechos del guion.
- Introducir assets sin licencia documentada.
- Operaciones R3 sin aprobación humana explícita.
- Cerrar ACCEPT sin registrar Productividad cuando hubo ciclo real de trabajo.
- Ignorar el baseline de hardware y lanzar renders concurrentes pesados en la máquina del operador sin documentar el riesgo.

## Integración OpenCode / modelos gratuitos

- Preferir herramientas locales y abiertas (Blender, ffmpeg, Remotion, etc.).
- Mantener cambios atómicos y mensajes de commit trazables a S1-MP-*.
- Ante duda: documentar OPEN QUESTION y detenerse; no inventar.
- En la instrucción de cada sesión, asumir que Productividad forma parte del contexto de DISCOVER y del checklist de cierre.

# DOMAIN_PROFILE — Movies_PRO (Soluctions1)

## Metadatos

- **Proyecto**: Movies_PRO
- **Framework**: Soluctions1 **S1-0.1.0**
- **Commit Soluctions1 de referencia**: `ce9b02ed66206360d116d86133a68cf77a1765fa` (actualizar solo con decisión documentada)
- **Riesgo de dominio base**: **R2** (múltiples componentes, percepción visual, experiencia de aprendizaje)
- **Estado**: Foundation / bootstrap — sin ciclos ACCEPT de video aún

## Objetivo

Generar cortometrajes y contenido visual profesional orientado a **comprensión y aprendizaje**, a partir de guiones proporcionados por el humano, con salidas `.mp4` verificables.

## Perfil hermano

Comparte el tramo **escena → animación → render → video** con **LANDING-PROMO-ENGINE**, pero el disparador no es “landing/servicio” sino **guion de aprendizaje** y la aceptación incluye criterios pedagógicos además de técnicos.

Comparte stack 3D con **GTA3-PILOT** (Blender, PBR, rigging, animación, glTF), sin requerir jugabilidad.

## Requisitos de adopción Soluctions1

1. Ciclo completo DISCOVER → … → ACCEPT.
2. Requisitos con id `S1-MP-<NUMBER>` (prefijo de dominio Movies_PRO).
3. Clasificación de afirmaciones (FACT / ASSUMPTION / …).
4. Evidencia reproducible en `knowledge/evidence/`.
5. Aprobación humana para R3 y para ACCEPT de publicación.

## Validación específica del dominio (además de CORE_STANDARD)

- Inspección de fotogramas por escena clave del storyboard.
- Specs técnicas del MP4 (resolución, FPS, duración, audio).
- Licencias de assets.
- Correspondencia guion ↔ contenido visible (no solo narración en voz sin soporte visual cuando la spec lo exige).

## No revalidado / histórico

Cualquier prototipo previo de video (incl. LANDING-PROMO) se trata como **contexto histórico**, no como estado vigente de Movies_PRO.

## Próximo paso operativo

Cuando el humano entregue el primer guion:

1. `DISCOVER` del tema y restricciones.
2. Crear `specs/S1-MP-001_<tema>.md`.
3. Seguir pipeline en `docs/PIPELINE.md` hasta evidencia y ACCEPT.

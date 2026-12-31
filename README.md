# Movies_PRO

**Producción de cortometrajes, películas y contenido visual profesional orientado a comprensión y aprendizaje mediante entretenimiento.**

Framework de gobernanza: [Soluctions1](https://github.com/horebazo961/Soluctions1) (versión fijada: S1-0.1.0).

## Objetivo

Convertir guiones (proporcionados por el humano) en videos finales `.mp4` de calidad profesional, reproducibles, trazables y verificables, usando el ciclo de ingeniería Soluctions1 y el ecosistema 3D compartido.

## Relación con el ecosistema

| Proyecto | Flujo semántico |
|----------|-----------------|
| **CONOCIMIENTO SEMÁNTICO** | Comprender qué debe representar cada elemento |
| **LANDING-PROMO-ENGINE** | Servicio → escena → animación → render → video |
| **GTA3-PILOT** | Mundo → modelos → animaciones → interacción → juego |
| **Movies_PRO** | Guion → storyboard semántico → escena 3D → cámara/iluminación → render → post → `.mp4` |
| **SOLUCTIONS1** | Gobernanza, especificaciones, trazabilidad, verificación y evidencia |

**Tecnologías compartidas**: Blender · Modelado 3D · PBR · Rigging · Animación · Cámara · Iluminación · glTF/GLB · (pipeline de render a video profesional).

## Principios

1. El humano otorga los **guiones** de los temas. El sistema no inventa narrativa sin fuente.
2. Todo requisito, decisión y aceptación sigue Soluctions1: `DISCOVER → SPECIFY → PLAN → IMPLEMENT → REVIEW → VERIFY → EVIDENCE → ACCEPT`.
3. No se declara “video profesional” sin evidencia (frames inspeccionados, specs de salida, licencia de assets, comando de render reproducible).
4. Local-first / reproducible: preferir herramientas abiertas y modelos gratuitos en VS Code + OpenCode.
5. Diferenciar **diseño** de **contenido realmente renderizado** (lección LANDING-PROMO-ENGINE).

## Estructura del repositorio

```
Movies_PRO/
├── README.md
├── AGENTS.md                 # Contrato para agentes (OpenCode / free models)
├── docs/
│   ├── VISION.md
│   ├── PIPELINE.md           # Guion → MP4 profesional
│   └── DOMAIN_PROFILE.md     # Perfil Movies_PRO bajo Soluctions1
├── specs/                    # FEATURE_SPEC por cortometraje / tema
├── scripts/                  # Guiones fuente (proporcionados por el humano)
├── storyboards/
├── scenes/                   # .blend / glTF / configs de escena
├── assets/                   # Modelos, texturas, audio (con licencia)
├── renders/                  # Salidas intermedias
├── deliverables/             # .mp4 finales + evidencias
├── knowledge/
│   └── evidence/
└── templates/                # Adaptados de Soluctions1
```

## Plataforma de trabajo

- **Editor**: VS Code
- **Agente**: OpenCode + modelos gratuitos
- **Gobernanza**: Soluctions1 (leer `AGENTS.md` de este repo y del framework)
- **Entrada humana**: Guiones en `scripts/`
- **Salida**: Videos `.mp4` en `deliverables/` con manifiesto de evidencia

## Primeros pasos (humano + agente)

1. Fijar commit de Soluctions1 (documentado en `docs/DOMAIN_PROFILE.md`).
2. Colocar el guion del tema en `scripts/<tema>/`.
3. Crear `specs/S1-MP-<id>_<tema>.md` a partir de la plantilla.
4. Ejecutar el ciclo Soluctions1 hasta ACCEPT con evidencia en `knowledge/evidence/`.
5. Publicar solo tras ACCEPT y aprobación humana cuando el riesgo lo exija.

## Estado

- **Fase**: Foundation (bootstrap)
- **Riesgo base del dominio**: R2 (múltiples componentes, percepción visual/usuario)
- **Sin entregables de video aún**: pendiente de guiones humanos y primer ciclo SPECIFY→ACCEPT

## Licencia y uso

Uso orientado a aprendizaje y comprensión. Assets de terceros deben llevar licencia verificable documentada en evidencia.

# TEMPLATE: IMPLEMENTATION_PLAN — Movies_PRO

## Metadatos
- **Característica**: S1-MP-<NUMBER>
- **Versión**: 0.1.0
- **Riesgo**: R1 / R2 / R3

## 1. Tareas
| # | Tarea | Descripción | Comando / herramienta | Riesgo | Verificación |
|---|-------|-------------|------------------------|--------|--------------|
| 1 | Storyboard semántico | Planos + intención | markdown en `storyboards/` | R1 | Revisión humana |
| 2 | Assets | Modelos/audio + licencia | Blender / import | R2 | Manifiesto |
| 3 | Escena | Layout, luces, cámara | Blender | R2 | Viewport / stills |
| 4 | Animación | Keyframes / NLA | Blender | R2 | Playback |
| 5 | Render | Frames o video | Blender CLI | R2 | Carpeta `renders/` |
| 6 | Post + encode | Edición + ffmpeg | ffmpeg | R1 | `ffprobe` |
| 7 | Evidencia | Frames + logs | scripts | R1 | `knowledge/evidence/` |

## 2. Secuencia
1. Spec aprobada (o en borrador explícito).
2. Storyboard.
3. Assets con licencia.
4. Escena + animación.
5. Render de prueba (baja resolución) → inspección.
6. Render final.
7. Post + VERIFY + EVIDENCE.
8. ACCEPT humano si aplica.

## 3. Comandos de ejemplo (ajustar versiones)
```bash
# Ejemplo inspección
ffprobe -hide_banner deliverables/<tema>/<id>.mp4

# Ejemplo extract frames (cada N segundos)
ffmpeg -i deliverables/<tema>/<id>.mp4 -vf fps=1/5 knowledge/evidence/frames/<id>_%04d.png
```

## 4. Rollback
- Conservar versiones intermedias en `renders/`.
- No sobrescribir deliverable ACCEPT sin nueva spec/versión.

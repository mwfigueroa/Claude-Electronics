# Claude-Electronics

Toolkit de [Claude Code](https://claude.com/claude-code) para trabajo de electrónica y mecánica:
skills, slash commands y hooks reutilizables en cualquier proyecto de hardware, firmware
o diseño mecánico.

> **Estado: esqueleto.** La estructura está definida; el contenido se agrega a medida
> que aparecen necesidades reales del laboratorio. Nada de acá es teórico — cada skill
> que se sume tiene que haber resuelto un problema concreto en el banco primero.

## Estructura

| Carpeta | Qué va adentro |
|---|---|
| `skills/` | Skills de Claude Code (`skills/<nombre>/SKILL.md`), cargadas bajo demanda |
| `commands/` | Slash commands (`commands/<nombre>.md`) para tareas repetitivas |
| `hooks/` | Hooks de seguridad y automatización (ej. no flashear la placa equivocada) |
| `mecanica/` | Lado mecánico: FreeCAD, kicad-StepUp, gabinetes, sellado, impresión 3D |
| `docs/` | Notas de entorno y decisiones de diseño del toolkit |

## Entorno de referencia

Relevado en el banco (Windows 11, PowerShell 5.1):

| Herramienta | Versión / ubicación | En PATH |
|---|---|:--:|
| KiCad | 10.0 — `C:\Program Files\KiCad\10.0` | no (`kicad-cli`) |
| ESP-IDF | v5.5.1 — `C:\Users\marti\esp\v5.5.1\esp-idf` | no (export script) |
| FreeCAD | 1.1 — `C:\Program Files\FreeCAD 1.1` | no |
| SOLIDWORKS | instalado | — |
| Vivado | no instalado en esta máquina | — |
| Git | `C:\Program Files\Git` | sí |

**Consecuencia de diseño:** ninguna skill puede asumir que la herramienta está en PATH.
Toda invocación resuelve la ruta absoluta o activa el entorno primero (`export.ps1` de
ESP-IDF, ruta completa a `kicad-cli.exe`).

## Instalación

Todavía no hay nada para instalar. Cuando lo haya, va un `install.ps1` que enlaza
`skills/` y `commands/` a `~/.claude/`.

## Ideas en cola

Sin definir. Se anotan acá a medida que surjan.

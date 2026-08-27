# Claude-Electronics

Toolkit de [Claude Code](https://claude.com/claude-code) para trabajo de electrónica y mecánica:
agentes, skills, slash commands y hooks reutilizables en cualquier proyecto de hardware,
firmware o diseño mecánico.

> **Estado: primer contenido.** Los 5 agentes y los 12 slash commands son un port del
> ecosistema de OpenCode que ya se usa en el laboratorio. Las skills siguen vacías: entran
> sólo cuando resolvieron un problema concreto en el banco.

## Estructura

| Carpeta | Qué va adentro |
|---|---|
| `agents/` | Subagentes de Claude Code (`agents/<nombre>.md`), invocados por la sesión principal |
| `skills/` | Skills de Claude Code (`skills/<nombre>/SKILL.md`), cargadas bajo demanda |
| `commands/` | Slash commands (`commands/<nombre>.md`) para tareas repetitivas |
| `hooks/` | Hooks de seguridad y automatización (ej. no flashear la placa equivocada) |
| `mecanica/` | Lado mecánico: FreeCAD, kicad-StepUp, gabinetes, sellado, impresión 3D |
| `docs/` | Notas de entorno y decisiones de diseño del toolkit |

## Agentes

| Agente | Rol | Escribe archivos |
|---|---|:--:|
| `plan` | Planifica por fases antes de tocar nada. Reconocimiento obligatorio primero. | no |
| `electronic-engineer` | KiCad, ngspice, sourcing, RF, potencia, medición en banco | sí |
| `embedded` | ESP-IDF, PlatformIO, FreeRTOS, HIL con GDB/JTAG, MATLAB→C | sí |
| `mech-engineer` | FreeCAD, Fusion, SolidWorks, Onshape, OpenSCAD, BOM mecánico | sí |
| `verify-engineer` | Valida piezas mecánicas antes de fabricar. Emite veredicto. | no |

`plan` y `verify-engineer` no tienen `Write` ni `Edit` en su frontmatter: la restricción
es estructural, no una instrucción que el modelo pueda ignorar.

## Slash commands

| Comando | Qué hace | Escribe archivos |
|---|---|:--:|
| `/commit` | Mensaje Conventional Commit desde el diff staged | no |
| `/review` | Review del diff actual por severidad, con veredicto | no |
| `/explain` | Explica código con citas por línea | no |
| `/plan` | Plan por fases sin escribir código | no |
| `/qa-report` | Resume salida de tests en reporte de QA | no |
| `/security-audit` | Auditoría de vulnerabilidades por severidad | no |
| `/standup` | Standup diario desde la actividad de git | no |
| `/test` | Genera tests unitarios ejecutables | sí |
| `/docs` | Genera documentación Markdown desde el código | sí |
| `/refactor` | Refactor priorizando claridad, valida con tests | sí |
| `/changelog` | Actualiza CHANGELOG.md desde los commits | sí |
| `/fix-traceback` | Analiza un traceback y propone fix de causa raíz | sí |

## Placeholders de rutas

Este repo es público, así que los agentes no llevan rutas de ninguna máquina. Donde el
agente necesita una raíz de trabajo usa un placeholder que hay que reemplazar en la
instalación local:

| Placeholder | Qué es |
|---|---|
| `<ELECTRONICS_ROOT>` | Raíz de trabajo de electrónica (memoria del agente, proyectos) |
| `<EMBEDDED_ROOT>` | Raíz de trabajo de firmware |
| `<MECHANICAL_ROOT>` | Raíz de trabajo mecánico (memoria, `datasheets/`, exports) |
| `<SOLIDWORKS_WORKSPACE>` | Carpeta a la que sw-mcp restringe su salida |

## Herramientas MCP

Las tablas de herramientas de cada agente (`kicad-mcp_*`, `freecad_*`, `pio_*`, `sw_*`,
`matlab_*`, `pdf_*`…) documentan el ecosistema para el que fueron escritos. **Quedan
inertes hasta que se configuren los servidores MCP correspondientes.** Los agentes
funcionan igual sin ellos: pierden las herramientas específicas, no la doctrina de
ingeniería.

## Entorno de referencia

Relevado en el banco (Windows 11, PowerShell 5.1):

| Herramienta | Versión / ubicación | En PATH |
|---|---|:--:|
| KiCad | 10.0 — `C:\Program Files\KiCad\10.0` | no (`kicad-cli`) |
| ESP-IDF | v5.5.1 — `%USERPROFILE%\esp\v5.5.1\esp-idf` | no (export script) |
| FreeCAD | 1.1 — `C:\Program Files\FreeCAD 1.1` | no |
| SOLIDWORKS | instalado | — |
| Vivado | no instalado en esta máquina | — |
| Git | `C:\Program Files\Git` | sí |

**Consecuencia de diseño:** ninguna skill puede asumir que la herramienta está en PATH.
Toda invocación resuelve la ruta absoluta o activa el entorno primero (`export.ps1` de
ESP-IDF, ruta completa a `kicad-cli.exe`).

## Instalación

Todavía no hay `install.ps1`. Por ahora, a mano:

```powershell
Copy-Item -Recurse agents   "$env:USERPROFILE\.claude\agents"
Copy-Item -Recurse commands "$env:USERPROFILE\.claude\commands"
```

Después reemplazar los placeholders de rutas por las del equipo.

## Ideas en cola

- **`holographic-memory`** — skill de memoria de proyecto sobre un MCP con SQLite/FTS5
  y aprobación explícita del usuario. Ya está escrita, pero el servidor MCP todavía no
  está instalado en el banco: por la regla de "nada teórico" no entra a `skills/` hasta
  que haya resuelto algo real.
- **`install.ps1`** — enlazar `agents/`, `skills/` y `commands/` a `~/.claude/` y
  sustituir los placeholders de rutas.
- **Servidores MCP** — portar la configuración de `opencode.json` a `.mcp.json`
  (kicad, matlab, platformio, freecad, fusion, mechanical-parts).

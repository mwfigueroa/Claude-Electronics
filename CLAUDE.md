# CLAUDE.md — Claude-Electronics

Toolkit de Claude Code para electrónica. Este archivo define las convenciones del repo.

## Reglas del toolkit

- **Nada teórico.** Una skill entra sólo si ya resolvió un problema real en el banco.
  Si no se usó todavía, va a "Ideas en cola" del README, no a `skills/`.
- **No asumir PATH.** `kicad-cli`, `idf.py` y `openFPGALoader` NO están en PATH en la
  máquina de referencia. Resolver ruta absoluta o activar el entorno antes de invocar.
- **Nada destructivo sin confirmación.** Flashear, borrar flash, escribir en un PLC o
  mover un eje son acciones físicas: se confirman antes, siempre.
- **Datos internos afuera.** Este repo es público: sin SKUs, precios, proveedores ni
  documentación interna de la empresa.

## Formato

- Agente: `agents/<nombre>.md` con frontmatter YAML (`name`, `description`, `tools`).
  La `description` decide cuándo se lo elige. `tools` es una lista separada por comas;
  **omitir una herramienta es la única forma de prohibirla** — no existe un campo de
  permisos. Un agente que no debe escribir simplemente no lleva `Write` ni `Edit`.
- Skill: `skills/<nombre>/SKILL.md` con frontmatter YAML (`name`, `description`).
  La `description` decide si Claude la carga — describir *cuándo* usarla, no sólo qué hace.
- Slash command: `commands/<nombre>.md`, frontmatter opcional (`description`,
  `argument-hint`, `allowed-tools`). Un bloque `` !`cmd` `` sólo se ejecuta si su binario
  está declarado en `allowed-tools` (ej. `Bash(git diff:*)`).
- Documentación en español. Nombres de archivo, de agente y de skill en minúsculas con
  guiones. El cuerpo de un command puede quedar en inglés si es un port fiel; la
  `description` va siempre en español, que es lo que se ve en el menú de `/`.
- **Sin rutas de máquina.** Repo público: usar placeholders (`<ELECTRONICS_ROOT>`,
  `<EMBEDDED_ROOT>`, `<MECHANICAL_ROOT>`, `<SOLIDWORKS_WORKSPACE>`) y documentarlos
  en el README.
- Mecánica y electrónica van juntas: si una skill toca la PCB y el gabinete, documentar
  ambos lados (ver `mecanica/`).

## Plataforma

Windows 11 + PowerShell 5.1. Sin `&&` ni `||` en los ejemplos: usar `;` e `if ($?)`.

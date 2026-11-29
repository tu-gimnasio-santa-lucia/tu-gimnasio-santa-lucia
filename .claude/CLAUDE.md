# Claude Code en este repositorio (versionado, también para sesiones en la nube)

@../AGENTS.md

Las reglas de `AGENTS.md` mandan (inicio, respaldo, preservación, separación, verificación, Git y cierre). Este archivo sólo agrega lo propio de Claude Code; no contiene configuración de ninguna PC. Español de Argentina con voseo: primero el resultado, después lo necesario.

En una sesión en la nube no existen los respaldos, materiales ni notas locales de la PC del propietario: no los inventes ni los busques; trabajá con lo versionado y dejá los pendientes escritos.

## Skills de este repositorio (`.claude/skills/`)

Asesoran; la marca, los datos aprobados y las puertas prevalecen.

| Skill | Cuándo |
|---|---|
| `ponytail` | Cualquier cambio de código: el más chico que resuelve todo. Nunca recorta respaldos, pruebas ni verificación. |
| `frontend-design` | Interfaces y propuestas de diseño, dentro de `DESIGN.md`. |
| `review-animations` | Revisar un cambio de movimiento contra los tokens de `DESIGN.md`. |
| `improve-animations` | Auditar el movimiento del sitio y escribir planes (no edita código). |
| `security-review` | Revisar código o un diff por vulnerabilidades. |
| `security-and-hardening` | Construir algo que toque datos externos, formularios o dependencias. |

## Créditos

Skills copiadas sin cambios, cada una con su licencia: Ponytail (MIT, DietrichGebert/ponytail), review-animations e improve-animations (MIT, emilkowalski/skills), security-and-hardening y `references/security-checklist.md` (MIT, addyosmani/agent-skills), security-review (Apache-2.0, getsentry/skills) y frontend-design (Apache-2.0, anthropics/skills).

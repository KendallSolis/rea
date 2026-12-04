# Cambios de seguridad de esta copia

Copia: `KendallSolis/rea`, rama `limpio`, basada en `morluto/rea` commit `c15d9f2` (2026-12-04).
Revisión: 2026-12-03. Antivirus (Windows Defender) sin amenazas, también en el paquete instalado. Licencia: MIT.

## Qué se quitó o cambió

| Qué | Archivo | Por qué |
|---|---|---|
| `rea-agents@latest` → `rea-agents@7.0.0` en skills, README, documentación y página web (70 archivos) | varios (`.agents/skills/...`, `README.md`, `docs/...`, `website/...`) | `@latest` baja y ejecuta lo último que se publique, sin revisión. |
| Reglas al inicio de la skill: nunca `rea setup`; pedir permiso antes de herramientas en vivo (runtime, Frida, attach, launch); usar el `rea` instalado | `.agents/skills/reverse-engineer-anything/SKILL.md`, `.cursor-plugin/skills/reverse-engineer-anything/SKILL.md` | `rea setup` reescribe `~/.claude` y `~/.claude.json`; las herramientas en vivo ejecutan el programa que se analiza. |

## Cómo se instaló

- **No se compiló desde esta copia.** El paquete `rea-agents@7.0.0` de npm trae sello de procedencia SLSA (`npm view rea-agents@7.0.0 dist.attestations`), que prueba que lo armó el CI de `morluto/rea`. Compilar el monorepo en Windows pide herramientas que no están en la lista.
- Se instaló **dentro de esta carpeta**, en `.instalado/` (ignorada por git), con `npm install rea-agents@7.0.0 --omit=optional --ignore-scripts`:
  - Sin Frida (dependencia opcional que baja un binario nativo y se mete en procesos vivos).
  - Sin scripts de instalación.
  - La huella `sha512-aIQx6EVG…AodGMng==` coincide con la del registro de npm.
- El servidor MCP se registra con el instalador `.ps1` del usuario, con `NO_UPDATE_NOTIFIER=1` (sin consulta diaria a npm).

## Pendiente

- REA exige **Node.js 24.22.1 o más nuevo** (este equipo tiene 24.21.0): sin eso, `rea` no arranca.
- Crecimiento de estrellas anómalo (de 90 mil a 300 mil en 6 días): no se pudo auditar. Por eso solo se instala desde npm con procedencia, nunca desde forks, ZIP ni enlaces de terceros.
- Analizar solo programas de confianza; con los demás, solo análisis estático o en Windows Sandbox.

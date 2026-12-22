# Claude Code + Obsidian: una memoria que se puede ver

Cómo uso un vault de Obsidian como memoria de trabajo de Claude Code, sin servidores extra.

## La idea
- El vault es una carpeta más para Claude Code (`additionalDirectories` en `~/.claude/settings.json`), no un servidor MCP. Claude lo lee con sus herramientas normales.
- Cada sesión se exporta sola al vault al terminar, así la próxima sesión puede buscar lo que se hizo.
- Un "rastro" registra qué notas leyó Claude, y el grafo de Obsidian lo muestra.

## Estructura del vault
```
Vault/
├── Empresas/
│   ├── <Empresa>/
│   │   ├── <Empresa>.md          ← nota índice
│   │   ├── Procesos/             ← una nota por proceso
│   │   ├── Proyectos/
│   │   └── Conversaciones/AAAA-MM/
│   └── Archivo de conversaciones/
├── Habilidades/                   ← skills de Claude Code (enlazadas a ~/.claude/skills)
└── Rastro de Claude.md
```
Las notas índice enlazan a procesos y proyectos; las conversaciones enlazan a la nota de su tema. Así el grafo se agrupa solo.

## Hooks
En `~/.claude/settings.json`:
- **Stop / SessionEnd → exportador de sesiones.** Uno solo; dos exportadores duplican notas.
- **PostToolUse (Read | Grep | Glob) → rastro.** Agrega a `Rastro de Claude.md` un enlace a cada nota leída.

Consecuencia práctica: leer el vault con la consola (`cat`, `ls`) no queda en el rastro. Por eso la regla es usar Read/Grep/Glob.

## Grafo
- Grupos de color por `path:` (una empresa, un color).
- Filtro `-file:"Rastro de Claude"` para que el rastro no lo tape todo.

## Instrucciones globales
En `~/.claude/CLAUDE.md`: "cuando pregunte si recuerdas algo, busca primero en el vault".

## Lecciones
- **No pegues claves en el chat**: el exportador las guarda en el vault. Si ya pasó, búscalas y límpialas.
- Las habilidades viven en el vault y se enlazan con junction (Windows) o symlink a `~/.claude/skills`: se editan en Obsidian y Claude ve el cambio.
- Lo que sale de notas automáticas de reuniones se marca "por confirmar" y se valida contra los datos antes de documentarlo.
- Lo que corre en la nube no ve el vault local.
- Una memoria con índice corto (una línea por recuerdo) y archivos aparte escala mejor que un archivo gigante.

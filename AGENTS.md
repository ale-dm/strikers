# Strikers 2013 Modding — instrucciones del proyecto

Herramientas y notas para modificar *Inazuma Eleven GO Strikers 2013* (Wii) sobre el mod Xtreme 2.0. Python 3.7 o superior, sin dependencias. Todo en español.

- `scripts/`: compresor ShadeLz, cambio de datos de jugadores y visor de `main.dol`. `templates/`: descriptores de Riivolution y Dolphin. `docs/`: estado y pruebas.

## Quién hace qué

Se trabaja desde T3 Code con dos papeles:

- **Claude, orquestador**: habla con el usuario, decide y encarga. No escribe código.
- **DeepSeek, `programador`** (`.opencode/agents/programador.md`, en OpenCode Go): hace la tarea entera, de buscar a abrir la PR. Si eres tú, salta a [Skills](#skills).

Para un cambio evidente, el usuario puede hablar directamente con el `programador`, sin Claude.

### Si eres Claude

Para hacer una tarea o elegir la siguiente, carga la skill `tarea` (`/tarea`): trae el orden y la plantilla del encargo.

1. **Gasta poco contexto.** Abre como mucho 2 o 3 ficheros; si hace falta buscar más, que lo haga el `programador`.
2. **Encarga con `delegate_task`**, con `target`: `{ "providerInstanceId": "opencode", "model": "opencode-go/deepseek-v4.1-flash", "options": { "variant": "high" } }`. Una tarea, un encargo; en paralelo solo si son independientes y con `isolation: "worktree"`. No uses subagentes de Claude salvo que el usuario los pida.
3. **El encargo se entiende solo**: el `programador` no ve la conversación. T3 ya lo arranca con su rol (`default_agent` en `opencode.json`), pero en `full-access` no cuentes con los permisos de su cabecera.
4. **Espera el aviso de T3**, sin consultar el estado. Al terminar, lee el diff una vez: entero si toca el formato de los datos; si es enorme, las partes delicadas. No repitas sus pruebas si el CI está verde.
5. **Si hay fallos, una ronda de correcciones** con la lista completa. Si sigue mal, replantea el encargo.
6. Si OpenCode Go falla o se queda sin cuota, dilo y pregunta; no cambies de modelo ni programes tú.

## Skills

Viven en `.claude/skills/` y las leen Claude Code y OpenCode. Quien hace el trabajo carga las que toquen antes de editar, y solo esas.

| Tema | Skill |
|---|---|
| Encargar una tarea de principio a fin (solo Claude) | `tarea` |
| Investigar un fallo (solo Claude) | `fallo` |
| Apuntar una idea como issue (solo Claude) | `idea` |
| Pruebas manuales pendientes (solo Claude) | `probar` |
| Documentación (y al cerrar cualquier cambio) | `docs-proyecto` |
| Rama, commit y PR | `git-pr` |
| Release, versión, tag, subir a `main` | `release` |

Crea una skill técnica cuando un tema tenga reglas que se repiten o un fallo que ya ha pasado dos veces, no antes. Añade aquí su fila.

## Dónde mirar

- `docs/SIGUIENTES_PASOS.md`: estado, prioridades y decisiones abiertas. `docs/planificacion/ERRORES.md` y `DEUDA_TECNICA.md`: problemas conocidos. `TAREAS.md`: lo que hay que hacer o probar a mano.
- `docs/CHANGELOG.md`: qué ha cambiado. `CONTRIBUTING.md`: ramas, PR y releases.
- `docs/estado.md`: qué funciona, formato de los datos y próximos pasos. `docs/pruebas.md`: qué se ha probado.
- `docs/NO_INCLUIDO.md`: qué no puede estar aquí y dónde se consigue.

Si un dato importa, compruébalo en el código: la documentación puede ir por detrás.

## Reglas

- Un script nunca escribe encima del original: lee uno y escribe otro.
- Las posiciones y tamaños del formato se documentan en `docs/estado.md`, con su fuente.
- Lo probado en Dolphin y lo supuesto se escriben por separado.

## Comprobar

`python3 -m py_compile scripts/*.py`. No hay tests ni se puede abrir el juego aquí: di qué hay que probar en Dolphin.

## Antes de dar un cambio por terminado

- ¿Funciona con el fichero de otra revisión o avisa?
- ¿Está apuntado en `docs/pruebas.md` lo que se ha probado?
- El cambio, en `docs/CHANGELOG.md`.
- En la PR, una línea por cada punto que aplique.

## Seguridad

- **Nada del juego en el repositorio**: ni ISO, ni ficheros extraídos, ni parches de traducción, ni mods de otros, ni partidas (`docs/NO_INCLUIDO.md`).
- No leas, imprimas ni subas secretos: `.env` no, `.env.example` sí.
- Nada de `git reset --hard`, `git clean`, borrados recursivos ni publicar paquetes sin permiso explícito.
- Nunca push directo a `main` ni a `developer`.

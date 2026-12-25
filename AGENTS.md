# Strikers 2013 Modding — instrucciones del proyecto

Herramientas y notas para modificar *Inazuma Eleven GO Strikers 2013* (Wii) sobre el mod Xtreme 2.0. Python 3.7 o superior, sin dependencias. Todo en español.

- `scripts/`: compresor ShadeLz, cambio de datos de jugadores y visor de `main.dol`. `templates/`: descriptores de Riivolution y Dolphin. `docs/`: estado y pruebas.

## Quién hace qué

Se trabaja desde T3 Code con dos papeles:

- **Claude, orquestador**: habla con el usuario, decide y encarga con la skill `tarea`. No escribe código, ni usa subagentes de Claude salvo que el usuario los pida.
- **DeepSeek, `programador`** (`.opencode/agents/programador.md`, en OpenCode Go): hace la tarea entera, de buscar a abrir la PR.

Para un cambio evidente, el usuario puede hablar directamente con el `programador`, sin Claude. Delicado, a revisar entero: el formato de los datos.

## Skills

Viven en `.claude/skills/` y las leen Claude Code y OpenCode. Quien hace el trabajo carga las que toquen antes de editar, y solo esas.

Las de la tabla son comunes a varios proyectos: enlaces a la copia del servidor donde se trabaja (`/home/dev/skills-comunes`), y se cambian allí. Fuera de él no están: sigue `CONTRIBUTING.md`.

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
- Para proponer tareas, mira también «Próximos pasos» de `docs/estado.md` y la rama `ccr-82b58084-dinobq`, que tiene trabajo sin integrar.

Si un dato importa, compruébalo en el código: la documentación puede ir por detrás.

## Reglas

- Un script nunca escribe encima del original: lee uno y escribe otro.
- Las posiciones y tamaños del formato se documentan en `docs/estado.md`, con su fuente.
- Lo probado en Dolphin y lo supuesto se escriben por separado.

## Comprobar

`python3 -m py_compile scripts/*.py`. No hay tests ni se puede abrir el juego aquí: di qué hay que probar en Dolphin.

## Si algo falla

Pide la revisión del juego, el fichero usado y lo que se ve en Dolphin.

## Release

La versión vive solo en el tag. Subir a `main` no despliega nada.

## Antes de dar un cambio por terminado

- ¿Funciona con el fichero de otra revisión o avisa?
- ¿Está apuntado en `docs/pruebas.md` lo que se ha probado?
- El cambio, en `docs/CHANGELOG.md`.
- Si algo ha cambiado de estado, también `docs/estado.md`.
- En la PR, una línea por cada punto que aplique.

## Seguridad

- **Nada del juego en el repositorio**: ni ISO, ni ficheros extraídos, ni parches de traducción, ni mods de otros, ni partidas (`docs/NO_INCLUIDO.md`).
- No leas, imprimas ni subas secretos: `.env` no, `.env.example` sí.
- Nada de `git reset --hard`, `git clean`, borrados recursivos ni publicar paquetes sin permiso explícito.
- Nunca push directo a `main` ni a `developer`.

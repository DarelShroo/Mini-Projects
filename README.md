# Mini-Projects

Proyectos personales pequeños: juegos y utilidades en Python y Java.

Cada carpeta es un **subproyecto independiente**: conserva sus propias dependencias, configuración, recursos e instrucciones de ejecución. No hay un build común; entra en la carpeta del subproyecto y sigue su README.

## Contenido

### Python

| Proyecto | Tecnologías | Commits | Periodo | Repositorio original |
|---|---|---:|---|---|
| [Arkanoid](Python/Arkanoid/) | Python 3, Pygame | 1 | 2022-01 → 2022-01 | `Arkanoid` |
| [PyNotepad (PyQt5)](Python/PyNotepad-PyQt5/) | Python 3, PyQt5 | 2 | 2020-07 → 2021-06 | `PyNotepad-PyQt5` |
| [Spotify top 50](Python/Spotify/) | Python 3 | 2 | 2021-06 → 2021-06 | `Spotify` |
| [Piedra, papel, tijera, lagarto, Spock](Python/pptls/) | Python 3 | 2 | 2020-07 → 2020-07 | `pptls` |

### Java

| Proyecto | Tecnologías | Commits | Periodo | Repositorio original |
|---|---|---:|---|---|
| [El juego de la vida](Java/The-game-of-life/) | Java (proyecto IntelliJ, sin Maven) | 1 | 2023-09 → 2023-09 | `The-game-of-life` |

## Historial

Este repositorio se creó reuniendo repositorios independientes **sin perder su historial**: cada proyecto se movió a su carpeta con `git filter-repo --to-subdirectory-filter` y se integró con un *merge* (`--allow-unrelated-histories`). Se conservan todos los commits, autores, fechas y mensajes originales.

Para ver la historia de un proyecto concreto:

```bash
git log -- <carpeta-del-proyecto>/
```

Las ramas secundarias de los repositorios originales se conservan como ramas `archive/<repositorio>/<rama>`:

- `archive/Spotify/master`

Solo se eliminaron del historial artefactos regenerables (carpetas de compilación, cachés, dependencias descargables) y, en su caso, secretos. El detalle está en el informe de la reorganización.

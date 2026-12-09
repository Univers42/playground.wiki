# Resolución de problemas

## Git

**`fatal: not a git repository`.** Entra en el directorio del proyecto con `cd playground`.

**`Permission denied` o `403` al enviar.** Comprueba `git remote -v`. Si trabajas desde una copia, `origin` debe apuntar al repositorio de tu usuario.

**`Updates were rejected because the remote contains work that you do not have`.** Otra persona envió cambios antes. Ejecuta `git pull --rebase`, resuelve los conflictos si los hay y vuelve a enviar.

**Creé mi commit en `develop` o `main` por error.** Crea una rama desde el commit actual con `git switch -c feature/mi-cambio` y abre la solicitud desde esa rama.

**`[ERROR] Commit header must match` u otro error del hook.** El commit no se creó. Lee el motivo y corrige el mensaje. Ejemplo: `docs(readme): Corrige la fecha de la batalla de Lodi`. Consulta la [guía de mensajes](Contribution-Workflow#6-escribe-un-mensaje-de-commit-convencional).

**Conflicto en el README.** Localiza `<<<<<<<`, `=======` y `>>>>>>>`. Decide qué texto conservar, elimina las marcas y ejecuta `git add README.md` y `git commit`.

## Solicitudes de cambios

**No aparecen las comprobaciones.** En una primera contribución desde una copia puede ser necesario que alguien autorice la ejecución. Pregúntalo en la solicitud.

**La comprobación falla aunque el texto parece correcto.** Lee la anotación de **Files changed**. Entre las causas frecuentes están los caracteres invisibles copiados de la web, los emojis y las frases en otro idioma.

**Se marca un nombre correcto.** Solicita su inclusión en el [vocabulario del control](README-Quality-Gate#cuando-el-control-se-equivoca).

## Convenciones

El control `conventions` indica si el problema está en la rama, la descripción, el título o un commit.

- **`is not a gitflow branch name`**. Cambia el nombre con `git branch -m feature/12-fecha-lodi`, envía la nueva rama con `git push -u origin feature/12-fecha-lodi`, abre otra solicitud y cierra la anterior.
- **`branches merge into develop, not into main`**. Selecciona **Edit** junto al título, cambia la rama de destino a `develop` y espera la nueva ejecución.
- **`say which issue this solves`**. Añade `Closes #<número>` con la incidencia real a la descripción. La comprobación se repite automáticamente.
- **Error en el título.** Usa el formato de un commit, por ejemplo `docs(readme): Corrige la fecha de la batalla de Lodi`.
- **Error en `commit <sha>`.** Para el último mensaje usa `git commit --amend`; para uno anterior, `git rebase -i upstream/develop` y `reword`. Envía tu rama con `git push --force-with-lease`. Reserva estas operaciones para tu propia rama de trabajo.

## Comprobaciones en el equipo local

| Mensaje o síntoma | Qué hacer |
|---|---|
| `make: command not found` | En Debian o Ubuntu, `sudo apt install make`; en macOS, `xcode-select --install`; en Windows, utiliza WSL. |
| `<tool> is missing` o `Node.js ... is too old for Vite 7` | Instala la herramienta indicada o utiliza `make docker` o `make docker-check`. La primera compilación de la imagen tarda unos minutos. |
| `could not run, which says nothing about your work` | Ha fallado una herramienta o la red. Lee el mensaje anterior o prueba el comando equivalente de Docker. |
| `Address already in use` | El puerto 8000 está ocupado. Prueba `make PORT=8001`. |
| `there is no upstream/develop to compare with` | Ejecuta `git remote add upstream https://github.com/Univers42/playground.git` y `git fetch upstream`. |
| `vendor/markdown-engine is not at <commit>` | `make` conserva tu clon del motor. Guarda tus cambios locales antes de reemplazarlo por la revisión de CI y ejecuta `make` otra vez. |
| `pipx: command not found` | Ejecuta `python3 -m pip install --user pipx` y `python3 -m pipx ensurepath`. Abre una terminal nueva. |
| `No matching distribution found for lingua-language-detector` | Usa Python 3.12 con `pipx run --python python3.12 scripts/readme_gate.py`. |
| Falta `java` o LanguageTool no arranca. | Instala Java 17 o posterior y comprueba la instalación con `java -version`. |
| La primera ejecución parece detenida. | Espera a que termine la descarga de LanguageTool. |
| Código de salida 2. | El control no pudo ejecutarse. Lee la última línea para identificar si falta una herramienta o ha fallado la red. |

## Si todavía necesitas ayuda

Publica en [Preguntas y respuestas](https://github.com/Univers42/playground/discussions/categories/q-a) el comando que ejecutaste y el mensaje completo que recibiste.

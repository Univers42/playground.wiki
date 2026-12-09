# Cómo contribuir

Seguimos **gitflow**. La rama `main` contiene lo publicado y `develop` reúne el trabajo para la siguiente versión. Los cambios entran en ambas ramas mediante solicitudes de cambios.

## 1. Elige una incidencia

Abre una [incidencia](https://github.com/Univers42/playground/issues) o elige una abierta y comenta que te encargas. Identifica en tu propuesta la incidencia que resuelves.

## 2. Prepara tu copia

Abre <https://github.com/Univers42/playground> y selecciona **Fork**. Sustituye `TU-USUARIO` por tu nombre de GitHub:

```sh
git clone https://github.com/TU-USUARIO/playground.git
cd playground
git remote add upstream https://github.com/Univers42/playground.git
git fetch upstream
```

## 3. Crea una rama

```sh
git switch -c feature/12-fecha-lodi upstream/develop
```

| Rama | Origen | Destino | Ejemplo |
|---|---|---|---|
| `feature/<tema>` | `develop` | `develop` | `feature/12-fecha-lodi` |
| `bugfix/<tema>` | `develop` | `develop` | `bugfix/enlace-roto` |
| `release/<x.y.z>` | `develop` | `main` | `release/1.1.0` (organización) |
| `hotfix/<tema>` | `main` | `main` | `hotfix/1.0.1` (organización) |

Escribe el tema en minúsculas, con guiones y sin tildes. Se rechazan nombres como `patch-1`, `fix_typo` y `Feature/Lodi`. Si usas [git-flow](https://github.com/petervanderdoes/gitflow-avh), ejecuta `git branch main upstream/main`, `git flow init -d` y `git flow feature start 12-fecha-lodi`.

## 4. Haz un cambio concreto

Edita el README, los estilos, el HTML o el archivo indicado en la incidencia. Un cambio centrado en un solo asunto facilita que otra persona lo revise línea por línea.

## 5. Comprueba el cambio antes de enviarlo

Ejecuta `make check` para compilar el sitio y comprobar el README, la rama y los commits. Si falta una herramienta, el mensaje indica dónde obtenerla. Con solo Docker puedes usar `make docker-check`. El comando `make` sirve la página en <http://localhost:8000>. Corrige los avisos antes de enviarla. Consulta el [control de calidad](README-Quality-Gate).

## 6. Escribe un mensaje de commit convencional

El primer `make` activa la comprobación local. También puedes hacerlo con `git config core.hooksPath .githooks`.

```sh
git add README.md
git commit -m "docs(readme): Corrige la fecha de la batalla de Lodi"
```

El formato es `tipo(ámbito): Descripción`. El tipo se escribe en minúsculas: `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `build`, `ci`, `chore` o `revert`. El ámbito identifica la parte modificada, como `readme`, `wiki`, `css` o `gate`. La descripción debe tener entre 25 y 170 caracteres, comenzar con mayúscula y terminar sin punto. Se rechazan `WIP`, `debug`, `temporary`, `fixup!` y `squash!` en cualquier parte del mensaje. Un mensaje como `update` tampoco cumple las reglas.

## 7. Envía la rama y abre la solicitud

```sh
git push -u origin feature/12-fecha-lodi
```

Abre el enlace que imprime GitHub. Para una mejora, selecciona **`develop`** como destino. Escribe el título como un mensaje de commit, explica qué cambiaste y por qué, cita las fuentes de los datos y enlaza la incidencia real con una línea como `Closes #12`.

## 8. Lee el resultado

| Control | Qué comprueba |
|---|---|
| `gate` | Calidad del README. |
| `conventions` | Ramas, incidencia enlazada, título y mensajes de commit. |
| `build` | Compilación del sitio. |

Los resultados suelen aparecer en uno o dos minutos. Si pasan, espera la revisión. Si fallan, lee el resumen o las anotaciones en **Files changed**. Corrige el error y vuelve a enviar a la misma rama para repetir las comprobaciones. Consulta [Resolución de problemas](Troubleshooting#convenciones).

## 9. Después de la fusión

Cuando el contenido de `develop` se publica en `main`, el sitio vuelve a compilarse. Una vez confirmada la fusión y comprobado que no tienes trabajo local pendiente, puedes limpiar la rama local:

```sh
git switch develop
git pull upstream develop
git branch -D feature/12-fecha-lodi
```

Una fusión mediante **Squash and merge** crea un commit nuevo: Git puede seguir considerando que los commits originales de tu rama están sin fusionar.

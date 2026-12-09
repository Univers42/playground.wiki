# Integración y despliegue continuos

Hay cuatro flujos en `.github/workflows/`. Tres de ellos evalúan cada solicitud de cambios.

## Integración continua con readme-gate.yml

El trabajo `gate` se ejecuta en cada solicitud, con cada envío a `main` o `develop` y bajo demanda.

| Paso | Motivo |
|---|---|
| Descargar la rama de destino | El control y su política proceden de una rama mantenida. |
| Leer el README propuesto | Solo se toma el archivo como dato. |
| Preparar Node.js, Java y Python 3.12 | Son los entornos que necesitan las herramientas. |
| Guardar LanguageTool en caché | Evita repetir una descarga grande. |
| Ejecutar las autopruebas | El control debe detectar los 27 casos conocidos antes de evaluar el README. |
| Comprobar `README.md` | Genera el diagnóstico de la propuesta. |

El token solo tiene lectura de contenido, las credenciales se descartan tras la descarga y los mensajes se escapan para que el texto del README no se interprete como instrucciones en los registros. Se rechazan los enlaces simbólicos llamados `README.md`.

## Ramas y commits con conventions.yml

El trabajo `conventions` se ejecuta al abrir o actualizar una solicitud y cuando se editan su título o descripción. Lee `scripts/conventions.py` y la configuración de commitlint desde la rama predeterminada. Descarga los commits de la propuesta como datos y contrasta el hook `.githooks/commit-msg` con las reglas de [commitlint](https://commitlint.js.org/). Comprueba ramas de origen y destino, el enlace `Closes #<número>`, el título y los mensajes de commit. Cada diagnóstico identifica la parte afectada.

## Despliegue con pages.yml

El trabajo `build` compila en cada solicitud y tras cada envío a `main`. Descarga el repositorio y una revisión concreta del motor de representación, y transforma el artículo en una página HTML estática. Las solicitudes solo compilan; el despliegue a GitHub Pages corresponde al trabajo con permisos de escritura al publicar la versión.

## Marcador con game.yml

Responde a incidencias, comentarios, debates, ediciones de la wiki, copias, estrellas y resultados de `gate` y `conventions`. Espera un minuto para agrupar eventos, recalcula todo el marcador desde GitHub y escribe la clasificación en la incidencia fijada. Puede leer los datos necesarios y editar incidencias. Las propuestas de copias externas puntúan a través de las comprobaciones que activan. Consulta el [juego de contribuciones](Contribution-Game).

## Reglas de rama

- Cada cambio en `main` o `develop` pasa por una solicitud con dos aprobaciones, conversaciones resueltas y comprobaciones actualizadas.
- `gate`, `conventions` y `build` deben proceder de GitHub Actions y aprobar el cambio.
- Se impiden los envíos forzados y la eliminación de las ramas protegidas.
- `develop` admite agrupar los commits de una funcionalidad. En `main` se utiliza un commit de fusión para conservar el historial de publicación y permitir la incorporación posterior a `develop`.
- El trabajo `conventions` aplica las reglas de nombres de ramas y mensajes.

## Limitaciones documentadas

| Asunto | Seguimiento |
|---|---|
| Una solicitud puede modificar el flujo que la evalúa. | [#12](https://github.com/Univers42/playground/issues/12) |
| El despliegue puede iniciarse sin esperar al control del README. | [#17](https://github.com/Univers42/playground/issues/17) |
| Las etiquetas de las acciones pueden cambiar de commit. | [#14](https://github.com/Univers42/playground/issues/14) |

## Elección del evento

El proyecto utiliza `pull_request` y selecciona explícitamente el origen de los scripts y de la política. Se descartó `pull_request_target` por las restricciones y los riesgos que encontró el equipo al ejecutar el flujo con el contexto de la rama de destino. La incidencia #12 recoge el riesgo pendiente relativo al propio archivo de flujo.

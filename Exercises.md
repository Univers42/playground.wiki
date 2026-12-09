# Ejercicios

Hazlos en orden. Cada uno dura unos diez minutos y puntúa en el [juego de contribuciones](Contribution-Game). Si te atascas, consulta [Resolución de problemas](Troubleshooting) o pide ayuda durante el seminario.

## Ejercicio 1. Tu primera solicitud

**Objetivo:** conseguir que se incorpore una mejora real.

1. Elige una incidencia y comenta que te encargas.
2. Crea una copia del repositorio, clónala y abre una rama desde `develop` con `git switch -c feature/<número>-<tema> upstream/develop`. Consulta la [guía](Contribution-Workflow).
3. Mejora una frase en español del README.
4. Usa un mensaje convencional, como `docs(readme): Corrige la fecha de la batalla de Lodi`.
5. Envía la rama y abre una solicitud hacia `develop` con `Closes #<número>` en la descripción.
6. Comprueba que `gate`, `conventions` y `build` pasan. Con las tres en verde has completado la parte práctica del ejercicio.

## Ejercicio 2. Interpreta un fallo

Abre una de las [solicitudes de demostración, de la #1 a la #10](https://github.com/Univers42/playground/pulls). Busca la anotación en **Files changed**. Identifica la línea, el control que se activó, el motivo y la corrección. Terminas cuando puedes explicarle el fallo a otra persona en una frase.

## Ejercicio 3. Introduce un error y corrígelo

Añade a una rama nueva una frase con una falta de ortografía y abre una solicitud. Localiza la ejecución fallida. Corrige la palabra, crea un commit y envíalo a **la misma rama**. Debes poder mostrar una ejecución fallida y otra correcta en la misma solicitud.

## Ejercicio 4. Poner a prueba los controles

Explora qué contenido editorial detecta el README. Observa qué ocurre con una palabra escrita con cifras, texto oculto, una letra de otro alfabeto o una frase en otro idioma. Prueba también una rama `patch-1`, un commit `update` o `WIP`, el destino `main` para una funcionalidad, o una descripción sin `Closes #<número>`.

El ejercicio termina cuando el control explica el error o cuando documentas un caso que debería haber detectado. Si la organización confirma el hallazgo, añade la etiqueta `hole-found`. Consulta el [juego](Contribution-Game).

## Ejercicio 5. Revisa una propuesta ajena

Elige una solicitud de otra persona y lee las diferencias. Comprueba si el dato es correcto y tiene fuente. Deja un comentario en una línea concreta con el cambio que propones y el motivo. Quien lo reciba debería poder aplicarlo sin pedirte aclaraciones.

## Ejercicio 6. Repara la integración continua

Elige una de las incidencias de aviso [entre la #11 y la #22](https://github.com/Univers42/playground/issues) que siga abierta. Las propuestas originales plantean reparaciones breves, de unas diez líneas o menos. Implementa la solución en una rama y enlaza la incidencia mediante `Closes #<número>`. El objetivo es que una persona responsable pueda fusionar tu propuesta sin reescribirla.

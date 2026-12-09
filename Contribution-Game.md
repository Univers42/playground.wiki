# Juego de contribuciones

Durante el seminario, cada actividad con la que practicas GitHub da puntos. La incidencia fijada del [marcador](https://github.com/Univers42/playground/issues/33) muestra la clasificación y el valor de cada actividad.

## Cómo jugar

1. **Elige una incidencia.** Busca una entre las [incidencias abiertas](https://github.com/Univers42/playground/issues) o crea la tuya. Deja un comentario para indicar que te encargas. Puedes trabajar en el texto, los estilos, el HTML o el Markdown.
2. **Abre una solicitud y supera las comprobaciones.** Sigue la [guía de contribución](Contribution-Workflow). Para una mejora, crea una rama `feature/` desde `develop`, usa mensajes convencionales y escribe `Closes #<número>` en la descripción. Deben pasar `gate`, `conventions` y `build`.
3. **Prueba los controles.** Observa cómo responden a faltas de ortografía, lenguaje inadecuado, otro idioma, caracteres invisibles, una rama `patch-1` o un commit llamado `update`. Conseguir que se detecte un error suma puntos; corregirlo en la misma propuesta suma más. Consulta el [ejercicio 4](Exercises#ejercicio-4-poner-a-prueba-los-controles).
4. **Ayuda a otra persona.** Revisa una solicitud ajena, edita la wiki, abre un [debate](https://github.com/Univers42/playground/discussions) o responde a una pregunta.
5. **Documenta un fallo real.** Si un control acepta contenido que debería rechazar, abre una incidencia y explica qué ocurrió. Cuando la organización lo verifica y añade `hole-found`, obtienes la mayor recompensa del juego.

## Juego limpio

- Cada actividad tiene un máximo. El décimo comentario en el mismo hilo y la sexta incidencia ya no suman.
- Los comentarios cuentan una vez por hilo y las revisiones una vez por solicitud ajena.
- Los bots y las personas organizadoras quedan fuera de la clasificación.
- Las expresiones vulgares solo sirven como ejemplos para el control. Dirígete a las personas con respeto, según el [código de conducta](https://github.com/Univers42/playground/blob/develop/.github/CODE_OF_CONDUCT.md).
- El marcador muestra los nombres públicos de GitHub. Participa con una cuenta cuyo nombre quieras mostrar.

## Cómo se actualiza el marcador

El flujo [game.yml](https://github.com/Univers42/playground/blob/develop/.github/workflows/game.yml) responde a incidencias, comentarios, debates, ediciones de la wiki, copias, estrellas y comprobaciones de solicitudes. Espera un minuto para agrupar la actividad. Después, [scripts/game.py](https://github.com/Univers42/playground/blob/develop/scripts/game.py) vuelve a leer los registros de GitHub y actualiza la clasificación. Cada ejecución recalcula los puntos sin depender de un estado anterior.

La actualización suele tardar uno o dos minutos. Si es tu primera solicitud desde una copia, puede que alguien de la organización tenga que autorizar las comprobaciones. La solicitud puntuará cuando se ejecuten. Puedes leer el código: si encuentras una forma de obtener puntos sin hacer la actividad, también cuenta como fallo del juego.

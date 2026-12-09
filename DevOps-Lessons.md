# Lecciones de DevOps

En este repositorio practicamos cómo detectar un error, repararlo en público y facilitarle el trabajo a la siguiente persona. Cada incidencia recoge un caso del proyecto y una propuesta de solución.

## Qué salió mal

| Lección | Qué ocurrió | Incidencia |
|---|---|---|
| Un control debe poder bloquear la fusión. | `main` estuvo desprotegida. | [#11](https://github.com/Univers42/playground/issues/11), resuelta |
| Protege el control que decide si se acepta el cambio. | Una propuesta podía editar su propio flujo de evaluación. | [#12](https://github.com/Univers42/playground/issues/12) |
| Depura en una rama propia. | Fallaron cinco commits de `main` y después se reescribió el historial. | [#13](https://github.com/Univers42/playground/issues/13) |
| Fija el código que ejecutas. | Las acciones estaban referenciadas mediante etiquetas móviles. | [#14](https://github.com/Univers42/playground/issues/14) |
| Haz reproducible la compilación. | Faltaba un archivo de bloqueo. | [#15](https://github.com/Univers42/playground/issues/15) |
| Verifica las descargas. | Se obtenían herramientas durante la ejecución sin comprobar su integridad. | [#16](https://github.com/Univers42/playground/issues/16) |
| Publica solo lo que ha superado los controles. | El despliegue no esperaba al control del README. | [#17](https://github.com/Univers42/playground/issues/17) |
| Activa las protecciones disponibles. | El análisis de secretos y las actualizaciones de seguridad estaban desactivados. | [#18](https://github.com/Univers42/playground/issues/18) |
| Automatiza las pruebas que haces en tu equipo. | El análisis estático solo se había pasado en un portátil. | [#19](https://github.com/Univers42/playground/issues/19) |
| El historial también documenta el proyecto. | Había commits llamados `update`. | [#20](https://github.com/Univers42/playground/issues/20), resuelta |
| Haz que los fallos reales se distingan. | Diez solicitudes de demostración permanecían en rojo. | [#21](https://github.com/Univers42/playground/issues/21) |
| Asigna responsables a los archivos sensibles. | Faltaban responsables y plantillas. | [#22](https://github.com/Univers42/playground/issues/22) |

## Qué funcionó

El control pudo mantenerse en unas 330 líneas porque reutilizaba herramientas existentes. Antes de revisar cada README, comprueba con ejemplos conocidos que sus propias reglas siguen funcionando. Cada trabajo recibe los permisos que necesita. La política se revisa como cualquier otro cambio en `readme-gate.toml`, y las limitaciones conocidas quedan documentadas.

## Qué aplicar en otro proyecto

1. Automatiza los controles repetitivos para dedicar la revisión humana a las decisiones importantes.
2. Detecta el error en el equipo local o en la solicitud antes de que llegue a `main`.
3. Envía cambios pequeños y frecuentes para facilitar la revisión.
4. Guarda en el control de versiones lo necesario para reproducir el trabajo.
5. Da prioridad a reparar una compilación fallida que afecta al equipo.
6. Documenta el fallo y su solución en una incidencia accesible a la siguiente persona.

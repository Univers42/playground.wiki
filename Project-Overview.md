# Descripción del proyecto

## La idea

El artículo es breve para que el trabajo del seminario se concentre en cómo colaborar. Una persona propone un cambio, los controles lo comprueban y otras personas lo revisan. Si falla una prueba, la corrección se envía a la misma rama. Una vez publicada la versión en `main`, el sitio se actualiza.

## Archivos

| Ruta | Función |
|---|---|
| `README.md` | Presentación del seminario y del juego en español. Es el documento que evalúa el control de calidad. |
| `napoleon.omd` | Artículo sobre Napoleón a partir del que se construye la página. |
| `Makefile` | `make` sirve el sitio, `make check` comprueba la propuesta y `make help` enumera las tareas. |
| `Dockerfile` | Reúne las herramientas para ejecutar `make docker` y `make docker-check`. |
| `scripts/readme_gate.py` | Coordina las herramientas de análisis del README. |
| `.github/readme-gate.toml` | Define idioma, caracteres, vocabulario y palabras restringidas. |
| `.github/.markdownlint-cli2.jsonc` | Reglas de estructura Markdown. |
| `scripts/build.mjs`, `src/` | Transforman el artículo en la página web. |
| `.github/workflows/readme-gate.yml` | Comprueba el README en las solicitudes y en las ramas `main` y `develop`. |
| `.github/workflows/conventions.yml`, `scripts/conventions.py`, `.github/commitlint.config.mjs` | Comprueban las ramas, los enlaces a incidencias y los mensajes de commit. |
| `.githooks/commit-msg` | Aplica las convenciones locales. Procede de [Univers42/scripts](https://github.com/Univers42/scripts). |
| `.github/workflows/pages.yml` | Compila cada propuesta y despliega los envíos a `main`. |
| `.github/workflows/game.yml`, `scripts/game.py` | Generan el [marcador del juego](Contribution-Game). |
| `.github/CONTRIBUTING.md` | Guía para quienes contribuyen. |

## Herramientas del control

| Comprobación | Herramienta |
|---|---|
| Estructura Markdown | markdownlint |
| Ortografía y gramática | LanguageTool |
| Idioma de cada frase | lingua |
| Expresiones vulgares | glin-profanity |
| Lectura de Markdown | markdown-it-py |

## Sitio publicado

Cada envío a `main` reconstruye la página en <https://univers42.github.io/playground/>. El motor de representación se descarga desde un commit concreto para que la compilación utilice la misma revisión del motor.

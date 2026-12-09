# Control de calidad del README

El control lee el `README.md` de la propuesta e indica los problemas encontrados.

## Qué comprueba

| Control | Qué detecta | Ejemplo |
|---|---|---|
| `markdown` | Estructura Markdown incorrecta | Pasar de un encabezado de nivel 2 a uno de nivel 4. |
| `structure` | Segundo título, metadatos iniciales o documento vaciado | Dos líneas que comienzan con `# `. |
| `spelling` | Ortografía | `increible`, `xq`. |
| `writing` | Gramática y tipografía | `La problema`. |
| `language` | Frases en otro idioma | `He was a great general anyway.` |
| `profanity` | Expresiones vulgares o coloquiales, incluso disimuladas | `m1erd4` o una palabra dividida por marcas de negrita. |
| `hidden` | Contenido que el lector no ve | HTML o `<!-- comentarios -->`. |
| `characters` | Emojis, caracteres invisibles o letras visualmente similares | Una `і` cirílica en una palabra latina. |

## Cómo ejecutarlo

`make check` ejecuta el control junto con las demás comprobaciones y `make test` ejecuta sus autopruebas. Para invocarlo directamente, necesitas Java 17 o posterior, Node.js, Python 3.12 y `pipx`:

```sh
pipx run --python python3.12 scripts/readme_gate.py
pipx run --python python3.12 scripts/readme_gate.py --self-test
```

Con solo Docker puedes usar `make docker-check`. La primera ejecución descarga LanguageTool; las siguientes reutilizan la descarga.

## Cómo leer el diagnóstico

```text
README.md:3: [spelling] «increible»: Se ha encontrado un posible error ortográfico. Suggested: «increíble», «increíbles». [MORFOLOGIK_RULE_ES]
```

El diagnóstico identifica el archivo, la línea, el control, el texto afectado, la explicación y, si existe, la sugerencia de LanguageTool. Debajo aparece una indicación de reparación por cada tipo de problema. En GitHub también se muestra junto a la línea en **Files changed**.

Códigos de salida: `0` indica que el documento ha pasado; `1`, que hay problemas en el contenido; `2`, que el propio control no pudo ejecutarse.

## Cuando el control se equivoca

Si marca un nombre propio o un título correcto, indícalo en la solicitud y conserva la grafía correcta. Una persona responsable puede añadirlo a `[vocabulary]` en `.github/readme-gate.toml` de la rama de destino. Después se repite la prueba. Cambiar el vocabulario dentro de la propia propuesta no cambia la política utilizada para juzgarla.

## Qué requiere revisión humana

«Napoleón ganó la batalla de Waterloo» es una frase correcta desde el punto de vista lingüístico y falsa históricamente. La comprobación de los hechos requiere una fuente y una persona que la contraste.

## Ejemplos reales

Cada [solicitud de la #1 a la #10](https://github.com/Univers42/playground/pulls) contiene un error deliberado. Abre la pestaña **Checks** para ver el diagnóstico.

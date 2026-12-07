# Autoresearch2

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.21423305.svg)](https://doi.org/10.5281/zenodo.21423305)

**Web:** https://fborrasumh.github.io/autoresearch2/
**Idiomas:** español (por defecto), inglés y portugués.

Mejora iterativa y auditable de documentos con IA. Subes una memoria, una propuesta o un informe y defines con qué rúbrica se juzga. La IA propone un cambio pequeño cada vez y el código decide si se queda: solo lo conserva si no toca lo intocable, sube la nota, no empeora ningún criterio y gana a ciegas frente a la versión anterior. Adapta a documentos las ideas de [karpathy/autoresearch](https://github.com/karpathy/autoresearch): un bucle de experimentos con una métrica que conserva o revierte cada cambio.

## Cómo funciona

1. **Documento.** Word, PDF con texto, Markdown, texto o PowerPoint. Marcas las **restricciones**: cifras, nombres o citas que no se pueden tocar.
2. **Rúbrica.** Hay plantillas (memoria académica, propuesta de proyecto, propuesta I+D+i de empresa, informe técnico, contrato, artículo, plan de negocio, documentación de software). También puede proponerla la IA a partir de tu documento o, mejor, de la convocatoria o la guía de evaluación. Cada plantilla añade un **criterio oculto** contra el relleno.
3. **El bucle.** Eliges la nota objetivo, las iteraciones, el margen de aceptación, la tolerancia de Pareto, el número de hipótesis por iteración, cada cuánto se prueba un cambio estructural, cuántas veces se evalúa cada versión y si se busca evidencia externa.
4. **Ejecutar.** El evaluador mide el documento. El experimentador propone un cambio en forma de parche («buscar» → «reemplazar»). El cambio pasa por las puertas y se conserva o se revierte.
5. **Resultados y documento final.** Tabla completa de experimentos, gráficas, notas por criterio, el documento mejorado en Word, Markdown o texto y un informe de cambios en Word.

Hay un **ejemplo que funciona sin clave**: una propuesta I+D+i ficticia. Sus respuestas de la IA están precalculadas, pero pasan por el mismo bucle. Muestra un cambio conservado, otro revertido por la puerta de Pareto y otro bloqueado por una restricción.

## Qué hace la IA y qué comprueba el código

| La IA | El código |
|---|---|
| Puntúa cada criterio (evaluador) | Toma la mediana de N evaluaciones por criterio, buscándolas por su identificador, y recorta las notas fuera de 1-10 |
| Propone un cambio en forma de parche (experimentador) | Comprueba que cada fragmento «buscar» aparece **exactamente una vez**; si no, el cambio es inválido |
| — | Cuenta las apariciones de cada **restricción** tras el parche; si cambian, revierte sin gastar una evaluación |
| — | **Puerta 1, margen:** la nota visible debe subir al menos Δ |
| — | **Puerta 2, Pareto:** ningún criterio, tampoco los ocultos, puede bajar más de ε |
| Compara dos versiones a ciegas, en orden aleatorio, tres veces (juez) | **Puerta 3:** la nueva versión debe ganar al menos dos de tres |
| — | Marca toda **cifra nueva** que no estaba en el documento original |
| — | Comprueba que el documento final es exactamente el original más los cambios conservados, en orden |
| Propone cambios a la metodología (meta-analista) | Comprueba si el fragmento citado existe literalmente; la persona aprueba o rechaza cada propuesta |
| Propone la rúbrica desde una convocatoria | Comprueba que cada criterio cita un fragmento literal de la convocatoria |

El experimentador **nunca ve los criterios ocultos**. Si la nota visible sube mientras la oculta baja, la app avisa de un posible «gaming» de la métrica. Un modelo distinto para el experimentador reduce el sesgo de auto-preferencia. Todos los prompts se pueden leer y editar en «Agentes y prompts».

## Privacidad

- El documento, la rúbrica, el registro y el resultado se guardan **solo en este navegador** (IndexedDB). El proyecto se puede exportar e importar en JSON, sin claves.
- El documento sale hacia el proveedor de IA elegido (OpenAI, Google Gemini o Anthropic Claude, con la clave de cada persona) una vez por evaluación e hipótesis. Antes, los **correos, DNI/NIE y teléfonos** se sustituyen por marcadores (⟦CORREO-1⟧…). La correspondencia no sale del navegador y el documento final se restaura en él. **Los nombres de personas no se enmascaran.**
- Antes del primer envío de la sesión se muestra lo que va a salir y se pide confirmación.
- Si activas la búsqueda de evidencia, salen frases cortas de consulta hacia CrossRef, OpenAlex, PubMed y Wikipedia (sin clave) o Tavily (con clave, enviada en la cabecera).

## Límites

- La nota la pone una IA con tu rúbrica: es una **guía, no un juicio experto**. El bucle puede conservar cambios discutibles.
- El código comprueba parches, restricciones, puertas y cifras nuevas, pero **no que lo que afirma un cambio sea cierto**. Revisa siempre el documento final, sobre todo las cifras marcadas.
- El coste depende del documento y de los ajustes. La app estima los tokens (unos 4 caracteres por token) y, si escribes los precios de tu modelo, el coste. No conoce los precios reales de tu proveedor.
- «Detener» corta el bucle cuando termina la llamada en curso. Si se recarga la página con el bucle en marcha, se cierra con los cambios aceptados hasta entonces.
- El Word conserva el texto y los encabezados en Markdown, no el formato original del documento.
- Probada con IA simulada (tres proveedores, respuestas erróneas, errores 429 y JSON roto) en Chromium, en escritorio y en móvil. No se ha probado con claves reales en esta versión.

## Novedades de la versión 2.0

- Reconstruida con el sistema Forja: pantallas por pasos, tres idiomas, ayuda y ejemplo sin clave.
- OpenAI, Google Gemini o Anthropic Claude, con desplegable de los modelos de tu clave.
- Enmascarado reversible de datos personales y aviso previo al envío.
- Aviso de cifras nuevas y comprobación de que el documento final es el original más los cambios conservados.
- Las citas de la rúbrica propuesta desde una convocatoria se comprueban.
- Word real (.docx), informe de cambios en Word, CSV de experimentos y proyecto en JSON, sin depender de librerías externas.
- Precios editables en lugar de precios fijos.

## Cómo citar

Borrás Rocher, F. (2026). *Autoresearch2* (versión 2.0.0) [Software]. Universidad Miguel Hernández de Elche. https://doi.org/10.5281/zenodo.21423305

El DOI es el de concepto: apunta siempre a la última versión.

## Autoría y licencia

Fernando Borrás Rocher (Universidad Miguel Hernández de Elche, [ORCID 0000-0002-5519-4573](https://orcid.org/0000-0002-5519-4573)). Adapta las ideas de karpathy/autoresearch. Licencia MIT.

# Estándares de archivos multilingües

*[EN](./en-multilingual-naming-standards.md)* | **ES**

*Resumen: cómo nombra la Sona Coalition los archivos entre idiomas para que tanto humanos como máquinas encuentren su camino. Los nombres de archivo hablan el idioma del lector; la correspondencia entre versiones de idioma vive en el vocabulario, medible como todo lo que construimos. Adoptado por about-private#86.*

## El estándar

1. **Los nombres de archivo están localizados y prefijados con el código de idioma.** Un archivo tiene un nombre por idioma, significativo en ese idioma: `en-multilingual-naming-standards.md`, `es-estándares-archivos-multilingües.md`. El código de idioma es un prefijo ISO en minúsculas seguido de un guion.

2. **`README.md` es el índice de enlaces neutro.** Sin prefijo, en cada directorio, y conteniendo *solo* enlaces a las versiones de idioma de su contenido (más el listado de directorio que el directorio necesite). Responde «¿qué idiomas tiene este directorio?» y nada más.

3. **La correspondencia entre versiones de idioma vive en un `skos.ttl` al mismo nivel de directorio.** Un concepto por documento; el nombre de archivo de cada idioma es el `skos:prefLabel` en ese idioma. Los términos usados solo a este nivel se definen aquí; **los términos usados a otros niveles se definen en el nivel más bajo del árbol de archivos para que todas las instancias queden cubiertas** (los componentes de toda la coalición viven en `i18n.skos.ttl` del repositorio sona).

4. **El texto del enlace está localizado; los nombres de archivo son los pares correspondidos.** Un documento en español enlaza nombres de archivo en español con texto de enlace en español. Las referencias externas enlazan el nombre canónico en inglés.

5. **El inglés es canónico para el significado.** El archivo de cualquier otro idioma es una traducción de registro — marcada como tal, con el original inglés nombrado al principio del archivo.

6. **Es medible.** Comprobaciones de jichi-measure, cuando el equipo exista: cada archivo nombrado en un skos.ttl existe; cada archivo localizado en un directorio está registrado en el skos.ttl de ese directorio; cada traducción nombra su original inglés. La fidelidad de significado queda con la revisión humana.

## Por qué

Para un humano que no habla inglés, un nombre de archivo en inglés es un muro. Para las máquinas y para la memoria de la coalición, un nombre localizado sin correspondencia es un enlace perdido. Este estándar conserva ambos: nombres que el lector entiende, y una correspondencia que una medida puede comprobar.

---

*Adoptado por la coalición el 2026-12-17 (about-private#86). Los cambios llegan por pull request, como todo lo compartido.*

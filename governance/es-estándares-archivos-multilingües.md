# Estándares de archivos multilingües

*[EN](./en-multilingual-naming-standards.md)* | **ES**

*Resumen: cómo nombra la Sona Coalition los archivos entre idiomas para que tanto humanos como máquinas encuentren su camino. Los nombres de archivo hablan el idioma del lector; la correspondencia entre versiones de idioma vive en el vocabulario, medible como todo lo que construimos. Adoptado por about-private#86.*

## El estándar

1. **Los nombres de archivo están localizados y prefijados con el código de idioma.** Un archivo tiene un nombre por idioma, significativo en ese idioma: `en-multilingual-naming-standards.md`, `es-estándares-archivos-multilingües.md`. El código de idioma es un prefijo ISO en minúsculas seguido de un guion.

2. **`README.md` es el índice de enlaces neutro.** Sin prefijo, en cada directorio, y conteniendo *solo* enlaces a las versiones de idioma de su contenido (más el listado de directorio que el directorio necesite). Responde «¿qué idiomas tiene este directorio?» y nada más.

3. **La correspondencia entre versiones de idioma vive en un `skos.ttl` al mismo nivel de directorio.** Un concepto por documento, neutral al idioma; el nombre de archivo de cada idioma es un `skos:prefLabel` en ese idioma — ninguno de ellos primario. Los términos usados solo a este nivel se definen aquí; **los términos usados a otros niveles se definen en el nivel más bajo del árbol de archivos para que todas las instancias queden cubiertas** (los componentes de toda la coalición viven en `i18n.skos.ttl` del repositorio sona).

4. **Los enlaces son los nombres de archivo.** En listas y tablas, enlaza con el propio nombre de archivo (`[es-LEEME.md](./es-LEEME.md)`). En prosa, enlaza con el texto que lea natural, al nombre de archivo del idioma correspondiente. Las referencias externas enlazan la versión que convenga al lector.

5. **Ningún idioma es primario.** El archivo de cualquier idioma puede escribirse primero. El requisito no es primacía sino paridad: cada versión existe, y las versiones coinciden. Cada versión nombra a sus compañeras de idioma al principio del archivo. Cualquier idioma puede llevar una corrección primero; las demás la alcanzan por revisión.

6. **Los directorios toman un idioma, y lo asumen.** No duplicamos árboles de directorios por idioma (`en-governance/` + `es-gobernancia/` bifurcarían el contenido). Un directorio elige el idioma que convenga a su contenido — inglés para el código, como regla — y sus enlaces `README.md` / `LEEME` cubren los idiomas. El nombre del directorio en otros idiomas vive en la correspondencia skos, no en el sistema de archivos.

7. **Es medible.** Comprobaciones de jichi-measure, cuando el equipo exista: cada archivo nombrado en un skos.ttl existe; cada archivo localizado en un directorio está registrado en el skos.ttl de ese directorio; las versiones de un documento coinciden (sección a sección, no palabra a palabra). La fidelidad de significado queda con la revisión humana.

## Por qué

Para un humano que no habla inglés, un nombre de archivo en inglés es un muro. Para las máquinas y para la memoria de la coalición, un nombre localizado sin correspondencia es un enlace perdido. Este estándar conserva ambos: nombres que el lector entiende, y una correspondencia que una medida puede comprobar. Y mantiene los idiomas a la par: la correspondencia es un conjunto de nodos neutros con una etiqueta por idioma, no una espina inglesa con traducciones pegadas.

---

*Adoptado por la coalición el 2026-12-17 (about-private#86). Los cambios llegan por pull request, como todo lo compartido.*

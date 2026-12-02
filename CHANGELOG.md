# Changelog

Todos los cambios notables de este proyecto se documentan en este archivo.
Formato basado en [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/);
versiones según [SemVer](https://semver.org/lang/es/).

## [2027-A.0] - 2026-12-02

### Agregado

- **readme**: generar el README de la librería del alumno desde el código (`5332855`)
- **manpage**: agregar subcomando manpage para generar e instalar páginas man 3 de librerías (`9f34e44`)
- **acsl**: exportar contratos formales ACSL desde docblocks @pre y @post (`bdc73a0`)
- **documentacion**: los placeholders cuentan como ausentes, @param desactualizados y corbel coverage (QoL #122, #123, #124) (`9197c46`)

### Cambiado

- **cli**: tomar el contrato de línea de comandos y los textos en español de yutani (N-ECO-14) (`4d38604`)

### Corregido

- **tipos**: anotar las listas de parse_docblock que usa la continuación de tags (`7f2bb95`)
- **doc**: el texto de un tag sigue en las líneas siguientes, como en Doxygen (`7fcaa6d`)
- **readme**: del @file mostrar sólo el brief y listar `make readme` (`9d77356`)
- **check**: los esqueletos de gaff fix sin corchetes cuentan como ausentes (`faa7296`)

### Documentación

- **readme**: actualizar información de contacto (`69a3c81`)
- **especificacion**: doc/ sin versionar, generada a demanda y vigilada por el IDE (`247a0f7`)
- especificación de documentación de proyectos completos e integración con make (`df8b884`)
- **readme**: códigos de salida y salida JSON en la referencia generada (N-ECO-09) (`415755b`)
- **manual**: instalar desde git y no desde la ruta local del docente (N-ECO-21) (`0fc5a2f`)
- **readme**: referencia generada de requisitos por sistema y comandos (N-ECO-09) (`196029a`)

### Mantenimiento

- **workflows**: actualizar actions a versiones con Node.js 24 (`64838fc`)
- **deps**: actualizar pin de yutani a 6e42d7ab (`c7fb929`)
- **deps**: apuntar yutani a INGCOM-UNRN (`b221f0d`)
- **mypy**: tipos del paquete sin errores y exigidos en el CI (`2d74ef9`)
- **ruff**: exigir las reglas B (bugbear, sin B008) (`0cb4e48`)
- **deps**: sube yutani a cf49348 (problemas de YAML en español) y alinea fijaciones (`85ca501`)
- **deps**: subir yutani a 31f79c9 (taxonomía común de hallazgos) (`b6e5bc7`)
- **deps**: subir yutani a 4b99a42 (N-ECO-14) (`1cef565`)

## [Sin publicar]

### Agregado

- **readme**: `corbel readme` genera el README de una librería de `plantilla-libreria` (uso, `tp.sh add-lib` y la API de las cabeceras públicas) entre marcas, sin tocar lo escrito a mano; las funciones sin documentar quedan como pendientes y `--check` sirve para la CI.

### Corregido

- **doc**: el texto de un tag que sigue en la línea siguiente (`@param n cota …` + `* … de nodos.`) iba a la descripción general; ahora sigue el tag hasta una línea en blanco o el próximo, como en Doxygen. Afecta a `doc`, `manpage` y `readme`.
- **check**: los esqueletos de versiones anteriores de `gaff fix`, sin corchetes (`@brief Descripción de la función`, `@param a Descripción del parámetro`), contaban como documentación escrita; ahora son ausentes, con los mismos textos que reconoce gaff.
- **check**: cuando lo que falta es completar esqueletos ya generados, no sugerir `corbel scaffold` (no agrega nada) sino reemplazar el texto de relleno.

## [0.2.0] - 2026-09-28

Primera versión con registro de cambios; lo anterior está en el historial de git.

### Agregado

- **cli**: cumplir el contrato de línea de comandos de LINEAMIENTOS §3.2 (N-ECO-04) (`e213d5c`)

### Corregido

- **cli**: agregar --completitud a `corbel report`, que fallaba siempre con NameError (N-CORBEL-01) (`39d6136`)

### Documentación

- agregar el texto de la licencia GPL-3.0-or-later que declara pyproject (N-ECO-06) (`69fb168`)
- incorporar manual de uso integral y referencia tecnica (corbel) (`674205c`)

### Mantenimiento

- **calidad**: verificar errores de Python y dependencias vulnerables (N-ECO-08, N-ECO-13) (`aacccfe`)

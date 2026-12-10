# 0001. `gespro.py` sigue siendo un solo archivo

Fecha: 9 de diciembre de 2026. Estado: aceptada.

## Contexto

Las reglas de calidad del proyecto ponen un tope de 800 líneas por archivo. `gespro.py` tiene unas
2900: el CLI, el cliente de la API de GesPro, la planificación, el Gantt y el autotest de `--check`.

Ese archivo se usa de tres formas, y las tres cuentan con que es uno solo:

- El README pide clonar el repositorio y correr `python gespro.py`, sin instalar nada.
- La guía de automatización pide copiar `gespro.py` a `scripts/` del repositorio de cada grupo, para
  que el workflow de PR no descargue código de internet.
- `gespro_mcp.py` y la skill de Claude lo llaman por su ruta.

## Alternativas

1. **Partirlo en un paquete** (`gespro/api.py`, `gespro/gantt.py`, `gespro/cli.py`...). Cada módulo
   quedaría bajo 800 líneas, pero copiar a `scripts/` pasaría a ser copiar una carpeta, y cada grupo
   que ya lo instaló tendría que rehacer la instalación.
2. **Sacar solo el autotest a otro archivo.** Baja unas 700 líneas, pero `--check` dejaría de funcionar
   en la copia de `scripts/`, y ahí es donde confirma que la copia de cada grupo funciona.
3. **Dejarlo en un archivo** y cuidar el tamaño por dentro: funciones de menos de 50 líneas, secciones
   por tema y un autotest que cubra cada comando.

## Decisión

La alternativa 3. `gespro.py` queda como excepción al tope de 800 líneas. El resto de las reglas sigue
igual: funciones de menos de 50 líneas, sin dependencias fuera de la biblioteca estándar y `--check`
en la CI.

## Consecuencias

- Instalar y actualizar sigue siendo copiar un archivo.
- Un archivo largo cuesta más de recorrer. Se compensa con las funciones cortas y con buscar por
  símbolo en vez de leerlo entero.
- Esta decisión se revisa si `gespro.py` pasa las 4000 líneas, o si dejan de usarse las copias en
  `scripts/` de los grupos.

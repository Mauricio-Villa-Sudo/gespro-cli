# Cambios

Los cambios de cada versión, del más nuevo al más antiguo.

## Sin publicar

### Cambiado

- La CI revisa el código con ruff. Las reglas están en `pyproject.toml`.
- `main()` y los checks largos de `--check` quedaron en funciones de menos de 50 líneas. Los comandos
  y sus opciones no cambian.
- `docs/adr/0001-un-solo-archivo.md` explica por qué `gespro.py` sigue siendo un solo archivo.
- `.gitattributes` guarda los archivos de texto con LF, para que `ejemplos/post-commit` no se rompa
  con saltos de línea de Windows.

## 1.10.0, 14 de octubre de 2026

### Agregado

- `gespro_mcp.py`: servidor MCP con diez herramientas (ver y buscar tareas, sprint actual, horas,
  revisión del proyecto, daily, actualizar y crear tareas). Corre `gespro.py` por dentro, con el mismo
  token y las mismas validaciones. Necesita Python 3.10 y el paquete `mcp`; `gespro.py` sigue sin
  dependencias. La forma de registrarlo está en el README.

## 1.9.0, 13 de octubre de 2026

### Agregado

- `--llenar-campos`: llena los campos personalizados de todas las tareas. `Sprint` sale de la versión,
  `Repository URL` del remoto de GitHub y `Pull Request URL` del PR más reciente que nombra la tarea
  con `OP#N` o con la rama `task/N`. Con `--campo NOMBRE=VALOR` se agrega un valor fijo para todas,
  también en campos de lista como Campus. Solo escribe en las tareas a las que les falta algo.

## 1.8.1, 13 de octubre de 2026

### Corregido

- Hitos. GesPro guarda la fecha de un hito en un solo campo (`date`) y no usa inicio ni fin, así que
  el script los trataba como tareas sin fechas. Ahora `--gantt` los muestra con su fecha y la marca
  `hito` (en CSV y JSON, la columna `hito`). `--mover` y `--cascada` corren esa fecha, `--atrasadas`
  cuenta los hitos vencidos y `--ver` muestra su fecha. Con `--inicio` o `--fin`, un hito recibe una
  sola fecha. Si le pasas las dos y son distintas, da error.

## 1.8.0, 13 de octubre de 2026

### Agregado

- `--gantt`: inicio, fin, duración y dependencias de cada tarea, de todo el proyecto o filtradas con
  `--sprint` o `--padre`. Acepta `--formato csv|json`.
- `--mover ID --dias N`: corre la tarea N días hábiles (con N negativo, la adelanta). Se salta los
  fines de semana y los feriados que tiene configurados GesPro. Si la tarea ignora los días no
  laborables, cuenta días corridos. Avisa si la tarea es automática y tiene predecesoras. Mantiene la
  duración y GesPro calcula el fin en días hábiles. Con `--cascada` mueve también las tareas que la siguen, salvo
  las de programación automática, porque a esas las mueve GesPro.
- `--retraso N` con `--relacionar ... --como precede` o `sigue`: los días entre una tarea y la otra.
  `--como` ahora da error si no va con `--relacionar`.
- `--desrelacionar ID --con ID`: borra la relación entre dos tareas.
- `--manual ID` y `--automatica ID`: cambian la programación de la tarea en el Gantt.

## 1.7.2, 12 de octubre de 2026

### Corregido

- `--formato csv`: un texto que empieza con `=`, `+`, `-`, `@`, tabulación o retorno de carro sale con
  un apóstrofo adelante. Antes, un asunto como `=1+1` se calculaba como fórmula al abrir el archivo en
  Excel. El JSON no cambia.
- Tableros: si el `queryId` de una columna no es un número, el script se salta esa columna en vez de
  usarlo para armar la ruta de la API.

## 1.7.1, 10 de octubre de 2026

### Cambiado

- `GUIA-AUTOMATIZACION.md`, `SKILL.md` y `ejemplos/instrucciones-ia.md`: la rama y el commit siguen el
  fragmento de Git de GesPro (`task/<número>-<asunto>` y `[#número] asunto`), con `OP#número` y el
  enlace a la tarea en el cuerpo. El PR termina con `GesPro: OP#número.` y el enlace.

## 1.7.0, 10 de octubre de 2026

### Agregado

- `SKILL.md`: clonado en `~/.claude/skills/gespro-cli`, el repositorio funciona como skill de Claude
  Code, con los comandos y las reglas de `ejemplos/instrucciones-ia.md`.
- Tableros de sprint: `--wp` con `--status` o `--sprint`, `--crear` y `--cerrar-sprint` dejan la
  tarjeta en la columna de su estado, en el tablero con el nombre de su sprint, y la sacan del tablero
  del sprint anterior. En GesPro una tarea no aparece sola en el tablero por tener sprint y estado. Si
  el tablero falla, el resto del cambio se registra igual y repetir el comando lo termina de ordenar.

## 1.6.0, 9 de octubre de 2026

### Agregado

- `--revisar`: tareas sin padre, sin asignar, sin estimado o sin sprint, historias sin puntos y tareas
  cerradas sin horas.
- `--atrasadas`: tareas abiertas con la fecha de término vencida, por persona.
- `--burndown`: las horas que faltan en el sprint, día a día, con la línea del ritmo parejo.
- `--daily`: el texto del standup con tus horas del día hábil anterior y tus tareas abiertas.
- `--cerrar-sprint`: pasa las tareas abiertas de un sprint al de `--sprint`.
- `--crear-desde`: crea una tarea por cada fila de un CSV y revisa el archivo entero antes de crear la
  primera.
- `--relacionar` con `--con` y `--como`: relaciones entre tareas (bloquea, precede, sigue...).
- `--adjuntar`: sube un archivo a una tarea.
- `--iniciar` y `--parar`: cronómetro que registra las horas al detenerlo.
- `--formato json` o `--formato csv` en `--report`, `--mis-horas` y `--horas-equipo`.
- CI en GitHub Actions que corre `--check` con Python 3.9 y 3.12 en cada PR.

### Cambiado

- Los avisos de «muestro N de M» salen por la salida de error, para no mezclarse con el JSON o el CSV.
- La guía de automatización avisa que quien puede hacer push puede leer el secreto del workflow.

### Corregido

- En Windows, las tildes salían rotas («Ã­» o «�») cuando la salida iba a un archivo o a otro
  programa. Ahora sale siempre en UTF-8.

## 1.5.1, 9 de octubre de 2026

### Corregido

- La tabla de `--puntos` deja fuera el prefijo de sprint del asunto («S1 · »), que sobra porque las
  tareas de una historia son del mismo sprint. Así, repetirlo sobre una tabla escrita sin ese prefijo
  no cambia sus filas.

## 1.5.0, 9 de octubre de 2026

### Agregado

- `--estimado`, `--inicio` y `--fin` en `--wp` y `--crear`: horas estimadas y fechas de la tarea. Las
  fechas pueden ser futuras.
- `--buscar`: las tareas con un texto en el asunto, sin importar mayúsculas ni tildes.
- `--ver`: todo lo de una tarea, con las tareas que tiene dentro, los PR enlazados y los últimos
  comentarios.

### Corregido

- Repetir `--puntos` borraba las notas escritas entre la tabla y la frase del redondeo. Ahora cambia
  solo las filas de la tabla y el redondeo.
- Una historia con el encabezado de puntos pero sin tabla, porque no tenía tareas, recibía un segundo
  bloque al final. Ahora la tabla queda bajo ese encabezado.
- `--crear` comparaba el asunto con tildes y podía duplicar «Página integradora» si escribías
  «pagina integradora».

## 1.4.0, 8 de octubre de 2026

### Agregado

- `--crear`: crea una tarea con `--tipo`, `--padre`, `--descripcion` y las opciones de `--wp` que no son
  horas ni comentarios. Sin `--asignar`, queda asignada a ti. Si ya hay una con el mismo asunto y la
  misma persona asignada, no crea otra.
- `--padre` en `--wp`: deja una tarea dentro de otra, por ejemplo dentro de su historia.
- `--editar-horas` y `--borrar-horas`: corrigen o borran un registro tuyo de `--mis-horas`. Los de
  otra persona no se tocan. En la terminal, `--borrar-horas` pide escribir `si` antes de borrar.
- `--mis-horas` muestra el `id` de cada registro.
- `--sprint-actual`: el sprint en curso con los días que le quedan, las tareas abiertas y cerradas de
  cada persona, tus tareas abiertas y lo que quedó abierto de sprints anteriores.
- `--horas-equipo`: las horas de cada integrante desde el lunes, o desde `--desde`, y quién con rol
  Developer no ha registrado.
- `--puntos`: reparte los puntos de una User story entre sus tareas según sus horas estimadas y deja
  en la descripción de la historia una tabla con los puntos y el porcentaje que abarca cada tarea.
  `--total` da o cambia los puntos de la historia y `--peso ID=HORAS` fija las horas de una tarea.

### Corregido

- `--hours` y la línea `Horas:` rechazan menos de un minuto. Antes quedaba un registro de 0 minutos.
- OpenProject a veces devuelve una duración larga en días o semanas («P1DT2H», «P1W») y el script la
  leía como 0. Ahora cuenta 24 horas por día y 168 por semana en `--mis-tareas`, `--mis-horas`,
  `--report` y `--horas-equipo`.

## 1.3.1, 8 de octubre de 2026

### Corregido

- `--wp` manda todos los cambios de una tarea en un solo `PATCH`. Antes mandaba uno por campo, y si
  GesPro rechazaba el estado, el sprint ya había cambiado.
- Si la conexión se corta a mitad de la respuesta o se queda esperando, el script muestra un error en
  vez de caerse. Con `--en-texto` y `--commit` sigue con las demás tareas.
- `--commit` no hace nada con los commits de un rebase (también de `git pull --rebase`) ni de un
  cherry-pick. Antes el hook dejaba un comentario nuevo por cada commit reaplicado.
- `Tu token no ve el proyecto` sale solo cuando GesPro responde 403 o 404. Si el token venció (401) o
  no hay internet, se muestra ese error.
- `gespro.env` se lee aunque tenga BOM, que agregan PowerShell 5.1 y el Bloc de notas antiguo, o
  espacios alrededor del `=`.
- `--check` prueba estos casos sin conectarse a GesPro.

## 1.3.0, 4 de octubre de 2026

### Agregado

- `--commit`: lee el último commit, comenta en cada tarea mencionada como `OP#número` con el enlace al
  commit y registra la línea `Horas: N` del mensaje cuando menciona una sola tarea. Si se ejecuta dos
  veces, no repite el comentario ni las horas. Tampoco vuelve a registrar las horas de un commit que
  sale de un `--amend`, un rebase o un cherry-pick.
- `--en-texto`: aplica las opciones de `--wp` a cada tarea mencionada como `OP#número` en un texto, por
  ejemplo la descripción de un PR. Si una tarea da error, sigue con las demás.
- `GUIA-AUTOMATIZACION.md`: cómo automatizarlo con un hook de Git, GitHub Actions, la integración de
  GesPro con GitHub y un asistente de IA.
- `ejemplos/`: hook `post-commit`, workflow `gespro-pr.yml` e instrucciones para un asistente de IA.
- El README explica dónde clonar el script.

### Cambiado

- `--status` y `--sprint` también se revisan antes de escribir nada, incluso con `--dry-run`.

## 1.2.0, 3 de octubre de 2026

### Agregado

- `--prioridad`: cambia la prioridad de una tarea (`Low`, `Normal`, `High` o `Immediate`).
- `--asignar`: reasigna una tarea a otro miembro del proyecto con parte de su nombre, sin importar
  mayúsculas ni tildes.
- `--miembros`: lista los miembros del proyecto.
- `--mis-tareas` muestra la prioridad de cada tarea, y `--wp` la muestra junto al asignado.

### Cambiado

- `--prioridad` y `--asignar` se revisan antes de escribir nada, también con `--dry-run`. Un nombre
  mal escrito ya no deja la tarea a medio cambiar.

## 1.1.0, 30 de septiembre de 2026

### Agregado

- Sirve para cualquier proyecto de GesPro: el proyecto sale de `GESPRO_PROJECT` o de `--proyecto`.
- `--proyectos`: lista los proyectos que ve tu token, con el identificador que hay que copiar.

### Cambiado

- El README está escrito para cualquier estudiante de la carrera.

## 1.0.0, 30 de septiembre de 2026

### Agregado

- `--mis-tareas`, `--mis-horas` y `--report` para ver tareas, horas y el estado del equipo.
- `--wp` con `--status`, `--percent`, `--hours`, `--fecha`, `--comment` y `--sprint` para actualizar una
  tarea.
- `--dry-run` para ver lo que haría sin escribir, y `--check` como prueba local.

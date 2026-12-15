# Práctica 2: Ver el protocolo MCP por dentro

## 1. Descripción

Práctica de Tópicos Avanzados de Programación (Ingeniería en Sistemas Computacionales, ITCM). El objetivo es ver
los mensajes JSON-RPC 2.0 que intercambian un cliente y un servidor MCP, primero con el **MCP Inspector** y después
con un **cliente propio** de unas 70 líneas (`cliente_mcp.mjs`) sin bibliotecas ni agente de IA.
El servidor inspeccionado es `@modelcontextprotocol/server-filesystem`, con acceso a la carpeta de la práctica.

Entorno de trabajo:

- Sistema operativo: Windows 11 (con PowerShell)
- Node.js: `v24.16.0`
- MCP Inspector: `v2.13.0`
- Servidor `@modelcontextprotocol/server-filesystem`: `2.4.3` (`secure-filesystem-server`)
- Navegador: Navegador integrado (Chromium)

## 2. Requisitos y reproducción

**Requisitos:** Node.js 22.19 o superior (lo exige el Inspector), un navegador (Chrome, Edge o Firefox), Git y conexión a internet.

**Pasos para repetir la práctica después de clonar el repositorio:**

```bash
git clone https://github.com/kevin1020rr-bit/practica2-mcp.git
cd practica2-mcp
node --version
```

1. **Inspector (actividad A).** Desde la carpeta del repositorio:
   ```bash
   npx -y "@modelcontextprotocol/inspector" --config mcp.json
   ```
   Abrir en el navegador la dirección que muestra la terminal (`http://127.0.0.1:6274` con su clave de acceso), activar el interruptor del servidor `filesystem`, abrir la pestaña *Tools* y ejecutar `List Directory` con `datos` en `path`.
2. **Cliente propio (actividades B, C y D).** Desde la misma carpeta:
   ```bash
   node cliente_mcp.mjs
   ```
   Imprime cada mensaje en la terminal y lo guarda en `salida/traza.jsonl` (13 líneas). La carpeta `salida/` debe existir.
3. Para usar la ruta de un archivo prohibido en Windows, cambiar `/etc/hosts` por `C:/Windows/win.ini` en `cliente_mcp.mjs`.

## 3. Actividad A: observar el protocolo con el MCP Inspector

### Inicialización (mensaje `INITIALIZE`)

- Versión del protocolo propuesta por el cliente (Inspector): `2025-11-25`
- Versión del protocolo aceptada por el servidor: `2025-11-25`
- `serverInfo` (nombre y versión): `secure-filesystem-server` `2.4.3`
- Capacidades declaradas por el servidor: `tools` (`listChanged: true`) y `resources` (`listChanged: true`)
- Capacidades declaradas por el cliente (Inspector): `sampling`, `elicitation` (`form`, `url`), `roots` (`listChanged: true`), `tasks` y `extensions` (`tasks`, `ui`, `skills`)
- Mensaje que va en dirección contraria (servidor → cliente): `roots/list` (el servidor solicita al cliente sus carpetas raíz; el Inspector respondió `{"roots": []}`)
- Número de herramientas que ofrece el servidor (pestaña *Tools*): 16 herramientas (`Tools (16)`)
- Segunda herramienta que ejecuté y qué observé: `read_text_file` con `path: "datos/calificaciones.csv"`; devolvió las 5 líneas del archivo CSV (`matricula,nombre,parcial1,parcial2,parcial3` y los 4 alumnos) en `51 ms` (`OK`).

### Mensajes en orden cronológico

Tomados de [`salida/historial_inspector.json`](salida/historial_inspector.json), del más antiguo al más reciente:

| # | Dirección | Método | Tipo (solicitud / notificación) |
|---|---|---|---|
| 1 | Cliente → Servidor | `initialize` | Solicitud |
| 2 | Cliente → Servidor | `notifications/initialized` | Notificación |
| 3 | Cliente → Servidor | `resources/list` | Solicitud |
| 4 | Cliente → Servidor | `tools/list` | Solicitud |
| 5 | Cliente → Servidor | `resources/templates/list` | Solicitud |
| 6 | Servidor → Cliente | `roots/list` | Solicitud |
| 7 | Cliente → Servidor | `tools/call` (`list_directory`) | Solicitud |
| 8 | Cliente → Servidor | `tools/call` (`read_text_file`) | Solicitud |

### Capturas

![Inspector conectado](evidencias/01_conectado.png)

![Llamada a List Directory](evidencias/02_tools_call.png)

## 4. Actividad B: un cliente MCP mínimo

`cliente_mcp.mjs` lanza el servidor como proceso hijo (`spawn`), escribe cada mensaje como una línea JSON en su `stdin` y lee las respuestas de su `stdout`.
Las funciones principales son:

- `enviar(mensaje)`: escribe un objeto JSON en una línea en `stdin` del servidor y lo registra.
- `solicitar(method, params)`: asigna un `id` nuevo, envía la solicitud y devuelve una promesa que se resuelve cuando llega la respuesta con el mismo `id` (se guarda en el mapa `pendientes`).
- `notificar(method)`: envía un mensaje sin `id`, por lo que no espera respuesta.
- El lector de `readline` procesa cada línea que llega por `stdout`, la registra y resuelve la promesa pendiente con ese `id`.

### Los siete mensajes de la actividad B

| # | Dirección | Método o contenido | Tipo | id |
|---|---|---|---|---|
| 1 | Cliente → Servidor | `initialize` | Solicitud | 1 |
| 2 | Servidor → Cliente | `result` con versión, capacidades e identidad | Respuesta | 1 |
| 3 | Cliente → Servidor | `notifications/initialized` | Notificación | (sin id) |
| 4 | Cliente → Servidor | `tools/list` | Solicitud | 2 |
| 5 | Servidor → Cliente | `result` con la definición de las herramientas | Respuesta | 2 |
| 6 | Cliente → Servidor | `tools/call` (`list_directory`, `path: datos`) | Solicitud | 3 |
| 7 | Servidor → Cliente | `result` con `[FILE] calificaciones.csv` | Respuesta | 3 |

Confirmado en [`salida/traza.jsonl`](salida/traza.jsonl): las siete líneas coinciden exactamente con la tabla anterior (cuatro mensajes del cliente y tres respuestas del servidor, con los `id` `1`, `2` y `3` emparejados).

Los avisos como `Secure MCP Filesystem Server running on stdio` los escribe el servidor en `stderr`; no son mensajes del protocolo.

### Herramienta `list_directory` (descrita con mis palabras)

Busca en la respuesta a `tools/list` de tu traza la herramienta `list_directory` y explica:

- **Qué dice su `description`:** Lista los archivos y subcarpetas que están directamente dentro de una ruta, marcando cada entrada con `[FILE]` o `[DIR]`, una línea por entrada. Solo funciona dentro de las carpetas permitidas por el servidor (y sugiere `list_directory_with_sizes` o `directory_tree` si se requieren tamaños o vista recursiva).
- **Qué parámetros exige su `inputSchema`:** Es un objeto JSON (`type: "object"`) con una sola propiedad, `path` de tipo `string` (ruta absoluta o relativa a una carpeta permitida), la cual es obligatoria (`"required": ["path"]`).
- **Qué indican sus `annotations`:**
  - `readOnlyHint: true`: la herramienta solo lee información y no modifica el sistema de archivos.
  - `idempotentHint: true`: llamarla varias veces con el mismo `path` produce el mismo efecto (sin efectos secundarios).
  - `destructiveHint: false`: no borra ni altera datos.
  - `openWorldHint: false`: opera únicamente en el entorno local cerrado (las carpetas permitidas), sin interactuar con el mundo exterior.

## 5. Actividad C: ampliar la conversación

Se agregaron tres solicitudes en la parte 3 del cliente, antes de cerrar la entrada del servidor:

```js
// C.1 Lectura correcta: archivo dentro de la carpeta permitida.
await solicitar('tools/call', {
  name: 'read_text_file',
  arguments: { path: 'datos/calificaciones.csv' },
});

// C.2 Lectura prohibida: ruta fuera de la carpeta de la practica (Windows).
await solicitar('tools/call', {
  name: 'read_text_file',
  arguments: { path: 'C:/Windows/win.ini' },
});

// C.3 Metodo inexistente: inventado para provocar un error de protocolo.
await solicitar('herramientas/inventada', {});
```

La traza final (`salida/traza.jsonl`) tiene **13 mensajes**. La solicitud C.1 devuelve el contenido del CSV.

### Las dos respuestas fallidas (copiadas de mi traza)

Lectura prohibida (id 5):

```json
{"direccion":"SERVIDOR -> CLIENTE","mensaje":{"result":{"content":[{"type":"text","text":"Access denied - path outside allowed directories: C:\\Windows\\win.ini not in C:\\Users\\kevin\\OneDrive\\Escritorio\\Practicas TAP\\Unidad 2\\Unidad 2 Practica 4\\practica2-mcp"}],"isError":true},"jsonrpc":"2.0","id":5}}
```

Método inexistente (id 6):

```json
{"direccion":"SERVIDOR -> CLIENTE","mensaje":{"jsonrpc":"2.0","id":6,"error":{"code":-32601,"message":"Method not found"}}}
```

### ¿En qué se diferencian?

- **Lectura prohibida → error de ejecución de la herramienta.** El servidor sí entendió la solicitud e invocó `read_text_file`; la herramienta falló al hacer su trabajo porque la ruta está fuera de las carpetas permitidas. La respuesta trae un `result` normal (con `content` y el mensaje de acceso denegado) marcado con `"isError": true`. No trae el campo `error`.
- **Método inexistente → error de protocolo.** El mensaje no se pudo atender porque `herramientas/inventada` no existe. La respuesta no trae `result`, sino un campo `error` con `code` y `message`.

En ambos casos el `id` de la respuesta coincide con el de la solicitud (`5` y `6`), que es lo que permite emparejarlas: en el error de ejecución de herramienta el texto exacto fue `"Access denied - path outside allowed directories: ..."`, mientras que en el error de protocolo el servidor devolvió `code: -32601` y `message: "Method not found"`.

## 6. Actividad D: comparar dos clientes

| | Inspector | Cliente mínimo |
|---|---|---|
| Nombre y versión del cliente (`clientInfo`) | `mcp-inspector` 2.13.0 | `cliente-minimo` 1.0.0 |
| Versión del protocolo que propuso el cliente | `2025-11-25` | `2025-06-18` |
| Versión del protocolo que respondió el servidor | `2025-11-25` | `2025-06-18` |
| Capacidades que declaró el cliente | `sampling`, `elicitation`, `roots`, `tasks`, `extensions` | Ninguna (`capabilities: {}`) |
| ¿El servidor envió una solicitud al cliente? ¿Cuál? | Sí: `roots/list` | No (en la traza solo hay respuestas del servidor) |

### ¿Por qué el servidor se comportó distinto con cada cliente?

En el mensaje `initialize`, cada lado declara qué capacidades soporta y ninguno debe usar una capacidad que el otro no declaró. El Inspector declaró `roots` (`listChanged: true`), por lo que el servidor le envió la solicitud `roots/list` para preguntarle qué carpetas raíz ofrecía. En cambio, el cliente mínimo declaró `capabilities: {}`, así que el servidor no pudo pedirle `roots/list` y, como avisó en `stderr` (`Client does not support MCP Roots, using allowed directories set from server args`), usó directamente la carpeta pasada por línea de comandos (`.`).

### Experimento: versión de protocolo inexistente

Se cambió temporalmente `protocolVersion` a `'1999-01-01'` y se ejecutó el cliente.

- Versión que respondió el servidor: `2025-11-25`
- Interpretación: cuando el cliente propone una versión de protocolo que el servidor no soporta, el servidor no rechaza la conexión con error sino que responde con su versión soportada más reciente (`2025-11-25`) para negociar la compatibilidad.
- Después se restauró `'2025-06-18'` y se volvió a ejecutar el cliente, para que `salida/traza.jsonl` quedara como en la actividad C.

## 7. Actividad E: diagrama de secuencia de la sesión

```mermaid
sequenceDiagram
    participant C as Cliente
    participant S as Servidor
    Note over C,S: Fase 1 - Inicializacion
    C->>S: 1. initialize (id 1)
    S-->>C: 2. result con version, capacidades e identidad (id 1)
    C-)S: 3. notifications/initialized (sin id)
    Note over C,S: Fase 2 - Operacion
    C->>S: 4. tools/list (id 2)
    S-->>C: 5. result con la lista de herramientas (id 2)
    C->>S: 6. tools/call list_directory datos (id 3)
    S-->>C: 7. result con FILE calificaciones.csv (id 3)
    C->>S: 8. tools/call read_text_file datos/calificaciones.csv (id 4)
    S-->>C: 9. result con el contenido del CSV (id 4)
    C->>S: 10. tools/call read_text_file ruta fuera de la carpeta (id 5)
    S-->>C: 11. ERROR DE EJECUCION - result con isError true y Access denied (id 5)
    Note right of S: Error de EJECUCION de herramienta: la herramienta se invoco pero fallo
    C->>S: 12. herramientas/inventada (id 6)
    S-->>C: 13. ERROR DE PROTOCOLO - error code -32601 Method not found (id 6)
    Note right of S: Error de PROTOCOLO: el metodo no existe
    Note over C,S: Fase 3 - Cierre
    C->>S: El cliente cierra stdin y el servidor termina
```

## 8. Problemas encontrados

- **Ruta prohibida en Windows (Actividad C):** la plantilla original de `cliente_mcp.mjs` tenía `/etc/hosts` (para macOS/Linux). Se actualizó a `C:/Windows/win.ini` para obtener la respuesta real de acceso denegado en Windows.
- **Diferencia de versiones respecto a la guía:** el servidor `@modelcontextprotocol/server-filesystem` instalado fue la versión `2.4.3` (en lugar de `2.2.0`) y negoció `protocolVersion: "2025-11-25"` con el Inspector; el comportamiento y las 16 herramientas coincidieron con lo esperado.
- **Verificaciones realizadas:** se comprobó que `salida/traza.jsonl` contiene exactamente 13 líneas JSON-RPC válidas, que todos los `id` (1 al 6) emparejan solicitud y respuesta, que `salida/historial_inspector.json` contiene los 8 mensajes de la sesión (incluyendo `roots/list` de servidor a cliente), y que las dos respuestas fallidas corresponden a error de ejecución (`isError: true`) y error de protocolo (`code: -32601`).

## 9. Fuentes

- Especificación de MCP: https://modelcontextprotocol.io/specification
- Especificación de JSON-RPC 2.0: https://www.jsonrpc.org/specification
- MCP Inspector: https://github.com/modelcontextprotocol/inspector
- Servidor filesystem: https://github.com/modelcontextprotocol/servers
- Diagramas de secuencia en Mermaid: https://mermaid.js.org/syntax/sequenceDiagram.html
- Guía de la práctica 2 de la asignatura (Ver el protocolo MCP por dentro)

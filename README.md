# Práctica 2: Ver el protocolo MCP por dentro

> **Cómo completar este README:** lo marcado como **[COMPLETAR: ...]** depende de TU ejecución
> (versiones, capturas, mensajes copiados de tu traza, datos del Inspector). Reemplázalo con lo
> que observaste y borra este recuadro antes de publicar.

## 1. Descripción

Práctica de Tópicos Avanzados de Programación (Ingeniería en Sistemas Computacionales, ITCM). El objetivo es ver
los mensajes JSON-RPC 2.0 que intercambian un cliente y un servidor MCP, primero con el **MCP Inspector** y después
con un **cliente propio** de unas 70 líneas (`cliente_mcp.mjs`) sin bibliotecas ni agente de IA.
El servidor inspeccionado es `@modelcontextprotocol/server-filesystem`, con acceso a la carpeta de la práctica.

Entorno de trabajo:

- Sistema operativo: **[COMPLETAR]**
- Node.js: **[COMPLETAR: salida de `node --version`]**
- MCP Inspector: **[COMPLETAR: versión que muestra su interfaz]**
- Servidor `@modelcontextprotocol/server-filesystem`: **[COMPLETAR: versión; aparece en `serverInfo` de la respuesta a `initialize`, o en `npm view @modelcontextprotocol/server-filesystem version`]**
- Navegador: **[COMPLETAR]**

## 2. Requisitos y reproducción

**Requisitos:** Node.js 22.19 o superior (lo exige el Inspector), un navegador (Chrome, Edge o Firefox), Git y conexión a internet.

**Pasos para repetir la práctica después de clonar el repositorio:**

```bash
git clone https://github.com/TU_USUARIO/practica2-mcp.git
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

- Versión del protocolo propuesta por el cliente (Inspector): **[COMPLETAR]**
- Versión del protocolo aceptada por el servidor: **[COMPLETAR]**
- `serverInfo` (nombre y versión): **[COMPLETAR]**
- Capacidades declaradas por el servidor: **[COMPLETAR]**
- Capacidades declaradas por el cliente (Inspector): **[COMPLETAR]**
- Mensaje que va en dirección contraria (servidor → cliente): **[COMPLETAR: método]**
- Número de herramientas que ofrece el servidor (pestaña *Tools*): **[COMPLETAR]**
- Segunda herramienta que ejecuté y qué observé: **[COMPLETAR]**

### Mensajes en orden cronológico

Tomados de [`salida/historial_inspector.json`](salida/historial_inspector.json), del más antiguo al más reciente:

| # | Dirección | Método | Tipo (solicitud / notificación) |
|---|---|---|---|
| 1 | **[COMPLETAR]** | `initialize` | **[COMPLETAR]** |
| 2 | **[COMPLETAR]** | **[COMPLETAR]** | **[COMPLETAR]** |
| 3 | **[COMPLETAR]** | **[COMPLETAR]** | **[COMPLETAR]** |
| 4 | **[COMPLETAR]** | `tools/list` | **[COMPLETAR]** |
| 5 | **[COMPLETAR]** | `tools/call` (`list_directory`) | **[COMPLETAR]** |
| … | **[COMPLETAR: agrega todas las filas del historial, mínimo 7 mensajes]** | | |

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

> **[COMPLETAR: confirma contra tu `salida/traza.jsonl` que tus siete primeras líneas coinciden con esta tabla.]**

Los avisos como `Secure MCP Filesystem Server running on stdio` los escribe el servidor en `stderr`; no son mensajes del protocolo.

### Herramienta `list_directory` (descrita con mis palabras)

Busca en la respuesta a `tools/list` de tu traza la herramienta `list_directory` y explica:

- **Qué dice su `description`:** **[COMPLETAR con tus palabras]**
- **Qué parámetros exige su `inputSchema`:** **[COMPLETAR: tipo de objeto, propiedades, cuáles son obligatorias (`required`)]**
- **Qué indican sus `annotations`:** **[COMPLETAR: significado de cada pista que aparezca, por ejemplo si la herramienta solo lee o si puede afectar el mundo exterior]**

## 5. Actividad C: ampliar la conversación

Se agregaron tres solicitudes en la parte 3 del cliente, antes de cerrar la entrada del servidor:

```js
// C.1 Lectura correcta: archivo dentro de la carpeta permitida.
await solicitar('tools/call', {
  name: 'read_text_file',
  arguments: { path: 'datos/calificaciones.csv' },
});

// C.2 Lectura prohibida: ruta fuera de la carpeta de la practica.
await solicitar('tools/call', {
  name: 'read_text_file',
  arguments: { path: '/etc/hosts' }, // en Windows: 'C:/Windows/win.ini'
});

// C.3 Metodo inexistente: inventado para provocar un error de protocolo.
await solicitar('herramientas/inventada', {});
```

La traza final (`salida/traza.jsonl`) tiene **13 mensajes**. La solicitud C.1 devuelve el contenido del CSV.

### Las dos respuestas fallidas (copiadas de mi traza)

Lectura prohibida (id 5):

```json
[COMPLETAR: pega aquí la línea 11 de tu salida/traza.jsonl]
```

Método inexistente (id 6):

```json
[COMPLETAR: pega aquí la línea 13 de tu salida/traza.jsonl]
```

### ¿En qué se diferencian?

- **Lectura prohibida → error de ejecución de la herramienta.** El servidor sí entendió la solicitud e invocó `read_text_file`; la herramienta falló al hacer su trabajo porque la ruta está fuera de las carpetas permitidas. La respuesta trae un `result` normal (con `content` y el mensaje de acceso denegado) marcado con `"isError": true`. No trae el campo `error`.
- **Método inexistente → error de protocolo.** El mensaje no se pudo atender porque `herramientas/inventada` no existe. La respuesta no trae `result`, sino un campo `error` con `code` y `message`.

En ambos casos el `id` de la respuesta coincide con el de la solicitud, que es lo que permite emparejarlas. **[COMPLETAR: confirma con tus propias respuestas el `code` y el `message` del error de protocolo y el texto exacto del error de ejecución.]**

## 6. Actividad D: comparar dos clientes

| | Inspector | Cliente mínimo |
|---|---|---|
| Nombre y versión del cliente (`clientInfo`) | **[COMPLETAR]** | `cliente-minimo` 1.0.0 |
| Versión del protocolo que propuso el cliente | **[COMPLETAR]** | `2025-06-18` |
| Versión del protocolo que respondió el servidor | **[COMPLETAR]** | **[COMPLETAR: de tu traza]** |
| Capacidades que declaró el cliente | **[COMPLETAR]** | Ninguna (`capabilities: {}`) |
| ¿El servidor envió una solicitud al cliente? ¿Cuál? | **[COMPLETAR]** | No (en la traza solo hay respuestas del servidor) |

### ¿Por qué el servidor se comportó distinto con cada cliente?

**[COMPLETAR con tus palabras, apoyándote en tu historial.]** Punto de partida: cada lado declara en `initialize` qué partes opcionales soporta, y ningún lado debe usar una capacidad que el otro no declaró. El Inspector declara capacidades de cliente, por lo que el servidor puede pedirle cosas (revisa si en tu historial aparece un mensaje del servidor al cliente y cuál es). El cliente mínimo declara `capabilities: {}`, así que el servidor no tiene nada que pedirle y se limita a responder. Verifica también el aviso que el servidor escribe en `stderr` cuando ejecutas el cliente mínimo.

### Experimento: versión de protocolo inexistente

Se cambió temporalmente `protocolVersion` a `'1999-01-01'` y se ejecutó el cliente.

- Versión que respondió el servidor: **[COMPLETAR: cópiala de tu traza]**
- Interpretación: **[COMPLETAR: qué hace el servidor cuando el cliente propone una versión que no soporta]**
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

**[COMPLETAR: qué falló y cómo lo resolviste. Si hubo diferencias entre tu interfaz o tus resultados y los de la guía (versiones del Inspector, del servidor, número de herramientas), descríbelas aquí. Si nada falló, indica qué verificaste: 13 líneas en la traza, `id` emparejados, mensajes de error de las dos clases, etc.]**

## 9. Fuentes

- Especificación de MCP: https://modelcontextprotocol.io/specification
- Especificación de JSON-RPC 2.0: https://www.jsonrpc.org/specification
- MCP Inspector: https://github.com/modelcontextprotocol/inspector
- Servidor filesystem: https://github.com/modelcontextprotocol/servers
- Diagramas de secuencia en Mermaid: https://mermaid.js.org/syntax/sequenceDiagram.html
- Guía de la práctica 2 de la asignatura (Ver el protocolo MCP por dentro)
- **[COMPLETAR: cualquier otra referencia que hayas usado]**

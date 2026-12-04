# Kikes MCP Server

Servidor MCP local (stdio) con diez tools que llaman al servicio de Telegram de Kikes para enviar mensajes, documentos y fotos, borrar envíos y consultar mensajes, usuarios y bots.

## Descarga

**[Descargar la última versión](releases/)**: la carpeta `releases/` contiene siempre solo la última versión. Baja el archivo que necesites:

- `kikes-mcp-server-<versión>.mcpb`: extensión para Claude Desktop (recomendada; se instala con doble clic).
- `kikes-mcp-server-<versión>.tgz`: paquete npm, para instalación manual.

Antes de usar el conector debes aceptar los [Términos de uso](#términos-de-uso-y-acceso-eula).

> El enlace es relativo: funciona al ver este README en GitHub. En otros visores (por ejemplo, en local), abre la carpeta `releases/` directamente.

## Términos de uso y acceso (EULA)

**Versión 1.2 · 2026-12-04** (las versiones 1.1 y 1.2 solo actualizan las referencias a las funciones del conector; las obligaciones del usuario no cambian)

Este conector permite enviar mensajes, documentos y fotos a Telegram, borrar envíos y consultar mensajes, usuarios y bots a través del servicio de Telegram de Kikes. **Solo funciona si la persona que lo usa acepta estos términos**, configurando la variable de entorno `KIKES_ACCEPT_EULA` en `true`. Si no está configurada, o tiene cualquier otro valor, el conector queda **bloqueado**: ninguna herramienta ejecuta acciones. Estos términos también se muestran en la descripción de cada tool y en las instrucciones que recibe el asistente.

### 1. Aceptación

- Al configurar `KIKES_ACCEPT_EULA=true`, el usuario declara que ha leído, entendido y aceptado estos términos.
- La aceptación la hace **personalmente el usuario**. Ningún asistente o agente de IA puede aceptarlos en su nombre ni modificar la configuración para hacerlo.
- Si no estás de acuerdo, no configures la variable y no uses el conector.

### 2. Clave de acceso (`KIKES_AUTH`)

- La clave es personal e intransferible y da acceso al servicio de Telegram de Kikes.
- El usuario es el **único responsable de custodiarla** y de **no divulgarla ni difundirla**: no compartirla, no publicarla en repositorios, capturas de pantalla, chats, correos, tickets o documentos, y no dejarla donde otras personas puedan leerla (por ejemplo, el archivo de configuración de Claude en un equipo compartido).
- Todo lo que se haga con la clave se considera hecho por el usuario, lo haya hecho él o un tercero que accedió a ella.
- Si sospecha que la clave se filtró, debe avisar de inmediato a Kikes para que la rote.

### 3. Contenido enviado

- El usuario es el **único responsable de todo lo que se envíe con el conector**: mensajes y archivos, su contenido, su legalidad, la titularidad de los derechos, su confidencialidad y los datos personales que contengan.
- Está prohibido enviar **archivos maliciosos** (virus, malware, documentos con código o enlaces dañinos), contenido ilícito, información confidencial sin autorización o que infrinja derechos de terceros.
- Los controles del conector (lista de tipos de archivo, verificación del contenido y límite de tamaño) son limitados y **no garantizan** que un archivo esté libre de código malicioso ni de información sensible. No sustituyen la revisión del usuario.

### 4. Uso a través de asistentes de IA

- Lo que un asistente (por ejemplo, Claude) ejecute con este conector se considera ejecutado por el usuario.
- Los asistentes pueden equivocarse o ser manipulados (por ejemplo, por instrucciones ocultas en un documento). El usuario debe revisar lo que se va a enviar o borrar, y a quién, antes de autorizarlo.

### 5. Usos prohibidos

Spam, phishing, suplantación de identidad, acoso, acceso o intentos de acceso no autorizados, eludir los controles del conector y cualquier uso contrario a la ley.

### 6. Sin garantías

El conector se ofrece "tal cual", sin garantía de disponibilidad, entrega ni ausencia de errores (por ejemplo, los túneles de ngrok pueden caerse).

### 7. Limitación de responsabilidad

En la medida en que lo permita la ley aplicable, Kikes no responde por los daños derivados del uso del conector, de la divulgación o el mal uso de la clave de acceso, ni del contenido que el usuario envíe.

### 8. Suspensión y cambios

Kikes puede rotar claves, suspender accesos y modificar estos términos. Los cambios se publicarán en este documento con una nueva versión.

### 9. Ley aplicable

[Pendiente de definir por Kikes: ley y jurisdicción aplicables.]

### Cómo aceptar los términos (configurar `KIKES_ACCEPT_EULA` en `true`)

Lo debe hacer el propio usuario, de una de estas formas, y después **reiniciar Claude Desktop**:

- **Extensión `.mcpb` (Claude Desktop):** en la configuración de la extensión, marcar la casilla *Acepto los Términos de uso (EULA)*.
- **Instalación manual:** en `claude_desktop_config.json`, dentro de `env` del conector, añadir `"KIKES_ACCEPT_EULA": "true"`.
- **Claude Code:** añadir `-e KIKES_ACCEPT_EULA=true` al comando `claude mcp add`.

Solo el valor `true` (sin distinguir mayúsculas) acepta los términos; `false`, `1`, `yes` o un valor vacío no.

**Comportamiento del asistente:** si el EULA no está aceptado, el asistente recibe esta información desde el inicio y cada tool devuelve un mensaje de bloqueo. Debe recordarte los términos y explicarte cómo configurar la variable en `true`; no puede aceptarlos por ti ni reintentar la acción.

## Tools

| Nombre | Parámetros | Descripción |
|---|---|---|
| `send_telegram_message` | `bot_id`, `user_id`, `text` (1–4096 caracteres, **HTML de Telegram**) | Envía un mensaje de texto a **un** usuario. |
| `send_telegram_message_to_bot_users` | `bot_id`, `text` (HTML de Telegram), `confirm` (debe ser `true`) | **Envío masivo:** el mismo mensaje a todos los usuarios con acceso al bot. |
| `send_telegram_document` | `bot_id`, `user_id`; una fuente: `file_path`, `content` + `filename` o `content_base64` + `filename`; `caption` (opcional, HTML de Telegram, hasta 1024 caracteres) | Envía un archivo (PDF, JPEG, PNG o XHTML) a **un** usuario. |
| `send_telegram_document_to_bot_users` | `bot_id`, `confirm` (debe ser `true`), la misma fuente y `caption` | **Envío masivo** de un documento a todos los usuarios del bot. |
| `send_telegram_photo` | `bot_id`, `user_id`, la misma fuente y `caption` | Envía una foto (JPEG, PNG o GIF) a **un** usuario; Telegram la muestra comprimida. |
| `send_telegram_photo_to_bot_users` | `bot_id`, `confirm` (debe ser `true`), la misma fuente y `caption` | **Envío masivo** de una foto a todos los usuarios del bot. |
| `delete_telegram_messages` | `group_id` (UUID del envío), `confirm` (debe ser `true`) | **Borra** en Telegram todos los mensajes de un envío y sus registros. No se puede deshacer. |
| `get_telegram_messages` | `limit` (1–50, por defecto 10), `group_id`, `user_id`, `bot_id` (todos opcionales) | Consulta los mensajes registrados, los más recientes primero. Solo lectura. |
| `list_telegram_users` | `user_id` (opcional) | Lista los usuarios registrados, o uno con los bots a los que tiene acceso. Solo lectura. |
| `list_telegram_bots` | `bot_id` (opcional) | Lista los bots registrados con sus usuarios, o uno solo. Solo lectura. |

**Quién elige el destinatario:** el asistente. Si no conoce los IDs, los consulta con `list_telegram_bots` y `list_telegram_users` y debe confirmar con la persona a quién se envía; nunca debe inventarlos.

**Acciones de alto impacto (`confirm=true`):** los envíos masivos y el borrado exigen el parámetro `confirm`, que el asistente solo debe pasar después de contarle a la persona qué se enviará o se borrará, y a quiénes, y de recibir su confirmación.

**Borrado:** `delete_telegram_messages` borra por **grupo de envío** (`groupId`): un mensaje individual es un grupo de un mensaje, y un envío masivo es un grupo con un mensaje por usuario. No se puede borrar un mensaje suelto de un envío masivo. Telegram solo permite borrar mensajes enviados hace **menos de 48 horas**; si falla el borrado de alguno, la operación se detiene: los ya borrados no se recuperan y los registros se conservan.

**Envío masivo de archivos:** si falla el envío a algún usuario, la operación se detiene. Quienes ya lo recibieron en Telegram **no quedan registrados** en el servicio, así que no aparecerán en `get_telegram_messages`.

**Qué no hace:** editar mensajes ni administrar bots y usuarios (crearlos, eliminarlos, dar o quitar accesos); aunque el servicio tenga endpoints para eso, este conector no los expone.

Las tools de envío devuelven la confirmación y el detalle que responde el servicio (por ejemplo, el ID del mensaje y el `groupId`). Las consultas devuelven JSON indentado. Si no hay resultados (el servicio responde 404), devuelven un texto como `No hay mensajes registrados.`, que no es un error. Los errores HTTP y de red se devuelven como error de la tool, con el detalle que dé el servicio.

**Seguridad de las respuestas:** el conector **elimina cualquier campo `apikey`** (o `apiToken`), a cualquier profundidad, de lo que devuelve al asistente, para que ninguna clave de bot llegue a la conversación.

### Peticiones que realizan

| Tool | Petición |
|---|---|
| `send_telegram_message` | `POST /api/telegram/sendTextMessage?user_id=<id>` con JSON `{"botId": ..., "text": "..."}` |
| `send_telegram_message_to_bot_users` | `POST /api/telegram/sendTextMessage/group` con JSON `{"botId": ..., "text": "..."}` |
| `send_telegram_document` | `POST /api/telegram/sendDocumentMessage?botId=..&userId=..&fileName=..&caption=..` con el archivo como cuerpo binario (no multipart) |
| `send_telegram_document_to_bot_users` | `POST /api/telegram/sendDocumentMessage/group?botId=..&fileName=..&caption=..` con el archivo como cuerpo binario |
| `send_telegram_photo` | `POST /api/telegram/sendPhotoMessage?botId=..&userId=..&fileName=..&caption=..` con la imagen como cuerpo binario |
| `send_telegram_photo_to_bot_users` | `POST /api/telegram/sendPhotoMessage/group?botId=..&fileName=..&caption=..` con la imagen como cuerpo binario |
| `delete_telegram_messages` | `DELETE /api/telegram/delete?group_id=..` |
| `get_telegram_messages` | `GET /api/message/all`, o `GET /api/message/group?groupId=..` con `group_id` |
| `list_telegram_users` | `GET /api/user/all`, o `GET /api/user?id=..` con `user_id` |
| `list_telegram_bots` | `GET /api/bot/all`, o `GET /api/bot?id=..` con `bot_id` |

Todas llevan el header `X-API-TOKEN`.

## Estructura del código

Cada módulo tiene una sola responsabilidad y depende de interfaces, no de los detalles de otro módulo. Todo se conecta en un único sitio, `index.ts`.

```
src/
  index.ts                 Arranque: carga la config, crea las piezas y conecta el transporte stdio
  eula.ts                  Aviso legal, instrucciones para el agente y bloqueo de todas las tools sin EULA aceptado
  config.ts                Lee y valida las variables de entorno (no escribe logs ni termina el proceso)
  icons.ts                 Carga el icono (assets/icon.png)
  server.ts                Crea el servidor MCP: metadatos, instrucciones y registro de las tools
  files/
    attachment.ts          Lee un archivo local o contenido directo: valida ruta, tipo, tamaño y contenido
    document-types.ts      Tipos permitidos para documentos y para fotos (extensión, MIME y comprobación de contenido)
  webhook/
    client.ts              Cliente HTTP: fetch, header X-API-TOKEN, servidor alternativo opcional
    response.ts            Interpreta las respuestas: mensaje o detalle del error, y oculta las claves
    url.ts                 Añade parámetros de consulta a una URL
  tools/
    context.ts             Lo que reciben las tools: endpoints + execute()
    respond.ts             Convierte el resultado HTTP en la respuesta que ve el modelo
    schemas.ts             Parámetros y textos compartidos (IDs, formato HTML, destinatario, pie)
    index.ts               Registra todas las tools
    send-telegram-message.ts
    send-telegram-message-to-bot-users.ts
    send-files.ts          Las 4 tools de archivos (documento o foto, a un usuario o a todos): una sola implementación
    delete-telegram-messages.ts
    get-telegram-messages.ts
    list-telegram-users.ts
    list-telegram-bots.ts
```

Flujo de una llamada: la tool llama a `execute()` → el cliente hace la petición (con auth y, si está configurado, reintento) y devuelve un resultado sin interpretar → `respond.ts` lo convierte en texto para el modelo.

**Para añadir una tool:** crea `src/tools/<nombre>.ts` con una función `register...(server, context)` que use `context.execute()`, y regístrala en `src/tools/index.ts`. Si usa un endpoint nuevo, añádelo a `endpoints` en `config.ts`. Para otra variante de envío de archivos, basta con una entrada más en `SPECS` de `send-files.ts`. El bloqueo por EULA y el aviso legal se aplican solos a toda tool registrada ahí.

## Instalación

```bash
npm install
npm run build
```

## Empaquetado e instalación en otro equipo

Generar el paquete (compila automáticamente antes de empaquetar):

```bash
npm pack --pack-destination releases
```

Crea `releases/kikes-mcp-server-<versión>.tgz`. Para usarlo en otro equipo (requiere Node 18 o superior):

```bash
npm install -g kikes-mcp-server-<versión>.tgz
```

Esto instala el comando `kikes-mcp-server`. En la configuración de Claude Desktop se puede usar así:

```json
{
  "mcpServers": {
    "kikes": {
      "command": "kikes-mcp-server",
      "env": { "KIKES_ACCEPT_EULA": "true", "KIKES_AUTH": "<tu-clave>" }
    }
  }
}
```

Si el comando no se encuentra, usa la ruta completa a `node` y al `build/index.js` instalado (ver más abajo).

Para publicar una versión nueva, sube la versión en `package.json` (la del servidor se lee de ahí) y vuelve a empaquetar: `npm run pack:mcpb` genera el `.mcpb` y `npm pack --pack-destination releases` el `.tgz`. Después, sustituye en `releases/` los archivos de la versión anterior por los nuevos (la carpeta debe contener solo la última versión) y haz commit; el enlace de la sección [Descarga](#descarga) apunta a esa carpeta.

## Extensión de Claude Desktop (.mcpb)

Alternativa al paquete npm: un único archivo que se instala sin npm ni editar JSON.

```bash
npm run pack:mcpb
```

Genera `releases/kikes-mcp-server-<versión>.mcpb` (incluye las dependencias; unos 4 MB). Para instalarlo: doble clic en el archivo, arrastrarlo a la ventana de Claude Desktop, o *Settings > Extensions > Advanced settings > Install Extension…*. Al instalar, Claude Desktop muestra un formulario con dos campos obligatorios: la casilla *Acepto los Términos de uso (EULA)* (`accept_eula`, que se pasa al servidor como `KIKES_ACCEPT_EULA`) y la clave de autenticación (`kikes_auth`, campo sensible, que se pasa como `KIKES_AUTH`).

El manifest está en `mcpb/manifest.json` y el script de empaquetado en `scripts/pack-mcpb.mjs`. La versión del manifest se toma siempre de `package.json`.

## Icono

El icono es `assets/icon.png`. Se usa en dos sitios:

- **Servidor MCP:** se incrusta como data URI en la información del servidor (`serverInfo.icons`). No hay confirmación de que Claude Desktop lo muestre para servidores lanzados desde `claude_desktop_config.json`.
- **Extensión .mcpb:** se copia como `icon.png` en la raíz del bundle y se referencia desde el manifest. Es la vía documentada por Anthropic (recomendado 512×512 px, mínimo 256×256, PNG con transparencia).

Para cambiarlo, reemplaza `assets/icon.png` y vuelve a empaquetar. El actual es provisional (320×320 px, tomado de `ti_logo.png`). Si falta el archivo, el servidor arranca igual sin icono.

## Configuración

Variables de entorno (se definen en el bloque `env` del conector de Claude):

- `KIKES_ACCEPT_EULA`: **obligatoria para usar el conector.** Debe valer `true` para aceptar los [Términos de uso](#términos-de-uso-y-acceso-eula). Sin ella, el conector arranca pero todas las tools devuelven un mensaje de bloqueo y el servidor deja un aviso por stderr.
- `KIKES_AUTH`: clave de autenticación. Su valor se envía en el header **`X-API-TOKEN`** en todas las peticiones. Si no se define, las peticiones van sin ese header (y el servicio responderá 401; el servidor registra un aviso por stderr). Solo admite ASCII imprimible: con otros caracteres el servidor no arranca. El valor nunca aparece en los mensajes de error ni en los logs.
- `KIKES_API_URL` (opcional): URL base del servicio de Telegram de Kikes. Por defecto apunta al servicio de Kikes; cámbiala, por ejemplo, para probar contra una instancia local (`http://localhost:2021`). Debe empezar por `http://` o `https://`; si usa `http://` hacia un equipo remoto, el servidor avisa de que la clave viajaría sin cifrar.
- `KIKES_API_FALLBACK_HOST` (opcional): servidor alternativo (`host` o `host:puerto`) al que reintentar si el principal no responde. Está desactivado por defecto.

### Reintento con un servidor alternativo (opcional)

Solo si defines `KIKES_API_FALLBACK_HOST`. Es interno: Claude solo ve el resultado final. Se repite la misma petición (mismo método, ruta y cuerpo) cambiando únicamente el servidor.

| Situación en el servidor principal | ¿Reintenta con el alternativo? |
|---|---|
| Fallo de conexión (DNS, conexión rechazada, etc.) | Sí |
| Túnel de ngrok caído (HTTP 404 con cabecera `Ngrok-Error-Code`, p. ej. `ERR_NGROK_3200`) | Sí |
| Timeout (10 s) en una consulta (`GET`) | Sí |
| Timeout al enviar (`POST`) o borrar (`DELETE`) | **No**: la petición pudo procesarse y reintentar duplicaría el mensaje o repetiría el borrado. La tool avisa de que se verifique antes de reintentar. |
| Error HTTP normal (400, 500, etc.) | No: el servidor sí recibió la petición |

Aunque no haya servidor alternativo, si el túnel de ngrok está caído el error lo indica con claridad en lugar de volcar la página HTML de ngrok.

### Claude Desktop

Edita `%APPDATA%\Claude\claude_desktop_config.json` y reinicia Claude Desktop:

```json
{
  "mcpServers": {
    "kikes": {
      "command": "node",
      "args": ["C:\\Users\\juan.cristancho\\Documents\\Kikes MCP Server\\build\\index.js"],
      "env": { "KIKES_ACCEPT_EULA": "true", "KIKES_AUTH": "<tu-clave>" }
    }
  }
}
```

### Claude Code

```bash
claude mcp add kikes -e KIKES_ACCEPT_EULA=true -e KIKES_AUTH=<tu-clave> -- node "C:\Users\juan.cristancho\Documents\Kikes MCP Server\build\index.js"
```

## Autenticación

Las peticiones llevan el header `X-API-TOKEN: <valor de KIKES_AUTH>`, que es el que exige el servicio. Quien reciba la petición debe validarlo; este servidor solo lo envía.

- Si el servicio responde 401 o 403, la tool lo indica y avisa si falta configurar `KIKES_AUTH` o si su valor es incorrecto.
- No se siguen redirecciones HTTP, para que la clave no pueda reenviarse a otro host.
- La clave queda en texto plano en el archivo de configuración de Claude. El paquete no la incluye.

## Envío de archivos: fuentes, tipos permitidos y seguridad

### De dónde sale el archivo

El servidor corre en tu equipo, así que solo puede leer archivos de tu equipo. Lo que Claude crea en la conversación, o en su entorno aislado, no tiene una ruta en tu equipo. Por eso las tools de archivos admiten **tres fuentes** (siempre exactamente una por llamada):

| Fuente | Cuándo usarla | Límite |
|---|---|---|
| `file_path` | Un archivo que ya está en tu equipo (se indica su ruta absoluta). | 50 MB |
| `content` + `filename` | Una página **XHTML** (texto) que Claude redacta en la conversación; solo para documentos. No hace falta guardarla antes. | 5 MB |
| `content_base64` + `filename` | Un binario **pequeño** (PDF, JPEG, PNG o GIF) cuyos bytes ya estén en base64. Solo es práctico para unos pocos cientos de KB, porque todo el contenido viaja por la conversación. | 5 MB |

Un archivo **binario y grande** que solo exista en el entorno de Claude no se puede enviar directamente: descárgalo a tu equipo y pasa su ruta (`file_path`).

### Tipos permitidos

Las tools de archivos suben un archivo al servicio, así que son las de más riesgo de fuga de información. Solo aceptan los tipos que admite el servicio, según una lista de permitidos (todo lo demás se rechaza), sea cual sea la fuente:

| Tools | Tipos | Extensiones |
|---|---|---|
| `send_telegram_document` y `_to_bot_users` | PDF | `.pdf` |
| | Imágenes | `.jpg`, `.jpeg`, `.png` |
| | XHTML | `.xhtml`, `.xht` |
| `send_telegram_photo` y `_to_bot_users` | Imágenes | `.jpg`, `.jpeg`, `.png`, `.gif` |

Una **foto** la muestra Telegram comprimida; para enviar la imagen original sin comprimir, usa un **documento**.

Quedan fuera, entre otros: Word, Excel, PowerPoint, Markdown, texto, CSV, HTML, SVG, WebP, ejecutables y scripts (`.exe`, `.msi`, `.bat`, `.ps1`, `.sh`, `.command`, `.jar`…), archivos comprimidos (`.zip`, `.rar`, `.7z`, `.gz`…), archivos sin extensión (`.env`, claves) y `.json`. Para permitir otro tipo (cuando el servicio lo admita), añádelo en `src/files/document-types.ts`.

- **El contenido debe corresponder a la extensión.** Se comprueban las firmas del archivo: un `.exe` renombrado a `.pdf`, un PNG con extensión `.jpg` o un `.zip` renombrado a `.xhtml` se rechazan.
- La tool exige una ruta absoluta (con `file_path`), que el archivo exista, no esté vacío y pese 50 MB o menos (el máximo de Telegram para bots). Los enlaces simbólicos se resuelven y se valida el archivo real.
- **El contenido directo cumple las mismas reglas:** tipo permitido, contenido acorde a la extensión, no vacío y como máximo 5 MB. El nombre (`filename`) se limpia: se descartan las carpetas (`../../x.pdf` pasa a `x.pdf`) y los caracteres no válidos en nombres de archivo.
- **Pie (`caption`):** el servicio lo envía con `parse_mode` HTML. Admite `<b>`, `<i>`, `<u>`, `<s>`, `<code>`, `<pre>` y `<a href>`; los caracteres `<`, `>` y `&` sueltos deben escaparse como `&lt;`, `&gt;` y `&amp;`, o Telegram rechazará el envío.
- **Límite de esta protección:** un `.pdf` o una imagen pueden contener información sensible (contraseñas, contratos). La lista de tipos no lo detecta. La descripción de las tools le indica al modelo que solo envíe lo que el usuario señale; es una instrucción, no una garantía.
- Subir un archivo tiene un timeout de 60 s (el resto de peticiones, 10 s). Como en los demás envíos, un timeout no se reintenta con el servidor alternativo, porque el archivo pudo haberse enviado ya.

## Notas

- La protección real depende de que el servicio valide `X-API-TOKEN`: si no lo hace, quien conozca la URL puede enviar mensajes.
- Tiempo máximo de espera: 10 s (60 s al subir un archivo).
- stdout está reservado para el protocolo MCP; los logs salen por stderr.

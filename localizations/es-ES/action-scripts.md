---
title: Scripts de acciones
description: >-
  Haz que los botones y los menús realicen acciones con scripts, y descubre
  todas las acciones de FancyMenu.
sourceBlobSha: 24255726eadbcdd8e9426c58a78c97a6f94626ce
---

# Scripts de acciones

Un script de acciones es una lista de cosas que FancyMenu hace cuando ocurre algo, como al hacer clic en un botón o al abrir un menú. Cada elemento es una acción: abrir un menú, conectarse a un servidor, mostrar un mensaje, reproducir un sonido y mucho más. Las instrucciones como IF y WHILE deciden qué acciones se ejecutan y con qué frecuencia.

> [!CAUTION]
> Los scripts de acciones pueden modificar archivos, conectarse a servidores, abrir enlaces y ejecutar comandos. Utiliza únicamente scripts de diseños en los que confíes.

<img width="800" alt="El script de acciones de un botón se crea en el editor de diseños: Edit Action Script, el selector de acciones con Show Toast y el título y el mensaje del aviso" src="https://raw.githubusercontent.com/Keksuccino/docs_fancymenu/refs/heads/wiki-2026/assets/action_script_make.gif?raw=true">

# Crear un script de acciones

1. En el editor de diseños, haz clic derecho en un botón y selecciona **Edit Action Script**.
2. Pulsa `A` para abrir el selector de acciones.
3. Busca la acción, haz clic en ella y selecciona **Next Step**.
4. Configura la acción en su ventana y selecciona **Done**. Las acciones sin opciones solo necesitan que selecciones **Done** en el selector.
5. Selecciona **Done** en el editor de scripts y, a continuación, guarda el diseño.

Fuera del editor, el script del botón se ejecuta al hacer clic en él:

<img width="800" alt="Al hacer clic en el botón What's New? de la pantalla de título, aparece un aviso con el título y el mensaje de la actualización" src="https://raw.githubusercontent.com/Keksuccino/docs_fancymenu/refs/heads/wiki-2026/assets/action_script_use.gif?raw=true">

> [!TIP]
> Haz clic derecho en el área del script y abre **Add Action** para ver una lista de todas las acciones. Haz clic derecho en una acción de la lista para añadirla a favoritos y que aparezca en la parte superior.

# Dónde puedes usar scripts de acciones

| Dónde | Cuándo se ejecuta | Dónde se edita |
|---|---|---|
| [Botón](/elements#button) | Al hacer clic en el botón. | Haz clic derecho en el botón -> **Edit Action Script** |
| [Control deslizante](/elements#slider) | Cuando cambia el valor del control. `$$value` es el nuevo valor. | Haz clic derecho en el control deslizante -> **Edit Action Script** |
| [Casilla](/elements#checkbox) | Al marcar o desmarcar la casilla. `$$value` es su nuevo estado: `true` o `false`. | Haz clic derecho en la casilla -> **Edit Action Script** |
| [Ticker](/elements#ticker) | Según lo que indique **Tick Mode**: repetidamente, una vez por sesión de juego o una vez al cargar el menú. | Haz clic derecho en el ticker -> **Edit Action Script** |
| Al abrir un menú | Cuando se abre el menú del diseño. | Haz clic derecho en el fondo del editor -> **Edit 'Open Screen' Action Script** |
| Al cerrar un menú | Cuando se cierra el menú del diseño. | Haz clic derecho en el fondo del editor -> **Edit 'Close Screen' Action Script** |
| [Listeners](/listeners) | Cuando se produce su evento, como al pulsar una tecla o recibir un mensaje de chat. | **barra de menú -> Customization -> Manage Listeners** |
| [Programadores](/schedulers) | Cuando se cumple su temporizador, incluso si no hay ningún menú abierto. | **barra de menú -> Customization -> Manage Schedulers** |

Los scripts de apertura y cierre también están en el menú **Layout -> Layout Properties** del editor.

# El editor de scripts

- Las acciones se ejecutan de arriba abajo. Las entradas dentro de una instrucción o carpeta aparecen sangradas debajo de ella.
- Las entradas nuevas se añaden debajo de la entrada seleccionada. Si hay una instrucción o carpeta seleccionada, se añaden al principio de esta.
- Haz doble clic en un valor para editarlo directamente en la lista. Si el valor muestra un resumen breve, se abrirá su ventana.
- Arrastra las entradas para moverlas. Las cadenas IF, los bucles y las carpetas se pueden contraer con el pequeño control que aparece delante. Esto solo cambia la vista.
- La barra de la derecha es un mapa de todo el script. Haz clic en ella para saltar a una sección.
- Haz clic derecho en el área del script para acceder a las demás opciones, como añadir instrucciones y **Export Action Script for AI** (consulta [Exportar para IA](/export-for-ai)).
- Si seleccionas **Cancel** o cierras la ventana, se descartan los cambios. Si los hay, el editor te lo preguntará antes.

## Atajos

En macOS, `Ctrl` equivale a `Cmd`.

| Atajo | Acción |
|---|---|
| `A` | Abre el selector de acciones. |
| `Enter` | Edita la entrada seleccionada. |
| `Delete` | Elimina la entrada seleccionada. |
| `Up` / `Down` | Selecciona la entrada anterior o siguiente. |
| `Shift + Up` / `Shift + Down` | Mueve la entrada seleccionada hacia arriba o hacia abajo. |
| `Ctrl + C` / `Ctrl + V` | Copia y pega una acción. No se pueden copiar instrucciones ni bloques. |
| `Ctrl + Z` | Deshacer. |
| `Ctrl + Y` o `Ctrl + Shift + Z` | Rehacer. |
| `Ctrl + S` | Guarda el script y cierra el editor, igual que **Done**. |

# Instrucciones

Las instrucciones deciden qué acciones se ejecutan y con qué frecuencia. Añádelas haciendo clic derecho en el área del script.

## If, Else-If y Else

**Add IF Statement** solicita [requisitos](/conditions). Las acciones dentro de IF solo se ejecutan si se cumplen.

Haz clic derecho en una instrucción IF para añadir elementos a la cadena:

- **Append ELSE-IF Statement**: comprueba sus propios requisitos si no se ha ejecutado el IF anterior.
- **Append ELSE Statement**: se ejecuta si no se ha ejecutado ninguna instrucción anterior de la cadena.

Por ejemplo, un IF con **Is Layout Enabled** puede mostrar un aviso solo mientras esté activado el diseño de invierno, y un ELSE puede reproducir un sonido en caso contrario.

## Bucle While

**Add WHILE Loop** repite sus acciones mientras se cumplan sus [requisitos](/conditions).

Cada ejecución se detiene al cabo de 3 segundos, así que un bucle infinito no puede bloquear el juego. No es un temporizador: para acciones que deban ejecutarse más tarde o repetidamente, usa [Execute Later](#execute-later), un [Ticker](/elements#ticker) o un [programador](/schedulers).

## Bucle For Each

**Add FOR EACH Loop** ejecuta sus acciones una vez por cada elemento de una [variable de lista](/variables#text-and-list-variables), desde el primero hasta el último.

- `$$list_entry` es el elemento actual y `$$list_index` es su índice. El primer elemento tiene el índice 0.
- Ambos funcionan en los valores de las acciones y en los requisitos del bucle.
- Escribe el nombre de la lista sin `$$`, por ejemplo, `quest_log`. También puedes usar marcadores de posición en el nombre.
- El bucle lee la lista una sola vez, al iniciarse, así que las acciones que contiene pueden modificarla sin problemas.
- Al igual que los bucles WHILE, cada ejecución se detiene al cabo de 3 segundos.

Consulta [Recorrer una lista](/variables#going-through-a-list) para ver ejemplos.

# Bloques

Los bloques modifican cuándo se ejecutan las acciones o ayudan a mantener organizado el script. Añádelos haciendo clic derecho en el área del script.

## Bloque Delay Gate

**Add DELAY GATE Block** retrasa sus acciones durante un tiempo expresado en milisegundos (`1000` equivale a un segundo).

- La primera vez que el script llega al bloque, inicia el temporizador y omite sus acciones. El resto del script continúa inmediatamente.
- Si el script vuelve a llegar al bloque antes de que termine el tiempo, vuelve a omitirlas.
- A partir de ese momento, sus acciones se ejecutan cada vez que el script llega al bloque.
- En los scripts de los elementos, el temporizador se reinicia cuando se vuelve a abrir o cambiar de tamaño el menú.

Es ideal para los [Tickers](/elements#ticker), por ejemplo, para mostrar algo solo después de que un menú lleve abierto unos segundos. El bloque nunca ejecuta acciones por sí solo: para eso, usa Execute Later.

## Execute Later

**Add EXECUTE LATER Block** ejecuta sus acciones una vez, tras un tiempo expresado en milisegundos. El resto del script continúa inmediatamente.

Cada vez que el script llega al bloque, inicia una nueva cuenta atrás. Es ideal para scripts que solo se ejecutan una vez, como al hacer clic en un botón o al abrir un menú.

## Carpeta

**Add Folder** agrupa acciones bajo un nombre. Ejecuta todo lo que contiene y sirve únicamente para organizar scripts largos. Haz doble clic en su nombre para cambiarlo.

## Comentario

**Add Comment** añade una nota para ti. No hace nada más. Haz doble clic en ella para editarla.

# Cómo se ejecutan los scripts

- Las acciones se ejecutan de arriba abajo. Si una acción falla, se escribe un error en el registro del juego y el resto del script continúa.
- Los marcadores de posición de los valores se sustituyen por su valor actual justo cuando se ejecuta la acción. Así, una acción ve los cambios realizados por las acciones anteriores.
- Las descargas, la extracción de archivos ZIP y las solicitudes web se completan en segundo plano. La acción siguiente no espera a que terminen. Para ejecutar acciones cuando finalicen, usa los listeners [**On File Downloaded via Action**](/listeners#on-file-downloaded-via-action) y [**On ZIP Extracted via Action**](/listeners#on-zip-extracted-via-action), o una variable de respuesta de [**Send HTTP Request**](#send-http-request).

# Valores de las acciones

La mayoría de las acciones necesitan un valor, como la dirección de un servidor. Los valores sencillos son texto que escribes. Las acciones con más opciones tienen su propia ventana.

## Marcadores de posición

Los valores pueden contener [marcadores de posición](/placeholders), como el nombre del jugador. Se sustituyen cuando se ejecuta la acción:

```
/say Welcome back, {"placeholder":"playername"}!
```

## Variables $$

Escribe `$$` seguido del nombre de una variable para usar su valor en una acción o un requisito. Se distingue entre mayúsculas y minúsculas en los nombres. Esto funciona con dos tipos de variables:

### Variables propias

Todas las variables que crees en **barra de menú -> Customization -> Manage Variables** funcionan con `$$` y su nombre. Una variable llamada `coins` se escribe `$$coins` en cualquier script. Por ejemplo, **Display In Chat [Client-Side]** con este valor indica al jugador cuántas monedas tiene:

```
&6Tienes $$coins monedas.
```

Consulta [Variables](/variables) para saber cómo crearlas y modificarlas.

### Variables del script

Algunas funciones proporcionan sus propias variables al script:

- Un [control deslizante](/elements#slider) proporciona `$$value`, su nuevo valor.
- Una [casilla](/elements#checkbox) proporciona `$$value`, su nuevo estado: `true` o `false`.
- Un [bucle For Each](#bucle-for-each) proporciona `$$list_entry` y `$$list_index`.
- Cada [listener](/listeners#listener-variables) indica las variables que proporciona, como la tecla que se ha pulsado.

Solo existen mientras se ejecuta el script. Si una de ellas tiene el mismo nombre que una de tus variables, `$$name` hace referencia a la variable del script.

# Todas las acciones

Todas las acciones de FancyMenu, organizadas según su función.

## Pantallas y menús

### Open Screen or Custom GUI

**Identifier:** `opengui`

Abre un menú del juego o de un mod, o una [interfaz personalizada](/custom-guis).

**Value:** el [identificador de pantalla](/screen-identifiers), por ejemplo, `options_screen`

Se distingue entre mayúsculas y minúsculas. Algunos menús de mods no se pueden abrir de esta forma. En ese caso, usa [**Mimic Vanilla/Mod Button**](#mimic-vanillamod-button) en un botón que los abra.

### Close Screen

**Identifier:** `closegui`

Cierra el menú abierto. Si no estás en un mundo, se abre la pantalla de título.

**Value:** ninguno

### Update Screen

**Identifier:** `update_screen`

Reconstruye el menú abierto, como al cambiar el tamaño de la ventana. Es útil después de modificar la escala de la interfaz u otras opciones.

**Value:** ninguno

### Back to Last Screen

**Identifier:** `back_to_last_screen`

Vuelve al menú que estaba abierto antes. En una [interfaz personalizada](/custom-guis), vuelve al menú desde el que se abrió.

**Value:** ninguno

### Show Toast

**Identifier:** `show_toast`

Muestra una notificación en la esquina superior derecha. Se configura en su ventana:

- **Toast Width**: de 120 a 320 píxeles.
- **Duration (ms)**: cuánto tiempo se muestra, desde 1 segundo (`1000`) hasta 10 minutos.
- **Title** y **Message**: texto con [códigos de formato](/text-formatting#minecraft-text-formatting) o JSON de componentes de texto de Minecraft.
- **Icon Texture Source** y **Background Texture Source**: [imágenes](/resources) opcionales. Los iconos se ven mejor a 20 × 20 píxeles; los fondos deberían tener 32 píxeles de alto y el mismo ancho que la notificación.

### Mimic Vanilla/Mod Button

**Identifier:** `mimicbutton`

Hace clic en un botón del juego o de un mod como si lo hubiera hecho el jugador.

**Value:** el [localizador de widget](/widget-locators) del botón, por ejemplo, `title_screen:mc_titlescreen_options_button`

Para obtenerlo, haz clic derecho en el botón del editor y selecciona **Copy Widget Locator**.

## Diseños y elementos

### Toggle Layout

**Identifier:** `toggle_layout`

Desactiva un diseño si está activado y lo activa si está desactivado.

**Value:** el nombre del diseño, sin `.txt`, por ejemplo, `winter_title_screen`

### Enable Layout

**Identifier:** `enable_layout`

Activa un diseño.

**Value:** el nombre del diseño, sin `.txt`

### Disable Layout

**Identifier:** `disable_layout`

Desactiva un diseño.

**Value:** el nombre del diseño, sin `.txt`

Las tres acciones de diseño guardan el cambio y actualizan el menú abierto de inmediato. Se distingue entre mayúsculas y minúsculas en el nombre.

### Toggle Element Animator

**Identifier:** `toggle_element_animator`

Activa un [animador de elementos](/element-animator) si está desactivado, o lo desactiva si está activado. La animación vuelve a empezar desde el principio. El estado se guarda.

**Value:** el identificador del animador de elementos

### Enable Element Animator

**Identifier:** `enable_element_animator`

Activa un [animador de elementos](/element-animator). Si estaba desactivado, la animación vuelve a empezar desde el principio.

**Value:** el identificador del animador de elementos

### Disable Element Animator

**Identifier:** `disable_element_animator`

Desactiva un [animador de elementos](/element-animator) y reinicia su animación.

**Value:** el identificador del animador de elementos

### Reset Element Animator

**Identifier:** `reset_element_animator`

Reinicia desde el principio la animación de un [animador de elementos](/element-animator), sin activarlo ni desactivarlo.

**Value:** el identificador del animador de elementos

### Set Text Input Field Value

**Identifier:** `set_text_input_field_value`

Establece el texto de un [campo de entrada de texto](/elements#text-input-field), tanto de FancyMenu como del juego.

**Value:** `element_identifier|||text|||force`

Si `force` está establecido en `true`, el texto también cambia cuando el campo está desactivado (inactivo).

### Scroll an Element

**Identifier:** `scroll_scroll_area`

Desplaza un [área desplazable](/scrollable-areas) o un elemento de [texto](/elements#text). Se configura en su ventana:

- **Identifier of the Element to Scroll**: el área o el texto que se desplazará.
- **Scroll To**:
  - **Start** o **End**.
  - **Position**: **Horizontal Position** y **Vertical Position** en píxeles. Deja uno vacío para mantenerlo como está.
  - **Element** (solo áreas): desplaza el contenido hasta que el elemento con el **Identifier of the Element to Scroll To** quede al principio.
  - **Line Number** (solo textos): la primera línea es la `1`.
  - **Line with Text** (solo textos): la primera línea que contenga el **Text in the Line**. No se distingue entre mayúsculas y minúsculas.
- **Glide There**: se desplaza suavemente en lugar de saltar. El desplazamiento suave debe estar activado para el elemento.

No hace nada si el elemento no existe.

## Audio y vídeo

### Next Track

**Identifier:** `audio_next_track`

Pasa a la siguiente pista de un [elemento de audio](/elements#audio).

**Value:** el identificador del elemento de audio, por ejemplo, `menu_music`

### Previous Track

**Identifier:** `audio_previous_track`

Vuelve a la pista anterior de un [elemento de audio](/elements#audio).

**Value:** el identificador del elemento de audio

### Set Track Volume

**Identifier:** `set_audio_element_volume`

Establece el volumen de un [elemento de audio](/elements#audio), entre `0.0` (0 %) y `1.0` (100 %).

**Value:** `element_identifier:volume`, por ejemplo, `menu_music:0.5`

### Toggle Play/Pause Track

**Identifier:** `audio_toggle_play`

Pausa un [elemento de audio](/elements#audio) que esté reproduciéndose o reproduce uno que esté en pausa.

**Value:** el identificador del elemento de audio

### Play Audio

**Identifier:** `play_audio`

Reproduce un archivo de audio una vez. Se configura en su ventana: **Audio Source**, **Sound Channel** y **Base Volume** (hasta el 100 %).

- FancyMenu espera hasta diez segundos a que se cargue el audio.
- No funciona en un [Ticker](/elements#ticker) que se ejecute en segundo plano (de forma asíncrona). En su lugar, FancyMenu muestra un error.

[**Stop All Action Audios**](#stop-all-action-audios) detiene los audios iniciados por esta acción.

### Stop All Action Audios

**Identifier:** `stop_all_action_audios`

Detiene todos los audios iniciados por [**Play Audio**](#play-audio). Los elementos de audio, los sonidos de menú y los sonidos de botones siguen reproduciéndose.

**Value:** ninguno

### Set Video Element Volume

**Identifier:** `set_video_element_volume`

Establece el volumen de un [elemento de vídeo](/video), entre `0.0` (0 %) y `1.0` (100 %).

**Value:** `video_element_identifier:volume`

### Set Video Element Play Time

**Identifier:** `set_video_element_play_time`

Salta a un instante de un [elemento de vídeo](/video), expresado en milisegundos.

**Value:** `video_element_identifier:time_in_ms`, por ejemplo, `intro_video:30000`

### Toggle Video Element Paused State

**Identifier:** `toggle_video_element_pause_state`

Pausa un [elemento de vídeo](/video) que se esté reproduciendo o reproduce uno que esté en pausa.

**Value:** el identificador del elemento de vídeo

### Set Video Background Volume

**Identifier:** `set_video_menu_background_volume`

Establece el volumen de un [fondo de menú de vídeo](/video), entre `0.0` (0 %) y `1.0` (100 %).

**Value:** `background_identifier:volume`

> [!NOTE]
> Para obtener el identificador de un fondo de menú, haz clic derecho en el fondo del editor y selecciona **Copy Background Identifier**.

### Set Video Background Play Time

**Identifier:** `set_video_menu_background_play_time`

Salta a un instante de un [fondo de menú de vídeo](/video), expresado en milisegundos.

**Value:** `background_identifier:time_in_ms`

### Toggle Video Background Paused State

**Identifier:** `toggle_video_menu_background_pause_state`

Pausa un [fondo de menú de vídeo](/video) que se esté reproduciendo o reproduce uno que esté en pausa.

**Value:** el identificador del fondo de menú

## Mundos y servidores

### Join Server

**Identifier:** `joinserver`

Se conecta a un servidor de Minecraft.

**Value:** `dirección` o `dirección:puerto`, por ejemplo, `play.example.net`

Si no se indica un puerto, se utiliza `25565`. Si hay un mundo o servidor cargado, se muestra un error. Los servidores que no estén en la lista de servidores se añaden a ella.

### Enter World

**Identifier:** `loadworld`

Carga un mundo de un jugador.

**Value:** el nombre de la carpeta del mundo en `saves`, por ejemplo, `Survival Island`

No hace nada si el mundo no existe. Si hay un mundo o servidor cargado, se muestra un error.

### Enter/Join Last World/Server

**Identifier:** `join_last_world`

Carga el mundo o se conecta al servidor al que jugó el jugador por última vez.

**Value:** ninguno

Si hay un mundo o servidor cargado, se muestra un error. Los servidores que no estén en la lista de servidores se añaden a ella.

### Leave World or Server

**Identifier:** `disconnect_server_or_world`

Sale del mundo o servidor y abre un menú.

**Value:** el [identificador de pantalla](/screen-identifiers) del menú que se abrirá, por ejemplo, `title_screen`

Solo funciona si hay un mundo cargado. También admite las [interfaces personalizadas](/custom-guis). Si no se puede abrir el menú, se abre la pantalla de título.

## Chat y comandos

### Send Chat Message/Command

**Identifier:** `sendmessage`

Envía un mensaje de chat o ejecuta un comando, como si lo hubiera escrito el jugador.

**Value:** el mensaje o un comando con `/`, por ejemplo, `/spawn`

### Execute Command As Integrated Server

**Identifier:** `execute_command_as_integrated_server`

Ejecuta un comando en el modo de un jugador como servidor, independientemente de los permisos del jugador o de si los trucos están activados.

**Value:** el comando, por ejemplo, `/give @p minecraft:diamond 1`

> [!WARNING]
> Solo funciona en el modo de un jugador si el mundo no está abierto a la LAN. En cualquier otro caso, no hace nada.

### Paste to Chat

**Identifier:** `paste_to_chat`

Introduce texto en el campo de entrada del chat cuando hay un mundo cargado. Si el chat no está abierto, lo abre con el texto.

**Value:** `true:text` añade el texto a lo que ya esté escrito; `false:text` lo reemplaza

### Display In Chat [Client-Side]

**Identifier:** `display_in_chat_client_side`

Muestra un mensaje de chat que solo ve este jugador. No se envía nada al servidor.

**Value:** el texto, con [códigos de formato](/text-formatting#minecraft-text-formatting) o en formato JSON de componentes de texto de Minecraft, por ejemplo, `&a¡Bienvenido de nuevo!`

No hace nada si no hay ningún mundo cargado.

## Variables y listas

### Set Variable Value (FM Variable)

**Identifier:** `set_variable`

Establece una [variable](/variables).

**Value:** `variable_name:value`, por ejemplo, `coins:100`

- Solo el primer `:` separa el nombre del valor.
- Las [variables de lista](/variables#text-and-list-variables) siguen siendo listas: una matriz JSON como `["a","b"]` se convierte en sus elementos; cualquier otro texto se convierte en su único elemento, y el texto vacío vacía la lista.

### Delete Variable (FM Variable)

**Identifier:** `delete_variable`

Elimina por completo una [variable](/variables). Las demás variables se conservan. Para vaciarla sin eliminarla, usa [**Set Variable Value (FM Variable)**](#set-variable-value-fm-variable).

**Value:** el nombre de la variable

### Clear All Variables (FM Variable)

**Identifier:** `clear_variables`

Elimina todas las [variables](/variables), tanto las de texto como las de lista.

**Value:** ninguno

### Add to List (FM Variable)

**Identifier:** `add_to_list`

Añade un elemento a una [variable de lista](/variables#list-actions).

- **List Variable**: el nombre de la lista. Si aún no existe ninguna variable con ese nombre, la acción crea la lista.
- **New Entry**: el texto del elemento.
- **Index (Optional)**: la posición del elemento. Si se deja vacío, se añade al final. Los elementos que haya a partir de esa posición se desplazan una posición.
- **Skip If Already in List**: no añade nada si la lista ya contiene un elemento con el mismo texto. **Ignore Case** hace que `Apple` y `apple` coincidan.

### Set List Entry (FM Variable)

**Identifier:** `set_list_entry`

Sustituye el elemento de una [variable de lista](/variables#list-actions) situado en el **Index** indicado por el **New Value**. No hace nada si la lista no tiene ningún elemento en esa posición.

### Remove from List (FM Variable)

**Identifier:** `remove_from_list`

Elimina elementos de una [variable de lista](/variables#list-actions). **Remove** permite elegir cuáles:

- **Entry at Index**: el elemento de un índice concreto.
- **First Match**: el primer elemento que coincida exactamente con el **Value to Remove**.
- **All Matches**: todos los elementos que coincidan.

**Ignore Case** hace que `Apple` y `apple` coincidan.

### Clear List (FM Variable)

**Identifier:** `clear_list`

Elimina todos los elementos de una [variable de lista](/variables#list-actions). La lista vacía se conserva.

### Set List (FM Variable)

**Identifier:** `set_list`

Reemplaza todos los elementos de una [variable de lista](/variables#list-actions). **Entries From** permite elegir de dónde proceden:

- **Split Text**: divide el **Text to Split** usando el **Separator**, por ejemplo, `,`. Si el separador está vacío, divide por saltos de línea. **Trim Entries** elimina los espacios al principio y al final de cada elemento; **Skip Empty Entries** omite los elementos vacíos.
- **JSON Array**: usa los elementos de una matriz como `["Diamonds","Emeralds"]`, o `$$other_list` para copiar otra lista. Cualquier otro texto se convierte en el único elemento y el texto vacío vacía la lista.

La ventana muestra una vista previa de los elementos.

### Arrange List (FM Variable)

**Identifier:** `arrange_list`

Cambia el orden de una [variable de lista](/variables#list-actions). **Arrangement**:

- **Sort A–Z** y **Sort Z–A**: ordena alfabéticamente.
- **Numbers, Smallest First** y **Numbers, Biggest First**: ordena por valor numérico. Los elementos que no sean números se colocan al final.
- **Reverse Order**: el último elemento pasa a ser el primero.
- **Shuffle**: orden aleatorio.
- **Remove Duplicates**: conserva solo la primera aparición de cada valor.

En todas las acciones de listas, el primer elemento tiene el índice `0` y `-1` corresponde al último. El nombre de la lista puede contener marcadores de posición y, si se antepone `$$`, la acción usa el valor de esa variable como nombre de la lista. Las variables de texto que tengan un valor se mantienen tal cual y la acción escribe un aviso en el registro del juego.

## Web y conexiones

### Open URL in Browser

**Identifier:** `openlink`

Abre un sitio web en el navegador predeterminado o redacta un correo nuevo en la aplicación de correo predeterminada, sin pedir confirmación.

**Value:** el enlace, por ejemplo, `https://discord.gg/example`

- Los enlaces a sitios web empiezan por `https://` o `http://`.
- Los enlaces de correo empiezan por `mailto:` y pueden rellenar los campos `to`, `cc`, `bcc`, `subject` y `body`, por ejemplo, `mailto:feedback@example.com?subject=Modpack%20Feedback`. `%20` representa un espacio.

Utiliza únicamente enlaces en los que confíes.

### Send HTTP Request

**Identifier:** `send_http_request`

Envía una solicitud web en segundo plano. Puede escribir la respuesta en el registro del juego o guardarla en una variable.

| Ajuste | Función |
|---|---|
| URL | La dirección HTTP o HTTPS. |
| Method | `GET`, `POST`, `PUT`, `DELETE`, `PATCH`, `HEAD` u `OPTIONS`. |
| Body | Los datos que se enviarán. No se envían con `GET` ni `HEAD`. |
| Content type | El `Content-Type` del cuerpo, por ejemplo, `application/json`. |
| Timeout | Segundos que se esperará a la conexión y a la respuesta. |
| Log response | Escribe la respuesta en el registro del juego. |
| Response variable | Guarda la respuesta en esta variable cuando llegue. |
| Single-line response | Elimina los saltos de línea de la respuesta antes de guardarla. |
| Authentication | Ninguna, Basic, Bearer o clave de API. |
| Headers | Encabezados adicionales de la solicitud. |

La acción siguiente no espera a que llegue la respuesta. Las respuestas de error también se registran y se guardan. No incluyas contraseñas ni tokens de acceso en la acción: cualquier persona con acceso al diseño puede leerlos.

### Send FM Data To Server

**Identifier:** `send_fm_data_to_server`

Envía [datos de FM](/fm-data) al servidor, que también debe tener FancyMenu.

**Value:** `data_identifier||data`

### Connect To Remote Server

**Identifier:** `connect_to_remote_server`

Se conecta a un servidor remoto o utiliza la conexión que ya esté abierta.

**Value:** la dirección del servidor, por ejemplo, `wss://example.com/ws`

Consulta [Comunicación con servidores remotos](/remote-server-communication#url-modes) para conocer las direcciones compatibles.

### Send Data To Remote Server

**Identifier:** `send_data_to_remote_server`

Envía texto a un servidor remoto y se conecta primero si es necesario.

**Value:** `server_address||data`

### Close Remote Server Connection

**Identifier:** `close_remote_server_connection`

Cierra una conexión con un servidor remoto.

**Value:** su ID de solicitud, normalmente `$$request_id` de [**On Remote Server Connected**](/listeners#on-remote-server-connected)

### Close All Remote Server Connections

**Identifier:** `close_all_remote_server_connections`

Cierra todas las conexiones con servidores remotos que haya abierto FancyMenu.

**Value:** ninguno

## Archivos

Las acciones de archivos solo funcionan dentro de la carpeta del juego (la carpeta de la instancia). Las rutas que empiezan por `.minecraft/` utilizan la carpeta `.minecraft` predeterminada, que puede ser distinta.

Para proteger los equipos de los jugadores:

- Las acciones de archivos solo crean archivos de datos, como configuraciones, imágenes, archivos de audio y de texto.
- En la carpeta `mods`, las acciones de archivos solo cambian el nombre de los archivos.
- Los archivos del launcher y de la propia instalación de Minecraft se pueden leer, pero no modificar.
- Algunas carpetas del launcher y del cargador de mods están restringidas.

Cuando FancyMenu bloquea una acción, muestra al jugador un aviso con lo que se ha bloqueado y el motivo.

### Create File in Game Directory

**Identifier:** `create_file_in_game_dir`

Crea un archivo vacío. También crea las carpetas que falten. Si el archivo ya existe, lo deja como está.

**Value:** la ruta del archivo, por ejemplo, `config/mymodpack/first_start.txt`

### Delete File/Folder in Game Directory

**Identifier:** `delete_file_in_game_dir`

Elimina un archivo o una carpeta con todo su contenido.

**Value:** la ruta, por ejemplo, `config/mymodpack/cache.txt`

Si termina en `*`, como `config/downloads/*`, elimina todos los archivos directamente dentro de esa carpeta, pero conserva la carpeta y las subcarpetas.

### Copy File/Folder in Game Directory

**Identifier:** `copy_file_in_game_dir`

Copia un archivo o una carpeta con todo su contenido.

**Value:** `source||destination`, por ejemplo, `config/presets/default.json||config/mymod/settings.json`

- Si la ruta de origen termina en `*`, como `config/presets/*||config/mymod/`, copia todos los archivos que haya directamente en esa carpeta, pero no las subcarpetas. En ese caso, el destino debe ser una carpeta y se crea si hace falta.
- No se sobrescribe nada: si el destino ya existe, la acción falla.

### Move File/Folder in Game Directory

**Identifier:** `move_file_in_game_dir`

Mueve un archivo o una carpeta con todo su contenido.

**Value:** `source||destination`

El `*` al final de la ruta de origen funciona igual que en [**Copy File/Folder in Game Directory**](#copy-filefolder-in-game-directory). No se sobrescribe nada.

### Rename File/Folder in Game Directory

**Identifier:** `rename_file_in_game_dir`

Cambia el nombre de un archivo o una carpeta. La acción falla si ya existe algo con el nombre nuevo.

**Value:** `path||new_name`, por ejemplo, `config/mymod/old_name.txt||new_name.txt`

Para desactivar un mod, añade `.disabled` al final del nombre del archivo:

```
mods/examplemod-1.0.jar||examplemod-1.0.jar.disabled
```

### Download File to Game Directory

**Identifier:** `download_file_to_game_dir`

Descarga un archivo en una carpeta, en segundo plano.

**Value:** `url||target_folder`, por ejemplo, `https://example.com/pack.zip||downloads`

- La segunda parte debe ser una carpeta, no el nombre de un archivo. FancyMenu obtiene el nombre de la descarga o del enlace.
- Si ya existe un archivo con el mismo nombre, se sobrescribe.
- [**On File Downloaded via Action**](/listeners#on-file-downloaded-via-action) se ejecuta cuando la descarga termina o falla. Si se realiza correctamente, `$$target_file_path` contiene la ruta del archivo guardado.

### Extract ZIP File In Game Directory

**Identifier:** `extract_zip_file_in_game_dir`

Extrae un archivo ZIP en una carpeta, en segundo plano.

**Value:** `zip_path||target_folder`, por ejemplo, `downloads/pack.zip||resourcepacks/MyPack`

Los archivos con el mismo nombre se reemplazan y no se crea ninguna carpeta adicional con el nombre del ZIP. [**On ZIP Extracted via Action**](/listeners#on-zip-extracted-via-action) se ejecuta cuando termina la extracción. Extrae únicamente archivos ZIP en los que confíes.

### Open File/Folder In Game Directory

**Identifier:** `open_file_folder_in_game_dir`

Abre una carpeta en el gestor de archivos o un archivo con el programa que el sistema tenga asociado.

**Value:** la ruta, por ejemplo, `screenshots`

Puede abrir carpetas y los siguientes tipos de archivo:

| Tipo | Extensiones |
|---|---|
| Imágenes | `png`, `apng`, `jpg`, `jpeg`, `jpe`, `jfif`, `gif`, `bmp`, `webp`, `tif`, `tiff`, `ico`, `avif`, `heic`, `heif`, `tga` |
| Audio | `mp3`, `ogg`, `oga`, `opus`, `wav`, `flac`, `m4a`, `aac`, `aif`, `aiff`, `mid`, `midi` |
| Vídeo | `mp4`, `m4v`, `webm`, `mkv`, `mov`, `avi`, `ogv`, `mpg`, `mpeg` |
| Texto y configuraciones | `txt`, `log`, `json`, `json5`, `jsonc`, `md`, `toml`, `yml`, `yaml`, `properties`, `cfg`, `conf`, `ini`, `mcmeta`, `lang`, `snbt`, `mcfunction`, `fsh`, `vsh`, `glsl` |

Durante los 10 segundos posteriores a la apertura, las acciones de archivos no pueden modificar, mover ni eliminar el archivo abierto ni las carpetas que lo contienen.

### Write File in Game Directory

**Identifier:** `write_file_in_game_dir`

Escribe texto en un archivo. El archivo y las carpetas que lo contengan se crean si hace falta.

**Value:** `path|||text|||append`, por ejemplo, `config/mymodpack/log.txt|||Me he conectado al servidor\n|||true`

`\n` inicia una nueva línea. Si `append` está establecido en `true`, el texto se añade al final del archivo; si está en `false`, reemplaza su contenido.

### Select File from System

**Identifier:** `select_file_to_game_dir`

Abre el selector de archivos del sistema y copia el archivo elegido en la carpeta del juego.

**Value:** `target_path|||filter_name|||extensions|||overwrite`, por ejemplo, `config/fancymenu/assets/background.png|||Imágenes|||png;jpg|||true`

- `target_path` es la ruta completa de la copia, incluido el nombre del archivo.
- Separa las extensiones con `;` o `,`. Si no indicas ninguna extensión, se puede seleccionar cualquier archivo.
- Si `overwrite` está establecido en `false`, la acción falla si el archivo ya existe.

[**On File Selected**](/listeners#on-file-selected) se ejecuta cuando se copia el archivo, se cancela el selector o se produce un error.

## El juego y FancyMenu

### Quit Minecraft

**Identifier:** `quitgame`

Cierra el juego.

**Value:** ninguno

### Set Minecraft Option

**Identifier:** `edit_minecraft_option`

Cambia una opción de Minecraft, como la distancia de renderizado o la escala de la interfaz.

**Value:** `option_name:value`, por ejemplo, `renderDistance:12`

Consulta [Opciones de Minecraft](/minecraft-options) para conocer los nombres de las opciones.

### Mimic Keybind

**Identifier:** `mimic_keybind`

Pulsa una tecla asignada de Minecraft, como saltar o agacharse, y puede mantenerla pulsada.

**Value:** `keybind|||hold|||duration_ms`, por ejemplo, `key.jump|||false|||1000`

| Parte | Descripción |
|---|---|
| `keybind` | El ID de la tecla asignada, como `key.jump` o `key.sneak`. |
| `hold` | `true` mantiene la tecla pulsada; `false` la pulsa una vez. |
| `duration_ms` | El tiempo que se mantiene pulsada, en milisegundos. Si se omite, se utiliza `1000`. |

### Manage Resource Pack

**Identifier:** `manage_resource_pack`

Activa o desactiva un paquete de recursos. Se configura en su ventana:

- **Target Resource Pack**: el nombre del paquete tal como aparece en la pantalla de paquetes de recursos. No se distingue entre mayúsculas y minúsculas.
- **Action Mode**: **Enable**, **Disable** o **Toggle**.
- **Reload Resources**: vuelve a cargar los paquetes de recursos justo después del cambio. Desactívalo para recargarlos más tarde, por ejemplo, con [**Reload Resource Packs**](#reload-resource-packs).

No se pueden desactivar los paquetes que el juego necesita.

### Reload Resource Packs

**Identifier:** `reload_resource_packs`

Vuelve a cargar los paquetes de recursos, como con `F3 + T`. Durante los cinco segundos posteriores a la recarga, la acción no hace nada, para evitar que se vuelva a cargar repetidamente.

**Value:** ninguno

### Reload FancyMenu

**Identifier:** `reloadmenu`

Vuelve a cargar los diseños, las [interfaces personalizadas](/custom-guis), los [panoramas](/panoramas), las [presentaciones](/slideshows), los ajustes y los archivos de FancyMenu. No vuelve a cargar los paquetes de recursos.

**Value:** ninguno

> [!WARNING]
> La recarga tarda un momento. Úsala en un botón, nunca en un [Ticker](/elements#ticker) ni en un [listener](/listeners) que se ejecute con frecuencia.

### Start Scheduler

**Identifier:** `start_scheduler`

Inicia un [programador](/schedulers).

**Value:** el identificador del programador

### Stop Scheduler

**Identifier:** `stop_scheduler`

Detiene un [programador](/schedulers).

**Value:** el identificador del programador

### Copy Text to Clipboard

**Identifier:** `copytoclipboard`

Copia texto en el portapapeles.

**Value:** el texto, por ejemplo, `play.example.net`

### Print to Game Log

**Identifier:** `print_to_log`

Escribe una línea en el registro del juego. Es útil para averiguar qué hace un script.

**Value:** el texto

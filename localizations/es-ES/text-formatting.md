---
title: Formato de texto
description: >-
  Cómo dar formato al texto con Markdown, códigos de formato de Minecraft y
  componentes de texto.
sourceBlobSha: 8503c1b1c5e6c16cd0f79430cedd830ec339dd24
---
# Formato de texto

FancyMenu te ofrece tres formas de dar formato al texto:

- **Markdown** para los [elementos de texto y de información emergente](/text-in-menus): títulos, listas, colores, imágenes, tablas y mucho más.
- **Códigos de formato de Minecraft**, como `&c`, para aplicar colores rápidamente. Funcionan en casi todos los campos de texto, incluido el texto Markdown.
- **Componentes de texto de Minecraft** para las etiquetas de botones y controles deslizantes.

> [!TIP]
> Esta página trata sobre *cómo escribir* texto con formato. Para aprender a añadir texto a tus menús, cambiar su aspecto o hacer que se desplace, consulta [Texto en los menús](/text-in-menus).

<img width="800" alt="Markdown en un elemento de texto" src="https://raw.githubusercontent.com/Keksuccino/docs_fancymenu/refs/heads/wiki-2026/assets/markdown_showcase.png?raw=true">

# Markdown

Markdown da formato al texto mediante algunos caracteres especiales. Por ejemplo, `**negrita**` se convierte en texto **en negrita**.

Markdown funciona en los [elementos de texto](/elements#text) y los [elementos de información emergente](/elements#tooltip). Los caracteres que escribes determinan *qué* es cada cosa (un título, una lista, una cita). El [aspecto](/text-in-menus#looks-and-styles) del elemento determina cómo se muestra, por ejemplo, sus colores y tamaños.

## Vista rápida

| Escribes | Obtienes |
|---|---|
| `**negrita**` o `__negrita__` | Texto en negrita |
| `*cursiva*` o `_cursiva_` | Texto en cursiva |
| `++subrayado++` | Texto subrayado |
| `~~tachado~~` | Texto tachado |
| `` `código` `` | Código en línea |
| `[Abrir sitio web](https://example.com)` | Un enlace en el que se puede hacer clic |
| `%#ff5555%texto rojo%#%` | Texto de color |
| `# Título` | Un título |
| `- Elemento` | Una lista con viñetas |
| `1. Elemento` | Una lista numerada |
| `> Texto` | Una cita |
| `> [!TIP]` | Un cuadro informativo |
| `---` | Una línea separadora |

## Estilos de texto

| Estilo | Cómo escribirlo |
|---|---|
| **Negrita** | `**texto**` o `__texto__` |
| **Cursiva** | `*texto*` o `_texto_` |
| **Subrayado** | `++texto++` |
| **Tachado** | `~~texto~~` (también funciona con un solo `~` a cada lado) |

Puedes combinar estilos, por ejemplo, `***negrita y cursiva***`.

Los guiones bajos sueltos dentro de las palabras se mantienen tal cual, así que `mi_diseño_molón` no se convierte en cursiva. Nombres como `C++` también se mantienen tal cual.

> [!TIP]
> En el editor de texto, selecciona una parte del texto y pulsa `Ctrl + B`, `Ctrl + I` o `Ctrl + U` (`Cmd` en macOS) para ponerla en negrita, cursiva o subrayado. Consulta [Atajos de formato](/text-in-menus#formatting-shortcuts).

## Color del texto (HEX)

Pon `%<color HEX>%` antes del texto y `%#%` después:

```
%#77fc03%¡Este texto es verde!%#%
```

El color HEX debe empezar por `#`. También puedes usar nombres de colores:

```
%#red%¡Este texto es rojo!%#%
```

Nombres compatibles: `black`, `silver`, `gray`, `grey`, `white`, `maroon`, `red`, `purple`, `fuchsia`, `magenta`, `green`, `lime`, `olive`, `yellow`, `navy`, `blue`, `teal`, `aqua`, `cyan` y `transparent`.

## Fuentes

Para mostrar el texto con otra fuente, pon `%!!<nombre de la fuente>%` antes y `%!!%` después. La fuente puede ser de Minecraft o de un paquete de recursos.

```
%!!uniform%Este texto usa la fuente uniform%!!%
```

## Alineación del texto

De forma predeterminada, el texto se alinea a la izquierda. Para centrar líneas o alinearlas a la derecha, pon el código de alineación en una línea aparte, antes y después del texto:

- `^^^` centra las líneas.
- `|||` las alinea a la derecha.

```
Esta línea está alineada a la izquierda.

^^^
Esta línea está centrada.
Esta también.
^^^

|||
Esta línea está alineada a la derecha.
|||
```

> [!TIP]
> En el editor de texto, `Ctrl + L`, `Ctrl + E` y `Ctrl + R` (`Cmd` en macOS) alinean las líneas seleccionadas a la izquierda, al centro o a la derecha.

## Títulos

Empieza una línea con `# ` (el más grande), `## ` (grande) o `### ` (pequeño):

```
# ¡Te damos la bienvenida!
## Novedades
### Título pequeño
```

## Listas

<img width="460" alt="Listas de Markdown" src="https://raw.githubusercontent.com/Keksuccino/docs_fancymenu/refs/heads/wiki-2026/assets/markdown_lists.png?raw=true">

### Listas con viñetas

Empieza una línea con `- `. Añade dos espacios delante por cada nivel de anidación:

```
- Primer elemento
- Segundo elemento
  - Elemento anidado
    - Aún más anidado
```

### Listas numeradas

Empieza una línea con un número y un punto o un paréntesis:

```
1. Abre la barra de menú
2. Haz clic en Personalización
3) Esto también funciona
```

### Marcadores de notas de la versión

Las líneas también pueden empezar con `+`, `-`, `~` o `*`. Cada uno tiene su propio marcador, ideal para notas de la versión y registros de cambios:

```
+ Se ha añadido un menú principal nuevo
- Se ha eliminado el logotipo antiguo
~ Se han cambiado los colores de los botones
* Se ha corregido un cierre inesperado al iniciar
```

| Marcador | Significado |
|---|---|
| `+` | Se ha añadido algo |
| `-` | Se ha eliminado algo |
| `~` | Se ha cambiado algo |
| `*` | Algo que merece destacarse |

Un elemento con `-` solo recibe el marcador de «eliminado» si su lista también contiene un elemento con `+`. De lo contrario, es un elemento normal de una lista con viñetas. Puedes cambiarlo en **Markdown -> Lists -> Extra Markers (+ - ~ \*) -> - Marker Used**.

> [!NOTE]
> Los elementos de texto y de información emergente nuevos tienen activadas las listas numeradas, los marcadores de notas de la versión y los [cuadros informativos](#callouts). En los elementos de diseños antiguos están desactivados para que el texto no cambie de repente. Actívalos en el menú **Markdown** del elemento: **Lists -> Numbered Lists**, **Lists -> Extra Markers (+ - ~ \*)** y **Callouts**.

## Citas

Empieza una línea con `> ` para crear una cita. La cita continúa hasta la siguiente línea vacía:

```
> Esto es una cita.
Esta línea también forma parte de la cita.

Esta línea vuelve a ser texto normal.
```

Las líneas dentro de una cita también pueden empezar con `>`. Si una línea solo contiene `>`, se añade una línea vacía a la cita:

```
> Primer párrafo de la cita.
>
> Segundo párrafo de la cita.
```

## Cuadros informativos

Los cuadros informativos son recuadros de colores con un icono y una etiqueta, ideales para consejos y advertencias. Escribe una cita cuya primera línea indique el tipo de cuadro:

```
> [!WARNING]
> ¡No olvides guardar el diseño!
```

<img width="640" alt="Cuadros informativos de Markdown" src="https://raw.githubusercontent.com/Keksuccino/docs_fancymenu/refs/heads/wiki-2026/assets/markdown_callouts.png?raw=true">

Hay cinco tipos: `[!NOTE]`, `[!TIP]`, `[!IMPORTANT]`, `[!WARNING]` y `[!CAUTION]`.

## Hipervínculos

Pon el texto entre `[ ]` y añade el enlace detrás, entre `( )`:

```
[Visita nuestro sitio web](https://example.com)
```

Los enlaces abren sitios web (`https://` o `http://`) y redactan nuevos correos electrónicos (`mailto:`), igual que la acción [**Abrir URL en el navegador**](/action-scripts#open-url-in-browser).

Los enlaces pueden contener paréntesis, como `https://en.wikipedia.org/wiki/Minecraft_(video_game)`. Para mostrar corchetes en el texto del enlace, pon `\` delante: `[Haz clic \[aquí\]](https://example.com)`.

## Eventos de clic y de pasar el cursor

El texto también puede activar [listeners](/listeners) en lugar de abrir un sitio web. Usa el prefijo `click:` o `hover:` seguido de un ID que elijas:

```
[texto en el que se puede hacer clic](click:unique_text_click_event_id)
[texto que responde al pasar el cursor](hover:unique_text_hover_event_id)
```

Puedes reaccionar a estos eventos con los listeners [**On Markdown Text Clicked**](/listeners#on-markdown-text-clicked) y [**On Markdown Text Hovered**](/listeners#on-markdown-text-hovered). Ambos proporcionan el ID como `$$text_event_id`.

## Imágenes

Pon una imagen en una línea aparte con `![](` + la fuente de la imagen + `)`:

```
![](https://example.com/image.png)
```

La fuente puede ser una URL web, un archivo local como `/config/fancymenu/assets/image.png` o una imagen de un paquete de recursos. Consulta [Recursos](/resources) para ver todos los tipos de fuentes.

El texto entre corchetes se convierte en el pie de foto:

```
![Mi captura de pantalla]( /config/fancymenu/assets/screenshot.png)
```

Los pies de foto aparecen debajo de la imagen si está activada la opción **Markdown -> Images -> Caption** del elemento.

Para que se pueda hacer clic en una imagen, ponla dentro de un enlace:

```
[![](https://example.com/image.png)](https://example.com)
```

## Tablas

Separa las celdas con `|`. La primera fila es el encabezado y la segunda lleva `---` para cada columna:

```
| Elemento | Precio |
|:---|---:|
| Espada de diamante | 10 |
| Manzana dorada | 5 |
```

Los dos puntos de la segunda fila alinean la columna: `:---` a la izquierda, `:---:` al centro y `---:` a la derecha. Para mostrar un `|` dentro de una celda, escribe `\|`.

<img width="640" alt="Tabla y código Markdown" src="https://raw.githubusercontent.com/Keksuccino/docs_fancymenu/refs/heads/wiki-2026/assets/markdown_table_code.png?raw=true">

## Separadores

Una línea que solo contenga `---` dibuja un separador a lo ancho del texto.

## Código

El código muestra el texto tal cual, sin aplicarle formato.

- **Código en línea:** encierra una parte de la línea entre `` ` ``, por ejemplo, `` `/spawn` ``.
- **Bloques de código:** pon una línea con `` ``` `` antes y después del texto. Los bloques de código no ajustan las líneas.

````
```
/give @p minecraft:diamond 64
```
````

Puedes escribir el nombre de un lenguaje después del primer `` ``` ``, por ejemplo, `` ```json ``. FancyMenu lo acepta, pero no cambia el aspecto del código.

Los [marcadores de posición](/placeholders) también se sustituyen dentro del código.

## Texto sin formato

El texto sin formato muestra los caracteres de formato tal cual, pero sin el aspecto de código. Encierra una parte de una línea entre `;;`:

```
Aquí se muestran ;;**los asteriscos**;; en lugar del texto en negrita.
```

Para hacerlo con líneas enteras, pon `;;;` en una línea aparte antes y después:

```
;;;
**Sin negrita**, _sin cursiva_.
;;;
```

## Escapar caracteres

Para mostrar un carácter de formato como texto normal, pon `\` delante. Por ejemplo, `\*sin cursiva\*` muestra `*sin cursiva*`.

Esto funciona con `\` `` ` `` `*` `_` `{` `}` `[` `]` `(` `)` `#` `+` `-` `.` `!` `|` `>` `~` y `^`.

# Formato de texto de Minecraft

Los códigos de formato de Minecraft funcionan en la mayoría de los campos de texto de FancyMenu. Usa `&` en lugar de `§`, el símbolo de Minecraft. Por ejemplo, `&cAdvertencia` muestra el texto en rojo y `&l` lo pone en negrita. `&r` restablece el formato.

Consulta la [Minecraft Wiki](https://minecraft.wiki/w/Formatting_codes) para ver todos los códigos.

Los códigos de formato también funcionan en el texto Markdown, excepto dentro del código y del texto sin formato. Para estilos como la negrita y la cursiva, Markdown suele ser más fácil de leer, pero los códigos son prácticos para aplicar colores rápidamente.

# Componentes de texto de Minecraft (sistema de componentes sin procesar)

Los componentes de texto de Minecraft son texto con formato escrito en JSON. Funcionan con texto de **una sola línea**, como las **etiquetas de botones y controles deslizantes**, pero no en los elementos de texto.

Para usar uno, establece el componente como única etiqueta:

```
{"text":"Texto de la etiqueta del botón","font":"uniform"}
```

Esto muestra `Texto de la etiqueta del botón` con la fuente `uniform`. Puedes usar [marcadores de posición](/placeholders) en el valor de `text`.

Para obtener más información, consulta las páginas de Minecraft Wiki sobre el [formato de componentes de texto](https://minecraft.wiki/w/Raw_JSON_text_format) y las [fuentes](https://minecraft.wiki/w/Resource_pack#Fonts).

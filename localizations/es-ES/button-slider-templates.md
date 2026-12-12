---
title: Plantillas de botones y controles deslizantes
description: >-
  Aplica a todos los botones o controles deslizantes de una pantalla las
  texturas, los sonidos y el estilo de etiqueta de un botón de plantilla.
sourceBlobSha: dcecf1f4b8ed8fd276d04cbd060f308c22ea655e
---

# Plantillas de botones y controles deslizantes

Una plantilla es un [elemento Botón](/elements#button) que transmite su aspecto a todos los demás botones o controles deslizantes de la pantalla, tanto a los que vienen de serie como a los que añadas. Cambia la plantilla y todos cambiarán con ella.

> [!TIP]
> Para que todos los menús del juego tengan el mismo aspecto, usa [Personalizaciones globales](/global-customizations). Las plantillas son para una sola pantalla o para todas las pantallas que cargue una [disposición universal](/universal-layouts).

# Crear una plantilla

1. Añade un elemento Botón a la disposición.
2. Haz clic derecho en él, abre **Ajustes de plantilla** y activa **Modo de plantilla**.
3. En **Compartir ajustes con**, selecciona **Botones** o **Controles deslizantes**.
4. Configura las texturas, los sonidos y los ajustes de etiqueta que quieras para la plantilla, como harías con cualquier otro botón. Si seleccionas **Controles deslizantes**, los ajustes de textura serán los de los controles deslizantes.

La plantilla no se muestra fuera del editor, así que colócala donde no moleste. En el editor, una plantilla para controles deslizantes tiene el aspecto de uno de ellos.

# Qué comparten las plantillas

## Siempre

- Sus texturas de botón (o de control deslizante), con los ajustes de [división en nueve partes](/nine-slicing-and-tiling).
- Sus sonidos al pasar el cursor por encima, al quitarlo y al hacer clic.

Mientras una plantilla esté activa, los botones usarán sus texturas y sonidos en lugar de los suyos. Si la plantilla no tiene texturas, los botones tampoco usarán las suyas.

## Al activar la opción

Activa estas opciones en **Ajustes de plantilla** de la plantilla:

| Ajuste | Qué obtienen los botones de la plantilla |
|---|---|
| **Compartir etiqueta en modo de plantilla** | Su **Etiqueta** y **Etiqueta al pasar el cursor**, así como todo su estilo de etiqueta: **Alineación de la etiqueta**, **Escala de la etiqueta**, **Color base de la etiqueta**, **Color de la etiqueta al pasar el cursor**, **Sombra de la etiqueta** y **Subrayar la etiqueta al pasar el cursor**. |
| **Compartir posición X en modo de plantilla** y **Compartir posición Y en modo de plantilla** | Su posición. Los botones de serie solo se mueven si su **Punto de anclaje** es distinto de **De serie (original)**. |
| **Compartir opacidad en modo de plantilla** | Su opacidad. |
| **Compartir visibilidad en modo de plantilla** | Su visibilidad. Los botones se muestran y se ocultan junto con la plantilla, y sus propios ajustes de visibilidad, como **Requisitos de carga**, no se tienen en cuenta. El texto de copyright de la pantalla de título siempre permanece visible. |

## Alineación de la etiqueta para todos los botones

Al activar **Compartir etiqueta en modo de plantilla**, todos los botones también adoptan el texto de la plantilla. Por eso, esta opción está pensada para pantallas en las que todos los botones deben mostrar el mismo texto.

Para alinear solo las etiquetas y conservar sus textos:

- En una pantalla, selecciona los botones con `Ctrl` + clic (consulta [Seleccionar](/layout-editor#selecting)), haz clic derecho en uno de ellos y configura **Alineación de la etiqueta** una sola vez para todos.
- Para todos los menús, usa **Alineación de la etiqueta** en [Personalizaciones globales](/global-customizations#labels).

# Información útil

- Solo los elementos Botón pueden ser plantillas, pero funcionan con botones y controles deslizantes, tanto de serie como personalizados.
- Una pantalla puede tener a la vez una plantilla para botones y otra para controles deslizantes. Si hay más de una plantilla del mismo tipo, solo funcionará una.
- Una plantilla solo funciona mientras está visible. Puedes activarla y desactivarla mediante [requisitos](/element-visibility).
- Una plantilla con **Compartir visibilidad en modo de plantilla** sigue funcionando aunque esté oculta, por lo que los botones se ocultan con ella. Si añades requisitos a una plantilla de este tipo, puedes ocultar todos los botones de la pantalla a la vez.

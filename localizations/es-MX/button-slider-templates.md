---
title: Plantillas de botones y controles deslizantes
description: >-
  Aplica a todos los botones o controles deslizantes de una pantalla las
  texturas, los sonidos y el estilo de etiqueta de un botón de plantilla.
sourceBlobSha: dcecf1f4b8ed8fd276d04cbd060f308c22ea655e
---

# Plantillas de botones y controles deslizantes

Una plantilla es un [elemento de botón](/elements#button) que aplica su apariencia a los demás botones o controles deslizantes de la pantalla, tanto los originales del juego como los personalizados. Cambia la plantilla y todos cambiarán con ella.

> [!TIP]
> Para usar la misma apariencia en todos los menús del juego, usa las [personalizaciones globales](/global-customizations). Las plantillas se aplican a una sola pantalla o a todas las pantallas que carga un [diseño universal](/universal-layouts).

# Crear una plantilla

1. Agrega un elemento de botón al diseño.
2. Haz clic derecho en él, abre **Configuración de plantilla** y activa **Modo de plantilla**.
3. En **Compartir configuración con**, selecciona **Botones** o **Controles deslizantes**.
4. Configura las texturas, los sonidos y las opciones de etiqueta que quieras para la plantilla, como harías con cualquier otro botón. Si seleccionas **Controles deslizantes**, la configuración de texturas corresponderá a las de los controles deslizantes.

La plantilla no aparece fuera del editor, así que colócala donde no estorbe. En el editor, una plantilla para controles deslizantes tiene la apariencia de uno de ellos.

# Qué comparten las plantillas

## Siempre

- Las texturas del botón (o las texturas del control deslizante) y su configuración de [división en nueve partes](/nine-slicing-and-tiling).
- Los sonidos al pasar el cursor, al quitarlo y al hacer clic.

Mientras una plantilla esté activa, los botones usan sus texturas y sonidos en lugar de los propios. Si la plantilla no tiene texturas, los botones tampoco usan las suyas.

## Al activar las opciones

Activa estas opciones en **Configuración de plantilla** de la plantilla:

| Opción | Qué obtienen los botones de la plantilla |
|---|---|
| **Compartir etiqueta en modo de plantilla** | Su **Etiqueta** y **Etiqueta al pasar el cursor**, además de todo su estilo de etiqueta: **Alineación de etiqueta**, **Escala de etiqueta**, **Color base de etiqueta**, **Color de etiqueta al pasar el cursor**, **Sombra de etiqueta** y **Subrayar etiqueta al pasar el cursor**. |
| **Compartir posición X en modo de plantilla** y **Compartir posición Y en modo de plantilla** | Su posición. Los botones originales del juego solo se mueven cuando su **Punto de anclaje** no es **Original (del juego)**. |
| **Compartir opacidad en modo de plantilla** | Su opacidad. |
| **Compartir visibilidad en modo de plantilla** | Su visibilidad. Los botones se muestran y se ocultan junto con la plantilla, y se ignoran sus propias opciones de visibilidad, como **Requisitos de carga**. El texto de derechos de autor en la pantalla de título siempre permanece visible. |

## Alineación de etiquetas para todos los botones

Al activar **Compartir etiqueta en modo de plantilla**, todos los botones también reciben el texto de la plantilla, por lo que esta opción está pensada para pantallas donde todos los botones deben mostrar lo mismo.

Para alinear solo las etiquetas y conservar su texto:

- En una sola pantalla, selecciona los botones con `Ctrl` + clic (consulta [Selección](/layout-editor#selecting)), haz clic derecho en uno y configura **Alineación de etiqueta** para todos a la vez.
- Para todos los menús, usa **Alineación de etiqueta** en las [personalizaciones globales](/global-customizations#labels).

# Información útil

- Solo los elementos de botón pueden ser plantillas, pero estas funcionan con botones y controles deslizantes originales del juego y personalizados.
- Una pantalla puede tener al mismo tiempo una plantilla para botones y otra para controles deslizantes. Si hay más de una plantilla del mismo tipo, solo una funcionará.
- Una plantilla solo funciona mientras está visible. Puedes agregarle [requisitos](/element-visibility) para activarla y desactivarla.
- Una plantilla con **Compartir visibilidad en modo de plantilla** sigue funcionando cuando está oculta, así que los botones se ocultan con ella. Si agregas requisitos a esa plantilla, puedes ocultar todos los botones de la pantalla a la vez.

# Web nueva: visión y estructura

Propuesta de web nueva para el Camping Selva de Oza. Aún no es la web oficial: son maquetas para enseñar al dueño.

## Archivos

| Archivo | Qué es |
| --- | --- |
| [maqueta-v4.html](maqueta-v4.html) | Maqueta v4 (propuesta): misma paleta, tipografía y páginas que la v2, con la portada depurada según las [webs de referencia](../docs/referentes.md). |
| [maqueta-v2.html](maqueta-v2.html) | Maqueta de varias páginas (navegación por `#hash`, solo español) con 25 recuadros de fotos pendientes. Es la versión de trabajo actual. |
| [prototipo.html](prototipo.html) | Primer prototipo de una sola página, en español, inglés y francés, con portada que cambia según la temporada. |

Los dos son un único HTML autocontenido, con las fotos incrustadas, así que se abren con doble clic sin servidor. Para editarlos, cambia el HTML directamente.

## Posicionamiento

La web vende lo que no tiene ningún otro camping del Pirineo: dormir dentro del bosque de un parque natural, a 1.150 m, sin cobertura. La falta de red no se esconde; es el argumento de desconexión.

Vectores diferenciales propuestos (pendientes de confirmar):

- Dormir dentro del bosque de la Selva de Oza, en el Parque Natural de los Valles Occidentales.
- 5.000 años de historia: Corona de los Muertos, dólmenes, calzada romana del Palo y Camino de Santiago.
- Campo base de alta montaña: Acher, Acherito, Aguas Tuertas, GR 11.
- Fauna: oso, quebrantahuesos, urogallo.
- Cultura del valle de Hecho (cheso).

Criterio de Alberto: visión global y equilibrada, sin sobrecargar la web con cada hallazgo.

## Cambios de la maqueta v4 (propuesta)

- Portada a pantalla completa con una sola frase de lugar ("Tu campo base en la Selva de Oza") y una barra de fechas que lleva al formulario de solicitud ya relleno.
- Botón "Reservar" fijo en la cabecera (en móvil, en la barra inferior).
- Alojamientos en tres tarjetas grandes con foto y precio "desde".
- "Por qué venir" se reduce a una frase y una foto aérea; "Cada estación, otra Oza" con el mismo encuadre en cada temporada, que enlaza a "Qué hacer" filtrado.
- "Antes de venir" pasa a una franja discreta.
- Los recuadros de la Corona de los Muertos y del ibón de Acherito se mueven a "Qué hacer". El resto de páginas no cambia.

## Estructura de páginas (maqueta v2)

| Página | Contenido |
| --- | --- |
| Inicio | "Un camping dentro del bosque", tres maneras de quedarse (acampada, tienda montada, habitación con desayuno), por qué venir (bosque y silencio, alta montaña, 5.000 años de historia, un valle con alma), tres cosas antes de venir (sin cobertura, etc.). |
| Alojamiento | Acampada en pradera y bosque, tiendas de alquiler ya montadas, habitaciones con desayuno. |
| Tarifas y reservas | Tarifas en HTML (no PDF), formulario de solicitud de habitación, condiciones claras. |
| Restaurante | Bar, terraza y restaurante en una sola página. |
| Qué hacer | Rutas en familia, alta montaña, naturaleza y fauna, historia, el valle de Hecho, nieve. |
| Antes de venir | Guía práctica: cobertura, electricidad, mascotas, normas. |
| Cómo llegar | Acceso por carretera (las caravanas llegan; carretera estrecha con semáforo). |
| El camping | Historia y personas del camping. |
| Fotos pendientes | Lista de las fotos que hay que hacer para rellenar los recuadros. |

## Principios

- Móvil primero, reserva siempre a un toque.
- Portada que cambia según la temporada (abierto, cerrado, nieve).
- Español, inglés y francés (el francés es clave por Francia y el GR 11).
- Fotos actuales del camping mientras no haya sesión profesional; la sesión es una mejora, no una urgencia.
- Tokens de diseño: ver [docs/tokens-diseno.md](../docs/tokens-diseno.md).

## Alojamiento previsto

Hasta que el dueño apruebe: este repositorio y GitHub Pages. Después, la web definitiva podría servirse con Cloudflare Pages u otro hosting estático.

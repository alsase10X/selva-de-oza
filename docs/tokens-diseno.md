# Tokens de diseño (propuesta)

> **Estado: propuesta, no aprobada.** Aplicada en la [maqueta v3](../web/maqueta-v3.html). La maqueta v2 conserva la paleta anterior (verde bosque `#183a2b`, naranja atardecer `#e5702a`, tipografía Archivo) para comparar. La [hoja de tokens](../web/tokens-diseno.html) muestra las dos lado a lado.

Paleta inspirada en el propio lugar: el abeto de la Selva, la caliza de las peñas y el rojo de las fachadas y la Corona de los Muertos.

## Colores

| Token | Hex | Uso |
| --- | --- | --- |
| `--abeto` | `#1e3a2c` | Color principal: cabecera, pie, titulares. |
| `--caliza` | `#f3f1ec` | Fondo general. |
| `--rojo-oza` | `#8e2424` | Acento: botones de reservar, avisos. |
| `--musgo` | `#5c7230` | Secundario: etiquetas, rutas, naturaleza. |
| `--pizarra` | `#4b5560` | Texto secundario, bordes. |
| `--madera` | `#c8a46e` | Detalles cálidos: iconos, separadores, restaurante. |

## Contraste (WCAG)

| Combinación | Ratio |
| --- | --- |
| Blanco sobre abeto | 12,4:1 |
| Abeto sobre caliza | 11,0:1 |
| Blanco sobre rojo Oza (botones) | 8,6:1 |
| Pizarra sobre caliza | 6,7:1 |
| Madera sobre abeto | 5,3:1 |
| Musgo sobre caliza | 4,8:1 |

En la paleta anterior, los botones naranjas daban 5,0:1 y el naranja de los recuadros 3,1:1 sobre el fondo, por debajo del mínimo para texto.

```css
:root {
  --abeto: #1e3a2c;
  --caliza: #f3f1ec;
  --rojo-oza: #8e2424;
  --musgo: #5c7230;
  --pizarra: #4b5560;
  --madera: #c8a46e;
}
```

## Tipografía

| Uso | Fuente |
| --- | --- |
| Titulares | Bitter (serif robusta, de cartel de montaña) |
| Texto | Source Sans 3 |

Las dos son libres en Google Fonts.

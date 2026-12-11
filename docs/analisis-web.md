# Análisis de la web del Camping Selva de Oza

11 de diciembre de 2026

Web analizada: https://camping-selvadeoza.com/ (WordPress). Revisión de solo lectura de la portada, Tarifas, Habitaciones, Instalaciones, Contacto y robots.txt. No se ha enviado ningún formulario ni contactado con nadie.

## Resumen

La web cumple lo mínimo: explica bien qué es el camping (1.150 m, Parque Natural de los Valles Occidentales, sin cobertura ni wifi) y tiene contenido útil y honesto. Pero es una web informativa de 2017 que no vende: no hay reservas online, los precios están en PDF escondidos tras imágenes, solo está en español, no tiene meta descripción y aparece por detrás de directorios (Booking, park4night, campercontact, salir.com) cuando se busca el camping. La prioridad es convertir la web en una herramienta de reserva clara y móvil.

## Puntos fuertes

- Ubicación espectacular y bien contada: altitud, parque natural, desconexión total como valor.
- Información práctica muy honesta: sin cobertura, wifi no garantizado, potencia de 1.200 W por parcela, sin luz de noche, normativa de mascotas y reglamento interno publicados.
- Webcams y tiempo en directo, muy útiles en montaña.
- Oferta variada: parcelas, alquiler de tiendas, 7 habitaciones con baño (una adaptada), bar terraza y restaurante.
- Contenido de entorno (visitas guiadas, pueblos del valle, BTT, Senda de Camille) que ayuda al SEO local.
- Dominio propio con HTTPS, robots.txt correcto y sitemap de WordPress activo.

## Puntos débiles

### Reservas y conversión

- No hay motor de reservas ni formulario. Solo teléfono y email de Gmail, y la propia web avisa de que el teléfono satelital falla a menudo.
- Las parcelas no admiten reserva; las habitaciones de 2027 se abren el 1 de marzo, pero sin sistema para hacerlo.
- Condiciones de reserva poco claras: depósito de un tercio sin indicar cómo se paga; la frase de cancelación "durante los 14 días antes" es ambigua.
- Teléfono y email en texto plano, no son enlaces que se puedan tocar en el móvil. Sin WhatsApp.

### Contenido

- Tarifas solo en imágenes que abren PDF de 2026: no se leen bien en móvil, Google no las indexa y los lectores de pantalla no las entienden.
- La portada mezcla el aviso de "cerrado por fin de temporada", el texto de reapertura de 2017 y entradas de blog de 2017. Da sensación de web abandonada.
- No se indican fechas de apertura de la temporada de forma clara.
- Pocas fotos y pequeñas (miniaturas de unos 300 x 200 en Instalaciones); casi ninguna de parcelas, bosque o restaurante.
- Faltas de ortografía repetidas: telefonica, sentiras, habias, electricas, vehiculos; "Menu" y "Menú" mezclados.
- Enlaces duplicados (Tarifas, logo BTT, vídeo de YouTube dos veces con URLs distintas). El vídeo es solo un enlace, no está incrustado.
- Webcams enlazadas por http, no https.

### Diseño y móvil

- Revisado con capturas en escritorio (1366 px) y móvil (390 px) de portada, Tarifas y Habitaciones. Las capturas están en [capturas/](capturas/).
- Escritorio: la cabecera con la foto del pico al atardecer funciona bien y el menú se lee claro. El aviso rojo "CERRADO POR FIN DE TEMPORADA" domina la portada y la tipografía mezcla tres estilos (menú manuscrito, títulos condensados, texto Ubuntu).
- Móvil, menú duplicado: aparecen dos iconos de hamburguesa, uno arriba a la izquierda y otro junto al logo. Confunde y gasta espacio.
- Móvil, logo: es una imagen gris con borde que ocupa media pantalla y se ve pixelada. Con la foto de cabecera, el contenido no empieza hasta la mitad de la pantalla.
- Móvil, banner de cookies: tapa cerca de un 20 % de la pantalla en todas las páginas hasta que se acepta.
- Móvil, tarifas: las tablas son imágenes reducidas al ancho del móvil; la de habitaciones tiene letra diminuta que obliga a hacer zoom.
- Móvil, habitaciones: 8 miniaturas de 150 px que se muestran a unos 60 px de ancho. No se aprecia cómo son las habitaciones.
- Móvil, portada: unos 5.600 px de alto con huecos grandes vacíos. Parte de esos huecos son webcams y vídeo de YouTube, que mi navegador de prueba no podía cargar, así que en un móvil real pueden verse llenos.
- Bar Terraza y Restaurante siguen como apartados separados que se solapan.

### SEO básico

- Sin meta descripción en la portada.
- Título de portada sobrecargado con razón social, dirección, teléfono y email.
- Varios H1 en la portada ("Cerrado por fin de temporada" y el agradecimiento), ninguno con palabras clave como "camping valle de Hecho" o "Pirineo".
- Solo español: sin inglés ni francés, a pesar de la cercanía con Francia y del público europeo de autocaravanas.
- Sin enlaces a redes sociales ni a reseñas.
- En la búsqueda de "Camping Selva de Oza" salen primero directorios de terceros.

### Legal

- Aviso de cookies del tipo "al continuar acepta" sin opción de rechazar, que no cumple el criterio actual de la AEPD.
- No hay política de cookies separada; solo "Aviso legal y política de privacidad".

### Velocidad

- Medición con un navegador Chrome sin cabeza desde un servidor en la nube (no es PageSpeed oficial): la portada responde en 0,25 a 0,45 s y termina de cargar en 1,0 a 1,2 s. Es una velocidad aceptable.
- Peso: portada de unos 1,15 MB y 35 peticiones en escritorio; 0,6 MB en móvil. 18 scripts y 6 hojas de estilo por página, mucho para una web tan sencilla.
- La imagen de la webcam (cam.jpg) se descarga a 2.560 px de ancho para mostrarse a 365 px, en todas las páginas.
- Técnico SEO: sin meta descripción en ninguna página revisada, sin imagen para compartir en redes (og:image), sin datos estructurados y sin hreflang. Idioma declarado: es.

## Mejoras priorizadas

### Prioridad alta (impacto alto, esfuerzo bajo o medio)

1. Portada actual: quitar el texto de 2017 y los avisos viejos. Poner fechas de temporada 2027, estado (abierto o cerrado) y un botón visible de "Reservar habitación".
2. Tarifas en HTML: una tabla sencilla por temporada (alta 15/6 a 15/9, baja resto) para parcela, persona, vehículo, tienda de alquiler y habitación. Mantener el PDF como descarga.
3. Contacto que funcione en móvil: enlaces tel: y mailto:, y un formulario de solicitud de reserva con fechas, personas y tipo de alojamiento, con casilla de privacidad.
4. Condiciones de reserva claras: cómo se paga el depósito, plazo de cancelación redactado sin ambigüedad ("con menos de 14 días de antelación").
5. SEO rápido: meta descripción y título de portada ("Camping Selva de Oza | Camping y habitaciones en el Valle de Hecho, Pirineo"), un solo H1, corregir faltas.
6. Banner de cookies con aceptar y rechazar.

### Prioridad media

7. Motor de reservas para habitaciones (y tiendas de alquiler) integrado en WordPress, o al menos un calendario de disponibilidad. Con 7 habitaciones basta un plugin sencillo.
8. Versión en inglés y francés de las páginas clave: portada, alojamiento, tarifas, cómo llegar, normativa.
9. Galería de fotos grande y actual: parcelas, bosque, habitaciones, restaurante, entorno en cada estación. Incrustar el vídeo de YouTube.
10. Email con dominio propio (por ejemplo reservas@camping-selvadeoza.com) en lugar de Gmail.
11. Perfil de Google Business actualizado, con enlace a la web y respuesta a reseñas; enlaces a redes y a reseñas en el pie.

### Prioridad baja

12. Simplificar el menú: unir Bar Terraza y Restaurante; quitar de la barra lateral lo que no hace falta en cada página.
13. Página de preguntas frecuentes (cobertura, electricidad, mascotas, autocaravanas, pan y tienda, acceso en invierno).
14. Datos estructurados (Campground / LodgingBusiness) con dirección, teléfono, temporada y precios.
15. Optimizar imágenes (WebP, tamaños adecuados) y medir con PageSpeed; cambiar enlaces http de las webcams a https si el proveedor lo permite.

## Pendiente de confirmar

- Medición oficial con pagespeed.web.dev, que da las métricas Core Web Vitals que usa Google.

Mejoras móviles añadidas a la prioridad alta tras la revisión visual: dejar un solo menú, cambiar el logo por una versión nítida y más pequeña, y un banner de cookies compacto con aceptar y rechazar.

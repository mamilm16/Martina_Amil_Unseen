# Ficha de los loops · Web final — UNSEEN · One Archive. Two Readings.
**Fecha:** 15/12/2026 · **Estado:** versión final validada por la usuaria · **Archivo:** `index.html`

Esta ficha describe cada loop (sección) tal como queda en la web entregada.
Todo el texto de la web está en inglés; las 15 imágenes van dentro de `index.html`.

> **Nota de color:** la web usa `#C55336` como acento; los archivos del proyecto
> definen `#BE4E31`. Pendiente de decidir (ver CONTEXT.md).

---

## Loop 01 · Portada
**QUIERO:** una entrada editorial que presente el archivo y su doble lectura.
- Fondo terracota con texto `#F1EEE7`.
- «A PERSONAL VISUAL ARCHIVE» / «ONE ARCHIVE» (Manrope) / «two readings.» (Instrument Serif cursiva).
- Abajo: «WHO DOES PINTEREST THINK I AM?» y el botón «LOOK BEYOND ›».
- **Interacción:** al cargar, las tres líneas del título suben una a una. El botón lleva a The Archive con un fundido.

**CRITERIOS EXTRA:**
- No hay frase de entrada previa (se eliminó «Most of it was never meant to be seen. Come in anyway.»).
- No hay transición añadida antes del título.

**LO SABRÉ PORQUE:** al abrir `index.html`, lo primero que veo es el título apareciendo línea a línea.

---

## Loop 02 · The Archive
**QUIERO:** mostrar los datos de la selección y el color de cada pin.
- Cabecera: «UNSEEN» + navegación (THE ARCHIVE · TWO READINGS · ABOUT).
- «// DATA»: 15 PINS · 04 BOARDS · 02 READINGS. Las cifras giran como un contador al entrar.
- «// COLOR SAMPLES»: galería horizontal infinita con el color de muestra de cada pin (número + hex).
- «// ABOUT»: «The gap between data reading / *and the reality of a pinterest board*» + botón «TWO READINGS ›».
- **Interacción:**
  - La galería avanza sola, despacio; se puede arrastrar o mover con la rueda.
  - Al pasar el cursor, la galería se detiene, la barra crece y muestra la foto.
  - Las muestras cercanas al cursor se elevan como una ola.

**CRITERIOS EXTRA:**
- Las cifras quedan juntas al terminar de girar (sin hueco entre el 1 y el 5).
- «UNSEEN» lleva a esta página desde cualquier sección.

**LO SABRÉ PORQUE:** paso el cursor por la galería y la ola sigue al cursor; pulso «UNSEEN» desde otra sección y vuelvo aquí.

---

## Loop 03 · Two Readings
**QUIERO:** elegir entre las dos lecturas del archivo.
- «Same images / *Different meanings*».
- Dos tarjetas: «// DATA · What the data sees. — WHAT HAPPENS WHEN AN IMAGE BECOMES DATA?» y «// CONTEXT · What I see. — WHAT LIES BEYOND THE DATA?».
- **Interacción:**
  - Al pasar el cursor, la tarjeta se rellena de terracota, se desplaza un poco hacia el cursor y la flecha avanza.
  - DATA entra con una transición de píxeles hechos con los 15 colores de muestra.
  - CONTEXT entra directamente.

**CRITERIOS EXTRA:** el título entra sin animación (solo la portada la tiene).

**LO SABRÉ PORQUE:** al pulsar DATA veo los píxeles de color antes de la página de datos.

---

## Loop 04 · What the data sees
**QUIERO:** leer cada pin como lo leería una plataforma.
- «Seven years *of data*»: 1,114 SAVED PINS · 22 BOARDS · 2019 SINCE FEBRUARY (datos de la exportación).
- Ficha de cada pin: foto, «PIN 01», 4 categorías en IBM Plex Mono («Illustrative categories»), «COLOR SAMPLE» con hex y muestra.
- Navegación: contador 01/15 + BACK / NEXT. Después del pin 15 vuelve a Two Readings.
- **Interacción:**
  - Los totales giran como un contador y se quedan en su sitio al parar.
  - Cada foto se revela con una línea de escaneo de arriba abajo (1,2 s).
  - La foto se inclina hacia el cursor con una sombra de base que da profundidad.

**CRITERIOS EXTRA:**
- Las categorías se presentan como ilustrativas, no como la clasificación interna de Pinterest.
- Los totales no se mueven al terminar de girar.

**LO SABRÉ PORQUE:** paso de un pin a otro y el escaneo es rápido; los números no saltan.

---

## Loop 05 · What I see
**QUIERO:** leer cada pin desde mi contexto personal.
- «PIN 01» + pestañas Meaning · Color · Geometry.
- Meaning: «WHY I SAVED IT» + mi motivo.
- Color: muestra + botón «Click to explore colors» (cuentagotas).
- Geometry: «GEOMETRY & SHAPES» + descripción de formas.
- Navegación: contador 01/15 + BACK / NEXT. En el pin 15, NEXT pasa a ser ABOUT.
- **Interacción:**
  - El texto de «Why I saved it» aparece palabra a palabra.
  - Con el cuentagotas activo, al mover el cursor sobre la foto se lee el color de cada punto.
  - La foto se inclina hacia el cursor, con sombra; la inclinación se detiene mientras el cuentagotas está activo.

**CRITERIOS EXTRA:** no hay nada encima de la foto (se eliminaron las etiquetas de datos).

**LO SABRÉ PORQUE:** activo el cuentagotas y el hex cambia al mover el cursor por la foto.

---

## Loop 06 · About
**QUIERO:** cerrar con la respuesta a la pregunta del proyecto.
- Pantalla terracota: «Data doesn't lie, / *but it doesn't tell the whole story.*»
- Al hacer scroll:
  - «// ABOUT — THE QUESTION»: «To what extent do the images I save *define me?*» con 01 — DATA y 02 — CONTEXT.
  - «// THE PROCESS»: 15 · 04 · 02 y el texto del proceso.
  - «// THE CONCLUSION»: «An interest is not an identity. / *Context changes everything.*»
- **Interacción:** la segunda línea está desenfocada y se revela letra a letra al acercar el cursor («Move your cursor to uncover the whole story.»).

**CRITERIOS EXTRA:** los bloques entran sin animación al hacer scroll.

**LO SABRÉ PORQUE:** muevo el cursor por la frase y se completa; bajo y leo la conclusión.

---

## En toda la web
- Un anillo terracota sigue al cursor sin tapar las interacciones.
- Si el sistema pide menos movimiento (*reduce motion*), las animaciones se desactivan.
- **Regla rota a propósito:** escala. El titular de About crece por encima de los 72 px del H1 para que la frase final pese más que cualquier otro texto.

## Comprobación ✅ / ❌
- ✅ Todo el texto en inglés.
- ✅ Solo las 15 imágenes dadas.
- ✅ Manrope + Instrument Serif (IBM Plex Mono solo para datos).
- ✅ Interacción con el cursor y el scroll.
- ✅ Funciona abriendo `index.html`, sin compilación.
- ✅ Diseño para desktop (1280 px o más).
- ❌ Color de acento: `#C55336` en la web frente a `#BE4E31` en los archivos.

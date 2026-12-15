<!--
LOG.md · ¿Qué hemos probado y qué ha pasado?
El registro de lo que has probado con la IA y de qué ha pasado.
- Una entrada por petición, con su fecha, en pocas líneas.
- Lo importante es «Aprendido»: la próxima vez irá a tu criterio o a tu SOUL.md.
- También va en los archivos del proyecto: así la IA sabe qué ya no funciona.
- Lo puede generar / actualizar la IA: revisa lo que escribe.
-->

# LOG · [Título de tu proyecto: DUES MIRADES SOBRE UN MATEIX TAULER. Qui creu Pinterest que soc?]

## [dd/mm] · [Qué pediste]
Criterio: [la condición clave]. [N] vueltas. [✅ / ❌]
Aprendido: [qué harás distinto la próxima vez].

# LOG · UNSEEN — One Archive. Two Readings.

Registro de pruebas y decisiones del proceso de diseño web. Fecha de revisión: 15/12/2026.

## [23/11] · Scroll 01: título de portada
**Petición:** Sustituir «This is an archive.» porque el título se veía demasiado solo.
**Criterio:** Título centrado, editorial y coherente con una selección de 15 pins de cuatro tableros.
**Vueltas:** 4 etapas documentadas: nuevo título → centrado → corrección conceptual → ajuste de caja y tipografía. **✅ Validado.**
**Aprendido:** «Two Views of the Same Board» no describía bien el proyecto, porque las imágenes procedían de varios tableros. El título definitivo es «ONE ARCHIVE.» + «two readings.»; el contenido debe guiar las decisiones formales.

## [23/11] · Scroll 02: galería interactiva
**Petición:** Mostrar 15 imágenes en una galería horizontal animada.
**Criterio:** Imágenes visibles y nítidas, movimiento lento, ampliación y pausa al hover, sin instrucciones visuales innecesarias.
**Vueltas:** Al menos 2 etapas documentadas: propuesta de galería → correcciones de interacción y presentación. **✅ Validado en conversación; pendiente de comprobación manual final en navegador.**
**Aprendido:** El movimiento aporta ritmo, pero debe detenerse cuando la persona quiere observar una imagen. Se eliminan el desenfoque inicial y «HOVER TO EXPLORE».

## [23/11] · Navegación UNSEEN
**Petición:** Poder volver al Scroll 02 desde cualquier sección pulsando «UNSEEN».
**Criterio:** El logotipo abre THE ARCHIVE, no la portada inicial.
**Vueltas:** 1 ajuste explícito sobre la navegación existente. **✅ Implementado en la versión HTML.**
**Aprendido:** La portada funciona como entrada narrativa; el archivo es el punto de retorno de la navegación.

## [23/11] · Scroll 02: texto de cierre
**Petición:** Sustituir la pregunta «But what does Pinterest see in them?» por una formulación que explique la desconexión entre datos y realidad.
**Criterio:** Mantener la jerarquía tipográfica y usar el texto aprobado en inglés.
**Vueltas:** 1 cambio. **✅ Incorporado al HTML.**
**Aprendido:** El cierre comunica mejor la hipótesis cuando nombra explícitamente el conflicto: «The disconnect between reading data and the reality of a Pinterest board.»

## [15/12] · Versión 2: más animaciones
**Petición:** Añadir movimiento a la web sin cambiar el contenido. Se prueban las tres opciones propuestas: aparición con el scroll, imágenes que siguen el cursor y paso de datos a contexto.
**Criterio:** Cada movimiento responde a lo que hace la persona y no añade texto ni imágenes.
**Vueltas:** 1 propuesta + ajustes posteriores. **✅ Validado.**
**Aprendido:** El movimiento que responde al cursor (ola en la galería, inclinación de las fotos) aporta más que el que se reproduce solo.

## [15/12] · Aparición solo en la portada
**Petición:** La aparición línea a línea solo en la portada; dentro de la web, no.
**Criterio:** Los títulos de las páginas interiores y de About entran sin animación.
**Vueltas:** 1. **✅ Validado.**
**Aprendido:** Fuera de la portada, la web funciona mejor quieta al entrar.

## [15/12] · Quitar el texto de entrada
**Petición:** Eliminar «Most of it was never meant to be seen. Come in anyway.».
**Criterio:** La portada se abre directamente con el título.
**Vueltas:** 1. **✅ Validado.**
**Aprendido:** La portada funciona mejor sin el paso previo de la frase.

## [15/12] · Transición de entrada a la portada
**Petición:** Añadir una transición al entrar en la portada.
**Criterio:** La entrada encaja con el tono sobrio de la portada.
**Vueltas:** 5: imágenes que pasan rápido («no me gusta») → cortina («sosa»; el color se confundía con el botón) → franjas → columnas de tableros → se descarta todo. **❌ Se vuelve a la aparición del título.**
**Aprendido:** En esta portada basta con que aparezca el título; una transición añadida no le suma nada.

## [15/12] · Espacio en el contador «15»
**Petición:** Quitar el hueco entre el 1 y el 5 en The Archive.
**Criterio:** Las cifras quedan igual de juntas en 15, 04 y 02.
**Vueltas:** 1. **✅ Validado.**
**Aprendido:** Un contador animado tiene que respetar el ancho real de cada cifra.

## [15/12] · Escaneo de las fotos más rápido
**Petición:** Acelerar el escaneo en What the data sees.
**Criterio:** La foto se ve antes, sin perder el efecto.
**Vueltas:** 1 (de 2,4 s a 1,2 s). **✅ Validado.**
**Aprendido:** Al pasar de un pin a otro, un escaneo largo se hace pesado.

## [15/12] · Salto de los totales en What the data sees
**Petición:** Que 1,114 · 22 · 2019 no se muevan a la izquierda al terminar de girar.
**Criterio:** Los números se quedan donde terminan.
**Vueltas:** 1. **✅ Validado.**
**Aprendido:** Cuando una animación termina, el resultado tiene que medir lo mismo que el texto final.

## [15/12] · Sombra con profundidad
**Petición:** Una sombra de base para que las fotos tengan profundidad.
**Criterio:** La sombra es sutil, usa #171816 con transparencia y se mueve con la inclinación.
**Vueltas:** 1. **✅ Validado.**
**Aprendido:** Una sombra que se mueve con la foto da más profundidad que una fija.

## [15/12] · Quitar las etiquetas sobre la foto en What I see
**Petición:** Eliminar las etiquetas que aparecían encima de la imagen.
**Criterio:** No hay nada encima de la foto; el texto sigue apareciendo palabra a palabra.
**Vueltas:** 1. **✅ Validado.**
**Aprendido:** En la lectura personal, cualquier cosa encima de la imagen estorba.

## [15/12] · UNSEEN lleva a The Archive
**Petición:** Al pulsar «UNSEEN» desde cualquier sección, ir a The Archive (galería de colores), no a la portada.
**Criterio:** El logotipo abre The Archive desde Two Readings, What the data sees, What I see y About.
**Vueltas:** 1. **✅ Pendiente de revisión manual.**
**Aprendido:** La portada se ve una sola vez, al entrar; después, el punto de retorno es el archivo (coincide con lo decidido el 23/11).

---
**Nota de revisión:** Los estados de aprobación reflejan las decisiones expresadas en la conversación; los controles técnicos de interacción y visualización deben verificarse abriendo `index.html` en un navegador de escritorio.

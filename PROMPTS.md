# PROMPTS.md · Uso de IA

Usé la IA como asistente puntual para revisar mi código contra el diseño de referencia y resolver dudas. Abajo están los prompts tal como los escribí.

## Prompt 1 · Revisión del carrusel

* Objetivo: entender por qué el carrusel de testimonios no se veía como en la referencia.
* Prompt: "eres un programador novato, y estamos haciendo un codgo que contiene un carrusel hecho en css, revisa porque esta mal esa sección del codigo de mi diseño de style con respecto a la referencia que nos dieron"
* Técnica: rol (programador novato) + contexto (sección del codigo `styles.css` y el PDF de la prueba con la referencia).
* Respuesta: la IA encontró que la regla `.testimonial-text p { flex-basis: 45%; }` no hacía nada porque el `blockquote` no es flex, que el párrafo tenía el margen del navegador, que las tarjetas de 420 px casi no dejaban cortada la tercera, que el texto de las tarjetas sin elegir debía ser gris y que a los avatares les faltaba `object-fit: cover`. También vio que al footer le faltaban estilos.
* Qué conservé o cambié: conservé los cambios. Cambié la regla del `flex-basis` por `margin: 0`, puse las tarjetas de 480 px y agregué los estilos del footer.

## Prompt 2 · ¿HTML o CSS?

* Objetivo: saber si también tenía que cambiar el `index.html`.
* Prompt: "solo hay que cambiar el css? no el index?"
* Técnica: pregunta de seguimiento sobre la respuesta anterior.
* Respuesta: la IA explicó que el HTML del carrusel ya estaba bien: cada tarjeta es un `article` con su `id`, los indicadores son enlaces dentro de un `nav` con `aria-label`, la cita va en `blockquote` y los encabezados van en orden.
* Qué conservé o cambié: no cambié el HTML. Esa explicación me sirve para ahorrar tiempo revisando.

## Prompt 3 · Flechas de la referencia

* Objetivo: comprobar si debía poner las flechas de anterior y siguiente que aparecen en la referencia.
* Prompt: "en la referencia usan dos flechas una que va hacia adelante y otra que va hacia revisa si la opción que plantie es válida o si debo corregir con respecto a la referencia"
* Técnica: corrección con contexto (la imagen del Anexo A).
* Respuesta: la IA me mostró que el enunciado (página 5) dice que, sin JavaScript, las flechas se reemplazan por 3 indicadores con el estilo circular de la referencia. Me dijo que se podían hacer flechas con 6 enlaces y `:has(:target)`, pero que eso se aparta de lo que pide la prueba.
* Qué conservé o cambié: dejé los 3 indicadores como ya lo tenía. Busqué la frase en el PDF para confirmar que la IA tenía razón.


## Reflexión

**¿En qué partes mi solución es distinta?** Mi HTML se quedó igual: la IA solo me ayudó a corregir el CSS. En la referencia hay dos flechas, pero yo usé 3 indicadores porque así lo pide el enunciado y porque sin JavaScript no se puede saber qué tarjeta se está viendo. Además, el indicador lima no cambia si alguien desliza el carrusel con el dedo; solo cambia al hacer clic en un indicador, porque `:target` depende del `id` que está en la URL.

**¿Qué hizo mal la IA y cómo lo noté?** Dudé de la respuesta sobre las flechas, porque la referencia sí las tenía, así que busqué la frase en el PDF para confirmarla antes de aceptarla. Por último, la IA probó la página con imágenes de relleno, así que yo tuve que revisarla con mis imágenes reales.
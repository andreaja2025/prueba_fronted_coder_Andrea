# Prueba Técnica Frontend · Coder Junior
## Coder: Andrea Julieth Arias Cantillo
_Clan: Turing_

_Cohorte 8_

```
_Repositorio:_ 

_Sitio publicado:_ https://andreaja2025.github.io/prueba_fronted_coder_Andrea/

```
## Capturas

- Móvil (375 px):
- Escritorio (1440 px): 
- Validador W3C: 

## Estructura

```
index.html
css/styles.css
assets/img/
assets/icons/
README.md
PROMPTS.md
```

## Decisiones técnicas

1. **Menú sin JavaScript:** uso un `input type="checkbox"` oculto y un `label` como botón. Con el selector `.menu-toggle:checked ~ .main-nav` el menú se muestra al marcar el checkbox. En escritorio el menú siempre se ve.
2. **Carrusel sin JavaScript:** las tarjetas están en un contenedor con `overflow-x: auto` y `scroll-snap`. Los tres indicadores son enlaces a `#testimonial-1`, `#testimonial-2` y `#testimonial-3`, y al hacer clic el navegador mueve el scroll hasta esa tarjeta.
3. **Etiquetas semánticas:** las preguntas frecuentes usan `details` y `summary` porque ya traen el abrir y cerrar. Los testimonios son `article` con `blockquote` porque son citas independientes.
4. **Grid y Flexbox:** uso Grid para las secciones de dos columnas (Nosotros, Cómo funciona, Preguntas) y Flexbox para cosas en una sola línea, como el encabezado, los formularios y el carrusel.

## Responsive

Lo hice con enfoque mobile-first. Los estilos base son para móvil y hay dos media queries: `768px` (tablet) y `1000px` (escritorio).

## Plus realizados

- **Plus A:** no lo hice. Preferí usar solo CSS propio en todo el sitio.
- **Plus B:** ver `PROMPTS.md`.
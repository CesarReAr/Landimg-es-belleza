# Landing · Taller de venta para equipos de perfumería

Landing page de **Es Belleza** que presenta un taller práctico de venta para equipos de tienda de perfumería: cómo descubrir qué busca cada cliente y recomendarle una rutina que encaje con sus necesidades.

Autor: César Real Ardite · [esbelleza.org](https://esbelleza.org)

## Contenido de la página

1. **Portada**: título, propuesta de valor y botón a la propuesta.
2. **Por qué este taller**: el problema en tienda y los indicadores que mejora (conversión, UPT y ticket medio).
3. **¿Qué vas a aprender?**: los tres objetivos del taller.
4. **Así practicamos en el taller**: un ejemplo de práctica por parejas.
5. **Formato propuesto**: para quién es, cómo se trabaja y qué se lleva el equipo.
6. **Cómo sabremos si funciona**: cómo se mide el resultado.
7. **Quién imparte el taller**: experiencia, formación y proyectos.
8. **Hablemos**: contacto.

La cabecera tiene un menú (`<nav>`) con enlaces a las secciones y la página cierra con un pie (`<footer>`).

## Tecnologías

- **HTML5** semántico: `<header>`, `<nav>`, `<main>`, `<section>`, `<footer>`, listas `<ul>` y `<dl>`, jerarquía `h1`/`h2`/`h3` y textos alternativos.
- **Tailwind CSS v4**, cargado por CDN (`@tailwindcss/browser`). Todos los estilos son clases de utilidad en el HTML.
- **Tema propio de Tailwind** (`@theme`) con los colores y las letras de la marca Es Belleza, que generan clases como `bg-fondo`, `text-acento` o `font-titulos`.
- **CSS propio** (`styles.css`) solo para lo que Tailwind no cubre con clases: la barra de desplazamiento y el cursor con los colores de la marca, el comportamiento en el móvil, el modo de movimiento reducido y la versión para imprimir.
- **Google Fonts**: Newsreader (títulos) y Karla (texto).
- **Diseño responsive**: tipografía fluida con `clamp()`, rejillas adaptables y breakpoints de Tailwind (`sm:` y `md:`).

## Estructura de archivos

```
├── index.html      # La página, con las clases de Tailwind
├── styles.css      # CSS propio que complementa a Tailwind
├── img/
│   └── eb-logo.png # Logo de Es Belleza
└── README.md
```

## Cómo verla

- **En local**: abre `index.html` en el navegador. Hace falta conexión a internet para cargar Tailwind y las letras.
- **En línea**: publicada con GitHub Pages.

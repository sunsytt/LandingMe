# Katia · Portafolio (landing)

Landing page personal, enlaza a mi blog, **Sunsytt Journal**.

- **Blog:** <https://sunsytt.github.io>
- **Demo de la landing:** <https://sunsytt.github.io/LandingMe/>


## Tecnologías

- **HTML5** semántico y accesible (`aria-*`, orden de encabezados, `alt`).
- **CSS** modular, sin frameworks: variables, patrones hechos solo con CSS y diseño responsive.
- **JavaScript** sin librerías, para el acordeón de proyectos y el año del footer.
- **Tipografías:** Fraunces y Figtree (Google Fonts).
- **Logos:** [Simple Icons](https://simpleicons.org/) (CC0) y algunos íconos propios.

## Estructura

```
.
├── index.html
├── css/
│   ├── variables.css      # paleta de colores
│   ├── base.css           # reset, tipografía y estructura
│   ├── patterns.css       # patrones de fondo (puntos, cuadros, rayas)
│   ├── buttons.css
│   ├── header.css
│   ├── hero.css
│   ├── marquee.css
│   ├── explore.css
│   ├── about.css
│   ├── technologies.css
│   ├── projects.css
│   ├── blog-banner.css
│   ├── contact.css
│   ├── footer.css
│   └── responsive.css
├── js/
│   ├── projects.js        # acordeón de proyectos
│   └── footer.js          # año actual
└── img/
    └── tech/              # logos en SVG
```

## Cómo verla en local

No necesita instalación. Abre `index.html` en el navegador, o usa un servidor local:

```bash
npx serve .
```


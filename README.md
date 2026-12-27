# Ventalamp

Sitio web de **Ventalamp**, un estudio de diseño y fabricación digital de lámparas y accesorios decorativos impresos en 3D. Proyecto del curso de desarrollo web.

## Sitio publicado

🔗 https://francobrunassi.github.io/coderhouse-projects/

📁 Repositorio: https://github.com/FrancoBrunassi/coderhouse-projects

## Páginas

- `index.html`: inicio, servicios, galería (carousel) y destacados del mes
- `pages/sobremi.html`: Nosotros
- `pages/proyecto.html`: etapas del proyecto
- `pages/faq.html`: preguntas frecuentes (accordion y modal)
- `pages/contacto.html`: contacto

## Tecnologías

- HTML5
- SCSS (partials, variables, mixins, nesting y `&`), compilado a CSS con Dart Sass
- CSS3 (Grid, Flexbox, media queries mobile-first)
- Bootstrap 5.3 (navbar, carousel, accordion y modal, vía CDN)
- Animaciones nativas (`@keyframes`, `transition`) y AOS 2.3.4 (vía CDN)
- SCSS avanzado: mixin `entrada` con parámetros y `@extend %boton-base`

## Estructura

```
├── index.html
├── pages/
├── assets/
├── style/
│   └── style.css          # resultado de la compilacion (no se edita a mano)
├── scss/
│   ├── main.scss          # unico punto de entrada (@use)
│   ├── utilities/         # _variables.scss, _mixins.scss
│   ├── base/              # _tipografia.scss, _base.scss
│   ├── layout/            # _header, _nav, _footer, _main, _grids
│   └── components/        # _buttons, _cards, _carousel, _accordion, _modal, _forms, _panels, _images
├── package.json
└── README.md
```

## Como compilar los estilos

```bash
npm install          # instala Sass (una sola vez)
npm run build        # compila scss/main.scss -> style/style.css
npm run sass         # modo watch: recompila al guardar
```

> `style/style.css` se genera automaticamente: cualquier cambio de estilo se hace en `scss/`.

## Autor

Franco Brunassi

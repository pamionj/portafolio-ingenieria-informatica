# Pablo Amion · Portafolio 2026

Portafolio personal con Astro y TypeScript, diseñado desde cero. Azul medianoche, tipografías locales, navegación lateral en escritorio y menú modal en móvil. Sin React en el cliente ni servicios externos para renderizar el contenido.

Publicado: **https://pabloamion-portfolio.pages.dev/**. Alojado en Cloudflare Pages mediante Direct Upload y publicación automática desde `main` con GitHub Actions y Wrangler. [Guía de publicación](deployment/README.md).

![Portafolio publicado](docs/preview-desktop.jpg)

La salida inicial contiene aproximadamente **1,9 KB de JavaScript comprimido**, tres fuentes WOFF2 locales y 13,9 KB de HTML comprimido. Son tamaños de archivos medidos durante la compilación, no una puntuación Lighthouse ni una promesa de tiempo de carga.

## Desarrollo

Requiere Node.js 24 LTS y npm. Node 22.18 del equipo es demasiado antiguo para esta versión de Astro. Usar Node 24, indicado en `.nvmrc` y `package.json`.

```sh
npm ci
npm run dev
```

## Verificación y producción

```sh
npm run check
npm run build
npm test
npm run preview
```

Salida publicable: `dist/`. Las pruebas de integración comprueban referencias, anclas, ARIA, SEO, archivos públicos y presupuesto de JavaScript. GitHub Actions ejecuta los mismos controles.

## Edición

- `src/data/portfolio.ts`: perfil, navegación, proyectos, capacidades y stack.
- `src/pages/index.astro`: página, SEO y diálogos de casos.
- `src/styles/`: diseño, figuras de proyectos y fuentes locales.
- `src/scripts/main.ts`: filtros, navegación activa, `Ctrl/Cmd + K`, copia de correo y guiños de Pokémon/slime.
- `public/PabloAmion_CV.pdf`: CV proporcionado por el propietario.
- `public/_headers`: cabeceras para Cloudflare Pages.

El contenido original del sitio se basó en el CV y README públicos consultados el 21 de octubre de 2026. El CV descargable se actualizó el 9 de diciembre de 2026: indica **egresado de Ingeniería Informática, con defensa de título aprobada**, según confirmación del propietario. Los 48.000+ registros corresponden al CV de la implementación institucional. La demo pública usa datos sintéticos y su volumen puede diferir.

Se distinguen casos reales, demos y laboratorios. Las visuales de las cards son esquemas e interpretaciones, no capturas de los productos. No se exponen datos institucionales ni porcentajes de mejora sin evidencia. El resultado de ML se contextualiza en su test sintético.

La sección Servicios presenta capacidades profesionales sin precios ni venta directa. El contacto es por correo y LinkedIn; no hay formulario que simule enviar sin backend.

## Accesibilidad y rendimiento

HTML semántico, salto al contenido, foco visible, diálogos nativos con Escape, estados accesibles, soporte de teclado, `prefers-reduced-motion`, WOFF2 locales y JavaScript mínimo.

No requiere `.env`. `SITE_URL` es una variable opcional de compilación para canonical, metadatos y sitemap. Nunca poner credenciales en el código.

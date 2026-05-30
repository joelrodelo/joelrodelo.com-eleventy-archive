# joelrodelo.com

Sitio web personal y blog de **Joel Rodelo** — UX Designer & Head of DesignOps.

Aquí escribo sobre diseño de experiencia, design operations y nuevas tecnologías.

## Stack

- [Eleventy](https://11ty.io) — generador de sitios estáticos
- [Netlify CMS](https://www.netlifycms.org/) — gestión de contenido
- Sass para los estilos y un sistema de design tokens

## Desarrollo local

Instala las dependencias y arranca el entorno de desarrollo:

```bash
npm install
npm start
```

El sitio quedará disponible en `http://localhost:8080`.

Para generar la build de producción:

```bash
npm run production
```

El resultado se genera en la carpeta `dist`.

## Estructura

- `src/_data/` — configuración del sitio (`site.json`), navegación y tokens de diseño
- `src/posts/` — artículos del blog en markdown
- `src/_includes/` — layouts y componentes (Nunjucks)
- `src/scss/` — estilos
- `src/admin/` — configuración de Netlify CMS

## Créditos

Este sitio está construido sobre el [Hylia Eleventy Starter Kit](https://hylia.website) de [Andy Bell](https://andy-bell.design), publicado bajo licencia MIT.

## Licencia

MIT

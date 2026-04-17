# Scarto Landing — scarto.com.mx

Landing page pública de Scarto. Proyecto Astro, deploy en Vercel.

## Stack
- **Astro 4** — HTML estático, SEO perfecto
- **CSS puro** — sin frameworks, carga ultrarrápida
- **Sin JS extra** — solo para el menú mobile

## Páginas
- `/` — Home principal con catálogo y CTA
- `/airbnb-merida` — Landing específica para propietarios de Airbnb
- `/sitemap.xml` — Sitemap automático
- `/robots.txt` — Configuración para crawlers

## Desarrollo local
```bash
npm install
npm run dev
```

## Deploy en Vercel
1. Crear nuevo proyecto en Vercel
2. Conectar este repo de GitHub
3. Framework: Astro (auto-detectado)
4. Conectar dominio `scarto.com.mx`

## Dominio
- Este proyecto: `scarto.com.mx`
- La plataforma (otro proyecto): `app.scarto.com.mx`

## SEO implementado
- Meta tags completos (title, description, og, twitter)
- Schema.org LocalBusiness + Service
- Geo tags para Mérida, Yucatán
- Sitemap XML
- Robots.txt
- Canonical URLs
- Fuentes: DM Serif Display + DM Sans (Google Fonts)

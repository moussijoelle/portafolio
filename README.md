# Portafolio — Joelle Moussi

Sitio personal de presentación: quién soy, proyectos publicados con demo y código, y enlaces de contacto / CV. Pensado para reclutadores y para postular a ofertas.

## Qué hace

- Hero con foto, disponibilidad y acceso rápido a proyectos
- Sección Sobre mí (junior frontend / fullstack, SOC–GRI, FR · ES · EN)
- Tarjetas de proyectos con clip corto, stack, Ver demo y GitHub
- Navbar con anclas, descarga de CV y Contáctame al pie
- Footer con email, GitHub, LinkedIn y CV
- Favicon de marca (J + colores del sitio)

## Cómo probarlo

Necesitas Node 22 o superior y pnpm.

```sh
pnpm install
pnpm dev
```

Build de producción:

```sh
pnpm build
pnpm preview
```

Repo: https://github.com/moussijoelle/portafolio

## Cómo lo construí

- **Astro** (sitio estático) + **Tailwind CSS v4**
- Una sola página en `src/pages/index.astro`
- Componentes: `Navbar`, `Footer`, `ProjectCard` en `src/components/`
- Datos de proyectos en `src/data/projects.js` (demo, github, clip)
- Estilos y tokens de color en `src/styles/global.css` (`#053A45`, accent teal)
- Assets en `public/` (foto, CV, clips, favicon)
- Deploy previsto en **Netlify** (`pnpm build` → carpeta `dist`)

Sin capas raras: HTML de Astro, datos en un JS claro, clips ligeros en `public/clips/`.

## Cómo verificarlo

No hay suite de tests. Reviso a mano:

1. Home: foto, texto y CTA “Ver proyectos”
2. Sobre mí: textos y scroll
3. Proyectos: cada tarjeta (clip, demo, GitHub; Hotel sin repo)
4. Navbar: anclas, CV y Contáctame → pie
5. Footer: email, GitHub, LinkedIn, CV
6. `pnpm build` sin errores

---

Moussi Joelle  
https://github.com/moussijoelle/portafolio

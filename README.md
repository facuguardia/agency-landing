## Agencia Creativa – Landing Page

Sitio de marketing construido con Next.js App Router para comunicar servicios de una agencia creativa. La landing combina secciones hero, credenciales, testimonios e invitaciones a contacto en un flujo de una sola página.

## Stack

- Next.js 13.4 (App Router)
- React 18 + TypeScript
- Tailwind CSS 3 para estilos utilitarios
- Headless UI + Heroicons para componentes accesibles
- react-slick / slick-carousel para carruseles

## Requisitos Previos

- Node.js 18.17+ (LTS recomendado)
- pnpm 8+ (o sustituye comandos por `npm`/`yarn`)
- Variables de entorno: no se requieren para desarrollo local

## Scripts Principales

- `pnpm dev` – inicia el servidor de desarrollo con recarga en caliente
- `pnpm build` – genera el build optimizado para producción
- `pnpm start` – arranca el servidor sobre el build generado
- `pnpm lint` – ejecuta las reglas de `eslint-config-next`

## Guía de Desarrollo

1. Instala dependencias: `pnpm install`
2. Levanta el entorno local: `pnpm dev`
3. Accede a `http://localhost:3000`

Los cambios en componentes se reflejan automáticamente gracias a Fast Refresh.

## Estructura del Proyecto

```
app/
  layout.tsx        # Shell global con Navbar + Footer
  page.tsx          # Landing principal (secciones importadas)
  components/       # Secciones independientes (Hero, FAQ, JoinUs, etc.)
public/
  images/           # Assets organizados por sección
tailwind.config.js  # Configuración de diseño y theme tokens
```

Cada sección dentro de `app/components/*` encapsula su copy, assets e interacciones, permitiendo reordenarlas desde `app/page.tsx`.

## Estilos y Assets

- Tailwind controla la tipografía responsive, grid y spacing.
- Recursos SVG/PNG viven en `public/images/<sección>`.
- Para nuevos assets, respeta la organización por carpeta y usa rutas relativas (`/images/...`).

## Accesibilidad y UX

- Navbar responsivo con Drawer móvil (`Navbar/Drawer.tsx`).
- Carruseles (`Featured`, `Testimonials`) usan `react-slick`; recuerda importar los estilos de `slick-carousel` cuando se reutilicen.
- Componentes Headless UI mantienen accesibilidad en toggles y menús.

## Deploy

1. Ejecuta `pnpm build` y verifica que no existan errores.
2. Sube el contenido a Vercel (stack recomendado por Next.js) o cualquier plataforma con soporte Node 18+.
3. Define la variable `NEXT_PUBLIC_*` si futuras integraciones lo requieren; hoy no hay dependencias externas.

## Mantenimiento

- Sigue las reglas de estilo de `eslint-config-next`.
- Actualiza la documentación (`README.md`, `docs/`) cuando añadas nuevas secciones o integraciones (ej. Supabase, Stripe).
- Antes de crear un `pull request`, ejecuta `pnpm lint && pnpm build`.

## Próximos Pasos Sugeridos

- Añadir tracking de analytics (ej. Vercel Analytics o Plausible).
- Conectar formularios (`Joinus`, `Contactus`) a Supabase/Stripe según las reglas del boilerplate.
- Documentar guidelines de contenido y paleta en `docs/design-system.md` si el proyecto escala.

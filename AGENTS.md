# AGENTS.md — CINE ANIMATIONS

Guía de trabajo para cualquier agente (o humano) que continúe tareas en este
proyecto. Léelo completo antes de tocar código.

## Qué es

SPA de cine para una sede ficticia en Bogotá: descubrir películas, series y
personas, elegir una función, escoger asientos y obtener una entrada de
demostración. No reproduce películas ni cobra dinero.

El catálogo viene de **TMDB** (`es-CO`) a través de un proxy. Sin catálogo, la
app muestra películas de demostración. Sin Supabase, la cuenta y las reservas
se guardan en el navegador.

## Stack

Ver `package.json` para las versiones exactas.

- React 18 y Vite 6, servidor de desarrollo en **5173**
- React Router: una ruta por página, varias con carga diferida
- `gsap` y `ScrollTrigger`: portada, carrusel, entradas y scroll
- `framer-motion`: cambio de página, menús y buscador
- `lenis`: scroll suave en escritorio, desactivado con movimiento reducido
- `zustand`: estado global (`src/store/useStore.js`)
- `tailwindcss` 3.4 y hojas propias en `src/styles/`
- `@supabase/supabase-js`: cuenta, listas y reservas (opcional)
- Vitest y Playwright

`three`, `@react-three/fiber` y `@react-three/drei` siguen instalados, pero
ninguna pantalla los usa. El carrusel 3D está hecho con GSAP y CSS.

## Comandos (desde la raíz)

| Comando | Uso |
| --- | --- |
| `npm run dev` | Levanta Vite en 5173 |
| `npm run lint` | ESLint sobre `src`: **0 errores** |
| `npm test` | Pruebas unitarias |
| `npm run build` | Build de producción |
| `npm run test:e2e` | Playwright (antes, `npm run pw:install`) |
| `npm run test:all` | Todo lo anterior seguido |
| `node scripts/check-docs.mjs` | Enlaces e imágenes de la documentación |
| `npm run commit` | `gitmoji -c` para commits convencionales con emoji |

**Verificación obligatoria al finalizar cualquier tarea:** `npm run lint`,
`npm test` y `npm run build`. Si cambia una pantalla, también las pruebas de
Playwright. GitHub Actions ejecuta todo en cada PR hacia `develop`.

## Arquitectura (`src/`)

```
App.jsx                 # Rutas, navegación y transición entre páginas
main.jsx                # Entrada y hojas de estilo
pages/                  # Una por ruta: Home, Showtimes, Movie, Series, SeriesDetail,
                        # People, Person, Experiences, SeatSelection, Checkout, Account, Auth
components/
  RotatingHero.jsx      # Portada: hasta cinco películas, cada 8 s, con pausa
  SpotlightDeck.jsx     # Carrusel 3D de pósteres
  DiscoveryRails.jsx    # Filas de recomendaciones
  CinemaExplorer.jsx    # Géneros y talento
  MovieFrames.jsx       # Carriles de fotogramas del final
  EditorialBackdrop.jsx # Fondos fotográficos
  TrailerModal.jsx      # Enlace al tráiler en YouTube, sin iframe
  CinemaTicket.jsx      # Entrada digital
  Navigation.jsx, SearchPalette.jsx, CinemaFooter.jsx, SmoothScroll.jsx
api/tmdb.js             # Cliente TMDB: proxy de Vite en desarrollo, Edge Function en producción
api/catalog.js          # Películas, series y personas normalizadas
api/cinema.js           # Catálogo de la cartelera, con respaldo de demostración
api/booking.js          # Funciones, asientos, retenciones y compras
data/cinema.js          # Formatos, precios y películas de demostración
store/useStore.js       # Sesión, listas, historial y tráiler
utils/                  # Reglas del carrusel, filtros y tráileres
```

Fuera de `src/`: `supabase/functions/tmdb-proxy`, `supabase/migrations`,
`tests/unit`, `tests/*.spec.js` y `docs/`.

Quedan componentes de la interfaz anterior que ninguna ruta usa, como
`HeroSection`, `CatalogSection`, `AuthModal` o `CinematicCanvas`. Antes de
editar uno, comprueba que se importe desde `App.jsx` o desde una página.

## Tokens de diseño

- Acento `#c41230` (`cinema-accent`), dorado `#c9a84c` (`cinema-gold`),
  gris azulado `#8b9bb4` (`cinema-gray`), fondo `#0a0a0a` (`cinema-black`)
- Tipografías: Bebas Neue (`font-display`), Inter y JetBrains Mono

## Entorno y secretos

- `.env` y `.env.local` no se suben; `.env.example` sí.
- `TMDB_TOKEN` es privado: solo lo leen el proxy de Vite y la Edge Function.
- `VITE_SUPABASE_URL`, `VITE_SUPABASE_PUBLISHABLE_KEY` y `VITE_TMDB_IMAGE_BASE`
  son públicas: todo lo que empieza por `VITE_` llega al navegador.
- **Nunca subas tokens ni claves.** No escribas valores de `import.meta.env` en
  la consola.

## Reglas de código

- NO agregar comentarios salvo que el usuario lo pida.
- Seguir las convenciones existentes de `pages/`, `components/`, `api/` y `utils/`.
- Toda animación debe limpiar su contexto GSAP y respetar
  `prefers-reduced-motion`.
- No añadir fondos fijos que tapen secciones, ni iframes de video de fondo, ni
  cursor artificial: se quitaron a propósito.
- Asientos y compra mantienen el scroll normal del navegador.

## Git

- `develop` es la rama principal. Cada cambio sale de ella y vuelve con un PR.
- Commits **convencionales con emoji**: `npm run commit`.
- Hacer commit SOLO cuando el usuario lo pida explícitamente.
- Antes de commit: revisa `git status`, `git diff` y `git log --oneline -10`.

## Delegar trabajo a otro agente

1. Define una tarea específica y acotada.
2. Ejecuta la verificación antes y después.
3. Comunica el estado con archivo:línea cuando menciones código.
4. Si tocas el estado, comprueba que `store/useStore.js` siga coherente.

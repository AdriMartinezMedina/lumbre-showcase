# LUMBRE — Guardianes del Farol

![LUMBRE — Guardianes del Farol](assets/lumbre-og.jpg)

**Juego web 3D del género *survivors*** (roguelite de hordas). Eres un **Farolillo**, un espíritu-farol vivo, y tienes
que sobrevivir **10 minutos de Noche Eterna** en el Pantano de Velasombra hasta que llegue el amanecer. Las armas
disparan solas; tú te mueves, saltas, haces *dash*, eliges mejoras y, sobre todo, **juegas con la luz**.

🎮 **Jugar gratis en el navegador:** [lumbre-lemon.vercel.app](https://lumbre-lemon.vercel.app) (versión de pruebas v1.10;
hace falta crear una cuenta para el ranking).

> **Repositorio de escaparate.** El código fuente de LUMBRE es privado (el objetivo es publicarlo como juego de pago en
> Steam e itch.io). Aquí está la documentación técnica y de producto para que se pueda ver cómo está hecho.

## Lo que lo hace distinto: la luz como recurso

- **Sombras tácticas**: tu farol proyecta sombras reales; los enemigos tapados de tu luz son más rápidos y resistentes.
- **Avivar con cera**: gastas cera para disparar más rápido, hacer más daño y disipar las sombras cercanas.
- **Modo Penumbra**: tu vida es el radio de luz; más allá solo ves los ojos de la horda.

## Documentación

| Documento | Contenido |
| --- | --- |
| [docs/FUNCIONALIDADES.md](./docs/FUNCIONALIDADES.md) | Bucle de juego, mecánicas de luz, contenido (personajes, armas, reliquias, enemigos...), online |
| [docs/TECNOLOGIAS.md](./docs/TECNOLOGIAS.md) | Lenguajes, stack (Three.js, WebAudio, Supabase, Vite) y herramientas de calidad |
| [docs/ARQUITECTURA.md](./docs/ARQUITECTURA.md) | Estructura, motor, rendimiento, datos de balance y sistema anti-trampas |
| [CONTRIBUTING.md](./CONTRIBUTING.md) | Ramas (`master`, `develop`, `feature/*`) y cómo publicar |

## En cifras (v1.10)

5 personajes · 6 armas con evolución · 21 reliquias y 8 sinergias · 8 enemigos, élites y jefe · 2 biomas · 2 modos y
5 niveles de dificultad · 12 logros · ranking online · teclado, mando y táctil (también iPhone) · música 100 % generativa.

## Cómo está hecho

TypeScript + JavaScript con **Three.js r187** (WebGL 2) y **Vite**; modelos 3D generados por script en **Blender**;
audio sintetizado con **WebAudio**; cuentas y ranking validado en servidor con **Supabase** (Postgres + RLS); tests con
**Vitest** y **Playwright** (Chromium y WebKit/iPhone) en **GitHub Actions**; desplegado en **Vercel** con CSP estricta.

## Autor

**Adrián Martínez Medina** · [Portfolio](https://adrimartinezmedina.github.io/react-portfolio-cv/) ·
[GitHub](https://github.com/AdriMartinezMedina)

© 2026 Adrián Martínez Medina. Todos los derechos reservados (ver [LICENSE](./LICENSE)).

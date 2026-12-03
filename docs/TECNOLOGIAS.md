# Tecnologías de LUMBRE

## Lenguajes

| Lenguaje | Dónde se usa |
| --- | --- |
| **TypeScript** | Código nuevo y portado (`src/`): datos de balance, azar con semilla, audio, online, arranque |
| **JavaScript (ESM)** | Motor del juego (`src/game/game.js`, en proceso de partirse en módulos TypeScript) |
| **HTML + CSS** | Pantallas (HUD, menús, taller, ranking) y páginas legales |
| **GLSL** (vía Three.js) | Postprocesado (bloom) y materiales |
| **SQL (PostgreSQL)** | Esquema, políticas RLS y funciones del servidor en Supabase (`supabase/schema.sql`) |
| **Python** | Generación de modelos 3D por script en Blender (`tools/blender/`) |
| **SVG** | 65 sprites originales |

## Stack

| Pieza | Tecnología | Detalle |
| --- | --- | --- |
| 3D | **Three.js r187** (WebGL 2) | Versión fija por npm, con parches que conservan el aspecto original de la r128 |
| Postprocesado | `EffectComposer` + `UnrealBloomPass` | Si falla, el juego sigue sin bloom |
| Modelos | glTF (`.glb`) generados con **Blender 5.3** por script | 13 modelos animados (personajes, enemigos y jefe) |
| Audio | **WebAudio** | Efectos y música generativa 100 % sintetizados, sin archivos de audio |
| Online | **Supabase** (Auth + Postgres con RLS + funciones `security definer`) | Cuentas y ranking validado en servidor; el cliente solo lleva la clave pública |
| Build | **Vite 8** | Empaqueta el código, añade huella a los recursos y sirve el desarrollo |
| Guardado | `localStorage` | Progreso permanente y ajustes |
| Fuente | Fredoka (OFL) servida desde la propia web | Sin peticiones a terceros |

## Calidad y herramientas

| Herramienta | Uso |
| --- | --- |
| **Vitest** | Tests de datos de balance, azar con semilla, reglas online y parches de Three.js |
| **Playwright** | e2e en Chromium y WebKit (iPhone): carga, controles, partida, móvil y online con Supabase simulado |
| **TypeScript** (`tsc`) | Comprobación de tipos |
| **GitHub Actions** | CI en cada PR y push a `develop`/`master`; e2e repartidos en 3 máquinas |
| **Git Flow** + *hook* pre-commit | Ramas `feature/*`, `release/*`, `hotfix/*`; nunca commits directos en `develop` ni `master` |
| **Vercel** | Hosting con despliegue automático desde `master` y cabeceras de seguridad con CSP estricta |
| Simulador de balance | `npm run sim`: partidas automáticas sin render y con semilla |

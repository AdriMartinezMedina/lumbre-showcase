# Arquitectura de LUMBRE

Juego de navegador **sin servidor de juego**: toda la simulación corre en el cliente (Three.js + WebAudio) y el
servidor (Supabase) solo gestiona cuentas y valida las puntuaciones.

```
index.html (pantallas como DOM fijo)
   │
   ▼
src/main.ts ──► three.js (src/legacy/three-global.ts) ──► src/game/game.js (motor)
   │                                                         │ importa
   │                                                         ├─► src/data/   balance (armas, reliquias, enemigos...)
   │                                                         ├─► src/core/   azar con semilla y utilidades
   │                                                         └─► src/audio/  efectos y música (WebAudio)
   └──► src/online/ (window.LumbreOnline) ──► Supabase: Auth + funciones SQL (start_run, submit_score, leaderboard)
```

## Estructura de carpetas

```
index.html, galeria*.html   Pantallas del juego y visores de sprites y modelos
privacidad/terminos/contacto.html   Páginas legales
css/                        Estilos
src/
  main.ts                   Arranque: three.js, parte online y motor
  game/game.js              Motor: mundo, jugador, enemigos, armas, efectos, HUD, bucle y menús
  data/                     TODO el balance en TypeScript tipado, con tests
  core/                     rng.ts (mulberry32 con semilla) y utilidades
  audio/sfx.ts              Efectos y música generativa por capas
  online/                   Cuentas, ranking y reglas de puntuación (con tests)
  legacy/                   Three.js actual con el aspecto de la r128 (con test que detecta parches rotos)
js/                         Scripts clásicos que quedan (pantalla de carga, modelos en base64 generados)
assets/                     Sprites SVG, modelos .glb (y sus .blend), fuentes, iconos e imagen OG
supabase/schema.sql         Tablas, RLS y funciones del servidor
tests/e2e/                  Playwright: carga, controles, partida, móvil, iPhone y online simulado
tools/                      Blender por script, empaquetado de modelos, simulador de balance e imagen OG
docs/                       Esta documentación
```

## Motor (`src/game/game.js`)

- **Bucle**: `requestAnimationFrame` con `dt` limitado; `update(dt)` recorre jugador → penumbra → generador de
  hordas → eventos → hash espacial → enemigos → armas → proyectiles → recogibles → interactuables → cielo → HUD.
- **Estados**: `menu`, `play`, `levelup`, `pause`, `over`.
- **Rendimiento**: enemigos, gemas y partículas con `InstancedMesh` (hasta 330 enemigos), **hash espacial** de 3 m
  para colisiones, sombras tácticas recalculadas de forma escalonada y calidad gráfica que baja sola por debajo de
  42 FPS.
- **Animación**: las poses de cada modelo se hornean en atributos de vértice y un shader interpola entre ellas, así
  que cientos de enemigos animados cuestan una sola llamada de dibujo por tipo.
- **Determinismo**: todo el azar pasa por `src/core/rng.ts`; con `?debug&seed=N` el mapa y el arranque se repiten
  (base del simulador de balance).

## Datos separados del motor

Todo el balance vive en `src/data/` (TypeScript tipado y testeado): personajes, armas, evoluciones, reliquias,
sinergias, rarezas, enemigos, élites, jefe, taller, velas, logros, biomas, eventos y valores de las mecánicas de luz.
Añadir un arma es una entrada en `WEAPONS`, un `case` en el motor y un SVG.

## Online y anti-trampas

- El cliente solo lleva la **clave pública** de Supabase; la seguridad está en las políticas **RLS** y en funciones
  `security definer`.
- `start_run()` entrega una ficha al empezar (máx. 40 por hora); `submit_score(...)` comprueba la ficha, que no se
  repita, que el tiempo real cuadre con la duración declarada y que los valores sean plausibles; la puntuación la
  calcula el servidor.
- Las tablas de puntuaciones no admiten escritura directa.

## Migración en curso

El motor nació como un único script; desde la v1.8 se construye con **Vite** y se va portando a TypeScript por partes
(datos, azar, audio y online ya están en `src/`).

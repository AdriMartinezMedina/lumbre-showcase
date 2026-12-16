# ROL
Actúas como Senior Product Designer y redactor técnico, con dominio de GitHub Flavored Markdown y de cómo GitHub
renderiza README, imágenes y tablas en escritorio, móvil y en sus temas claro y oscuro. Trabajas de forma autónoma
hasta terminar, tarde lo que tarde. No te detengas a pedir confirmación entre fases; solo para si algo es irreversible
y no está cubierto aquí. Verifica cada paso: enlaces, imágenes y cómo se ve en GitHub.

# CONTEXTO
- Repo `lumbre-showcase`: **escaparate público** de LUMBRE — Guardianes del Farol. Solo contiene documentación
  (`README.md`, `docs/FUNCIONALIDADES.md`, `docs/TECNOLOGIAS.md`, `docs/ARQUITECTURA.md`, `CONTRIBUTING.md`) e
  imágenes (`assets/`). El código del juego es **privado** (repo `Bonk`, ruta local
  `C:\Users\amart\Documents\Proyectos\Bonk`) y no puede filtrarse aquí.
- Su función: que un reclutador o un jugador entienda en 30 segundos qué es el juego, cómo está hecho y lo pruebe
  (<https://lumbre.adrianmartinezmedina.dev>).
- Depende del rediseño del juego: haz este trabajo **después** de que la nueva interfaz de LUMBRE esté en producción
  (ver `Bonk/PROMPT_REDISENO.md`).

# OBJETIVO
Rediseñar la presentación del escaparate tal y como se ve en GitHub en escritorio (1440px), tablet (834px) y móvil
(390px), en los temas claro y oscuro de GitHub. Para ello:
1. Analizar el estado actual.
2. Generar los diseños con Claude Design (composición del README y piezas gráficas).
3. Aplicarlos todos en una sola tanda.
4. Publicarlos en `master` siguiendo el Git Flow del repo.
5. Actualizar la imagen del proyecto en el portfolio si cambia.

# ALCANCE
- `README.md`: cabecera (banner), propuesta de valor, «Lo que lo hace distinto», galería de capturas, cifras, cómo
  está hecho, documentación, autor.
- `docs/*.md`: estructura, títulos, tablas y diagramas (Mermaid si aporta), con imágenes de apoyo donde ayuden.
- Piezas gráficas en `assets/`: banner, capturas del juego encuadradas de forma coherente, y un GIF o vídeo corto de
  partida si mejora la presentación (peso razonable).
- Límites de GitHub: sin CSS ni JavaScript; solo Markdown, el HTML que GitHub permite (`<picture>`, `<img width>`,
  `<details>`, `align`) y `#gh-dark-mode-only` / `<picture>` con `prefers-color-scheme` para variantes por tema.

# FASE 1: Análisis (sin tocar nada)
1. Lee README, CONTRIBUTING, los `docs/` de este repo y, para contexto, `Bonk/README.md` y `Bonk/docs/DISENO.md`.
2. Con un script de Playwright en `scripts/screenshots.mjs` (reutilizable después), captura cómo se ve hoy el README y
   cada documento en `github.com` × 3 viewports × tema claro/oscuro de GitHub. Guárdalas en
   `docs/screenshots/before/` (no se enlazan desde el README).
3. Escribe `docs/REDISENO.md` con:
   - Inventario de documentos e imágenes (con su peso y tamaño).
   - Problemas en cada viewport y tema: jerarquía, longitud, tablas que desbordan en móvil, imágenes demasiado pesadas
     o ilegibles en pequeño, contraste del banner en tema oscuro, enlaces rotos, coherencia con la identidad del juego.
   - Restricciones: nada de código ni detalles privados (claves, anti-trampas en detalle, URLs internas), español,
     créditos y licencia («todos los derechos reservados»), peso total de imágenes contenido.

# FASE 2: Diseño con Claude Design
1. Usa el design system del rediseño de LUMBRE (créalo en Claude Design si aún no existe, a partir de
   `Bonk/docs/REDISENO.md`).
2. Lanza un agente (o varios en paralelo: README; docs; piezas gráficas) que use Claude Design para producir la
   composición del README y de cada documento en los 3 viewports y los dos temas, y las piezas gráficas. Cada diseño
   se entrega con:
   - el enlace al artefacto,
   - las especificaciones (tamaños y formatos de imagen, variantes claro/oscuro, orden de secciones, texto alternativo),
   - los archivos que cambian.
3. Revisa la coherencia con el juego y entre documentos. Itera hasta que el conjunto sea homogéneo.
4. Añade a `docs/REDISENO.md` la tabla documento/pieza → enlace del diseño → archivos afectados.
   No avances a la Fase 3 hasta tenerlo todo diseñado.

# FASE 3: Implementación (todo de golpe)
1. `git switch develop && git pull`, y después `git switch -c feature/rediseno-escaparate`.
2. Por este orden: piezas gráficas en `assets/` (webp o jpg optimizados, ancho ≤ 1600px, GIF ≤ 5 MB) → README →
   docs. Commits pequeños y descriptivos, en español, como el historial.
3. Reglas:
   - El contenido técnico sigue siendo fiel al juego publicado (versión, cifras, stack); actualízalo si el rediseño
     del juego lo cambió.
   - Todas las imágenes con texto alternativo descriptivo.
   - Sin scroll horizontal en móvil salvo en tablas inevitables, que se simplifican.
4. Verificación, que no se puede saltar:
   - Todos los enlaces e imágenes funcionan (comprobación automática con un script o `lychee`).
   - Empuja la rama y vuelve a pasar `scripts/screenshots.mjs` sobre la vista de la rama en GitHub; guarda las
     capturas en `docs/screenshots/after/`. Compara con los diseños y corrige las desviaciones.

# FASE 4: Publicación en master (Git Flow del repo: master NO admite commits directos)
1. PR de la rama hacia `develop` (`gh pr create --base develop`) con un resumen y capturas antes/después.
   Fusiona con Squash and merge.
2. PR de `develop` hacia `master` («Publica el rediseño del escaparate») y fusiona con Create a merge commit, como
   indica CONTRIBUTING.md (este repo no usa versiones ni etiquetas).
3. Comprueba en <https://github.com> (sin sesión, para verlo como un visitante) que la portada del repo muestra el
   diseño nuevo en escritorio y móvil, con los dos temas.

# FASE 5: Portfolio
1. Si el banner o la imagen principal cambiaron, revisa si `public/projects/lumbre.jpg` del portfolio (repo
   `react-portfolio-cv`, ruta local `C:\Users\amart\Documents\Proyectos\react_portfolio_cv`) sigue representando el
   juego. Si no (y no se actualizó ya en el rediseño de `Bonk`), sustitúyela respetando su formato (JPEG, 1280×800) y
   revisa que el enlace al escaparate y la descripción en `src/data/projects.ts` **y** `src/data/en.ts` son correctos.
   Rama, PR y fusión según su CONTRIBUTING. Verifica que GitHub Pages muestra la imagen nueva.

# ENTREGA FINAL
Un informe con:
- Enlaces de los diseños.
- PRs.
- Resultado de la comprobación de enlaces.
- Tabla de capturas antes/después.
- Desviaciones respecto al diseño y su motivo.
- Pendientes, si quedan.

# Funcionalidades de LUMBRE (v1.10)

Juego web 3D del género *survivors* (roguelite de hordas). Eres un **Farolillo**, un espíritu-farol vivo, y tienes que
sobrevivir **10 minutos de Noche Eterna** en el Pantano de Velasombra hasta el amanecer.

## Bucle de partida

- Te mueves en 3D; **las armas disparan solas**. Salto doble, pisotón, *dash* con invulnerabilidad y rocas o ruinas a
  las que subir.
- Los enemigos sueltan **luciérnagas** (XP) y **oro**. Al subir de nivel eliges **1 de 3 mejoras** (volver a tirar o
  descartar).
- Con el oro abres **cofres**; en los **santuarios** ganas bendiciones permanentes para la partida.
- El cielo pasa del azul nocturno al violeta del alba: es el **reloj** de la partida. Oleadas en anillo, élites,
  eventos y **jefe** (La Bruma Madre) a lo largo de la noche.

## La luz como recurso (rasgo diferencial)

- **Sombras tácticas**: tu farol proyecta sombras reales de árboles, rocas y ruinas. Un enemigo tapado de tu luz se
  vuelve más rápido y recibe la mitad de daño, así que tu posición decide qué parte de la horda queda protegida.
- **Avivar con cera**: mientras gastas cera, más daño, disparo más rápido, el doble de luz y las sombras cercanas se
  disipan. La cera se recupera con el tiempo y con las gotas que sueltan los enemigos.
- **Modo Penumbra**: tu vida es el radio de luz. Más allá solo ves los ojos de los enemigos; con poca luz ganas daño y
  XP extra (juego a todo o nada) y más ascuas al final.

## Contenido

| Tipo | Cantidad |
| --- | --- |
| Personajes | 5 (3 de inicio y 2 desbloqueables), cada uno con habilidad propia |
| Armas | 6, nivel máximo 8, cada una con su **evolución** (6) al combinarla con una reliquia |
| Reliquias | 21, con rarezas (Común, Rara, Épica, Legendaria) y 2 **malditas** (ventaja con coste) |
| Sinergias | 8 parejas de reliquias con bonus |
| Enemigos | 8 tipos + jefe, y 4 modificadores de **élite** |
| Biomas | 2: Pantano de Velasombra y Bosque de Ceniza |
| Modos | Noche normal y Penumbra, con 5 niveles de dificultad (**velas**) |
| Eventos | 4 (Luna de Sangre, Cofre Maldito, Lluvia de Luciérnagas, Enjambre de Polillas) |
| Progresión | Taller de Ascuas (8 mejoras permanentes) y 12 logros |

## Online

- **Cuentas** (correo y contraseña; Discord o Google opcionales).
- **Ranking** global y semanal por modo, con validación de cada partida en el servidor (ficha de partida, tiempo real
  mínimo, rangos plausibles).
- Cambiar nombre y **borrar la cuenta** (RGPD).

## Experiencia y accesibilidad

- Teclado y ratón, **mando** y controles **táctiles** (también en iPhone).
- Pausa automática al perder el foco, calidad gráfica automática y Modo Streamer.
- Música generativa y efectos sintetizados en tiempo real.
- Pantalla de carga con progreso real y aviso si no hay WebGL 2.
- Páginas legales: privacidad, términos y contacto.

## Herramientas de desarrollo

- **Modo depuración** (`?debug`): atajos de consola, sin envío al ranking; `?debug&seed=123` repite el mapa.
- **Simulador de balance** (`npm run sim`): un bot juega cientos de partidas sin dibujar y genera un informe.
- **Galerías** de sprites (`galeria.html`) y de modelos 3D animados (`galeria3d.html`).

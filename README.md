# NIGHTSHIFT — Wrecking Ball Royale

> Hecho con amor por **Titinho**.

Sorteo en directo con formato **battle royale**: pegas la lista de tu comunidad y una bola de demolición va eliminando participantes al azar dentro de una arena circular, hasta que solo queda uno. Pensado para streamers: visual, rápido de preparar y fácil de leer en pantalla.

## Cómo usarlo

1. Abre `index.html` en el navegador (doble clic o `start index.html`).
2. Pega los nombres del chat, uno por línea o separados por comas.
3. Ajusta las opciones:
   - **Evitar duplicados**: ignora nombres repetidos.
   - **No repetir ganadores**: excluye a quien ya haya ganado en la sesión.
   - **Ritmo**: `Cine` (más lento y dramático), `Normal` o `Caos` (rápido).
4. Pulsa **¡SOLTAR LA BOLA!**.
5. Al terminar, puedes copiar el nombre del ganador o lanzar otra ronda.

El botón **Cargar ejemplo** rellena la lista con 12 nombres de prueba. Los participantes aparecen en la arena en cuanto pegas la lista, antes de empezar.

## Qué incluye

- **Arena en perspectiva** con plataforma, borde de peligro, luces, neblina, skyline de Vice City y grúa.
- **Personajes animados** que caminan, cambian de dirección y huyen cuando la bola les apunta.
- **Bola de demolición** colgada de una grúa que se balancea, persigue al objetivo y golpea con impacto, polvo, chispas y temblor de cámara.
- **Zona que se cierra** a medida que caen participantes, como en un battle royale.
- **HUD en directo**: cronómetro, supervivientes, zona segura, última baja y radio de la arena con eventos.
- **Sonido generado en el navegador** (impactos, golpes de viento, cuenta atrás y fanfarria) con botón para silenciar.
- **Final cinematográfico**: cámara cercana, foco de luz, confeti y tarjeta de ganador con botón de copiar.
- **Ranking en vivo** con los nombres que siguen en pie, historial de bajas y hall of fame de la sesión.
- **Diseño responsive** y respeto por `prefers-reduced-motion` en las sacudidas de cámara.

## Cómo se elige al ganador

El ganador se escoge con `crypto.getRandomValues` entre todos los inscritos, con la misma probabilidad para cada uno. La carrera de la bola es una representación visual de esa selección, no una competición con ventaja para nadie.

## Personalización rápida

Todo está en `index.html`:

- **Colores**: variables CSS al inicio (`--pink`, `--orange`, `--lime`, `--cyan`).
- **Textos**: hero, nombre del evento y mensajes de la radio.
- **Ritmo por defecto**: atributo `selected` del `<select id="paceSelect">`.
- **Duración de las rondas**: constante `base` dentro de `eliminateOne()`.
- **Densidad de la arena**: función `personSize()` y el tamaño mínimo/máximo de los personajes.

## Notas

- No usa imágenes externas: el skyline, la grúa, la bola y los personajes están dibujados con CSS y SVG. Solo el logo de Titinho (`assets/titinho.png`) y las tipografías de Google Fonts (con fuentes de sistema como respaldo) son archivos externos.
- No guarda datos ni requiere servidor. Todo ocurre en el navegador.

## Créditos

- Idea, diseño y desarrollo: **Titinho**.
- Logo: `assets/titinho.png`, usado como avatar del pie de página y favicon.
- Tipografías: Barlow Condensed, DM Sans y DM Mono (Google Fonts).

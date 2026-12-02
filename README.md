# Ruleta de la Calidad

Juego interactivo para la Feria de Calidad de Ingeniería de Manufactura: una ruleta de temas con preguntas de opción múltiple a nivel operador, timer tipo torre Andon, equipos, comodines y ranking.

Todo está en un solo archivo (`index.html`), sin instalación ni servidor.

## Cómo usarla

- **Directo en la computadora:** descarga `index.html` y ábrelo con Chrome o Edge.
- **En línea con GitHub Pages:** en el repositorio ve a *Settings → Pages*, en *Source* elige *Deploy from a branch*, rama `main` y carpeta `/ (root)`, y guarda. En un par de minutos queda publicada en `https://erikbandall.github.io/ruletacalidaddana/`.

## Modos de juego

- **Por equipos:** de 2 a 6 equipos, con rondas y segundos por pregunta configurables (10, 15, 20, 30, 45 o 60 s). Si un equipo falla, otro puede ganar la mitad de los puntos con un rebote.
- **Reto rápido (stand):** cada visitante gira 5, 8 o 10 veces. Gana 100 pts por acierto más un bono por rapidez y entra al ranking del día.
- **Casillas especiales:** DOBLE ×2 y PIERDE TURNO. Cada equipo o jugador tiene un comodín 50/50.

Atajos de teclado: **Espacio** gira, **1–4** o **A–D** responden, **Enter** continúa.

## Temas incluidos

5S · Calidad en mi estación · Poka-Yoke · Herramientas de calidad · Medición · Mi hoja de trabajo · Ejes traseros · Ejes delanteros · Barras cardán (57 preguntas).

## Editar preguntas

Usa el botón **Preguntas** dentro de la app. Formato:

```
# Nombre del tema
¿Pregunta? | *Respuesta correcta | Opción | Opción | Opción | > Explicación opcional
```

- `#` inicia un tema.
- Las opciones van separadas con `|` (de 2 a 4).
- La correcta lleva `*`.
- La explicación opcional lleva `>`.

Para que los cambios queden para todos, también se pueden editar directamente en `index.html`, dentro de la constante `SAMPLE`.

## Inicio de sesión

Al abrir la página aparece una pantalla de acceso con dos perfiles:

- **Jugador:** escribe su nombre (y, si quiere, su número de empleado) y entra directo a una partida individual. No ve los botones de configuración ni de edición. Al terminar, la sesión se cierra para el siguiente jugador.
- **Organizador:** entra con PIN. Puede configurar el juego, editar el contenido y borrar el ranking. **El PIN de fábrica es `1234`**: cámbialo en *Nuevo juego → Nuevo PIN de organizador* en la computadora que se usará en la feria.

> Es un control de acceso sencillo para la feria, no una medida de seguridad: el código es visible en el repositorio y el PIN se guarda solo en el navegador.

## Notas

- Los cambios hechos desde la app, el logo y el ranking se guardan solo en el navegador donde se hicieron.
- El logo se carga desde *Nuevo juego → Cargar logo*.

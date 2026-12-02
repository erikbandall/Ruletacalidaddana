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

Al abrir la página se pide usuario y contraseña de administrador. Una vez dentro, todo funciona igual.

- **Usuario:** `admin`
- **Contraseña de fábrica:** `1234`. Cámbiala en *Nuevo juego → Cambiar contraseña de administrador*, en la computadora que se usará en la feria.
- La sesión se mantiene mientras la pestaña esté abierta; el botón **Cerrar sesión** vuelve a pedir el acceso.

> Es un control de acceso sencillo para la feria, no una medida de seguridad: el código es visible en el repositorio y la contraseña se guarda solo en el navegador.

## Base de datos (Turso)

La página puede guardar todo en una base de datos [Turso](https://turso.tech). Así no se pierde nada al cambiar de computadora o borrar el navegador.

**1. Crear la base y el token** (con el [CLI de Turso](https://docs.turso.tech/cli/introduction)):

```bash
turso db create feria-calidad
turso db show feria-calidad --url      # libsql://feria-calidad-TU-ORG.turso.io
turso db tokens create feria-calidad   # token de lectura y escritura
```

También se puede hacer desde el panel web de Turso.

**2. Conectar:** inicia sesión y en *Nuevo juego → Base de datos Turso* pega la URL y el token. Luego toca **Conectar y probar**. Las tablas se crean solas. La ruleta y el memorama pueden usar la misma base.

**3. Guardar la conexión para cualquier computadora (recomendado):** la URL y el token se guardan en el navegador, y cada dirección o computadora nueva empieza sin ellos. Para no volver a pegarlos:

1. Cambia la contraseña de administrador por una de al menos 8 caracteres.
2. En el recuadro de Turso, en *Guardar la conexión en el repositorio (cifrada)*, escribe esa contraseña y toca **Generar conexión cifrada**.
3. Copia el texto y pégalo como contenido completo de `conexion.json` en este repositorio. Al guardar, Vercel o GitHub Pages publican de nuevo.

Desde ese momento, en cualquier computadora basta con iniciar sesión (`admin` y tu contraseña) para entrar y conectarse a Turso. El archivo está cifrado con AES-256 y solo se abre con la contraseña. Si `conexion.json` existe, la contraseña de fábrica deja de funcionar. Si cambias la contraseña, genera y guarda el archivo otra vez.

**Qué se guarda**

- `ajustes`: preguntas, nombre del evento y logo.
- `respuestas`: cada pregunta contestada (equipo o jugador, tema, pregunta, respuesta, si fue correcta, puntos y segundos).
- `partidas`: cada partida terminada (modo, jugador o equipo ganador, puntaje, aciertos, intentos, duración y fecha). El ranking del día se calcula de aquí. "Borrar ranking" solo oculta las partidas, no las elimina.
- `accesos`: cada inicio y cierre de sesión.

Si se cae el internet, los registros se guardan en el navegador y se envían solos al reconectar. El indicador del encabezado muestra el estado.

**Consultas útiles** (en `turso db shell feria-calidad`):

```sql
-- Partidas del día
SELECT app, modo, jugador, puntaje, aciertos, total, intentos, duracion_s, fin
FROM partidas WHERE fecha = date('now','localtime') ORDER BY fin;

-- Preguntas que más se fallan
SELECT tema, pregunta, COUNT(*) AS veces, ROUND(100.0*SUM(correcta)/COUNT(*)) AS pct_aciertos
FROM respuestas WHERE respuesta <> '(rebote)'
GROUP BY tema, pregunta ORDER BY pct_aciertos, veces DESC LIMIT 20;
```

> **Seguridad:** el token se guarda en el navegador de la computadora donde lo capturaste, no en este repositorio. Nunca lo escribas en el código, porque el repositorio es público. Con el token, cualquiera puede leer y modificar la base: úsala solo para la feria y revoca el token al terminar (`turso db tokens invalidate feria-calidad`).
>
> La conexión funciona desde GitHub Pages o abriendo el archivo en la computadora.

## Logo

Para que el logo aparezca siempre, en cualquier computadora, súbelo al repositorio con el nombre **`logo.png`**, junto a `index.html`. En GitHub se hace con *Add file → Upload files*. La página lo carga sola. Un logo cargado desde la app con *Cargar logo* tiene prioridad, pero solo se ve en ese navegador o en Turso si está conectado.

## Notas

- Los cambios hechos desde la app, el logo y el ranking se guardan solo en el navegador donde se hicieron.
- El logo se carga desde *Nuevo juego → Cargar logo*.

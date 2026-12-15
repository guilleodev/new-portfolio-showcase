<p align="center">
  <a href="https://guilleodev.netlify.app/">
    <img src="docs/readme/portada.png" alt="Portada del portfolio con la terminal interactiva" width="80%">
  </a>
</p>

<h1 align="center">🖥️ GuilleODEV: Portfolio</h1>

<p align="center">
  <strong>Un portfolio que se lee, se maneja desde una terminal y se puede destruir</strong>
</p>

<p align="center">
  Terminal interactiva | Proyectos | Modo destrucción
</p>

<p align="center">
  <a href="https://guilleodev.netlify.app/"><strong>🌐 Ver portfolio</strong></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Versión-2.0_-67E8F9" alt="Versión 2.0">
  <img src="https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white" alt="HTML5">
  <img src="https://img.shields.io/badge/CSS3-1572B6?logo=css&logoColor=white" alt="CSS3">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black" alt="JavaScript">
  <img src="https://img.shields.io/badge/Canvas_API-0B1218" alt="Canvas API">
  <img src="https://img.shields.io/badge/Web_Audio_API-0B1218" alt="Web Audio API">
  <img src="https://img.shields.io/badge/Claude-D97757?logo=claude&logoColor=white" alt="Claude">
</p>

Soy **Guillermo Redondo**, desarrollador FullStack especializándome en **Inteligencia Artificial y Big Data** en Málaga, y este es mi portfolio personal. Puedes leerlo como una web normal, manejarlo desde una **terminal interactiva** o, si te atreves, **destruirlo por completo**.

> **Nota:** Este repositorio es solo de presentación. El código fuente del portfolio es privado, código a petición, aquí encontrarás capturas y GIF del resultado.

> **✨ Novedad de la versión 2.0:** el modo destrucción se ha mejorado, incorporando un personaje en pixel art, tres armas, inventario, experiencia y una transformación del retrato ASCII de la terminal en el propio personaje. [Míralo antes y ahora](#-de-la-versión-10-a-la-20).

## ⌨️ Terminal interactiva

Quería que la terminal no fuera decorativa, sino otra forma de recorrer mi portfolio. Por eso tiene autocompletado, sugerencias cuando te equivocas, historial y comandos clicables para usarla también desde el móvil.

<p align="center">
  <img src="docs/readme/terminal.gif" alt="Uso de la terminal: comandos help y ls, cambio de color y whoami" width="80%">
</p>

<p align="center">
  <em>Comandos, cambios de color y respuestas en tiempo real</em>
</p>

| Comando              | Qué hace                                |
| -------------------- | --------------------------------------- |
| `help`               | Muestra los comandos principales        |
| `projects`           | Lista los proyectos con sus enlaces     |
| `about` · `skills`   | Perfil y tecnologías                    |
| `filter personal`    | Filtra los proyectos por categoría      |
| `open steam`         | Lleva a un proyecto concreto            |
| `theme purple`       | Cambia el color de la página            |
| `customize`          | Muestra las opciones de personalización |
| `ls` · `cat` · `pwd` | Comandos clásicos                       |
| `destroy`            | Inicia el modo destrucción              |

## 🗂️ Proyectos

Aquí reúno una selección de mis proyectos académicos del Máster, personales (datos y desarrollo web) y de diseño, con su portada, una descripción breve, tecnologías, enlaces y filtros por categoría (Academic, Personal y Design). Las tarjetas son compactas, en tres columnas, para recorrerlas sin tanto scroll.

<p align="center">
  <img src="docs/readme/proyectos.gif" alt="Navegación por los proyectos: tarjetas, filtros por categoría y scroll" width="80%">
</p>

<p align="center">
  <em>Tarjetas de proyecto y filtros por Academic, Personal y Design</em>
</p>

## 🎨 Personalización

He incluido tres colores a un clic desde `~/color`, o desde la terminal. Tu elección se guarda para la siguiente visita.

<p align="center">
  <img src="docs/readme/colores.gif" alt="Cambio de color de la página entre cian, verde y morado" width="80%">
</p>

<p align="center">
  <em>Toda la web cambia de color al momento</em>
</p>

## 💥 Modo destrucción

He convertido mi portfolio en un juego. Pulsa la tecla `destroy` de la terminal (o ejecuta `./destroy.sh`) y vuelve a pulsarla para confirmar: el retrato ASCII del terminal se transforma en pixel art, se hace pequeño y se convierte en el muñeco, que rompe la terminal desde dentro. Toda la web se convierte en el nivel.

<p align="center">
  <img src="docs/readme/juego-v2.gif" alt="Modo destrucción 2.0: el retrato ASCII se transforma en pixel art y en el personaje, que rompe la terminal y destroza la web" width="80%">
</p>

<p align="center">
  <em>De retrato ASCII a personaje, y de la terminal rota a la restauración de la página</em>
</p>

- **Una entrada con transformación:** una línea de barrido convierte el retrato ASCII en pixel art, y ese mismo dibujo se encoge hasta ser el personaje antes de romper la terminal.
- **Personaje en pixel art:** sprites animados con jetpack, inercia y balanceo en el aire, con sus armas, balas y explosiones también en pixel art.
- **Tres armas que se ganan jugando:** pistola, escopeta al 30 % de destrucción y lanzacohetes al 65 %, con inventario para cambiar de arma.
- **Experiencia y vida:** cada bloque roto suma XP, y las imágenes, los cristales y los botones muestran una barra de vida mientras aguantan.
- **Mi portfolio es el escenario:** se camina sobre el texto y las tarjetas, y las plataformas desaparecen al romperse.
- **Destrucción real:** las letras salen volando, las imágenes y tarjetas pierden trozos y las portadas estallan como cristal.
- **Restauración animada:** el muñeco vuelve al agujero y la página se recompone sin recargar.

| Acción             | Ordenador                     | Móvil                         |
| ------------------ | ----------------------------- | ----------------------------- |
| Moverse            | `A` `D` o flechas             | Joystick izquierdo            |
| Saltar y jetpack   | `W` o `Espacio`, mantén       | Joystick izquierdo, arriba    |
| Bajar              | `S`                           | Joystick izquierdo, abajo     |
| Apuntar y disparar | Ratón y clic                  | Joystick derecho              |
| Cambiar de arma    | Rueda del ratón o `1` `2` `3` | Tocar su hueco del inventario |
| Silenciar          | `M`                           | Botón de sonido               |
| Salir              | `Esc`                         | Botón de restaurar            |

<p align="center">
  <em>¿Y al llegar al 100 %? Eso tendrás que descubrirlo tú...</em>
</p>

### 🆚 De la versión 1.0 a la 2.0

La versión 1.0 ya permitía romper el portfolio con un muñeco y una sola arma. La 2.0 rehace el modo destrucción por completo:

<table align="center">
  <tr>
    <td align="center">
      <img src="docs/readme/juego-v1.gif" alt="Modo destrucción en la versión 1.0" width="100%">
      <br>
      <em>Versión 1.0</em>
    </td>
    <td align="center">
      <img src="docs/readme/juego-v2.gif" alt="Modo destrucción en la versión 2.0" width="100%">
      <br>
      <em>Versión 2.0</em>
    </td>
  </tr>
</table>

|            | Versión 1.0                           | Versión 2.0                                                     |
| ---------- | ------------------------------------- | --------------------------------------------------------------- |
| Personaje  | Muñeco articulado dibujado por código | Sprites en pixel art de mi propio personaje                     |
| Armas      | Una                                   | Tres, que se desbloquean según se destruye                      |
| Progreso   | Porcentaje de destrucción             | Porcentaje, XP flotante, inventario y barras de vida            |
| Entrada    | La terminal se rompe de golpe         | El retrato ASCII se transforma en pixel art y en el muñeco      |
| Activación | `./destroy.sh` y confirmar            | Tecla `destroy` en la terminal, con confirmación por doble clic |

## 📈 Contribuciones en GitHub

He integrado un gráfico propio con mi actividad del último año, que se actualiza solo y adopta el color elegido en la página.

<p align="center">
  <img src="docs/readme/contribuciones.png" alt="Gráfico de contribuciones de GitHub" width="80%">
</p>

<p align="center">
  <em>Actividad del último año, integrada en la temática de la web</em>
</p>

## 📱 Versión móvil

He adaptado toda la web a pantallas pequeñas, terminal y modo destrucción incluidos.

<p align="center">
  <img src="docs/readme/movil.gif" alt="Scroll por todo el portfolio en un móvil" width="300">
</p>

<p align="center">
  <em>Recorrido completo por la versión móvil</em>
</p>

## 🔍 Aspectos destacados

Lo que más destaco de este proyecto:

- **26 comandos** en una terminal con autocompletado, sugerencias e historial.
- **0 frameworks:** todo está escrito con HTML, CSS y JavaScript puro.
- **Sonido generado por código:** el juego no usa un solo archivo de audio.
- **Calidad automática:** el juego ajusta sus efectos al rendimiento de cada dispositivo.
- **Dos joysticks táctiles** para jugar en móvil con una mano en cada lado.
- **Pixel art propio:** el personaje, las armas, los efectos y la transformación del retrato salen de ilustraciones que he preparado y recortado para el juego.
- **Carga bajo demanda:** los recursos del juego solo se descargan cuando alguien se acerca al botón `destroy`, y si fallan, el juego sigue funcionando con la versión sencilla.

> **Nota:** El modo destrucción solo ocurre en el navegador de quien juega: al restaurar, la página vuelve a su estado original. Mis contribuciones se obtienen de la API pública [github-contributions-api](https://github.com/grubersjoe/github-contributions-api).

## 📌 Sobre este proyecto

Proyecto realizado como portfolio donde reúno mi trayectoria, experiencia, una terminal interactiva y un pequeño juego.

<br>
<div align="center">
  <i>Hecho por</i>
  <br>
  <a href="https://github.com/guilleodev">
    <img src="https://raw.githubusercontent.com/guilleodev/guilleodev/main/guilleODEVWhite-transparent.png" alt="guilleODEV" width="125">
  </a>
</div>

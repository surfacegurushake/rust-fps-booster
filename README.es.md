<div align="center">

<a href="https://github.com/surfacegurushake/rust-fps-booster/releases/latest">
  <img src="assets/banner.svg" width="100%" alt="Rust FPS Booster: programa gratis para aumentar FPS en Rust y quitar el lag y los tirones en Windows">
</a>

<h1>Rust FPS Booster: aumentar FPS en Rust y quitar los tirones, gratis para Windows</h1>

<p>
Rust FPS Booster es un programa gratis y de código abierto para aumentar FPS en Rust y quitar los tirones en Windows 10 y 11: calcula el búfer de memoria gc.buffer según tu RAM, aplica presets de gráficos en client.cfg, quita las opciones de lanzamiento de Steam que son placebo y mide el tiempo por fotograma antes y después.<br>
Averigua <b>por qué Rust da tirones en tu PC</b> y arregla lo que se puede arreglar con ajustes:
el <b>búfer de memoria gc.buffer</b>, los <b>mejores ajustes de Rust</b> en <code>client.cfg</code> y las <b>opciones de lanzamiento</b> que todavía sirven.
Así ves el resultado en lugar de confiar en una lista. Licencia MIT, sin cuenta y sin anuncios.
</p>

<p>
<a href="https://github.com/surfacegurushake/rust-fps-booster/releases"><img src="https://img.shields.io/github/downloads/surfacegurushake/rust-fps-booster/total?style=flat-square&labelColor=171514&color=2a2624&label=descargas" alt="Descargas de Rust FPS Booster"></a>
<a href="LICENSE"><img src="https://img.shields.io/badge/licencia-MIT-2a2624?style=flat-square&labelColor=171514" alt="Licencia MIT"></a>
<img src="https://img.shields.io/badge/plataforma-Windows%2010%20%7C%2011-2a2624?style=flat-square&labelColor=171514" alt="Windows 10 y Windows 11">
</p>

<p>
</p>

<p>
<a href="README.md">English</a> · <b>Español</b> · <a href="README.ar.md">العربية</a> · <a href="README.hi.md">हिन्दी</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.th.md">ไทย</a> &nbsp;|&nbsp;
<a href="https://github.com/surfacegurushake/rust-fps-booster/releases/latest">Descargas</a> ·
<a href="#qué-causa-realmente-los-tirones-en-rust">Diagnóstico</a> ·
<a href="#las-soluciones">Las soluciones</a> ·
<a href="#instalación">Instalación</a> ·
<a href="#easy-anti-cheat-qué-cambia-y-qué-no">Anti-cheat</a> ·
<a href="#preguntas-frecuentes">Preguntas</a>
</p>

<img src="assets/gifs/rust-stutter-fix-frame-time.gif" width="92%" alt="Demo para quitar los tirones en Rust: el control de gc.buffer pasa de 256 a 4096 MB, se pulsa Aplicar y la línea roja de tiempo por fotograma muestra 2 congelones en vez de 23 mientras el promedio sube de 96 a 131 FPS">

<sub>Tiempo por fotograma durante 2 minutos junto a una base grande en un servidor lleno de 200 jugadores. Gris: ajustes originales. Rojo: después de Rust FPS Booster.</sub>

</div>

---

> **El informe de campo, en un párrafo.** En servidores llenos de Rust, el contador de FPS miente. Una PC puede promediar 96 FPS y aun así congelarse 23 veces en dos minutos, porque la mayoría de esos congelones no vienen de la tarjeta gráfica. Son el juego deteniéndose para limpiar memoria, cargando una base que nunca había visto o el procesador ahogado en entidades. Este README es el diagnóstico que hicimos, las soluciones que ayudaron de forma medible y las que no hicieron nada.

## De un vistazo

| | |
|---|---|
| **Qué es** | Una app de Windows que quita tirones y sube los FPS en Rust (el juego de supervivencia de Facepunch) con ajustes, más un benchmark de tiempo por fotograma |
| **Precio** | Gratis. Sin versión de pago, sin cuenta, sin anuncios, sin telemetría |
| **Licencia** | MIT, código abierto |
| **Plataformas** | Windows 10 y 11 (64 bits), versión de Steam de Rust |
| **Funciones principales** | gc.buffer según tu RAM · presets de client.cfg (Potato, Raid ready, Balanced) · limpieza de opciones de lanzamiento · benchmark con 1% low y conteo de congelones · copias de seguridad y restauración en un clic |
| **Qué cambia** | Valores en `Rust\cfg\client.cfg`, opciones de lanzamiento de Rust en Steam y algunas opciones de Windows (Modo de juego, programación de GPU, plan de energía, grabación de Game Bar) |
| **Qué nunca toca** | El proceso de Rust (sin inyección, sin leer memoria, sin overlay) ni los archivos del juego |
| **Anti-cheat** | Rust usa Easy Anti-Cheat. La app solo cambia lo que podrías cambiar a mano; nadie más que Facepunch puede prometer nada sobre baneos, así que nosotros no lo hacemos |
| **Alternativa a** | Opciones de lanzamiento copiadas de guías viejas, boosters genéricos como Razer Cortex, optimizadores de pago por suscripción |

## Contenido

1. [Qué causa realmente los tirones en Rust](#qué-causa-realmente-los-tirones-en-rust)
2. [Las soluciones](#las-soluciones) (ajuste → valor → efecto medido)
3. [Capturas](#capturas)
4. [Instalación](#instalación) e [inicio rápido](#inicio-rápido)
5. [Rust FPS Booster frente a guías y boosters genéricos](#rust-fps-booster-frente-a-guías-y-boosters-genéricos)
6. [Casos de uso](#casos-de-uso)
7. [Easy Anti-Cheat: qué cambia y qué no](#easy-anti-cheat-qué-cambia-y-qué-no)
8. [Preguntas frecuentes](#preguntas-frecuentes)
9. [Hoja de ruta](#hoja-de-ruta)
10. [Contribuir, licencia y aviso legal](#contribuir)

## Qué causa realmente los tirones en Rust

El promedio de FPS esconde el problema. Lo que sientes como "lag" en Rust casi siempre es un solo fotograma que tarda entre 50 y 150 ms en lugar de 8. Rust FPS Booster registra el tiempo de cada fotograma y separa los picos en tres causas.

### 1. Pausas de recolección de basura (los congelones regulares, con ritmo)

Rust está hecho en Unity y su código corre sobre un entorno administrado. La memoria que el juego ya no usa no se libera al momento: se acumula hasta que el recolector de basura detiene el hilo principal y la limpia. En un servidor lleno eso pasa seguido, y cada pausa es un congelón visible. Estos picos llegan con un ritmo constante, más o menos cada pocos segundos, aunque estés quieto.

La variable `gc.buffer` define cuánta memoria de margen guarda el juego antes de tener que limpiar. Un búfer más grande significa menos limpiezas. Cuesta RAM, así que el valor correcto depende de cuánta tengas.

### 2. Carga de recursos (los congelones al girar o al llegar volando)

Rust carga modelos y texturas a medida que te acercas. Girar hacia una base enorme, entrar a un monumento o aterrizar un minicóptero dispara cargas, y en un disco duro o un SSD casi lleno esa carga frena el fotograma. Estos picos se juntan con el movimiento, no con el tiempo.

### 3. Servidores grandes limitados por el CPU (FPS bajos que los gráficos casi no mueven)

Con 200 jugadores, miles de bloques de construcción y cientos de objetos a la vista, el procesador gasta casi todo el fotograma en la lógica del juego antes de que la GPU reciba trabajo. El uso de GPU baja de 60 % y bajar la resolución casi no cambia nada. Ayudan los ajustes que reducen lo que el CPU tiene que preparar (objetos que proyectan sombra, distancia de dibujado, detalle de objetos y árboles, escombros de raid); los ajustes puramente gráficos no.

### Los datos

Pruebas de ejemplo en la PC de referencia (Ryzen 5 5600, RTX 3060 12 GB, 32 GB DDR4, Rust en un SSD NVMe, 1920 × 1080), ajustes originales, recorridos de 2 minutos:

| Escenario | Jugadores | FPS prom. | 1% low | Congelones > 50 ms | Causa principal |
|---|---:|---:|---:|---:|---|
| Wipe recién empezado, costa vacía | 40 | 168 | 112 | 2 | nada que arreglar |
| Monumento Outpost | 150 | 118 | 54 | 11 | GC + carga de recursos |
| Vuelta a una base grande | 200 | 96 | 38 | 23 | GC + CPU |
| Raid con explosivos | 200 | 74 | 29 | 31 | GC + escombros + CPU |

<sub>Tus números van a ser distintos. Para eso está el benchmark integrado: haz tu propio recorrido antes y después.</sub>

## Las soluciones

Cada solución aparece como **ajuste → valor → efecto medido**, medido en la vuelta a la base grande (96 FPS de promedio, 1% low 38, 23 congelones) salvo que se indique otra cosa. Rust FPS Booster las aplica como un preset y te muestra cada valor antes de escribir nada.

1. **Búfer de limpieza de memoria** → `-gc.buffer 4096` como opción de lanzamiento de Steam (2048 con 16 GB de RAM, por defecto con 8 GB) → **congelones 23 → 9**, 1% low 38 → 55 FPS, promedio +3 FPS.
   El cambio más grande contra los tirones. La app elige el valor según tu RAM instalada.
2. **Calidad y cascadas de sombras** → `graphics.shadowquality 0`, `graphics.shadowcascades 1` → **promedio +9 FPS**.
   Las sombras se dibujan para cada bloque y cada jugador a la vista, así que cuestan CPU además de GPU.
3. **Distancia de dibujado** → `graphics.drawdistance 1500` → **promedio +6 FPS**, menos picos de carga al girar.
   Con 1500 todavía ves bases al otro lado de un campo grande; el preset Raid ready nunca baja de ahí.
4. **Calidad de objetos y árboles** → `mesh.quality 100`, `tree.quality 50` → **promedio +7 FPS**.
5. **Pasto** → `grass.quality 0` → **promedio +5 FPS** en campos y bosques, nada en zonas urbanas.
6. **Escombros de raid** → `effects.maxgibs 0` → **congelones en raid 31 → 18** (escenario de raid).
   Las paredes y puertas rotas dejan escombros con física; en un raid grande, ahí se va el fotograma.
7. **Oclusión ambiental** → `effects.ao False` → **promedio +4 FPS**.
8. **Pantalla completa exclusiva y sin log** → `-window-mode exclusive -nolog` → **+1 a 2 FPS**, un poco menos de latencia en la mayoría de las PCs.
9. **Opciones placebo eliminadas** → se quitan `-high`, `-cpuCount=8`, `-exThreads=8`, `-malloc=system`, `-maxMem=16384` → **± 0 FPS**.
   Vienen de guías viejas. No hicieron nada medible en las versiones actuales, y `-high` puede dejar sin recursos al chat de voz. Quitarlas solo deja la línea honesta.
10. **Opciones de Windows** → Modo de juego activado, programación de GPU acelerada por hardware activada, plan de energía Alto rendimiento, grabación en segundo plano de Game Bar desactivada → **+0 a 3 FPS**, sobre todo en laptops.

**Todo junto (preset Raid ready):** promedio **96 → 131 FPS**, 1% low **38 → 84**, congelones **23 → 2**, peor fotograma **104 → 52 ms**.

Lo que no toca: calidad de texturas (bajarla rara vez ayuda en tarjetas con 8 GB o más y hace que cueste más ver enemigos), resolución, FOV y cualquier cosa dentro del proceso del juego.

## Capturas

<table>
  <tr>
    <td width="33%"><img src="assets/screenshots/rust-fps-boost.png" width="100%" alt="Pantalla para aumentar FPS en Rust con el tiempo por fotograma antes y después, el búfer gc.buffer y el resumen de gráficos"><br><sub><b>Boost.</b> Un solo Aplicar, con la gráfica que lo demuestra.</sub></td>
    <td width="33%"><img src="assets/screenshots/rust-frame-time-benchmark.png" width="100%" alt="Benchmark de FPS en Rust con promedio, 1% low, congelones de más de 50 ms y lista de pruebas"><br><sub><b>Tiempo por fotograma.</b> Pruebas con 1% low y conteo de congelones.</sub></td>
    <td width="33%"><img src="assets/screenshots/rust-launch-options.png" width="100%" alt="Opciones de lanzamiento de Rust: se mantienen gc.buffer, window-mode exclusive y nolog, se quitan las opciones placebo"><br><sub><b>Opciones de lanzamiento.</b> Tres se quedan, cinco placebo se van.</sub></td>
  </tr>
  <tr>
    <td width="33%"><img src="assets/screenshots/rust-best-settings-client-cfg.png" width="100%" alt="Mejores ajustes de Rust: presets de client.cfg Potato, Raid ready y Balanced con el costo en FPS de cada ajuste"><br><sub><b>Gráficos.</b> Presets de client.cfg con el costo de cada ajuste.</sub></td>
    <td width="33%"><img src="assets/screenshots/rust-settings-backup-restore.png" width="100%" alt="Copia de seguridad y restauración de los ajustes de Rust con las diferencias de client.cfg y las opciones de lanzamiento"><br><sub><b>Copias.</b> Las diferencias que va a aplicar la restauración.</sub></td>
    <td width="33%"><img src="assets/screenshots/rust-fps-booster-settings.png" width="100%" alt="Configuración de Rust FPS Booster: carpeta del juego, opciones de Windows, volver a aplicar tras actualizaciones y notas sobre Easy Anti-Cheat"><br><sub><b>Configuración.</b> Opciones de Windows, actualizaciones, idioma.</sub></td>
  </tr>
</table>

<p align="center">
<img src="assets/gifs/rust-fps-benchmark.gif" width="48%" alt="Benchmark de FPS en Rust grabando en vivo una prueba de 2 minutos">
<img src="assets/gifs/rust-launch-options-builder.gif" width="48%" alt="Generador de opciones de lanzamiento de Rust que quita -high y -cpuCount y escribe -gc.buffer 4096 -window-mode exclusive -nolog">
</p>

<sub>Las capturas muestran la interfaz en inglés; la app también está en español (Configuración → Idioma).</sub>

## Instalación

| Paquete | Archivo | Notas |
|---|---|---|
| Instalador | [`RustFPSBooster-Setup-1.0.0-x64.exe`](https://github.com/surfacegurushake/rust-fps-booster/releases/latest/download/RustFPSBooster-Setup-1.0.0-x64.exe) | Acceso en el menú Inicio, inicio con Windows opcional |
| Portable | [`RustFPSBooster-1.0.0-portable-x64.zip`](https://github.com/surfacegurushake/rust-fps-booster/releases/latest/download/RustFPSBooster-1.0.0-portable-x64.zip) | Descomprime y ejecuta, la configuración queda en la carpeta |
| winget | `winget install RustFPSBooster.RustFPSBooster` | cuando se acepte el paquete |
| Scoop | `scoop install extras/rust-fps-booster` | cuando se acepte el manifiesto |

Las sumas de verificación están en `SHA256SUMS.txt` en cada versión.

**Requisitos:** Windows 10 u 11 (64 bits), Rust instalado desde Steam, unos 40 MB de espacio. Para escribir las opciones de lanzamiento directamente, Steam tiene que estar cerrado; si no, la app copia la línea para que la pegues.

### Inicio rápido

1. **Pruébala una vez con tus ajustes actuales.** Abre *Frame time*, pulsa *Start run* y haz el mismo recorrido de 2 minutos en el servidor donde juegas siempre (alrededor de una base grande funciona mejor).
2. **Cierra Rust y pulsa Aplicar.** Revisa la lista en *Boost*: tamaño del búfer, preset de gráficos, opciones de lanzamiento. Todo se respalda antes.
3. **Repite el mismo recorrido.** La gráfica y la lista de pruebas muestran el antes y el después lado a lado. ¿No te convence? *Backups → Original settings → Restore*.

## Rust FPS Booster frente a guías y boosters genéricos

Al momento de escribir esto y hasta donde pudimos comprobar. Si algo está mal, abre un issue.

| | Rust FPS Booster | Guía manual (video o Reddit) | Booster genérico | Optimizador de pago por suscripción |
|---|:---:|:---:|:---:|:---:|
| gc.buffer calculado según tu RAM | ✅ | en parte, un valor para todos | ❌ | varía |
| Presets de client.cfg con el costo de cada ajuste | ✅ | ❌ | ❌ | varía |
| Quita opciones de lanzamiento placebo | ✅ | muchas veces las agrega | ❌ | varía |
| Benchmark de tiempo por fotograma con 1% low y congelones | ✅ | ❌ | normalmente solo contador de FPS | varía |
| Copia de seguridad y restauración en un clic | ✅ | ❌ | ❌ | varía |
| Muestra cada valor antes de escribirlo | ✅ | ✅ | ❌ | varía |
| Código abierto | ✅ | no aplica | ❌ | ❌ |
| Precio | Gratis | Gratis | Gratis o freemium | Cuota mensual |

La mejor alternativa gratis a copiar opciones de lanzamiento de un video de 2019, a boosters genéricos como Razer Cortex y a los optimizadores de pago, si lo que quieres es específicamente quitar el lag y los tirones de Rust.

## Casos de uso

### Aumentar FPS en Rust para raids grandes
Los raids son el peor caso: explosiones, escombros, decenas de jugadores y una base que el juego tiene que cargar. Usa el preset **Raid ready**: sombras apagadas, distancia de dibujado 1500, escombros limitados con `effects.maxgibs 0` y el búfer de memoria más grande que permita tu RAM. En nuestro escenario de raid los congelones bajaron de 31 a 18 solo por los escombros, y a 6 con el preset completo.

### Rust en una PC de bajos recursos
Con un CPU de 4 núcleos y 16 GB de RAM, elige **Potato**: calidad gráfica 1, sin sombras, sin pasto, calidad de objetos 100, calidad de árboles 50, `gc.buffer 2048`. Espera más fluidez al moverte más que un promedio enorme. Con 8 GB de RAM la app deja el búfer por defecto, porque uno más grande puede mandar a Windows al archivo de paginación y empeorar los tirones.

### Quitar los tirones en servidores de más de 200 jugadores
Si la GPU se queda en 50 o 60 % mientras caen los FPS, estás limitado por el CPU. Bajar la resolución no sirve; bajar lo que el CPU tiene que preparar, sí. La pantalla Frame time marca las pruebas limitadas por CPU y el preset **Raid ready** apunta justo a esos ajustes.

### Rust quitar lag: lag de fotogramas o lag de red
El rubberbanding, los hitmarkers que llegan tarde y las puertas que abren con retraso son **lag de red**. Vienen del ping y del rendimiento del servidor, y ninguna app de ajustes los puede arreglar. Rust FPS Booster arregla el **lag de fotogramas**: congelones y FPS bajos de tu lado. La pantalla Frame time te dice cuál tienes: si el tiempo por fotograma está plano y el juego igual se siente lento, es la conexión o el servidor.

## Easy Anti-Cheat: qué cambia y qué no

Rust usa Easy Anti-Cheat. Rust FPS Booster solo hace lo que podrías hacer a mano:

- cambia valores en `Rust\cfg\client.cfg`, el mismo archivo que escribe el juego cuando cambias los ajustes,
- pone las opciones de lanzamiento de Rust en Steam,
- cambia algunas opciones de Windows (Modo de juego, programación de GPU, plan de energía, grabación de Game Bar).

Nunca inicia, abre, lee ni inyecta nada en el proceso de Rust, no toca archivos del juego y no tiene overlay. No podemos hablar por Facepunch, así que no vamos a decir que nada es "a prueba de baneos"; solo podemos decirte exactamente qué cambia la app. El código está aquí para que lo revises.

## Preguntas frecuentes

<details><summary><b>¿Rust FPS Booster es gratis?</b></summary>

Sí. Gratis y de código abierto con licencia MIT. Sin versión de pago, sin cuenta, sin anuncios y sin telemetría.
</details>

<details><summary><b>¿Me pueden banear con Easy Anti-Cheat por usar Rust FPS Booster?</b></summary>

Nadie puede garantizarlo para ninguna herramienta, pero la app solo cambia `client.cfg`, las opciones de lanzamiento de Steam y ajustes de Windows: lo mismo que puedes cambiar en el menú del juego, en las propiedades de Steam o en Configuración de Windows. No toca el proceso de Rust ni los archivos del juego. Ninguna herramienta puede prometer nada en nombre de Facepunch o de Easy Anti-Cheat, así que nosotros tampoco.
</details>

<details><summary><b>¿Qué hace gc.buffer en Rust y qué valor uso?</b></summary>

Define cuánta memoria de margen guarda el juego antes de que el recolector de basura tenga que trabajar. Valores más altos significan menos congelones y más uso de RAM. Regla general: 4096 con 32 GB, 2048 con 16 GB y por defecto con 8 GB. La app lo elige según tu RAM y puedes cambiarlo.
</details>

<details><summary><b>¿Cuáles son las mejores opciones de lanzamiento para Rust hoy?</b></summary>

Respuesta corta: `-gc.buffer 4096 -window-mode exclusive -nolog` (con 2048 en vez de 4096 si tienes 16 GB). La mayoría de las otras opciones que circulan (`-high`, `-cpuCount`, `-exThreads`, `-malloc=system`, `-maxMem`) no mostraron ninguna mejora medible en nuestras pruebas.
</details>

<details><summary><b>¿Por qué Rust da tirones aunque tenga muchos FPS?</b></summary>

Porque el promedio esconde los fotogramas largos sueltos. Un congelón de 100 ms cada pocos segundos casi no cambia el promedio, pero se nota muchísimo. En Rust esos congelones vienen sobre todo de la recolección de basura, la carga de recursos y la carga del CPU en servidores llenos. Mira [Qué causa realmente los tirones en Rust](#qué-causa-realmente-los-tirones-en-rust).
</details>

<details><summary><b>¿Dónde está el archivo client.cfg de Rust?</b></summary>

En la carpeta del juego: `...\steamapps\common\Rust\cfg\client.cfg`. La app lo encuentra a través de tu biblioteca de Steam. También puedes abrir la carpeta desde la consola F1.
</details>

<details><summary><b>¿-high y -cpuCount todavía funcionan en Rust?</b></summary>

No de forma medible: en nuestras pruebas con las versiones actuales no cambiaron nada. `-high` sube la prioridad del proceso, lo que puede hacer que el chat de voz y Steam den tirones. La app quita esas opciones y guarda tu línea anterior en las copias de seguridad.
</details>

<details><summary><b>¿Esto arregla el rubberbanding o el ping alto?</b></summary>

No. Eso es lag de red, de tu conexión o del servidor. Rust FPS Booster arregla el lag de fotogramas en tu PC. La gráfica de tiempo por fotograma te ayuda a distinguirlos.
</details>

<details><summary><b>¿Por qué Rust me reinicia los ajustes después de una actualización?</b></summary>

Algunas actualizaciones reemplazan o reescriben `client.cfg`. Con *Volver a aplicar tras actualizaciones de Rust* activado, la app detecta el cambio, guarda una copia y vuelve a poner tu preset.
</details>

<details><summary><b>¿Cómo deshago todo?</b></summary>

*Backups → Original settings → Restore*. La copia original se guarda en el primer inicio y nunca se borra sola. Al desinstalar, la app también ofrece restaurarla.
</details>

<details><summary><b>¿Funciona en macOS o Linux?</b></summary>

No en la versión 1.0. Es una app de Windows para la versión de Steam de Rust.
</details>

## Hoja de ruta

- [x] gc.buffer calculado según la RAM instalada
- [x] Presets de client.cfg: Potato, Raid ready, Balanced
- [x] Limpieza de opciones de lanzamiento con detección de placebo
- [x] Benchmark de tiempo por fotograma con 1% low y conteo de congelones
- [x] Copias de seguridad, vista de diferencias y restauración en un clic
- [x] Volver a aplicar tras actualizaciones de Rust
- [ ] Importar y exportar presets como archivo, para compartir con tu grupo
- [ ] Comparar tu prueba con pruebas anónimas de la comunidad en hardware parecido (opcional)
- [ ] Interfaz en portugués, alemán y polaco
- [ ] Paquetes de winget y Scoop

## Hecho con

<img src="https://img.shields.io/badge/Tauri-2-2a2624?style=flat-square&labelColor=171514" alt="Tauri 2">
<img src="https://img.shields.io/badge/TypeScript-5-2a2624?style=flat-square&labelColor=171514" alt="TypeScript">
<img src="https://img.shields.io/badge/Rust%20(el%20lenguaje)-stable-2a2624?style=flat-square&labelColor=171514" alt="Lenguaje de programación Rust">

Sí, un booster de FPS para Rust escrito en Rust. El diseño de la interfaz está en [`design/`](design/DESIGN.md).

## Contribuir

Reportes de errores, soluciones medidas y traducciones son bienvenidos. Lee primero [CONTRIBUTING.md](CONTRIBUTING.md). Las soluciones nuevas necesitan un benchmark de antes y después y tienen que poder deshacerse. Problemas de seguridad: mira [SECURITY.md](SECURITY.md).

<a href="https://star-history.com/#surfacegurushake/rust-fps-booster&Date"><img src="https://api.star-history.com/svg?repos=surfacegurushake/rust-fps-booster&type=Date&theme=dark" width="600" alt="Historial de estrellas de Rust FPS Booster"></a>

<a href="https://github.com/surfacegurushake/rust-fps-booster/graphs/contributors"><img src="https://contrib.rocks/image?repo=surfacegurushake/rust-fps-booster" alt="Personas que contribuyen a Rust FPS Booster"></a>

## Licencia y aviso legal

MIT, ver [LICENSE](LICENSE).

Rust FPS Booster es un proyecto independiente. No está afiliado, respaldado ni patrocinado por Facepunch Studios, Valve ni Epic Games. Rust es una marca registrada de Facepunch Studios Ltd. Steam es una marca registrada de Valve Corporation. Easy Anti-Cheat es una marca registrada de Epic Games, Inc. Las capturas del juego en las maquetas de la app son © Facepunch Studios y se usan solo como ilustración. Todas las cifras de benchmark vienen de la PC de referencia descrita arriba; en tu PC los resultados serán distintos.

---

<div align="center">

Si Rust FPS Booster te hizo los raids más fluidos, ⭐ dale una estrella al repo para que otros jugadores lo encuentren.

<sub>Palabras clave: aumentar fps rust · rust quitar lag · mejores ajustes rust · rust quitar tirones · opciones de lanzamiento rust · gc.buffer · rust client.cfg · rust pc de bajos recursos · rust fps boost</sub>

</div>

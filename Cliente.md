## Requisitos
- **Lee antes de hacer, así no cometerás errores.**
- Conexión a Internet (no se requiere para una LAN física).
- Una copia del **[Call of Duty: Black Ops II](../wiki/Preguntas-Frecuentes#qué-versiones-del-juego-puedo-usar-para-jugar-por-plutot6)**.
  - Los [DLCs](../wiki/Preguntas-Frecuentes#necesito-los-dlcs) no son obligatorios, a menos que quieras jugar algo de un DLC.
- Permitir `plutonium.exe`, `plutonium-bootstrapper-win32.exe` y `plutonium-launcher-win32.exe` en el **Firewall de Windows** (y en cualquier otro Firewall que tengas en uso).
  - Quizás debas permitir esos mismos archivos en el **Windows Defender** (y en cualquier otro Antivirus que tengas en uso).

### Aviso
- 🎥 He creado un **vídeo tutorial**, quizás te sea de gran ayuda: [PlutoT6 : Descarga e Instalación de Black Ops 2 - YouTube](https://www.youtube.com/watch?v=Tnqffd4zdvg)
  - El vídeo se hace como si no tenés nada, donde te tocará descargar e instalar el juego base y se te enseñará a como instalar PlutoT6, jugar en Solo, Crear y Unirte a las Partidas, etc.
  - ⚠️ Lee la descripción y usa la cabeza porque el vídeo se hizo para la [R372](../../PlutoT6/tree/master/Archivado), pero eso no significa que todo el vídeo es obsoleto.
- PlutoT6 no edita tus archivos del juego, así que puedes [tener el juego de Steam y PlutoT6 en la misma carpeta](../wiki/Preguntas-Frecuentes#puedo-usar-plutot6-en-la-misma-carpeta-que-mi-juego-de-steam) y no preocuparte por algún tipo de ban.
- Siempre debes iniciar el **Plutonium Updater** (`plutonium.exe`) para actualizar e iniciar el juego.
  - Todo queda instalado en `%LOCALAPPDATA%\Plutonium`, quizás te guste mover aquí el `plutonium.exe` y hacer un acceso directo.

## Proceso de Instalación
1. Descargar e instalar el **[Juego Base](../wiki/Preguntas-Frecuentes#qué-versiones-del-juego-puedo-usar-para-jugar-por-plutot6)**.
    - Quizás debas instalar manualmente el **[Visual C++ Redistributable 2010](https://www.microsoft.com/en-US/download/details.aspx?id=5555)** (`vcredist_x86.exe`) y **[DirectX End-User Runtimes (June 2010)](https://www.microsoft.com/en-US/download/details.aspx?id=8109)** (`DXSETUP.exe`) desde la carpeta `Redist`.
2. Descarga **[Plutonium Updater](../wiki/Preguntas-Frecuentes#donde-puedo-descargar-la-última-versión-de-plutot6)** y luego abrelo.
3. Una vez que termine de descargar todo, se iniciará automáticamente el **Plutonium Launcher** donde deberás poner tu **Usuario** y **Contraseña** que tengas en el **[Foro](../../PlutoT6#enlaces-de-plutonium)** y luego darle click a **SIGN IN**.
4. Dale click a **T6 Multiplayer**, luego a **SETUP** y selecciona la carpeta donde tengas el juego base (`\steamapps\common\Call of Duty Black Ops II`).
    - Si solo te aparece **PLAY** o quieres elegir otra carpeta donde tienes el Juego Base, haz click en **Game Settings**.
5. Listo, ahora haz click en **T6 Multiplayer** o **T6 Zombies** y finalmente en **PLAY** para que se inicie el juego.
6. Te aparecerá un menú que dice **Downloading playlists...**, una vez que termine te aparecerá la lista de servidores.
    -  Lo puedes cerrar para navegar por el menú original del juego y abrir más tarde con <kbd>F10</kbd> / <kbd>Inicio</kbd>.
7. Listo, ahora decide qué quieres hacer. :P 

## Crear una partida
<blockquote>
<p><b>⚠️ Aviso</b><br>
<b>-</b> No hagas una partida (para jugar con los demás) si tienes bajones de FPS y esas cosas, dado que afectarás al resto.<br>
&nbsp;&nbsp;<b>*</b> Si tenes 1 Gbps simétrico, 1 ms con todo el mundo, blablabla, pero pocos FPS y problemas de rendimiento, afectarás a todos.</p>
</blockquote>

- **MODO ZOMBIS**
  - Espera a que termine de cargar el Menú de PlutoT6 y luego ciérralo.
  - Haz click en **CONECTADO**.
  - Haz click en **Privacidad del grupo** (o pulsa <kbd>P</kbd>) y configura a tu gusto.
  - Haz click en **PARTIDAS PERS.**, selecciona el mapa y configura a tu gusto.
  - Haz click en **INICIAR PARTIDA** y espera a que termine de cargar el mapa.
  - Listo, ya puedes jugar y decirle a tus amigos que se conecten.
    - En **PARTIDA PÚBLICA** deberás de [abrir la consola](../wiki/Preguntas-Frecuentes#c%C3%B3mo-puedo-abrir-la-consola) y poner `xpartygo` para iniciar la partida.
- **MODO MULTIJUGADOR**
  - Espera a que termine de cargar el Menú de PlutoT6 y luego ciérralo.
  - Haz click en **CONECTADO**.
  - Haz click en **Privacidad del grupo** (o pulsa <kbd>P</kbd>) y configura a tu gusto.
  - Haz click en **PARTIDAS PERS.**, selecciona el mapa y configura a tu gusto.
  - Haz click en **INICIAR PARTIDA** y espera a que termine de cargar el mapa.
    - Quizás debas [abrir la consola](../wiki/Preguntas-Frecuentes#c%C3%B3mo-puedo-abrir-la-consola) y poner `xpartygo` para iniciar la partida.
  - Listo, ya puedes jugar y decirle a tus amigos que se conecten.
    - En **PARTIDA PÚBLICA** deberás de [abrir la consola](../wiki/Preguntas-Frecuentes#c%C3%B3mo-puedo-abrir-la-consola) y poner `xpartygo` para iniciar la partida.
      - Si te olvidaste de poner BOTS (o el modo de juego no te deja elegirlos en el menú), inicia la partida, [abre la consola](../wiki/Preguntas-Frecuentes#c%C3%B3mo-puedo-abrir-la-consola) y escribe `spawnBot X` (`X` = el número de BOTS que quieras agregar).

## Unirse a una partida
- **MODO ZOMBIS Y MULTIJUGADOR**
  - Inicia el juego, espera a que termine la pantalla de **Downloading Playlists...** para luego cerrarla y espera a que tu amigo te diga que puedes unirte.
    - No te salgas de esta pantalla, o no podrás conectarte.
  - [Abre la consola](../wiki/Preguntas-Frecuentes#c%C3%B3mo-puedo-abrir-la-consola), escribe `connect IP:Puerto` y luego pulsa <kbd>Entrar</kbd>.
    - La `IP` te la tiene que decir el Host (el creador de la partida) al igual que el `Puerto` (un ejemplo puede ser `connect 192.168.1.100:4976`).
  - Listo, si todo esta bien verás que estás en la partida con él.
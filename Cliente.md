## Requisitos
- **Lee antes de hacer, así no cometerás errores.**
- Conexión a Internet (no se requiere para una LAN física).
- Una copia del **[Call of Duty: Black Ops II](../wiki/Preguntas-Frecuentes#qué-versiones-del-juego-puedo-usar-para-jugar-por-plutot6)**.
  - Los [DLCs](../wiki/Preguntas-Frecuentes#necesito-los-dlcs) no son obligatorios, a menos que quieras jugar algo de un DLC.
- Permitir `t6rmp.exe` y `t6rzm.exe` en el **Firewall de Windows** (y en cualquier otro Firewall que tengas en uso).
- Permitir `t6r.dll` en el **Windows Defender** (y en cualquier otro Antivirus que tengas en uso).

### Aviso
- 🎥 He creado un **vídeo tutorial**, quizás te sea de gran ayuda: [PlutoT6 : Descarga e Instalación de Black Ops 2 - YouTube](https://www.youtube.com/watch?v=Tnqffd4zdvg)
  - El vídeo se hace como si no tenés nada, donde te tocará descargar e instalar el juego base y se te enseñará a como instalar PlutoT6, jugar en Solo, Crear y Unirte a las Partidas, etc.
- PlutoT6 no edita tus archivos del juego, así que puedes [tener el juego de Steam y PlutoT6 en la misma carpeta](../wiki/Preguntas-Frecuentes#puedo-usar-plutot6-en-la-misma-carpeta-que-mi-juego-de-steam) y no preocuparte por algún tipo de ban.

## Proceso de Instalación
1. Descargar e instalar el **[Juego Base](../wiki/Preguntas-Frecuentes#qué-versiones-del-juego-puedo-usar-para-jugar-por-plutot6)**.
    - Quizás debas instalar manualmente el **[Visual C++ Redistributable 2010](https://www.microsoft.com/en-US/download/details.aspx?id=5555)** (`vcredist_x86.exe`) y **[DirectX End-User Runtimes (June 2010)](https://www.microsoft.com/en-US/download/details.aspx?id=8109)** (`DXSETUP.exe`) desde la carpeta `Redist`.
2. Descarga **[PlutoT6](../wiki/Preguntas-Frecuentes#donde-puedo-descargar-la-última-versión-de-plutot6)** y muévelo a la carpeta del juego base (`\steamapps\common\Call of Duty Black Ops II`).
3. Ejecuta `t6rzm.exe` para iniciar el **Modo Zombis** o el `t6rmp.exe` para iniciar el **Modo Multijugador**.
4. [Abre la consola](../wiki/Preguntas-Frecuentes#c%C3%B3mo-puedo-abrir-la-consola) y escribe `name XXX` (por ejemplo: `name GitHub`).
    - Si necesitas más ayuda para cambiar el nombre, puedes leer [¿Cómo puedo cambiar mi nombre?](../wiki/Preguntas-Frecuentes#cómo-puedo-cambiar-mi-nombre)
      - Es importante ponerte un nombre, usar el predeterminado causará error a la hora de jugar.
5. Listo, disfruta del juego.

## Crear una partida
<blockquote>
<p><b>⚠️ Aviso</b><br>
<b>-</b> No hagas una partida (para jugar con los demás) si tienes bajones de FPS y esas cosas, dado que afectarás al resto.<br>
&nbsp;&nbsp;<b>*</b> Si tenes 1 Gbps simétrico, 1 ms con todo el mundo, blablabla, pero pocos FPS y problemas de rendimiento, afectarás a todos.</p>
</blockquote>

- **MODO ZOMBIS**
  - Haz click en **CONTINUE TO MAIN MENU** y luego en **CONECTADO**.
  - Haz click en **Privacidad del grupo** (o pulsa <kbd>P</kbd>) y configura a tu gusto.
  - Haz click en **PARTIDAS PERS.**, selecciona el mapa y configura a tu gusto.
  - Haz click en **INICIAR PARTIDA** y espera a que termine de cargar el mapa.
  - Listo, ya puedes jugar y decirle a tus amigos que se conecten.
    - En **PARTIDA PÚBLICA** deberás de [abrir la consola](../wiki/Preguntas-Frecuentes#c%C3%B3mo-puedo-abrir-la-consola) y poner `xpartygo` para iniciar la partida.
- **MODO MULTIJUGADOR**
  - Haz click en **CONTINUE TO MAIN MENU** y luego en **CONECTADO**.
  - Haz click en **Privacidad del grupo** (o pulsa <kbd>P</kbd>) y configura a tu gusto.
  - Haz click en **PARTIDAS PERS.**, selecciona el mapa y configura a tu gusto.
  - Haz click en **INICIAR PARTIDA** y espera a que termine de cargar el mapa.
    - Quizás debas [abrir la consola](../wiki/Preguntas-Frecuentes#c%C3%B3mo-puedo-abrir-la-consola) y poner `xpartygo` para iniciar la partida.
  - Listo, ya puedes jugar y decirle a tus amigos que se conecten.
    - En **PARTIDA PÚBLICA** deberás de [abrir la consola](../wiki/Preguntas-Frecuentes#c%C3%B3mo-puedo-abrir-la-consola) y poner `xpartygo` para iniciar la partida.
      - Si te olvidaste de poner BOTS (o el modo de juego no te deja elegirlos en el menú), inicia la partida, [abre la consola](../wiki/Preguntas-Frecuentes#c%C3%B3mo-puedo-abrir-la-consola) y escribe `spawnBot X` (`X` = el número de BOTS que quieras agregar).

## Unirse a una partida
- **MODO ZOMBIS Y MULTIJUGADOR**
  - Inicia el juego, espera a que termine la pantalla de **Downloading Playlists...** y espera a que tu amigo te diga que puedes unirte.
    - No te salgas de esta pantalla, o no podrás conectarte.
  - [Abre la consola](../wiki/Preguntas-Frecuentes#c%C3%B3mo-puedo-abrir-la-consola), escribe `connect IP:Puerto` y luego pulsa <kbd>Entrar</kbd>.
    - La `IP` te la tiene que decir el Host (el creador de la partida) al igual que el `Puerto` (un ejemplo puede ser `connect 192.168.1.100:4976`).
  - Listo, si todo esta bien verás que estás en la partida con él.
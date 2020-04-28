## Fallos Conocidos
- **[MP]** "Desbloquear todo" no desbloquea todo (todavía).
- **[MP]** El Ping no se muestra correctamente en el Marcador.
- **[MP]** Faltan iconos de Rango en el Marcador.
- **[MP]** Los Emblemas Personalizados no funcionan.
- **[ZM]** El HUD no funciona en servidores con más de 4 jugadores.
  - Los fallos de arriba son de la **R353**, ni idea si siguen sucediendo actualmente.

***

- **[ZM]** En TranZit y Buried, la partida se congela (a veces).
- **[ZM]** Los Perma-Perks no se guardan (los desbloqueas pero luego de unos días desaparecen).
- **[ZM]** No aparece la Lápida (Tombstone Soda).
- **[ZM]** En TranZit, hay veces que los monos se bugean y no aparecen.
  - Los fallos de arriba son de la **R372**, reportados por un usuario (Mr_PEPE).


## El punto de entrada del procedimiento AddDllDirectory no podía estar ubicado en la biblioteca de enlaces dinámicos KERNEL32.dll
- Tener una copia desactualizada de Windows es una mala idea, instala todas las actualizaciones vía Windows Update y listo.


## La ejecución del código no puede continuar porque no se encontró binkw32.dll.
- [Verifica tus archivos](../wiki/Preguntas-Frecuentes#cómo-puedo-verificar-mis-archivos), porque ese archivo es parte del juego.
  - O consigue una [copia pirata](../wiki/Preguntas-Frecuentes#qué-versiones-del-juego-puedo-usar-para-jugar-por-plutot6) de calidad.


## La ejecución del código no puede continuar porque no se encontró D3DCompiler_47.dll.
- Descarga e instala [DirectX](https://www.microsoft.com/es-ES/download/details.aspx?id=35).
  - Si el error persiste, y estas en Windows 7, descarga la [Actualización para Windows 7 (KB4019990)](https://www.catalog.update.microsoft.com/Search.aspx?q=KB4019990) correspondiente a tu arquitectura (x86 o x64).


## La ejecución del código no puede continuar porque no se encontró XINPUT1_3.dll.
- Descarga e instala [DirectX](https://www.microsoft.com/es-ES/download/details.aspx?id=35).


## La ejecución del código no puede continuar porque no se encontró t6r/t6r.dll.
- Debes permitir el archivo `t6r.dll` (o la carpeta del juego) en el Antivirus (como Windows Defender).
  - Busca en Google como hacerlo, dado que cada AV puede ser diferente.
- Verifica que tienes el archivo `t6r.dll` dentro de la carpeta `t6r`.
  - En caso de no tenerlo, vuelve a [descargar e instalar PlutoT6](../wiki/Cliente).


## Failed to Load libcef
- Verifica que tu carpeta de juego está almacenada en una ubicación correcta (como `C:\Juegos\CoD BO II`). Las áreas de usuario como Escritorio, Documentos y Descargas **NO** son las ubicaciones correctas para instalar Software.
  - Y verifica de que en dicha ruta, no haya caracteres no ingleses o símbolos.


## Could not load default asset
- Si recibes este error significa que estás usando una versión obsoleta del juego (Skidrow / nosTEAM) o que tus archivos de juego están corruptos.
  - La única solución es eliminar los archivos del juego y reinstalarlos utilizando archivos limpios (puedes leer [¿Qué versiones del juego puedo usar para jugar por PlutoT6?](../wiki/Preguntas-Frecuentes#qué-versiones-del-juego-puedo-usar-para-jugar-por-plutot6)).


## Menú principal vació, sin texto o pantalla en gris.
- Esto puede ocurrir porque la ruta del juego es muy larga (o contiene caracteres especiales).
  - Te recomiendo mover tu juego a `C:\Juegos\CoD BO II`.


## Authentication error: Unknown error. / Game will run in offline mode.
- **Opción A**
  - Verifica que estás usando la [última versión](../wiki/Cliente) de Plutonium.
- **Opción B**
  - Plutonium se encuentra caído, visita su [Discord o Foro](../blob/master/README.md#enlaces-de-plutonium) para saber si va volver o que.
- **Opción C**
  - Algo está bloqueando la conexión, verifique que el Firewall y el Antivirus no estén bloqueando el juego.
    - El problema puede pasar por el Router, tu ISP, etc. No hay mucho que pueda decirte, solo sabes que algo le impide a PlutoT6 acceder a Internet.


## Could not authenticate to Plutonium!
- Vos y el Servidor están en [Modo Offline](../wiki/Preguntas-Frecuentes#cómo-puedo-jugar-sin-internet--offline).
  - **ZM** : Si tienes el juego abierto por más de 30 minutos, tendrás este error (reinicia el juego y listo).


## El juego se crashea cuando se une el quinto jugador en Origin
- Origin solo soporta hasta 4 jugadores, cuando se une uno más se cerrará el juego con un error de GSC.


## Me aparece este error al iniciar mi Servidor Dedicado de Zombis: 8 script error(s) / 2 script error(s)
- Algunos mapas/modos de Zombis no son soportados en el modo de Servidor Dedicado, dado que requieren una actualización por parte de Plutonium.
  - Es probable que hayas visto algún que otro servidor dedicado en "Green Run -> Town -> Survival", pero es porque el creador de dicho servidor ha hallado la forma de hacerlo funcionar (y no comparten la forma de hacerlo, porque puede ser peligroso en las manos equivocadas).
    - Si quieres una lista de los "mapas/modos no soportados" puedes leer esto: [Codes for ZM maps](https://github.com/xerxes-at/T6ServerConfigs/issues/2)


## UI ERROR 5XXXX (por ejemplo: 58339)
- Tu perfil está corrupto, deberías [abrir la consola](../wiki/Preguntas-Frecuentes#cómo-puedo-abrir-la-consola) y escribir `resetStats` o eliminar tu carpeta `t6r\player`.
  - Se perderá todo tu progreso, y nunca desbloquees clases extras.


## Missing config file "default_mp.cfg" during initiliazation. May need to add to code_pre_gfx.
- Tus archivos del juego están en mal estado.
  - [Verifica tus archivos](../wiki/Preguntas-Frecuentes#cómo-puedo-verificar-mis-archivos) o consigue una [copia pirata](../wiki/Preguntas-Frecuentes#qué-versiones-del-juego-puedo-usar-para-jugar-por-plutot6) de calidad.


## EXE_CONFIGSTRINGMISMATCH
- Te falta algún archivo DLC o tienes una copia pirata de mala calidad.
  - [Verifica tus archivos](../wiki/Preguntas-Frecuentes#cómo-puedo-verificar-mis-archivos) o consigue una [copia pirata](../wiki/Preguntas-Frecuentes#qué-versiones-del-juego-puedo-usar-para-jugar-por-plutot6) de calidad.


## Estoy cargando un mapa y me salen cuadrados rojos/verdes
- Te falta dicho mapa, descargalo o entra a otro.


## Siempre que hay un cambio de mapa, soy desconectado!
- Suponiendo que tus archivos de juego y servidor están en buen estado:
  - **[ZM]** No está del todo soportado que haya reinicio de mapas o cambio de mapa/modo.
  - **[MP]** No estamos del todo seguros pero parece estar relacionado con que ciertos comandos no se ajustan a su valor predeterminado.
    - El único comando conocido que causa esto (por ahora) es: `party_maxplayers`. Tambíen puede aplicar para **ZM**.


## Quiero conectar a un servidor y me aparece que fui desconectado! (Server Disconnected - Timed Out)
- Tu PC no es capaz de cargar el mapa a tiempo, así que sos expulsado del servidor. La única solución es que compres una PC mejor (o des con la forma de que puedas cargar más rápido el mapa).
  - Cliente: Puedes probar en poner `cl_connectionAttempts 50` en la consola.
  - Servidor: Puedes probar en aumentar el `sv_connectTimeout`...pero puede generar inestabilidad.


## No me aparece ningún servidor en la lista de servidores
- Asegurate de estar usando la [última versión](../wiki/Cliente#proceso-de-instalación) de PlutoT6.
- Asegurate de que puedes acceder a [este sitio](https://kerberos.plutonium.pw/servers).
  - Si tienes la última versión, puedes acceder al sitio mencionado y en este te aparece un montón de texto (IP, Nombre, etc. de todos los servidores que hay), lee [esto](../wiki/Preguntas-Frecuentes#debo-abrir-los-puertos).


## Mi juego funciona, pero no tiene sonido
- Ve a **Opciones** -> **Ajustes** -> **Sonido** y verifica que **Dispositivo de sonido** esté usando el que corresponda.
  - Además de que tengas el **Volumen de efectos** y **Volumen general** al máximo (solo para probar). No olvides de darle a **Prueba del sistema** para saber si tienes sonido o no.
- En caso de que lo anterior no funcione, cierra el juego y descarga el [T6-Redist.zip](https://drive.google.com/file/d/1rue2s0FW1uqhDG8Ibb4Dj3weeb-QKu7Q/view) (a menos que tengas la carpeta `Redist` donde tu juego), extraelo y ejecuta el `DXSETUP.exe` para instalar el [DirectX End-User Runtimes (June 2010)](https://www.microsoft.com/en-US/download/details.aspx?id=8109).
  - Si quieres, también puedes aprovechar y ejecutar el `vcredist_x86.exe` para instalar el [Visual C++ Redistributable 2010](https://www.microsoft.com/en-US/download/details.aspx?id=5555).
    - Una vez instalados ambos, ya debería de funcionar todo sin problemas (quizás debas volver a verificar los ajustes de sonido y/o reiniciar la PC).
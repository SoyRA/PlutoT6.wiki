## Failed to start launcher: exit status 1073741515 / 3221225781 / 3221225775
- Descarga e Instala el [Visual C++ Redistributable 2019 (x86)](https://aka.ms/vs/16/release/vc_redist.x86.exe) (Incluye 2015 y 2017), luego de eso reinicia la PC.
  - Si el problema persiste, descarga e instala las Librerías faltantes con [All in One Runtimes](https://www.computerbase.de/downloads/systemtools/all-in-one-runtimes/) y reinicia la PC.

## Context deadline exceeded (Client.Timeout or context cancellation while reading body)
- Inicia el **Símbolo del sistema** (`cmd.exe`) en la misma carpeta donde tienes el `plutonium.exe` (`CD /D "C:\Juegos\Ejemplo"`) y escribe `plutonium.exe -timeout 600`.
  - Esto iniciará `plutonium.exe` con un tiempo de espera para cada archivo de 10 minutos.
    - El tiempo de espera puede ser cambiado como quieras (por defecto está en 60 segundos).

## Unable to refresh server list / Failed to fetch info: Get "https\://cdn.plutoium.pw/updater" / tls: first record does not look like a TLS handshake
- Probablemente es un problema con el Firewall, asegúrate de permitir `plutonium.exe`, `plutonium-bootstrapper-win32.exe` y `plutonium-launcher-win32.exe` en el **Firewall de Windows** (y en cualquier otro Firewall que tengas en uso).
- También asegúrate de que tu ISP no tenga un Firewall en tu Cable-Módem / Router, como es el caso con [Xfinity](https://forums.xfinity.com/t5/Email-Web-Browsing/Unblock-all-websites/m-p/3303661/highlight/true#M215393) (ve [aquí](https://internet.xfinity.com/more/my-services) y desactiva el *Xfinity xFi Advanced Security*).
  - Recuerda que siempre puedes llamar a tu ISP y pedirles soporte, si tienes suerte: sabrán más que vos y lo podrán solucionar.

## Failed to fetch info: Get "https\://cdn.plutonium.pw/updater/prod.json": dial tcp: lookup cdn.plutonium.pw: no such host
- Tu proveedor de DNS (probablemente tu ISP) está filtrando las solicitudes, cambiá los servidores DNS de tu PC por otros (como [1.1.1.1](https://1.1.1.1/dns/#setup-instructions)).

## El punto de entrada del procedimiento AddDllDirectory no podía estar ubicado en la biblioteca de enlaces dinámicos KERNEL32.dll
- Tener una copia desactualizada de Windows es una mala idea, instala todas las actualizaciones vía Windows Update y listo.

## Unable to load import '_BinkWaitStopAsyncThread@4' from module 'binkw32.dll'
- Debes elegir la carpeta donde tienes el juego base, como dice el [proceso de instalación](../wiki/Cliente#proceso-de-instalación).
  - La otra es que [verifiques tus archivos](../wiki/Preguntas-Frecuentes#cómo-puedo-verificar-mis-archivos) (porque ese archivo es parte del juego) o consigas una [copia pirata](../wiki/Preguntas-Frecuentes#qué-versiones-del-juego-puedo-usar-para-jugar-por-plutot6) de calidad.

## La ejecución del código no puede continuar porque no se encontró binkw32.dll.
- [Verifica tus archivos](../wiki/Preguntas-Frecuentes#cómo-puedo-verificar-mis-archivos), porque ese archivo es parte del juego.
  - O consigue una [copia pirata](../wiki/Preguntas-Frecuentes#qué-versiones-del-juego-puedo-usar-para-jugar-por-plutot6) de calidad.

## La ejecución del código no puede continuar porque no se encontró D3DCompiler_47.dll.
- Descarga e instala [DirectX](https://www.microsoft.com/es-ES/download/details.aspx?id=35).

## La ejecución del código no puede continuar porque no se encontró XINPUT1_3.dll.
- Descarga e instala [DirectX](https://www.microsoft.com/es-ES/download/details.aspx?id=35).

## El Lanzador se tilda tras pulsar PLAY / El juego no inicia / Error XINPUT1_4.dll
- PlutoT6 ya no es compatible con Windows 7, deberás actualizar a Windows 8 o superior.
  - La mejor opción es [Windows 10](https://www.microsoft.com/es-mx/software-download/windows10).

## Could not load default asset
- Si recibes este error significa que estás usando una versión obsoleta del juego (Skidrow / nosTEAM) o que tus archivos de juego están corruptos.
  - La única solución es eliminar los archivos del juego y reinstalarlos utilizando archivos limpios (puedes leer [¿Qué versiones del juego puedo usar para jugar por PlutoT6?](../wiki/Preguntas-Frecuentes#qué-versiones-del-juego-puedo-usar-para-jugar-por-plutot6)).

## El juego se crashea cuando se une el quinto jugador en Origin
- Origin solo soporta hasta 4 jugadores, cuando se une uno más se cerrará el juego con un error de GSC.

## Me aparece este error al iniciar mi Servidor Dedicado de Zombis: 8 script error(s) / 2 script error(s)
- Algunos mapas/modos de Zombis no son soportados en el modo de Servidor Dedicado, dado que requieren una actualización por parte de Plutonium.
  - Es probable que hayas visto algún que otro servidor dedicado en "Green Run -> Town -> Survival", pero es porque el creador de dicho servidor ha hallado la forma de hacerlo funcionar (y no comparten la forma de hacerlo, porque puede ser peligroso en las manos equivocadas).
    - Si quieres una lista de los "mapas/modos no soportados" puedes leer esto: [Codes for ZM maps](https://github.com/xerxes-at/T6ServerConfigs/issues/2)

## Error de interfaz 58339
- Tu perfil está corrupto, deberías [abrir la consola](../wiki/Preguntas-Frecuentes#cómo-puedo-abrir-la-consola) y escribir `resetStats`.
  - O con el juego cerrado, eliminar la carpeta `%LOCALAPPDATA%\Plutonium\storage\demonware\18397\user`.
  - Se perderá todo tu progreso, y nunca desbloquees clases extras.
- La otra opción, es que intentes de conectarte desde el menú **[CONECTADO](https://gfycat.com/immaculaterealisticalpaca)**.

## Fastfile for zone is corrupt or unreadable (o mensaje de error similar)
- Tus archivos del juego están en mal estado.
  - [Verifica tus archivos](../wiki/Preguntas-Frecuentes#cómo-puedo-verificar-mis-archivos) o consigue una [copia pirata](../wiki/Preguntas-Frecuentes#qué-versiones-del-juego-puedo-usar-para-jugar-por-plutot6) de calidad.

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
- Asegurate de permitir `plutonium.exe`, `plutonium-bootstrapper-win32.exe` y `plutonium-launcher-win32.exe` en el **Firewall de Windows** (y en cualquier otro Firewall que tengas en uso).
- Asegurate de no estar iniciando el juego en [Modo LAN / Offline](../wiki/Preguntas-Frecuentes#c%C3%B3mo-puedo-jugar-sin-internet--offline).
- Tu Router puede ser demasiado débil como para manejar todo el tráfico, entonces pierde los paquetes.
  - Actualizar el Firmware puede ayudar.
- Tu Router detecta el tráfico de la lista como un ataque DoS / DDoS y bloquea la conexión.
  - Busca una opción al respecto en tu Router y desactivalo.
- Vivís en un país "libre" que bloquea a otros países.

## Mi juego funciona, pero no tiene sonido
- Ve a **Opciones** -> **Ajustes** -> **Sonido** y verifica que **Dispositivo de sonido** esté usando el que corresponda.
  - Además de que tengas el **Volumen de efectos** y **Volumen general** al máximo (solo para probar). No olvides de darle a **Prueba del sistema** para saber si tienes sonido o no.
- En caso de que lo anterior no funcione, cierra el juego y descarga el [T6-Redist.zip](https://drive.google.com/file/d/1rue2s0FW1uqhDG8Ibb4Dj3weeb-QKu7Q/view) (a menos que tengas la carpeta `Redist` donde tu juego), extraelo y ejecuta el `DXSETUP.exe` para instalar el [DirectX End-User Runtimes (June 2010)](https://www.microsoft.com/en-US/download/details.aspx?id=8109).
  - Si quieres, también puedes aprovechar y ejecutar el `vcredist_x86.exe` para instalar el [Visual C++ Redistributable 2010](https://www.microsoft.com/en-US/download/details.aspx?id=5555).
    - Una vez instalados ambos, ya debería de funcionar todo sin problemas (quizás debas volver a verificar los ajustes de sonido y/o reiniciar la PC).

## Mi problema no aparece aquí
- Puedes darle una mirada a mi [Repositorio / Wiki de la R372](../../PlutoT6/tree/master/Archivado), quizás algo sea similar a la versión actual y te puede dar una idea.
- La otra, y mejor opción, es que revises el [Foro / Discord de Plutonium](../../PlutoT6#enlaces-de-plutonium).
  - Incluso puedes pedir soporte aquí, no olvides de mirar en donde la vas a hacer y, en caso de que no haya un lugar regional, hacerlo en Inglés (y siendo detallista, claro).
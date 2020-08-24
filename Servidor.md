## Requisitos
- **Lee antes de hacer, así no cometerás errores.**
- Conexión a Internet (no se requiere para una LAN física).
- Una copia del **[Call of Duty: Black Ops II](../wiki/Preguntas-Frecuentes#qué-versiones-del-juego-puedo-usar-para-jugar-por-plutot6)**.
  - Los [DLCs](../wiki/Preguntas-Frecuentes#necesito-los-dlcs) no son obligatorios, a menos que quieras jugar algo de un DLC.
    - Puedes optar por el **[Dedicated Server Edition](../wiki/Servidor#optimizar-servidor)** que trae lo justo y necesario.
- Permitir `plutonium.exe`, `plutonium-bootstrapper-win32.exe` y `plutonium-launcher-win32.exe` en el **Firewall de Windows** (y en cualquier otro Firewall que tengas en uso).
  - Quizás debas permitir esos mismos archivos en el **Windows Defender** (y en cualquier otro Antivirus que tengas en uso).
- Un editor de texto más "avanzado", como [Notepad++](https://sjsolojuegos.cf/Forum/viewtopic.php?f=16&t=25)
  - Bastante útil para cuando debas editar los archivos archivos `.bat` y `.cfg` de más abajo.
- Habilitar la opción para ver la [Extensión de los Archivos](https://sjsolojuegos.cf/Forum/viewtopic.php?f=16&t=27).
  - Bastante útil para que sepas cual es el archivo `.bat` y `.cfg`. :P 
- [Abrir los puertos](https://sjsolojuegos.cf/Forum/viewtopic.php?f=17&t=38) necesarios en tu Router.

### Aviso
- 🎥 He creado un **vídeo tutorial**, quizás te sea de gran ayuda: [PlutoT6 : Crea un Servidor Dedicado en Black Ops 2 - YouTube](https://www.youtube.com/watch?v=_KTxqJ6jrKs)
  - El vídeo explica como crear un Servidor Dedicado en el Modo Zombis y Multijugador.
  - ⚠️ Lee la descripción y usa la cabeza porque el vídeo se hizo para la [R372](../../PlutoT6/tree/master/Archivado), pero eso no significa que todo el vídeo es obsoleto.
- PlutoT6 no edita tus archivos del juego, así que puedes [tener el juego de Steam y PlutoT6 en la misma carpeta](../wiki/Preguntas-Frecuentes#puedo-usar-plutot6-en-la-misma-carpeta-que-mi-juego-de-steam) y no preocuparte por algún tipo de ban.
  - Aunque no es recomendado que tengas Cliente y Servidor en la misma carpeta.
- Revisá **[qué puertos](../wiki/Preguntas-Frecuentes#debo-abrir-los-puertos)** debes abrir.
  - Si tienes Cliente y Servidor en la misma red, deberás cambiar el puerto en el servidor (a **4977**, por ejemplo) o tendrás un conflicto entre ambos.
- También te puede interesar leer: [¿Por qué no puedo ver mi propio servidor?](../wiki/Preguntas-Frecuentes#por-qué-no-puedo-ver-mi-propio-servidor) - [Loading Custom GSC Scripts on Dedicated Servers](https://forum.plutonium.pw/topic/10/tutorial-loading-custom-gsc-scripts)

## Proceso de Instalación
1. Descargar e instalar el **[Juego Base](../wiki/Preguntas-Frecuentes#qué-versiones-del-juego-puedo-usar-para-jugar-por-plutot6)**.
    - Quizás debas instalar manualmente el **[Visual C++ Redistributable 2010](https://www.microsoft.com/en-US/download/details.aspx?id=5555)** (`vcredist_x86.exe`) y **[DirectX End-User Runtimes (June 2010)](https://www.microsoft.com/en-US/download/details.aspx?id=8109)** (`DXSETUP.exe`) desde la carpeta `Redist`.
2. Descarga **[Plutonium Updater](../wiki/Preguntas-Frecuentes#donde-puedo-descargar-la-última-versión-de-plutot6)** y **[PlutoT6-DS-CFG.zip](../../PlutoT6/blob/master/PlutoT6/PlutoT6-DS-CFG.zip)**, muévelos a la carpeta del juego base (`\steamapps\common\Call of Duty Black Ops II`).
3. Inicia el `PU-Updater.bat` para que se instale / actualice PlutoT6.
4. Ponte a leer la parte de **[Configuración del Servidor Dedicado](../wiki/Servidor#configuraci%C3%B3n-del-servidor-dedicado)**.
5. Listo, ahora te toca iniciar el `Start-Zombies-Dedicated-Server.bat` o `Start-Multiplayer-Dedicated-Server.bat` tras haber configurado todo.

## Configuración del Servidor Dedicado
- Editar el `Start-Zombies-Dedicated-Server.bat` o `Start-Multiplayer-Dedicated-Server.bat` a gusto.
  - No olvides de crear una "Server Key", y que el nombre que pongas en la misma será el nombre que tenga tu servidor.
- Editar el `ZM-Dedicated-Server.cfg` o `MP-Dedicated-Server.cfg` que se encuentra en la carpeta `t6r\data` a gusto.
  - Algunas opciones solo toman efecto si las pones en el modo de juego, lee lo que dice la CFG.
  - Puedes encontrar más comandos en [Gmzorz](https://gmzorz.com/bo2dvars.html) y `\storage\t6\dvars.json`.
- Puedes eliminar algunos archivos para ahorrar bastante espacio, y al mismo tiempo mejorar el servidor (dado que usará lo justo y necesario), lee la parte de [Optimizar Servidor](../wiki/Servidor#Optimizar-Servidor) para más información.
  - Obviamente, no podrás jugar si eliminas todo eso...así que puedes crear una copia de tu juego para usarla como servidor.

## Optimizar Servidor
- Optimizar el servidor para un mejor rendimiento, desde una mayor estabilidad, menos tiempo de carga y consumo, hasta algunas (posibles) mejoras de conexión.
- Recuerda que todos los Call of Duty se basan en el mismo Motor (**Id Tech 3** / **Quake III engine**), así que puedes buscar información sobre CoD, CoD: UO, CoD 2, CoD 4: MW, etc. y puede servirte para este CoD. :P 

## Paso #01: Eliminar archivos innecesarios
- Hacer este paso dará una mejora de rendimiento y estabilidad, usando menos recursos y mejorando los tiempos de carga...además tendrás un servidor con un peso de ~1.70 GB.
- Deberás eliminar todos los archivos / carpetas, excepto:
  - La otra opción es que descargues el **Dedicated Server Edition** que ya trae lo justo y necesario:
    - [AlterWarez](https://dss0.cc/alterwarez/download/pluto_t6_dedicated_server_full.torrent) | Quizás incluye una versión vieja de PlutoT6, ten cuidado...
    - [Google Drive](https://drive.google.com/file/d/1ljbIZaq0PsfRZTl0DUh1mMxlAinSyw-l/view) | Incluye los archivos de abajo, pero sin PlutoT6 y la CFG.
      - [Mirror 1](https://drive.google.com/file/d/12HwTNeob-I3tliJIBtDl2wGwrP9eL24l/view) - [Mirror 2](https://drive.google.com/file/d/1OSFrsGo9RZFaZBDJgxxX_quit58fCGek/view) - [Mirror 3](https://drive.google.com/file/d/1lWyHgl0M-blPnqWonD07g_et1cAp_YqV/view)
    - [OneDrive](https://jxjjxy-my.sharepoint.com/:u:/g/personal/fmv3wy7z_t_odmail_cn/ET5YtCTZezFDj1d5u7rl41ABsA4XPPTBt7DzODWX6gJqYA?e=EzeRyG) | Incluye los archivos de abajo, pero sin PlutoT6 y la CFG.
      - [Mirror 1](https://jxjjxy-my.sharepoint.com/:u:/g/personal/fmv3wy7z_t_odmail_cn/EWPVA1Lc4YFChJ9ghKUtv70B0vhr9HukXcGncVChpQv9jg?e=LJ0jVe) - [Mirror 2](https://jxjjxy-my.sharepoint.com/:u:/g/personal/fmv3wy7z_t_odmail_cn/EXR0jy1djtdNrRhK97rMJAEBB7dBbar4T-_P7ut4SrTZvQ?e=MIp9Vr) - [Mirror 3](https://jxjjxy-my.sharepoint.com/:u:/g/personal/fmv3wy7z_t_odmail_cn/EbaHZ7iCU-ZBgOkpG600F7sBgP84c037i_PS1FYHnAVS8Q?e=KBSAac)
        - ¿Algún archivo corrupto? revisa [este enlace](https://mmsai-my.sharepoint.com/:f:/g/personal/y5rijfzq_stu_1tb_fun/EiTx2LBRtEBMlXtXrJvTdRcBg2vlqBvBBq2BtgivJ4CM_g?e=78iPBB).
```
plutonium.exe
PU-Updater.bat
Start-Multiplayer-Dedicated-Server.bat
Start-Zombies-Dedicated-Server.bat
t6r\*
zone\all\code_post_gfx_mp.ff
zone\all\code_post_gfx_zm.ff
zone\all\code_pre_gfx_mp.ff
zone\all\code_pre_gfx_zm.ff
zone\all\common_mp.ff
zone\all\common_patch_mp.ff
zone\all\common_zm.ff
zone\all\dlc0_load_mp.ff
zone\all\dlc1_load_mp.ff
zone\all\dlc1_load_zm.ff
zone\all\dlc2_load_mp.ff
zone\all\dlc2_load_zm.ff
zone\all\dlc3_load_mp.ff
zone\all\dlc3_load_zm.ff
zone\all\dlc4_load_mp.ff
zone\all\dlc4_load_zm.ff
zone\all\dlczm0_load_zm.ff
zone\all\faction_cd_mp.ff
zone\all\faction_cd_sand_mp.ff
zone\all\faction_fbi_mp.ff
zone\all\faction_isa_mp.ff
zone\all\faction_isa_sand_mp.ff
zone\all\faction_multiteam_mp.ff
zone\all\faction_multiteam_sand_mp.ff
zone\all\faction_multiteam_snow_mp.ff
zone\all\faction_multiteam_wet_mp.ff
zone\all\faction_pla_mp.ff
zone\all\faction_pla_wet_mp.ff
zone\all\faction_pmc_mp.ff
zone\all\faction_pmc_snow_mp.ff
zone\all\faction_seals_mp.ff
zone\all\faction_seals_snow_mp.ff
zone\all\faction_seals_wet_mp.ff
zone\all\mp_bridge.ff
zone\all\mp_carrier.ff
zone\all\mp_castaway.ff
zone\all\mp_concert.ff
zone\all\mp_dig.ff
zone\all\mp_dockside.ff
zone\all\mp_downhill.ff
zone\all\mp_drone.ff
zone\all\mp_express.ff
zone\all\mp_frostbite.ff
zone\all\mp_hijacked.ff
zone\all\mp_hydro.ff
zone\all\mp_la.ff
zone\all\mp_magma.ff
zone\all\mp_meltdown.ff
zone\all\mp_mirage.ff
zone\all\mp_nightclub.ff
zone\all\mp_nuketown_2020.ff
zone\all\mp_overflow.ff
zone\all\mp_paintball.ff
zone\all\mp_pod.ff
zone\all\mp_raid.ff
zone\all\mp_skate.ff
zone\all\mp_slums.ff
zone\all\mp_socotra.ff
zone\all\mp_studio.ff
zone\all\mp_takeoff.ff
zone\all\mp_turbine.ff
zone\all\mp_uplink.ff
zone\all\mp_vertigo.ff
zone\all\mp_village.ff
zone\all\patch_mp.ff
zone\all\patch_ui_mp.ff
zone\all\patch_ui_zm.ff
zone\all\patch_zm.ff
zone\all\so_zclassic_zm_buried.ff
zone\all\so_zclassic_zm_prison.ff
zone\all\so_zclassic_zm_transit.ff
zone\all\so_zencounter_zm_buried.ff
zone\all\so_zencounter_zm_prison.ff
zone\all\so_zencounter_zm_transit.ff
zone\all\so_zsurvival_zm_transit.ff
zone\all\ui_mp.ff
zone\all\ui_zm.ff
zone\all\zm_buried.ff
zone\all\zm_buried_patch.ff
zone\all\zm_highrise.ff
zone\all\zm_highrise_patch.ff
zone\all\zm_nuked.ff
zone\all\zm_nuked_patch.ff
zone\all\zm_prison.ff
zone\all\zm_prison_patch.ff
zone\all\zm_tomb.ff
zone\all\zm_tomb_patch.ff
zone\all\zm_transit.ff
zone\all\zm_transit_dr.ff
zone\all\zm_transit_dr_patch.ff
zone\all\zm_transit_gump_bridge.ff
zone\all\zm_transit_gump_busstation.ff
zone\all\zm_transit_gump_cornfield.ff
zone\all\zm_transit_gump_diner.ff
zone\all\zm_transit_gump_farm.ff
zone\all\zm_transit_gump_forest.ff
zone\all\zm_transit_gump_forest2.ff
zone\all\zm_transit_gump_labs.ff
zone\all\zm_transit_gump_powerstation.ff
zone\all\zm_transit_gump_prealloc_0.ff
zone\all\zm_transit_gump_prealloc_1.ff
zone\all\zm_transit_gump_prealloc_2.ff
zone\all\zm_transit_gump_prealloc_3.ff
zone\all\zm_transit_gump_town.ff
zone\all\zm_transit_gump_tunnel.ff
zone\all\zm_transit_patch.ff
localization_mp.txt
localization_zm.txt
binkw32.dll
```

## Paso #02: Comprimir archivos
- Bastante útil si vas a habilitar los **logs**, dado que pueden llegar a ocupar algunos GB.
- Haz click derecho a la carpeta `t6r\data\logs`, dale a **Propiedades**, selecciona la pestaña **General** y luego **Opciones avanzadas...**
- Selecciona **Comprimir contenido para ahorrar espacio en disco**, haz click en **Aceptar** y nuevamente en **Aceptar**.
- Elige **Aplicar cambios a esta carpeta y a todas las subcarpetas y archivos** y luego haz click en **Aceptar**.
- Listo. :P 
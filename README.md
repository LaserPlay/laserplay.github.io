# LaserPlay CRT Manager

Herramienta para PC (Windows 10 y 11) que instala **LaserPlay CRT** en un Recalbox
(Raspberry Pi), sube ROMs y BIOS y administra `/recalbox/share` por SSH, desde el navegador.
Sin .exe: se distribuye como ZIP con Python portable.

Funciona con las salidas que ya trae la Raspberry: **HDMI** y **video compuesto**.
No hace falta placa RGB (RGB Dual, RGB-Pi ni similares).

**Página y descargas:** https://laserplay.github.io

## Uso rápido
1. Descargá el ZIP para tu Windows desde [Releases](../../releases/latest) y descomprimilo.
2. Abrí `iniciar.bat`. Se abre el navegador en `http://127.0.0.1:8765`.
3. Ingresá la IP del Recalbox, usuario `root`, contraseña `recalboxroot` y apretá **Probar conexión SSH**.

**¿Actualizás desde la v1.0?** Después de abrir la versión nueva, reinstalá tu perfil una vez
(pestaña Instalación) para habilitar el ajuste de pantalla. No se pierden ROMs, BIOS ni ajustes.

## Funciones
- Instalación por perfil:
  - Desde la salida **HDMI** (con adaptador HDMI a RGB/VGA): TV CRT RGB 15 kHz y monitor VGA 31 kHz.
  - Desde la salida de **video compuesto**: TV CRT compuesto 15 kHz.
- **Ajuste de pantalla (15 kHz):** centrá la imagen sin entrar al menú de servicio del TV.
  - General para arcade (FinalBurn Neo y MAME): posición X, posición Y y ancho.
  - General para consolas (cores de Cores PI): posición X y posición Y.
  - Por juego: detecta el juego actual o el último jugado, o lo buscás por nombre. La corrección
    se suma al ajuste general.
  - Los ajustes se guardan en el equipo y se mantienen al reinstalar el perfil.
- Subida de ROMs y BIOS por SSH, con barra de progreso.
- Explorador de `/recalbox/share`: copiar, cortar, renombrar, borrar, descargar, buscar y arrastrar archivos.
- Estado del equipo (versión, temperatura, memoria, espacio, perfil CRT activo) y LED de conexión.
- RESET y POWER OFF.

## Seguridad
El servidor escucha solo en `127.0.0.1`, la contraseña no se guarda, la huella SSH se confirma
la primera vez y todas las operaciones quedan limitadas a `/recalbox/share`.

# LaserPlay CRT Manager

Herramienta para PC (Windows 7, 10 y 11) que instala **LaserPlay CRT** en un Recalbox
(Raspberry Pi), sube ROMs y BIOS y administra `/recalbox/share` por SSH, desde el navegador.
Sin .exe: se distribuye como ZIP con Python portable.

**Página y descargas:** https://laserplay.github.io

## Uso rápido
1. Descargá el ZIP para tu Windows desde [Releases](../../releases/latest) y descomprimilo.
2. Abrí `iniciar.bat`. Se abre el navegador en `http://127.0.0.1:8765`.
3. Ingresá la IP del Recalbox, usuario `root`, contraseña `recalboxroot` y apretá **Probar conexión SSH**.

## Funciones
- Instalación por perfil: TV CRT RGB 15 kHz, TV CRT compuesto 15 kHz, monitor VGA 31 kHz.
- Subida de ROMs y BIOS por SSH, con barra de progreso.
- Explorador de `/recalbox/share`: copiar, cortar, renombrar, borrar, descargar, buscar y arrastrar archivos.
- Estado del equipo (versión, temperatura, memoria, espacio, perfil CRT activo) y LED de conexión.
- RESET y POWER OFF.

## Seguridad
El servidor escucha solo en `127.0.0.1`, la contraseña no se guarda, la huella SSH se confirma
la primera vez y todas las operaciones quedan limitadas a `/recalbox/share`.

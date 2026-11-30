# Instalación

> Todavía no hay versión pública. Estas instrucciones aplicarán a la primera versión publicada.

1. Descarga `BM64-Online-Setup-<versión>-x64.exe` y `SHA256SUMS.txt` desde la última release.
2. (Recomendado) Comprueba el hash en PowerShell:
   ```powershell
   Get-FileHash .\BM64-Online-Setup-<versión>-x64.exe -Algorithm SHA256
   ```
   y compáralo con la línea correspondiente de `SHA256SUMS.txt`.
3. Ejecuta el instalador. Se instala solo para tu usuario (no requiere administrador).
   Si aparece SmartScreen: «Más información» → «Ejecutar de todas formas» (el instalador no tiene firma comercial).
4. Abre **Bomberman 64 Online Multiplayer**:
   - Escribe tu nombre de jugador.
   - En **ROM**, selecciona tu copia de *Bomberman 64 (USA)* (`.z64`, `.n64` o `.v64`).
   - Pulsa **Emulador** para descargar Gopher64 (≈58 MB, se verifica automáticamente).
   - En **Controles**, configura tu mando o teclado y pruébalo.
5. Para jugar: el anfitrión pulsa **Crear partida** y comparte el código; los demás pulsan **Unirse**.

Las actualizaciones posteriores se instalan desde la pantalla **Actualizaciones** del propio launcher;
tus ajustes y perfiles de mando se conservan.

## Requisitos

- Windows 10 u 11 de 64 bits, WebView2 (incluido en Windows 11).
- GPU compatible con Vulkan (Gopher64 usa parallel-rdp).
- Conexión a Internet estable; el ping entre jugadores afecta a la experiencia (rollback).

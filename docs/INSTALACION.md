# Guía rápida de instalación y partida online

## 1. Requisitos

- Windows 10 u 11 de 64 bits (x64) con GPU compatible con Vulkan.
- Tu propia copia legítima de **Bomberman 64 (USA, 1997)** en formato `.z64`, `.v64` o `.n64`.
- [Tailscale](https://tailscale.com/) instalado y conectado a la misma red (tailnet o equipo compartido) para jugar por Internet sin abrir puertos en el router.

## 2. Instalación inicial (una sola vez)

1. Descarga `Bomberman64-Online-v0.2.0-preview.5-Setup.exe` desde [Releases](https://github.com/SC-Sergio/BombermanN64-Online-Releases/releases).
2. Si aparece Windows SmartScreen, pulsa **Más información → Ejecutar de todas formas** (puedes verificar el SHA-256 contra `SHA256SUMS.txt`).
3. Al abrir el launcher:
   - Escribe tu nombre de jugador.
   - Ve a **Configuración → ROM** y selecciona tu archivo de *Bomberman 64 (USA)*.
   - El emulador **Gopher64 v1.2.4** se descarga y verifica automáticamente por SHA-256 desde su release oficial.

## 3. Preparación recomendada antes del primer juego online

1. **Precalentar shaders (una sola vez):** ve a **Configuración → Vídeo**, elige tu perfil local (por ejemplo `Equilibrado 2×` o `Alta calidad 4×`) y pulsa **Precalentar shaders (~10 s)**. Evita tirones fuertes en el primer arranque de la partida.
2. **Verificar mando:** si juegas con mando (Xbox, PlayStation, Switch Pro, N64 USB), ve a **Configuración → Controles**, pulsa un botón para probarlo en el mando interactivo y pulsa **Verificar en Gopher64**.

## 4. Cómo jugar con amigos

### Anfitrión (P1)
1. Asegúrate de tener **Tailscale** conectado.
2. Ve a **Crear partida**, elige número de jugadores (2, 3 o 4) y pulsa **Crear sala y obtener código**.
3. Pulsa **Copiar invitación** (`BM64://IP:PUERTO/CÓDIGO`) y envíasela a tus amigos por Discord o WhatsApp.
4. Deja el **Modo de latencia** en **Auto** (recomendado) y cuando todos marquen **¡Estoy listo!**, pulsa **¡Iniciar batalla!**.

### Invitados (P2–P4)
1. Asegúrate de tener **Tailscale** conectado a la red del anfitrión.
2. Ve a **Unirse a partida**, pega la invitación `BM64://...` y pulsa **Conectar**.
3. Pulsa **¡Estoy listo!**. Tu configuración de vídeo (resolución, pantalla completa, escalado) y tu mando local son totalmente independientes.

## 5. Actualizaciones automáticas

Desde **Actualizaciones** en la barra lateral, pulsa **Buscar actualizaciones** e **Instalar**. Tus ajustes, perfiles de mando y ruta de la ROM se conservan intactos.

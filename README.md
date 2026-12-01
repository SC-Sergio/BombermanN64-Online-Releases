# Bomberman 64 Online Multiplayer — Descargas y Actualizaciones

Launcher **fan no oficial** para jugar el modo Battle de *Bomberman 64* (Nintendo 64, 1997) en línea entre 2, 3 y 4 jugadores desde Windows 10/11 (x64), con netplay rollback (GGRS + WebRTC), salas privadas, mandos modernos y actualizaciones automáticas firmadas.

> **Estado actual:** `v0.2.0-preview.5` (**Pre-release / Canal Beta**) · Backend: **Gopher64 v1.2.4** · Protocolo de salas: **v2**.  
> **Aviso legal:** No incluye ni distribuye la ROM ni ningún recurso del juego. Cada jugador debe aportar su propia copia legítima de *Bomberman 64 (USA)*. Sin afiliación con Konami, Hudson Soft ni Nintendo.

---

## Descarga rápida

| Canal | Versión actual | Instalador Windows x64 | Verificación |
|---|---|---|---|
| **Beta / Preview (recomendado)** | **`v0.2.0-preview.5`** | [Descargar instalador](https://github.com/SC-Sergio/BombermanN64-Online-Releases/releases/tag/v0.2.0-preview.5) | Firma `minisign` + `SHA256SUMS.txt` |
| **Anterior** | `v0.2.0-preview.4` | [Ver release](https://github.com/SC-Sergio/BombermanN64-Online-Releases/releases/tag/v0.2.0-preview.4) | Firma `minisign` + `SHA256SUMS.txt` |

> **Solo instalas una vez:** a partir de `v0.2.0-preview.5`, todas las versiones nuevas (tanto preview como estables) se descargan, verifican e instalan directamente desde el propio launcher.

---

## Cómo actualizar desde una versión instalada

- **Si ya tienes `v0.2.0-preview.4`:**
  1. Abre el launcher → **Configuración → Actualizaciones**.
  2. Cambia el canal a **Beta (experimental)** una única vez.
  3. Pulsa **Buscar actualizaciones** → **Instalar 0.2.0-preview.5**.
  4. El launcher verifica la firma criptográfica y el SHA-256, instala y reinicia conservando tu ROM, nombre y controles.
- **Si ya tienes `v0.2.0-preview.5` o superior:**
  - El launcher detecta automáticamente las actualizaciones al abrirse (en canal **Estable** o **Beta / Preview**) y puedes instalarlas con un clic desde **Actualizaciones**.

---

## Novedades destacadas de `v0.2.0-preview.5`

- **Netplay optimizado:** sistema inteligente de latencia (`Automático`, `2f`, `3f`, `5f`, `Personalizado`), retraso individual por jugador (GGRS), medición de jitter/pérdida y detección de ruta Tailscale (directo P2P vs relay DERP).
- **Shaders y estabilidad Vulkan:** precalentamiento de shaders en **Configuración → Vídeo** (evita pausas de ~800 ms al iniciar online) y corrección de raíz del aviso `Texture load snapshots need single-threaded command processing`.
- **Mandos corregidos:** detección SDL + XInput + DirectInput, autoasignación real del primer mando, verificación real contra `config.json`, plantillas rápidas (Xbox, PlayStation, Teclado WASD, N64 USB) y asistente paso a paso.
- **Gráficos independientes y HD:** perfiles locales (`Rendimiento 1×`, `Equilibrado 2×`, `Alta calidad 4× HD`, `Ultra`, `Personalizado`) 100 % independientes por jugador + opción **Panorámico 16:9 real sincronizado (Experimental)** en la sala.
- **Diagnóstico persistente:** historial de eventos guardado en disco, últimas 10 sesiones rotadas y telemetría real opcional en partida.

---

## Estructura de este repositorio

Este repositorio contiene **exclusivamente** artefactos autorizados para distribución pública:

| Ruta | Propósito |
|---|---|
| [Releases](https://github.com/SC-Sergio/BombermanN64-Online-Releases/releases) | Instaladores NSIS (`.exe`), firmas `minisign` (`.sig`), `SHA256SUMS.txt` y `latest.json` |
| [`channels/beta/latest.json`](channels/beta/latest.json) | Manifiesto oficial del canal Beta / Preview consumido por el actualizador |
| [`docs/INSTALACION.md`](docs/INSTALACION.md) | Guía paso a paso para instalar, configurar ROM/mandos y jugar con amigos por Tailscale |
| [`LICENSE-NOTICE.md`](LICENSE-NOTICE.md) | Licencias de terceros y avisos legales (GPL-3.0, MIT, Apache-2.0, OFL) |

---

## Seguridad e integridad

- Todas las actualizaciones se descargan por **HTTPS** sin necesidad de cuenta de GitHub.
- Cada paquete se verifica con firma criptográfica **minisign** (clave pública integrada en el launcher) y comprobación **SHA-256** adicional antes de ejecutarse.
- El instalador **no** dispone de firma Authenticode comercial: Windows SmartScreen puede mostrar un aviso la primera vez. Puedes comprobar el hash contra `SHA256SUMS.txt` antes de ejecutarlo.
- Nunca se distribuyen ROMs, guardados, savestates, claves privadas ni datos personales.

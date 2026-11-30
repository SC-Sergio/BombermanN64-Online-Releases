# Bomberman 64 Online Multiplayer — Descargas

Launcher **fan no oficial** para jugar el modo Battle de *Bomberman 64* (Nintendo 64, 1997)
en línea entre 2, 3 y 4 jugadores, cada uno desde su propio PC con Windows 10/11 de 64 bits.

> **Estado: en desarrollo (Fase 1).** Todavía no hay ninguna versión publicada para el público.
> Cuando exista, aparecerá en la sección [Releases](../../releases).

## Qué es y qué no es

- Es un launcher que configura el emulador libre [Gopher64](https://github.com/gopher64/gopher64)
  (GPL-3.0), valida tu ROM, gestiona tus mandos y crea salas privadas con un código corto.
- **No incluye la ROM** ni ningún recurso del juego. Cada jugador debe usar su propia copia legítima
  de *Bomberman 64 (USA)*.
- No está afiliado, patrocinado ni respaldado por Konami, Hudson Soft ni Nintendo.

## Contenido de este repositorio

Este repositorio contiene **solo** material autorizado para distribución:

| Elemento | Dónde |
|---|---|
| Instaladores verificados (`BM64-Online-Setup-<versión>-x64.exe`) | Releases |
| Firmas de actualización (`.sig`, minisign) | Releases |
| Manifiesto de actualizaciones `latest.json` (canal estable) | Release más reciente |
| Manifiesto del canal beta | `channels/beta/latest.json` |
| Hashes SHA-256 (`SHA256SUMS.txt`) | Releases |
| Cambios de cada versión | Notas de cada release |
| Instrucciones de instalación | [`docs/INSTALACION.md`](docs/INSTALACION.md) |
| Licencias y avisos | [`LICENSE-NOTICE.md`](LICENSE-NOTICE.md) |

El código fuente se desarrolla en un repositorio privado. Las versiones publicadas incluirán el
código fuente correspondiente cuando la licencia lo exija (ver `LICENSE-NOTICE.md`).

## Seguridad

- Las actualizaciones se descargan por HTTPS y se verifican con firma minisign y SHA-256 antes de instalarse.
- El instalador **no** tiene firma Authenticode comercial: Windows SmartScreen puede mostrar un aviso.
  Comprueba el SHA-256 con `SHA256SUMS.txt` antes de ejecutarlo.
- Nunca se te pedirá una cuenta de GitHub ni contraseñas.

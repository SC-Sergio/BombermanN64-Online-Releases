# Licencias y avisos legales

## Launcher "Bomberman 64 Online Multiplayer"

Código propio del proyecto: **GPL-3.0-or-later**. Cada versión publicada incluirá, junto al
instalador, el archivo de código fuente correspondiente a esa versión (`source-<versión>.tar.gz`)
o un enlace permanente a él, conforme a la sección 6 de la GPL-3.0.

## Componentes de terceros

| Componente | Licencia | Cómo se distribuye |
|---|---|---|
| Gopher64 (emulador) | GPL-3.0 | **No se incluye en el instalador.** El launcher lo descarga desde su release oficial de GitHub (`gopher64/gopher64`) y verifica su SHA-256. Código fuente: https://github.com/gopher64/gopher64 |
| Tauri 2, matchbox, axum, tokio, serde, reqwest y demás crates Rust | MIT / Apache-2.0 (mayoritariamente) | Incluidos en el ejecutable del launcher |
| React, Vite, Lucide | MIT / ISC | Incluidos en el ejecutable del launcher |
| Press Start 2P, Rubik (fuentes) | SIL Open Font License 1.1 | Incluidas en el ejecutable del launcher |

El inventario completo y actualizado se mantiene en `docs/distribucion/LICENCIAS_TERCEROS.md` del
repositorio de desarrollo y se adjuntará a cada release.

## Marcas y contenido comercial

*Bomberman* es una marca de Konami Digital Entertainment. *Nintendo 64* es una marca de Nintendo.
Este proyecto es un trabajo de aficionados sin ánimo de lucro, sin afiliación con dichas empresas.
**No se distribuyen ROMs, BIOS, savestates, guardados ni recursos gráficos o sonoros extraídos del juego.**

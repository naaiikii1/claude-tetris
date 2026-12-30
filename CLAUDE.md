# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

Tetris en JavaScript vanilla + Canvas 2D. Sin dependencias, `package.json`, build, linter ni tests. UI y README en español.

## Ejecutar

Abrir `index.html` directamente (`start index.html` en Windows) o usar un servidor estático:

```bash
python -m http.server 8000   # o: npx serve .
```

Los cambios se verifican a mano en el navegador.

## Arquitectura

Toda la lógica está en `game.js`, un script clásico (no módulo) que se carga al final de `<body>`, captura los elementos del DOM por `id` y arranca con `init()`. El estado vive en variables `let` globales del script; `init()` lo reinicia entero, así que todo estado nuevo debe inicializarse ahí.

- **El índice de pieza (1–7) lo conecta todo**: es la posición en `PIECES` y en `COLORS`, el valor de las celdas dentro de cada matriz de `PIECES` y lo que se guarda en `board` (0 = vacía). Añadir una pieza exige actualizar ambos arrays y el `7` fijo en `randomPiece()`.
- **Ciclo de una pieza**: la gravedad (`loop`), `softDrop` y `hardDrop` convergen en `lockPiece()` → `merge()` → `clearLines()` → `spawn()`. `spawn()` llama a `endGame()` si la pieza nueva ya colisiona.
- **Movimiento**: todo desplazamiento o rotación se valida antes con `collide(shape, x, y)`; las celdas por encima del tablero (`y < 0`) son válidas.
- **Renderizado**: `loop()` redibuja el tablero completo en cada frame, por lo que los controles solo mutan estado. La excepción es la vista previa, que `drawNext()` dibuja solo desde `spawn()`. El HUD es DOM y requiere `updateHUD()` tras cambiar puntuación, líneas o nivel.
- **Pausa y Game Over** comparten el mismo `#overlay`; ambos paran el bucle con `cancelAnimationFrame(animId)`. `lockPiece()` puede ejecutarse dentro de `loop()`, que después vuelve a programar un frame.

## Valores acoplados entre archivos

- `COLS`, `ROWS` y `BLOCK` deben coincidir con `width`/`height` de `<canvas id="board">` en `index.html` (`COLS × BLOCK` por `ROWS × BLOCK`).
- `drawNext()` asume una rejilla de 4 × 4 con celdas de 30 px, igual que el `<canvas id="next-canvas">` de 120 × 120.
- La velocidad inicial (`1000`) aparece tanto en `init()` como en la fórmula de `clearLines()`.
- Los controles están documentados en `index.html` y en `README.md`, además del handler de `keydown`.

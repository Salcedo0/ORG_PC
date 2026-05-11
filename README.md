# Guerra Mundial z Batalla de jerusalen — Planeación del Proyecto
**Curso:** Organización de Computadores  
**Universidad:** EAFIT  
**Juan Andres Salcedo**
**Entrega final:** 28 de mayo · Sustentación: 29 de mayo

---

## 1. Brief del Proyecto

**Maze Intelligence** es un videojuego desarrollado en el lenguaje **Jack (Nand2Tetris)** que corre sobre la arquitectura virtual **Hack**. El jugador navega un laberinto estático intentando escapar de un enemigo controlado por IA básica.

| Elemento | Descripción |
|----------|-------------|
| Plataforma | Emulador Jack / VM Hack |
| Lenguaje | Jack (OOP restringido) |
| Pantalla | 512 × 256 píxeles (1-bit) |
| Entrada | Teclado (flechas) |
| Condición de victoria | Jugador llega a la salida |
| Condición de derrota | Enemigo alcanza al jugador |

---

## 2. Arquitectura de Clases

```
Main
 └── Game
      ├── Maze          ← mapa como array 2D (0=camino, 1=muro, 2=salida)
      ├── Player        ← posición, input, validación de movimiento
      ├── Enemy         ← posición, heurística Manhattan
      └── Renderer      ← dibuja laberinto + entidades en pantalla
```

### 2.1 Descripción de cada clase

#### `Main`
- Punto de entrada del programa.
- Crea instancia de `Game` y llama `game.run()`.

#### `Game`
- Orquesta el ciclo de vida completo.
- Mantiene el **estado global** del juego.
- Contiene el **game loop** principal.

#### `Maze`
- Almacena el laberinto como un array plano simulando una matriz 2D.
- Métodos: `isWall(row, col)`, `isExit(row, col)`, `draw()`.
- El mapa se define de forma estática (hardcoded para el MVP).

#### `Player`
- Atributos: `row`, `col`.
- Métodos: `move(direction)`, `getRow()`, `getCol()`.
- Valida que el movimiento no sea hacia un muro ni fuera de límites.

#### `Enemy`
- Atributos: `row`, `col`.
- Métodos: `update(playerRow, playerCol)`, `getRow()`, `getCol()`.
- Lógica: evalúa los 4 vecinos, elige el que minimiza la distancia Manhattan al jugador.

#### `Renderer`
- Métodos: `drawMaze(maze)`, `drawPlayer(row, col)`, `drawEnemy(row, col)`, `drawMessage(text)`.
- Usa `Screen` y `Output` de la biblioteca estándar de Jack.

---

## 3. Estados del Juego

```
┌─────────┐     tecla      ┌─────────┐    llega salida   ┌─────────┐
│  INIT   │ ─────────────► │ PLAYING │ ────────────────► │   WIN   │
└─────────┘                └─────────┘                   └─────────┘
                                │
                                │ enemigo atrapa
                                ▼
                           ┌─────────┐
                           │  LOSE   │
                           └─────────┘
```

| Estado | Descripción |
|--------|-------------|
| `STATE_INIT` (0) | Pantalla de bienvenida, espera tecla Enter |
| `STATE_PLAYING` (1) | Game loop activo |
| `STATE_WIN` (2) | Muestra "¡Escapaste!" y opción de reiniciar |
| `STATE_LOSE` (3) | Muestra "Capturado." y opción de reiniciar |

---

## 4. Game Loop

```
MIENTRAS estado = PLAYING:
  1. key ← Keyboard.keyPressed()
  2. player.move(key)          // valida límites y muros
  3. enemy.update(player)      // heurística Manhattan
  4. SI colisión(player, enemy) → estado = LOSE
  5. SI player en salida       → estado = WIN
  6. renderer.draw()           // redibuja todo
  7. Sys.wait(200)             // ~5 FPS, controlable
```

---

## 5. IA del Enemigo — Distancia Manhattan

En cada turno el enemigo evalúa sus **4 vecinos** (arriba, abajo, izquierda, derecha):

```
distancia(a, b) = |a.row - b.row| + |a.col - b.col|
```

Selecciona el vecino libre (no muro, no fuera de límites) con **menor distancia** al jugador. Si hay empate, prioriza en orden: arriba → abajo → izquierda → derecha.

> Para el MVP: el enemigo se mueve 1 vez por cada 2 movimientos del jugador (usando un contador), lo que lo hace desafiante pero vencible.

---

## 6. Representación del Laberinto

Jack no tiene arrays 2D nativos. Se simula con un **array plano**:

```jack
// Acceso: índice = row * COLS + col
let index = (row * cols) + col;
let cellValue = mazeData[index];
```

Valores de celda:
- `0` → camino libre
- `1` → muro
- `2` → salida

**Tamaño del MVP:** 10 × 10 celdas (escalable a 16 × 16 en la versión final).

---

## 7. Renderizado en Pantalla Hack (512 × 256)

Cada celda se dibuja como un **bloque de píxeles**. Con una grilla de 10×10 y celdas de 16×16 píxeles:

- Área del laberinto: 160 × 160 px (centrada o esquina superior izquierda)
- Muro: bloque negro sólido (`Screen.setColor(true)`)
- Camino: bloque blanco (`Screen.setColor(false)`)
- Jugador: símbolo pequeño (cuadro blanco sobre camino)
- Enemigo: símbolo diferenciado (cuadro negro invertido)
- Salida: borde especial o patrón diferente

---

## 8. Plan de Desarrollo por Semanas

### Semana 1 — Análisis y diseño
- [ ] Definir estructura del laberinto (array hardcoded 10×10)
- [ ] Implementar clase `Maze` con `isWall()` y dibujo básico
- [ ] Implementar clase `Player` con movimiento en 4 direcciones
- [ ] Probar movimiento en emulador Jack
- [ ] Diagrama de clases finalizado

### Semana 2 — Implementación core
- [ ] Implementar clase `Enemy` con heurística Manhattan
- [ ] Implementar clase `Game` con estados y game loop
- [ ] Conectar `Player` + `Enemy` + detección de colisión
- [ ] Implementar pantallas de WIN / LOSE

### Semana 3 — Integración y pulido
- [ ] Implementar `Renderer` completo
- [ ] Ajustar velocidad del enemigo (contador de turnos)
- [ ] Pruebas de integración en emulador
- [ ] Revisión de Clean Code: nombres, separación de responsabilidades

### Semana 4 — Pruebas, documentación y sustentación
- [ ] Pruebas de borde: esquinas, entradas bloqueadas, enemigo atrapado
- [ ] Corrección de bugs
- [ ] Documentación del código fuente (comentarios Jack)
- [ ] Elaboración del informe final
- [ ] Preparación de la sustentación

---

## 9. Criterios de Evaluación (Anexo 1)

| Criterio | Peso | Meta |
|----------|------|------|
| Correctitud lógica del programa | 30% | Funciona en todos los escenarios |
| Lógica de la IA (enemigo) | 20% | Heurística Manhattan implementada |
| Manejo de estados del juego | 15% | INIT → PLAYING → WIN/LOSE |
| Validación de movimientos | 10% | Límites y muros controlados |
| Modularidad y diseño | 10% | 5 clases bien separadas |
| Calidad del código (Clean Code) | 10% | Nombres claros, sin redundancias |
| Renderizado y representación visual | 5% | Laberinto y entidades diferenciadas |

---

## 10. Riesgos y Mitigaciones

| Riesgo | Mitigación |
|--------|------------|
| Jack no tiene arrays 2D | Usar array plano con fórmula `row*cols+col` |
| Renderizado lento en Hack | Redibujar solo celdas que cambian (optimización futura) |
| Enemigo demasiado difícil | Ajustar frecuencia de movimiento con contador |
| Tiempo limitado | Priorizar MVP jugable antes de optimizar |

---

## 11. Referencias

- Nisan, N., & Schocken, S. (2005). *The Elements of Computing Systems*. MIT Press.
- Harris, D. & Harris, S. (2012). *Digital Design and Computer Architecture*. Morgan Kaufmann.
- Materiales del curso — Organización de Computadores, EAFIT.

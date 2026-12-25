# Chessle

Un juego diario de puzzles de ajedrez al estilo Wordle. Cada día hay 5 posiciones, las mismas para todo el mundo, y en cada una tienes que encontrar la mejor jugada.

> En desarrollo: todavía no se puede jugar.

## Cómo se juega

Cada posición tiene una única mejor jugada y dispones de 3 intentos para encontrarla. Cada movimiento gasta uno.

| Tu movimiento | Resultado |
|---|---|
| Mueves una pieza equivocada | Su casilla se marca en rojo |
| Mueves la pieza correcta a una casilla equivocada | La casilla se marca en amarillo |
| Aciertas la pieza y la casilla | La casilla se marca en verde y pasas al siguiente puzzle |

Si agotas los 3 intentos, pasas al siguiente puzzle.

## Tecnologías

- **Frontend:** Angular y TypeScript
- **Backend:** Java 21 y Spring Boot
- **Base de datos:** PostgreSQL

## Desarrollo

Necesitas JDK 21 y Node 24.

```bash
# Frontend
npm --prefix frontend install
npm --prefix frontend start

# Tests
npm --prefix frontend test
backend/mvnw -f backend/pom.xml test
```

## Créditos

Los puzzles proceden de la [base de datos abierta de Lichess](https://database.lichess.org/) (CC0).

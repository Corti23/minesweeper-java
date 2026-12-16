<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg">
  <img alt="Minesweeper Java — Competitive local game" src="assets/banner-light.svg" width="900">
</picture>

**English** · [Español](README.es.md)

</div>

# Competitive Minesweeper in Java

## Overview

An academic desktop application implementing a competitive Minesweeper variant for two local players. Instead of avoiding mines, players compete to discover them. The application includes a Swing interface, user accounts, rankings, statistics and match history, with local file-based persistence.

## Technology stack

![Java 8](assets/badges/java.svg) ![Swing](assets/badges/swing.svg) ![Apache Ant](assets/badges/ant.svg) ![NetBeans](assets/badges/netbeans.svg) ![Java Serialization](assets/badges/serialization.svg) ![Git](assets/badges/git.svg)

The original project uses Java 8, Apache Ant and NetBeans GUI designer forms.

## Features

- 16 × 16 board with 51 randomly placed mines; the first player to discover 26 wins.
- Local turns: discovering a mine scores a point and retains the turn; revealing a non-mine cell switches turns.
- Recursive reveal of empty regions and adjacent mine counts.
- Player and administrator authentication; opponent selection using local credentials.
- Rankings by name or wins; individual statistics and head-to-head comparisons.
- Player registration and removal, bulk TXT import and administrative match inspection.
- Storage of initial boards, scores and moves for completed matches.

## Screenshots

### Gameplay

![Competitive board and scores](assets/screenshots/gameplay.png)

<details>
<summary>Main menu and administration</summary>

![Main menu](assets/screenshots/home.png)

![Administration menu](assets/screenshots/administration.png)

</details>

These images were produced by rendering the original Swing classes on Linux using a temporary compatible implementation of the AbsoluteLayout manager, not included in the repository. The example match was generated using scripted clicks and fictional player names; this is not an end-to-end authentication or full-match test.

## Design and structure

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/classes-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/classes-light.svg">
  <img alt="Simplified relationships between game and persistence classes" src="assets/classes-light.svg" width="900">
</picture>

Simplified relationship diagram reconstructed from source code; it is not an original UML diagram and does not show every dependency.

| Component | Responsibility |
| --- | --- |
| [`Tablero`](src/buscaminas/Tablero.java), [`Casilla`](src/buscaminas/Casilla.java) | Board, mine generation, neighbours and reveal. |
| [`Partida`](src/buscaminas/Partida.java), [`Marcador`](src/buscaminas/Marcador.java) | Turns and scores. |
| [`Usuario`](src/buscaminas/Usuario.java), [`Jugador`](src/buscaminas/Jugador.java), [`Administrador`](src/buscaminas/Administrador.java) | User model and inheritance. |
| [`Estadisticas`](src/buscaminas/Estadisticas.java), [`InfoPartidas`](src/buscaminas/InfoPartidas.java) | Statistics and match records. |
| [`Almacen_*`](src/buscaminas) | Reading, writing and updating files. |
| [`interfaces/`](src/interfaces) | Swing windows, events and gameplay coordination. |

## Algorithms

1. `calcularMinas()` selects random positions until 51 distinct mines have been placed.
2. `calcularNumeros()` scans the board and increments the count of each mine's neighbours. `casillasAdyacentes()` checks all eight directions and the board boundaries.
3. `seleccionarCasilla()` uses `Consumer<Casilla>` callbacks to notify the interface; for an empty cell, it recursively visits neighbours that have not been marked as selected.
4. `InterfazPartida` updates scores and turns and records the result when the winning condition is reached.

For an R × C board with M mines, neighbour counting costs O(R × C + 8M); recursive reveal can visit up to O(R × C) cells, with stack use proportional to traversal depth. Random mine placement can repeat attempts, so its cost depends on occupancy.

## Getting started

Requirements: JDK 8 (original target), Apache NetBeans with Java/Ant support and the GUI libraries referenced by the project (Absolute Layout and Beans Binding). A graphical environment is required.

```bash
git clone https://github.com/Corti23/minesweeper-java.git
cd minesweeper-java
```

1. Open the project folder in NetBeans (`File → Open Project`).
2. If library references are unresolved, resolve them in the project properties (`Libraries`). The interface imports `org.netbeans.lib.awtextra` (Absolute Layout).
3. Select `interfaces.InterfazInicio` as the main class if necessary.
4. Choose `Clean and Build`, then `Run Project` (F6).

Run from the repository root: the code uses relative paths under `src/ficheros/`. Keep a backup of the test data, since matches and administrative actions can modify these files. Only use demonstration data with no real credentials.

## Persistence and files

```text
src/
├── buscaminas/   # Game logic, models and file stores
├── interfaces/  # Swing windows and .form files
├── ficheros/    # Serialized data and TXT records
└── img/         # Original interface images
nbproject/       # NetBeans configuration
build.xml        # Ant build
```

The application stores users and statistics in `.ser` files and match/board records in TXT files; no database or external server is required.

## Verification and limitations

- `Prueba.java` contains manual checks of the file stores; it is not an automated test suite.
- During portfolio review, the core was compiled using JDK 21 with Java 8 as the target, and 100 generated boards were checked: dimensions, mine count and neighbouring mine counts were correct in all of them.
- The interface was compiled and captured with a temporary AbsoluteLayout adaptation. The original Ant/NetBeans build and a complete match with persistence were not verified.

## Future improvements

- Replace string identity comparisons with `.equals()` or an enum for cell states.
- Separate turn coordination and end-of-game logic from Swing; add tests for recursive reveal, scores, turns and persistence.
- Remove plaintext credentials and sample user data from the public repository, use password hashing and avoid deserializing untrusted data.
- Make dependency management reproducible and automate builds and tests.

Academic project preserved in its original language. This portfolio documentation does not modify the source code or attribute unverified individual contributions.

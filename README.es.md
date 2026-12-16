<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg">
  <img alt="Minesweeper Java — Competitive local game" src="assets/banner-light.svg" width="900">
</picture>

[English](README.md) · **Español**

</div>

# Buscaminas competitivo en Java

## Descripción

Proyecto académico de escritorio que implementa una variante competitiva de Buscaminas para dos jugadores locales. En lugar de evitar las minas, los jugadores compiten por encontrarlas. El sistema incluye una interfaz gráfica Swing, cuentas de usuario, clasificaciones, estadísticas e historial de partidas, con persistencia en archivos locales.

## Tecnologías

![Java 8](assets/badges/java.svg) ![Swing](assets/badges/swing.svg) ![Apache Ant](assets/badges/ant.svg) ![NetBeans](assets/badges/netbeans.svg) ![Java Serialization](assets/badges/serialization.svg) ![Git](assets/badges/git.svg)

El proyecto original utiliza Java 8, Apache Ant y los formularios del diseñador de NetBeans.

## Funcionalidades

- Tablero de 16 × 16 casillas con 51 minas aleatorias; gana quien encuentre 26.
- Turnos locales: encontrar una mina suma un punto y mantiene el turno; descubrir una casilla sin mina cambia el turno.
- Revelado recursivo de regiones vacías y contador de minas adyacentes.
- Autenticación de jugadores y del administrador; selección de rival mediante sus credenciales locales.
- Clasificación por nombre o victorias; estadísticas individuales y comparación con rivales.
- Alta y baja de jugadores, importación de jugadores desde TXT y consulta administrativa de partidas.
- Registro del tablero inicial, puntuaciones y movimientos de partidas finalizadas.

## Capturas

### Partida

![Tablero competitivo y puntuaciones](assets/screenshots/gameplay.png)

<details>
<summary>Menú principal y administración</summary>

![Menú principal](assets/screenshots/home.png)

![Menú de administración](assets/screenshots/administration.png)

</details>

Las imágenes se obtuvieron renderizando las clases Swing originales en Linux con una implementación temporal compatible del gestor de diseño AbsoluteLayout, no incluida en el repositorio. La partida de ejemplo se generó mediante clics programados con nombres ficticios; no es una prueba integral de autenticación ni de una partida completa.

## Diseño y estructura

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/classes-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/classes-light.svg">
  <img alt="Relaciones simplificadas entre las clases de juego y persistencia" src="assets/classes-light.svg" width="900">
</picture>

Diagrama de relaciones simplificado, reconstruido a partir del código; no es un UML original ni incluye todas las dependencias.

| Componente | Responsabilidad |
| --- | --- |
| [`Tablero`](src/buscaminas/Tablero.java), [`Casilla`](src/buscaminas/Casilla.java) | Matriz, generación de minas, vecinos y revelado. |
| [`Partida`](src/buscaminas/Partida.java), [`Marcador`](src/buscaminas/Marcador.java) | Turnos y puntuaciones. |
| [`Usuario`](src/buscaminas/Usuario.java), [`Jugador`](src/buscaminas/Jugador.java), [`Administrador`](src/buscaminas/Administrador.java) | Modelo de usuarios e herencia. |
| [`Estadisticas`](src/buscaminas/Estadisticas.java), [`InfoPartidas`](src/buscaminas/InfoPartidas.java) | Estadísticas y registros de partidas. |
| [`Almacen_*`](src/buscaminas) | Lectura, escritura y actualización de archivos. |
| [`interfaces/`](src/interfaces) | Ventanas Swing, eventos y coordinación de juego. |

## Algoritmos

1. `calcularMinas()` selecciona posiciones aleatorias hasta colocar 51 minas distintas.
2. `calcularNumeros()` recorre el tablero y aumenta el contador de cada vecino de las minas. `casillasAdyacentes()` comprueba las ocho direcciones y los límites de la matriz.
3. `seleccionarCasilla()` utiliza callbacks `Consumer<Casilla>` para notificar a la interfaz; si la casilla está vacía, recorre recursivamente los vecinos no marcados como seleccionados.
4. `InterfazPartida` actualiza la puntuación y el turno, y registra los resultados al alcanzar la condición de victoria.

Para un tablero de F × C con M minas, el cálculo de vecinos cuesta O(F × C + 8M); el revelado recursivo puede visitar hasta O(F × C) casillas, con pila proporcional a la profundidad de recorrido. La colocación aleatoria puede repetir intentos, por lo que su coste depende de la ocupación.

## Instalación y ejecución

Requisitos: JDK 8 (objetivo original), Apache NetBeans con soporte Java/Ant y las bibliotecas de diseño referenciadas por el proyecto (Absolute Layout y Beans Binding). Se necesita un entorno gráfico.

```bash
git clone https://github.com/Corti23/minesweeper-java.git
cd minesweeper-java
```

1. Abre la carpeta del proyecto en NetBeans (`File → Open Project`).
2. Si aparecen referencias de bibliotecas sin resolver, corrígelas en las propiedades del proyecto (`Libraries`). La interfaz importa `org.netbeans.lib.awtextra` (Absolute Layout).
3. Selecciona `interfaces.InterfazInicio` como clase principal si fuese necesario.
4. Ejecuta `Clean and Build` y después `Run Project` (F6).

Ejecuta desde la raíz del proyecto: el código utiliza rutas relativas a `src/ficheros/`. Mantén una copia de los datos de prueba, ya que las partidas y las acciones administrativas pueden modificar estos archivos. Utiliza únicamente datos de demostración sin credenciales reales.

## Persistencia y archivos

```text
src/
├── buscaminas/   # Lógica de juego, modelos y almacenes
├── interfaces/  # Ventanas Swing y formularios .form
├── ficheros/    # Datos serializados y registros TXT
└── img/         # Imágenes originales de la interfaz
nbproject/       # Configuración NetBeans
build.xml        # Compilación Ant
```

La aplicación conserva usuarios y estadísticas en archivos `.ser` y registros de partidas/tableros en TXT; no necesita una base de datos ni un servidor externo.

## Verificación y limitaciones

- `Prueba.java` contiene comprobaciones manuales de los almacenes; no constituye una suite automatizada de tests.
- Durante la revisión del portfolio se compiló el núcleo con JDK 21 y objetivo Java 8, y se verificaron 100 tableros generados: dimensiones, número de minas y recuentos de vecinos correctos en todos ellos.
- La interfaz se compiló y se capturó con una adaptación temporal de AbsoluteLayout. No se verificó la compilación Ant/NetBeans original ni una partida completa con persistencia.

## Próximas mejoras

- Sustituir comparaciones de cadenas por `.equals()` o un enum para los estados de casilla.
- Separar la coordinación de turnos y el fin de partida de la interfaz Swing; añadir tests de revelado recursivo, puntuación, turnos y persistencia.
- Eliminar credenciales en texto plano y datos de usuario de ejemplo del repositorio público, utilizar hashes de contraseña y evitar deserializar datos no confiables.
- Gestionar dependencias de forma reproducible y automatizar la compilación y los tests.

Proyecto académico conservado en su idioma original. La documentación de portfolio no modifica el código fuente ni atribuye contribuciones individuales no verificadas.

<div align="center">

# Sistema de Gestión de Biblioteca Municipal

**Aplicación de escritorio en Java y MySQL** para administrar libros, lectores, préstamos, devoluciones y sanciones.

[Capturas](#capturas) · [Cómo funciona](#cómo-funciona) · [Base de datos](#base-de-datos) · [Instalación](#instalación)

![Java](https://img.shields.io/badge/Java-Swing-ED8B00?logo=openjdk&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white)
![JDBC](https://img.shields.io/badge/JDBC-Connector%2FJ-5382A1)
![SQL](https://img.shields.io/badge/SQL-Procedimientos%20almacenados-336791)
![Eclipse](https://img.shields.io/badge/Eclipse-2C2255?logo=eclipseide&logoColor=white)

</div>

## Contexto

Proyecto académico desarrollado en equipo. Simula la operación de una biblioteca municipal con dos tipos de usuario: **administradores**, que gestionan el catálogo y a los lectores, y **lectores**, que consultan, rentan y devuelven libros.

![Catálogo de libros del administrador](docs/img/admin-libros.png)

## El problema

Cuando los préstamos se controlan a mano es difícil saber cuántos ejemplares quedan, quién tiene cada libro y quién se retrasó en devolverlo.

## La solución

Un sistema que aplica las reglas de la biblioteca de forma automática y guarda cada movimiento:

- **Dos perfiles de acceso:** administrador y lector, cada uno con su propia interfaz.
- **Catálogo e inventario:** alta, edición y consulta de libros. El stock baja al prestar y sube al devolver.
- **Límite de préstamos:** cada lector puede tener hasta 3 libros a la vez y no puede rentar dos veces el mismo.
- **Sanciones automáticas:** si la devolución pasa de 3 días (sin contar domingos), el sistema registra una sanción. Con 3 sanciones la cuenta queda suspendida.
- **Historial de movimientos:** registros, ingresos, rentas, devoluciones y sanciones, con filtro por tipo.
- **Control de intentos:** el programa se cierra después de 3 inicios de sesión fallidos.

## Capturas

| Inicio de sesión | Catálogo del lector |
|---|---|
| ![Inicio de sesión](docs/img/login.png) | ![Catálogo del lector](docs/img/lector-catalogo.png) |

| Lectores y sanciones | Historial de movimientos |
|---|---|
| ![Lectores y sanciones](docs/img/admin-lectores.png) | ![Historial](docs/img/admin-historial.png) |

> Los lectores que aparecen en las capturas son datos de ejemplo.

## Cómo funciona

```mermaid
flowchart LR
  L["Lector elige un libro"] --> V{"¿Tiene menos de 3 libros<br/>y hay stock?"}
  V -- "No" --> X["Se rechaza el préstamo"]
  V -- "Sí" --> P["Se registra el préstamo<br/>y baja el stock"]
  P --> D["Devolución<br/>y sube el stock"]
  D --> T{"¿Pasaron más de 3 días?"}
  T -- "No" --> H["Historial"]
  T -- "Sí" --> S["Sanción automática"]
  S --> H
```

## Base de datos

```mermaid
erDiagram
  LECTOR ||--o{ LECTOR_LIBRO : renta
  LIBRO ||--o{ LECTOR_LIBRO : "es rentado"
  LECTOR |o--o{ HISTORIAL : genera
  LIBRO |o--o{ HISTORIAL : aparece
  ADMINISTRADOR |o--o{ HISTORIAL : genera
```

El script [`BD_BIBLIOTECA_MUNICIPAL.sql`](BD_BIBLIOTECA_MUNICIPAL.sql) crea las 5 tablas, los 9 procedimientos almacenados (libros, sanciones, historial y lectores) y los datos de ejemplo.

## Estructura del proyecto

```text
BD_BIBLIOTECA_MUNICIPAL.sql      Tablas, procedimientos y datos de ejemplo
GestionBibliotecaMunicipal/src/
├── Interfaces/                  Ventanas Swing: login, registro, administrador y lector
├── Clases/                      Libro, Lector, Administrador, préstamos e historial
├── Arrays/                      Consultas y listados de libros y lectores
├── ConexionMySQL/               Conexión JDBC
└── IMAGENES/                    Recursos gráficos
```

## Instalación

**Requisitos:** JDK 17 o superior, MySQL 8, Eclipse y [MySQL Connector/J](https://dev.mysql.com/downloads/connector/j/).

1. Clonar el repositorio:
   ```bash
   git clone https://github.com/RobertoTC04/SistemaGesti-nBiblioteca.git
   ```
2. Ejecutar `BD_BIBLIOTECA_MUNICIPAL.sql` en MySQL.
3. Importar la carpeta `GestionBibliotecaMunicipal` en Eclipse y agregar el conector de MySQL en *Build Path*.
4. Poner el usuario y la contraseña de MySQL en `src/ConexionMySQL/ConexionMySQL.java`.
5. Ejecutar `src/Interfaces/InicioDeSesion.java`. Los usuarios de ejemplo están en el script SQL.

## Mejoras pendientes

- Guardar las contraseñas cifradas.
- Leer los datos de conexión desde un archivo de configuración.
- Agregar pruebas automáticas a las reglas de préstamo y sanción.

## Autor

**Roberto Torres Casapia** · Estudiante de Ingeniería de Sistemas Computacionales

[GitHub @RobertoTC04](https://github.com/RobertoTC04) · rtorrescasapia@gmail.com

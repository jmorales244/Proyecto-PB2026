# Sistema de Control de Préstamos de Equipo de Laboratorio

Aplicación de consola desarrollada en **lenguaje C** para administrar el inventario de equipo de laboratorio, registrar préstamos y devoluciones, consultar historiales de movimientos y generar reportes generales.

Este proyecto fue desarrollado como parte de la asignatura **Programación Básica** de la Licenciatura en Ingeniería en Ciencias de la Computación de la Benemérita Universidad Autónoma de Puebla (BUAP).

## Descripción del proyecto

El sistema permite llevar el control de los equipos disponibles en un laboratorio académico. Cada equipo cuenta con un código único, nombre, categoría, cantidad total de unidades, unidades disponibles y unidades prestadas.

También registra los movimientos realizados durante un periodo de cuatro semanas, permitiendo consultar el historial de préstamos y devoluciones de cada equipo.

La aplicación utiliza una estructura modular, separando las responsabilidades en distintos archivos fuente y de cabecera para facilitar la organización, mantenimiento y comprensión del código.

## Funcionalidades principales

- **Registro de equipos:** captura de códigos únicos, nombres, categorías y cantidades iniciales.
- **Catálogo de equipos:** visualización de los equipos registrados y sus existencias.
- **Préstamos:** registro de unidades prestadas, validando la disponibilidad.
- **Devoluciones:** registro de unidades devueltas, evitando exceder la cantidad actualmente prestada.
- **Búsqueda lineal:** localización de equipos mediante su código.
- **Búsqueda binaria:** búsqueda por código después de ordenar el catálogo.
- **Búsqueda por nombre:** localización de equipos mediante su nombre.
- **Ordenamiento por inserción:** organización del catálogo en orden ascendente según el código.
- **Historial de movimientos:** consulta de préstamos y devoluciones registrados durante las cuatro semanas.
- **Reporte general:** resumen de las existencias y movimientos del inventario.

## Tecnologías y conceptos utilizados

- Lenguaje C
- GCC (GNU Compiler Collection)
- Programación modular mediante archivos `.c` y `.h`
- Estructuras (`struct`)
- Arreglos unidimensionales y matrices
- Funciones y prototipos
- Apuntadores y aritmética de apuntadores
- Paso de parámetros por valor y por referencia
- Búsqueda lineal y binaria
- Ordenamiento por inserción
- Validación de datos y condiciones de integridad

## Organización del proyecto

El código fuente está dividido en los siguientes módulos:

| Archivo | Responsabilidad |
|---|---|
| `main.c` | Control del menú principal y coordinación del programa. |
| `laboratorio.c` / `laboratorio.h` | Definición de la estructura `Equipo`, constantes y funciones auxiliares compartidas. |
| `equipos.c` / `equipos.h` | Registro inicial y visualización del catálogo de equipos. |
| `prestamos.c` / `prestamos.h` | Registro y validación de préstamos y devoluciones. |
| `busquedas.c` / `busquedas.h` | Búsquedas por código y nombre, y ordenamiento por inserción. |
| `reportes.c` / `reportes.h` | Consulta del historial de movimientos y generación del reporte general. |

## Integrantes y contribuciones

El proyecto fue desarrollado en equipo. Cada integrante tuvo asignados módulos y responsabilidades específicas:

| Integrante | Módulos asignados | Contribución |
|---|---|---|
| **Pérez Flores Eileen Hilda** | `main.c`, `laboratorio.c`, `laboratorio.h` | Arquitectura general del programa, coordinación del menú principal, estructura compartida `Equipo`, constantes y funciones auxiliares. |
| **Martínez Martínez Samuel** | `equipos.c`, `equipos.h` | Registro de equipos, validación de datos y administración del catálogo. |
| **Vazquez Bernardino Jonas** | `prestamos.c`, `prestamos.h` | Lógica de préstamos y devoluciones, actualización del inventario y validación de las transacciones. |
| **Juárez Morales Julian Jheremy** | `busquedas.c`, `busquedas.h` | Búsqueda lineal, búsqueda binaria, búsqueda por nombre y ordenamiento por inserción. |
| **Juárez Nájera Oscar Giovanni** | `reportes.c`, `reportes.h` | Consulta del historial de movimientos, generación de reportes generales y verificación de las condiciones de integridad del inventario. |

## Compilación y ejecución

Para compilar el proyecto es necesario tener instalado GCC y ejecutar el siguiente comando desde la carpeta que contiene los archivos fuente:

```bash
gcc -Wall -Wextra -pedantic -std=c99 main.c laboratorio.c equipos.c prestamos.c busquedas.c reportes.c -o laboratorio.exe
```

Para ejecutar el programa en Windows PowerShell:

```powershell
.\laboratorio.exe
```

## Modelo de datos

La información de cada equipo se organiza mediante la estructura `Equipo`, que contiene los siguientes atributos:

| Atributo | Descripción |
|---|---|
| `codigo` | Identificador único del equipo. |
| `nombre` | Nombre o descripción del equipo. |
| `categoria` | Categoría del equipo. |
| `total` | Cantidad total de unidades registradas. |
| `disponibles` | Unidades disponibles para préstamo. |
| `prestados` | Unidades que actualmente se encuentran prestadas. |
| `movimientos[4][2]` | Historial de préstamos y devoluciones durante cuatro semanas. |

Las categorías utilizadas son `Computo`, `Medicion` y `Electronica`.

La matriz de movimientos almacena las unidades prestadas en la primera columna y las unidades devueltas en la segunda, con una fila correspondiente a cada semana.

## Condiciones de integridad

El sistema verifica que las operaciones mantengan la consistencia del inventario:

- Las unidades disponibles y prestadas no pueden ser negativas.
- La suma de unidades disponibles y prestadas debe coincidir con el total.
- Las unidades prestadas acumuladas menos las devueltas deben coincidir con las unidades actualmente prestadas.
- No se permiten préstamos superiores a las unidades disponibles.
- No se permiten devoluciones superiores a las unidades actualmente prestadas.
- Los movimientos deben registrarse dentro de las cuatro semanas establecidas.
- La búsqueda binaria requiere que el catálogo esté previamente ordenado por código.

## Alcance del proyecto

La información se almacena temporalmente en memoria durante la ejecución del programa. No se utiliza una base de datos ni almacenamiento permanente en archivos externos.

El sistema se enfoca exclusivamente en la administración del inventario, sus existencias y los movimientos de préstamo y devolución.

## Objetivo académico

Este proyecto tiene como finalidad aplicar los fundamentos de programación en C mediante el desarrollo de una aplicación funcional y modular. Su implementación permite poner en práctica el uso de estructuras, arreglos, matrices, funciones, apuntadores, validaciones y algoritmos de búsqueda y ordenamiento.

---

**Benemérita Universidad Autónoma de Puebla (BUAP)**  
Facultad de Ciencias de la Computación  
Licenciatura en Ingeniería en Ciencias de la Computación  
Asignatura: Programación Básica  

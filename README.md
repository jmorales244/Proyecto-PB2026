# Sistema de Control de Préstamos de Equipo de Laboratorio

**Proyecto PB2026 – Programación Básica**

Aplicación de consola desarrollada en lenguaje C para administrar el inventario de equipos de un laboratorio académico, controlar préstamos y devoluciones, consultar historiales de movimientos y generar reportes generales.

---

## 1. Descripción del proyecto

El sistema permite llevar un control organizado de los equipos disponibles en un laboratorio académico. Su propósito es facilitar la administración del inventario y mantener un registro de las operaciones realizadas durante un periodo de cuatro semanas.

La aplicación utiliza estructuras (`struct`), arreglos unidimensionales, matrices, funciones y apuntadores para almacenar, consultar y modificar la información de los equipos.

Toda la información se conserva en memoria durante la ejecución del programa.

## 2. Funcionalidades principales

El sistema cuenta con las siguientes opciones:

| Opción | Funcionalidad |
|---|---|
| 1 | Mostrar catálogo de equipos |
| 2 | Registrar préstamos |
| 3 | Registrar devoluciones |
| 4 | Búsqueda lineal por código |
| 5 | Ordenamiento por código mediante inserción |
| 6 | Búsqueda binaria por código |
| 7 | Búsqueda de equipos por nombre |
| 8 | Consultar historial de movimientos |
| 9 | Generar reporte general |
| 0 | Finalizar el programa |

### Características adicionales

- Validación de códigos únicos.
- Control de unidades disponibles y prestadas.
- Registro de movimientos durante cuatro semanas.
- Validación de cantidades para evitar inconsistencias en el inventario.
- Protección de los registros cuando una operación es rechazada.
- Búsqueda binaria habilitada únicamente después de ordenar el catálogo.

## 3. Tecnologías utilizadas

- **Lenguaje:** C
- **Estándar:** C99
- **Compilador:** GCC
- **Entorno de desarrollo:** Visual Studio Code
- **Control de versiones:** Git y GitHub

### Bibliotecas estándar

- `stdio.h` – Entrada y salida de datos.
- `stdlib.h` – Funciones generales y conversión de datos.
- `string.h` – Manipulación y comparación de cadenas.
- `errno.h` – Manejo de errores en conversiones.
- `limits.h` – Límites de los tipos de datos enteros.

## 4. Organización del proyecto

El código fuente se encuentra dividido en archivos para facilitar su mantenimiento y comprensión.

```text
Codigo/
│
├── main.c
│
├── laboratorio.c
├── laboratorio.h
│
├── equipos.c
├── equipos.h
│
├── prestamos.c
├── prestamos.h
│
├── busquedas.c
├── busquedas.h
│
├── reportes.c
├── reportes.h
│
└── laboratorio.exe
```

### Responsabilidades de los módulos

| Archivo | Responsabilidad |
|---|---|
| `main.c` | Control del flujo general y menú principal. |
| `laboratorio.c / .h` | Definiciones compartidas, estructura `Equipo`, constantes y funciones auxiliares. |
| `equipos.c / .h` | Registro inicial y visualización del catálogo. |
| `prestamos.c / .h` | Registro y control de préstamos y devoluciones. |
| `busquedas.c / .h` | Búsquedas lineal, binaria, por nombre y ordenamiento por inserción. |
| `reportes.c / .h` | Consulta de historiales y generación de reportes. |

## 5. Compilación y ejecución

### Requisitos

- GCC instalado y disponible en el PATH del sistema.
- Terminal de Windows, PowerShell, MSYS2 o una terminal compatible.

### Compilar el proyecto

Desde la carpeta `Codigo`, ejecutar:

```bash
gcc -Wall -Wextra -pedantic -std=c99 main.c laboratorio.c equipos.c prestamos.c busquedas.c reportes.c -o laboratorio.exe
```

### Ejecutar el programa

En Windows PowerShell:

```powershell
.\laboratorio.exe
```

En caso de que la compilación termine correctamente, el programa solicitará el registro inicial de los equipos y posteriormente mostrará el menú principal.

## 6. Modelo de datos

La información de cada equipo se organiza mediante una estructura denominada `Equipo`, que contiene:

| Atributo | Descripción |
|---|---|
| `codigo` | Identificador único del equipo. |
| `nombre` | Nombre o descripción del equipo. |
| `categoria` | Categoría correspondiente. |
| `total` | Cantidad total de unidades. |
| `disponibles` | Unidades disponibles para préstamo. |
| `prestados` | Unidades actualmente prestadas. |
| `movimientos[4][2]` | Historial semanal de préstamos y devoluciones. |

Las categorías disponibles son Computo, Medicion y Electronica.

## 7. Consideraciones del sistema

- Los datos permanecen en memoria mientras el programa está en ejecución.
- No se requiere una base de datos ni almacenamiento permanente en archivos.
- El catálogo se administra mediante un arreglo unidimensional de estructuras.
- Las operaciones de préstamo y devolución mantienen la integridad de las existencias.
- La búsqueda binaria requiere que el catálogo esté previamente ordenado por código.

## 8. Objetivo académico

Este proyecto tiene como finalidad aplicar los fundamentos de programación en C mediante el desarrollo de una aplicación funcional que integra:

- Estructuras de datos mediante `typedef struct`.
- Arreglos y matrices.
- Funciones y prototipos.
- Apuntadores y aritmética de apuntadores.
- Paso de parámetros por valor y por referencia.
- Algoritmos de búsqueda y ordenamiento.
- Validación de datos e integridad de información.

---

**Proyecto desarrollado en equipo para la materia de Programación Básica.**

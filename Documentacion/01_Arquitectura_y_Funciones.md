# Pérez Flores Eileen Hilda — Arquitectura e integración

**Integrante:** Pérez Flores Eileen Hilda  
**Código a su cargo:** `main.c`, `laboratorio.h`, `laboratorio.c`

## 2. Descripción del problema y objetivo del sistema

### 2.1 Descripción del problema

En un laboratorio académico, diferentes equipos se prestan a estudiantes y profesores para realizar actividades prácticas. Cuando los registros se hacen manualmente existe el riesgo de perder datos importantes, no detectar que un equipo no ha sido devuelto, desconocer la disponibilidad de los equipos y tardar en localizar la información.

El control manual de las existencias y de los movimientos de préstamo dificulta conocer la disponibilidad de cada equipo y consultar su historial.

### 2.2 Objetivo general

Crear una aplicación en lenguaje C que permita organizar y administrar un catálogo de equipos de laboratorio, llevar el control de los préstamos y las devoluciones, y generar reportes que muestren cuántos equipos están disponibles y cuántos se encuentran prestados.

### 2.3 Objetivos específicos

- Registrar equipos verificando que cada uno tenga un código único, un nombre y una categoría válida.
- Controlar qué equipos se prestan y devuelven en cada semana, evitando préstamos de equipos no disponibles y devoluciones excedentes.
- Implementar búsquedas lineal, binaria y por nombre, además del ordenamiento por inserción.
- Registrar los movimientos de cada equipo y generar reportes generales de unidades disponibles y prestadas.

### 2.4 Alcance y delimitaciones

- **Almacenamiento en memoria:** los equipos y movimientos se guardan temporalmente mientras el programa está en ejecución; no se utilizan archivos externos ni bases de datos para persistencia.
- **Enfoque exclusivo del inventario:** no se guardan datos personales de estudiantes o docentes.
- **Capacidad:** el arreglo contempla entre 20 y 100 tipos de equipo, con entre 1 y 500 unidades por registro.
- **Periodo:** los movimientos se registran durante cuatro semanas.
- **Interfaz y búsqueda:** la interfaz es de consola y la búsqueda por nombre es exacta y distingue mayúsculas de minúsculas.

## 3. Marco teórico: funciones

Una función es un bloque de código reutilizable que tiene un nombre y realiza una tarea específica. Las funciones permiten dividir un programa grande en partes más ordenadas, facilitan el trabajo en equipo y evitan repetir código.

### Prototipo de una función

El prototipo anticipa lo que una función espera recibir —la lista de argumentos— y el tipo de dato que devuelve. Debe declararse antes de la llamada para que el compilador conozca el nombre, los parámetros y el retorno de la función.

> “El prototipo, también llamado header, describe la lista de argumentos que la función espera recibir y el tipo de dato de su valor de retorno” (Sznajdleder, *Programación Estructurada a Fondo*, p. 78).

### Paso de parámetros por valor

Se envía una copia del dato original. Si la función modifica su parámetro, no cambia la variable original. En el proyecto se ejemplifica con `semanaValida(int semana)` y `leerEnteroEnRango()`.

> “Cuando le pasamos argumentos a una función, esta solo recibe su valor. La función puede utilizar el valor del parámetro, pero no puede modificar el contenido de la variable original” (Sznajdleder, *Programación Estructurada a Fondo*, p. 88).

### Paso de parámetros por referencia mediante apuntadores

Quien llama envía una dirección mediante `&`, y la función recibe un apuntador que utiliza con `*` para modificar el dato original. En el proyecto, `leerNumero("...", &opcion)` permite que `leerNumero()` guarde el número leído directamente en la variable `opcion` de quien la llamó.

El ejemplo de `permutar(int *x, int *y)` muestra que, al enviar `&a` y `&b`, la función puede modificar los valores originales mediante `*x` y `*y`.

## 5. Organización funcional

`main()` coordina el menú y delega cada opción en la función del módulo correspondiente. Las líneas del diagrama del documento final distinguen las llamadas de `main()` a los módulos y las llamadas entre módulos.

Los módulos se apoyan entre sí en llamadas puntuales: `buscarCodigoLineal()` se utiliza desde más de un módulo, `mostrarEquipo()` y `mostrarHistorial()` también se comparten. El módulo `laboratorio` sirve de base para los demás porque proporciona la estructura `Equipo`, las constantes y las funciones auxiliares de lectura y presentación.

### Relación entre el menú y las funciones

| Momento u opción | Función llamada desde `main()` | Módulo |
|---|---|---|
| Inicio | `capturarEquipos` | `equipos` |
| Cada ciclo | `mostrarMenu` | `main.c` |
| 1 | `mostrarCatalogo` | `equipos` |
| 2 | `procesarPrestamo` | `prestamos` |
| 3 | `procesarDevolucion` | `prestamos` |
| 4 | `procesarBusquedaLineal` | `busquedas` |
| 5 | `ordenarPorCodigo` | `busquedas` |
| 6 | `procesarBusquedaBinaria` | `busquedas` |
| 7 | `procesarBusquedaNombre` | `busquedas` |
| 8 | `procesarHistorial` | `reportes` |
| 9 | `generarResumen` | `reportes` |
| 0 | Finaliza el programa | `main.c` |

## 6. Documentación de funciones del módulo

### `semanaValida`

**Prototipo:** `int semanaValida(int semana);`

- **Parámetro:** `semana` (`int`), pasado por valor; es la semana que se desea verificar.
- **Retorno:** devuelve `1` si está entre `1` y `SEMANAS` (4), y `0` en caso contrario.
- **Responsabilidad:** verifica que la semana se encuentre dentro del rango permitido. No modifica datos.

### `mostrarMenu`

**Prototipo:** `int mostrarMenu(void);`

- **Parámetros:** no recibe parámetros; obtiene la selección leyendo el teclado.
- **Retorno:** devuelve `-1` si el usuario no escribe un entero; si escribe un entero, devuelve la selección.
- **Responsabilidad:** imprime el menú y lee la opción ingresada.

### `imprimirLinea`

**Prototipo:** `void imprimirLinea(char caracter);`

- **Parámetro:** `caracter` (`char`), pasado por valor; es el carácter que se imprimirá.
- **Retorno:** `void`.
- **Responsabilidad:** dibuja un separador del ancho estándar usando `ANCHO_LINEA` y termina con un salto de línea.

### `leerLinea`

**Prototipo:** `int leerLinea(char destino[], int tam);`

- **Parámetros:** `destino` es el arreglo donde se guarda la línea; `tam` (`int`) indica su capacidad y se pasa por valor.
- **Retorno:** devuelve `1` cuando la línea cabe, `0` cuando no cabe; si ya no hay nada que leer, el programa se cierra.
- **Responsabilidad:** lee una línea completa, elimina el salto de línea y verifica el tamaño. Si la entrada es demasiado larga, descarta el excedente para no afectar la siguiente lectura.

### `leerNumero`

**Prototipo:** `int leerNumero(const char mensaje[], int *valor);`

- **Parámetros:** `mensaje` contiene el texto que se mostrará y es de solo lectura; `valor` es un apuntador a la variable donde se guardará el entero válido.
- **Retorno:** devuelve `1` si obtiene un entero válido y `0` si no lo es.
- **Responsabilidad:** muestra el mensaje, lee la línea y convierte el contenido a entero. Solo modifica la variable apuntada cuando la entrada es válida.

### `leerEnteroEnRango`

**Prototipo:** `int leerEnteroEnRango(const char mensaje[], int minimo, int maximo);`

- **Parámetros:** `mensaje` contiene el texto que se mostrará; `minimo` y `maximo` indican el rango permitido. Los tres se reciben como parámetros.
- **Retorno:** devuelve un entero dentro del rango establecido.
- **Responsabilidad:** solicita un número y vuelve a pedirlo hasta que sea válido; muestra un mensaje de error cuando corresponde.

### `leerTexto`

**Prototipo:** `int leerTexto(const char mensaje[], char destino[], int tam);`

- **Parámetros:** `mensaje` es de solo lectura; `destino` es el arreglo donde se almacena el texto; `tam` indica el tamaño máximo.
- **Retorno:** devuelve la longitud del texto, `0` si queda vacío y `-1` si supera el límite.
- **Responsabilidad:** lee una línea, elimina espacios, comprueba que quepa en el arreglo y copia el texto al destino cuando es válido.

### `recortarEspacios`

**Prototipo:** `void recortarEspacios(char texto[]);`

- **Parámetro:** `texto` es la cadena cuyos espacios y tabuladores de los extremos se eliminarán.
- **Retorno:** `void`.
- **Responsabilidad:** modifica directamente el arreglo original para quitar espacios y tabuladores al inicio y al final.

### `main`

**Prototipo:** `int main(void);`

- **Parámetros:** no recibe parámetros.
- **Retorno:** devuelve `0` cuando el programa finaliza correctamente.
- **Responsabilidad:** coordina el funcionamiento del programa: registra los equipos, muestra el menú, recibe la opción, llama a las funciones de los módulos y repite el menú hasta seleccionar `0`.

## Fuentes consultadas

- Sznajdleder, P. A. (2017). *Programación estructurada a fondo: Implementación de algoritmos en C*. Alfaomega Grupo Editor Argentino.

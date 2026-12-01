# Juárez Morales Julian Jheremy — Búsqueda y ordenamiento

**Integrante:** Juárez Morales Julian Jheremy  
**Código a su cargo:** `busquedas.h`, `busquedas.c`

## 6. Documentación de funciones

Para mantener una arquitectura modular, el programa utiliza archivos de cabecera `.h` para declarar funciones compartidas, tipos de datos personalizados y constantes. Así, varios archivos `.c` pueden comunicarse sin duplicar código.

Este módulo busca registros del catálogo por código —mediante búsqueda lineal o binaria— y por nombre. También implementa el algoritmo de ordenamiento por inserción para organizar la lista según las instrucciones del proyecto.

Las funciones principales del módulo son:

- `buscarCodigoLineal()`
- `buscarCodigoBinaria()`
- `buscarPorNombre()`
- `ordenarPorCodigo()`

Las funciones de procesamiento son:

- `procesarBusquedaLineal()`
- `procesarBusquedaBinaria()`
- `procesarBusquedaNombre()`

### 6.1. `buscarCodigoLineal`

**Prototipo:** `Equipo *buscarCodigoLineal(Equipo equipos[], int cantidad, int codigo);`

La función recibe el arreglo, el número de registros almacenados y el código que el usuario desea localizar. Recorre el arreglo utilizando apuntadores: define el inicio en `equipos`, calcula el final con `equipos + cantidad` y avanza con `p++` hasta encontrar el código o llegar al final.

```c
Equipo *p;
Equipo *fin = equipos + cantidad;

for (p = equipos; p < fin; p++) {
    if (p->codigo == codigo) {
        return p;
    }
}
return NULL;
```

Al devolver `p`, proporciona la dirección del registro original y permite acceder a todos sus campos desde otras funciones. Si no encuentra el código, devuelve `NULL`.

### 6.2. `buscarCodigoBinaria`

**Prototipo:** `Equipo *buscarCodigoBinaria(Equipo equipos[], int cantidad, int codigo);`

La búsqueda binaria localiza el código mediante la reducción sucesiva del intervalo, pero requiere que la lista esté ordenada de menor a mayor.

La posición central se calcula mediante:

\[
medio = bajo + rac{alto-bajo}{2}
\]

`bajo` representa el índice inferior del intervalo considerado y `alto` el índice superior. Si el valor central es menor que el buscado, se continúa desde `medio + 1`; si es mayor, se reduce el límite superior a `medio - 1`. El proceso continúa hasta encontrar el código o agotar el intervalo. Si no lo encuentra, devuelve `NULL`.

La búsqueda binaria requiere un arreglo ordenado porque, de lo contrario, al descartar una mitad se podría eliminar la parte que contiene el valor buscado. El indicador `catalogoOrdenado` evita ejecutar la búsqueda antes de ordenar el catálogo.

### 6.3. `buscarPorNombre`

**Prototipo:** `Equipo *buscarPorNombre(Equipo equipos[], int cantidad, const char nombre[]);`

La función recorre los registros y compara los nombres con `strcmp()`. La comparación es exacta y sensible a mayúsculas y minúsculas. Cuando encuentra una coincidencia devuelve la dirección del registro; si no existe, devuelve `NULL`.

### 6.4. `ordenarPorCodigo`

**Prototipo:** `void ordenarPorCodigo(Equipo equipos[], int cantidad);`

La función utiliza el algoritmo de ordenamiento por inserción para acomodar los códigos en orden ascendente. Comienza en el índice uno y compara cada elemento con la parte que ya está ordenada. Si un elemento anterior es mayor, lo desplaza a la derecha para hacer espacio e insertar el elemento actual en la posición correspondiente.

El ordenamiento prepara el catálogo para la búsqueda binaria. Además, mueve estructuras completas, no solamente el campo del código, para conservar asociados todos los datos de cada equipo.

### 6.5. Funciones de procesamiento

Las funciones de procesamiento coordinan la interacción con el usuario y el manejo de los resultados:

- **`procesarBusquedaLineal()`** es de tipo `void`. Solicita el código, valida que sea un entero y muestra el resultado de `buscarCodigoLineal()`.
- **`procesarBusquedaBinaria()`** es de tipo `void`. Verifica que el catálogo esté ordenado antes de utilizar la búsqueda binaria; después muestra el resultado.
- **`procesarBusquedaNombre()`** proporciona la entrada para que `buscarPorNombre()` realice la búsqueda y muestra el resultado.

Estas funciones no implementan los algoritmos de búsqueda; actúan como intermediarias entre el usuario y las funciones que buscan. Si una función de búsqueda devuelve `NULL`, informan que no se encontró el valor solicitado.

## 7. Explicación de apuntadores

El proyecto utiliza un arreglo de estructuras `Equipo`, por lo que el tipo `Equipo *` permite acceder a los registros originales. Por ejemplo, `buscarCodigoLineal()` devuelve el apuntador `p`, que contiene la dirección del registro encontrado. Si no lo encuentra, devuelve `NULL`.

Esto permite que el programa compruebe si la información existe antes de mostrarla o editarla y conecta las funciones de búsqueda con el resto del programa.

### 7.1. Aritmética de apuntadores y acceso a estructuras

El apuntador conoce el tamaño de la estructura `Equipo`. Al utilizar `p++`, avanza de una estructura a la siguiente, no campo por campo dentro de la misma estructura.

| Operador o expresión | Uso descrito |
|---|---|
| `*` | Declara o desreferencia un apuntador. |
| `Equipo *p` | Declara un apuntador a una estructura `Equipo`. |
| `&` | Obtiene la dirección de una variable o estructura. |
| `p->codigo` | Accede a un campo de la estructura a través del apuntador. |

## 8. Descripción de los algoritmos de ordenamiento y búsqueda

La búsqueda lineal y la binaria comparan elementos con el valor solicitado. La búsqueda lineal revisa los elementos uno por uno y no requiere que estén ordenados. La búsqueda binaria reduce el intervalo de búsqueda, pero requiere que los elementos estén ordenados.

El ordenamiento por inserción organiza los códigos de manera ascendente. Toma cada elemento, lo compara con los elementos ya ordenados y desplaza los valores mayores hacia la derecha hasta encontrar la posición correcta.

Un detalle importante es que el ordenamiento utiliza el código para decidir la posición, pero desplaza toda la estructura. Así, todos los valores permanecen asociados al registro correcto.

### 8.1. Eficiencia de los algoritmos

La notación Big O representa el orden de crecimiento del trabajo de un algoritmo cuando aumenta la cantidad de registros.

| Complejidad | Interpretación | Algoritmo |
|---|---|---|
| `O(n²)` | Puede crecer proporcionalmente al cuadrado del número de registros. | Ordenamiento por inserción, en el caso general descrito. |
| `O(n)` | El trabajo crece proporcionalmente a la cantidad de elementos. | Búsqueda lineal. |
| `O(log₂ n)` | Reduce aproximadamente a la mitad el intervalo restante en cada paso. | Búsqueda binaria. |

## Fuentes consultadas

- Microsoft. (2023, 25 de enero). *Pointer declarations*. Microsoft Learn. https://learn.microsoft.com/en-us/cpp/c-language/pointer-declarations?view=msvc-160
- OpenDSA Project Contributors. (2024, 18 de julio). *7.1. Searching in an array*. OpenDSA Data Structures and Algorithms Modules. https://opendsa-server.cs.vt.edu/ODSA/Books/pubbook/odsa-all-0013bb43-a12f-4ab3-9b86-73b317f1e37e/fall-2024/Public_OpenDSA_F24/html/BinarySearch.html
- OpenDSA Project Contributors. (2026, 25 de octubre). *12.3. Insertion sort*. OpenDSA Complete Catalog. https://dsa.ariostar.com/Books/Catalog/html/InsertionSort.html
- cppreference.com. (s. f.). `strcmp`. https://en.cppreference.com/w/c/string/byte/strcmp

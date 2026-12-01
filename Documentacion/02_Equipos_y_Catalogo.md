# Martínez Martínez Samuel — Registro de equipos y catálogo

**Integrante:** Martínez Martínez Samuel  
**Código a su cargo:** `equipos.c`, `equipos.h`

## 3. Marco teórico: aritmética de apuntadores

La aritmética de apuntadores es el conjunto de operaciones permitidas sobre direcciones de memoria. Estas operaciones permiten desplazarse de forma secuencial según el tamaño en bytes del tipo de dato al que apunta el puntero. Por eso, sumar o restar una unidad a un apuntador no lo desplaza un solo byte, sino el tamaño completo del tipo base.

### Principio de escalamiento

El desplazamiento de un apuntador se ajusta automáticamente al tamaño del tipo de dato al que apunta. El compilador utiliza `sizeof(tipo_dato)` para posicionarlo correctamente en el siguiente elemento de memoria.

### Operaciones permitidas descritas

1. **Incremento (`ap++`):** avanza la dirección almacenada exactamente `sizeof(tipo_dato)` bytes, hasta el siguiente elemento contiguo.
2. **Decremento (`ap--`):** retrocede exactamente `sizeof(tipo_dato)` bytes, hasta el elemento anterior.

El acceso `equipos[i].codigo` equivale a desplazar el apuntador y utilizar el operador flecha: `(equipos + i)->codigo`.

```c
equipos[i].codigo       // Notación de arreglo
(equipos + i)->codigo  // Notación de apuntador
```

### Paso por valor y por referencia

- **Paso por valor:** la función recibe una copia del dato original. Por ejemplo, `int cantidad` en `mostrarCatalogo()`. Una modificación local no cambia el valor original.
- **Paso por referencia mediante apuntadores:** se pasa la dirección de memoria de la variable original, como `int *cantidad` en `capturarEquipos()`. La función puede utilizar `*cantidad` para modificar directamente el valor almacenado en `main()`.
- **Calificador `const`:** parámetros como `const Equipo equipos[]` o `const Equipo *equipo` establecen un contrato de solo lectura. El compilador impide que la función altere los atributos durante consultas o impresiones.

## 4. Diseño de la estructura `Equipo`

Se utiliza `typedef` junto con `struct` para definir la estructura `Equipo`. `typedef` facilita su uso al crear variables, arreglos y parámetros sin tener que repetir la palabra `struct`.

La estructura agrupa siete miembros y el catálogo puede almacenar hasta 100 registros.

| Miembro | Tipo | Descripción |
|---|---|---|
| `codigo` | `int` | Identificador único del equipo, entre 1 y 99,999; sirve para buscarlo y ordenarlo. |
| `nombre` | `char` | Nombre del equipo; permite espacios y hasta 39 caracteres visibles. |
| `categoria` | `char` | Clasificación del equipo: `Computo`, `Medición` o `Electrónica`. |
| `total` | `int` | Cantidad total de unidades existentes, entre 1 y 500. |
| `disponibles` | `int` | Cantidad de unidades disponibles para préstamo. |
| `prestados` | `int` | Cantidad de unidades actualmente prestadas. |
| `movimientos[SEMANAS][COLUMNAS_MOV]` | `int` | Matriz que registra el historial de operaciones durante cuatro semanas. |

### 4.1. Matriz de movimientos

`movimientos[SEMANAS][COLUMNAS_MOV]` equivale a una matriz de 4 filas por 2 columnas.

- **Filas (índices 0 a 3):** representan las semanas 1, 2, 3 y 4, respectivamente.
- **Columnas (índices 0 y 1):** distinguen el tipo de operación:
  - Columna 0: acumula las unidades prestadas.
  - Columna 1: acumula las unidades devueltas.

Al dar de alta un equipo, todas las celdas de la matriz se inicializan en cero durante `capturarEquipos()`. Cada nuevo registro inicializa todas las semanas y columnas antes de incrementar `*cantidad`.

## 7. Documentación de funciones del módulo

### `capturarEquipos`

**Prototipo:** `void capturarEquipos(Equipo equipos[], int *cantidad);`

- **Parámetros:** `equipos[]` es el arreglo donde se guardarán los registros; `cantidad` es un apuntador entero que almacena el número de equipos registrados.
- **Retorno:** `void`; actualiza el arreglo y el contador mediante el apuntador.
- **Responsabilidad:** solicita el código, nombre, categoría y cantidad total de cada equipo. Verifica que el código no esté repetido, que el nombre no esté vacío ni exceda el límite y que la categoría sea válida.

### `mostrarCatalogo`

**Prototipo:** `void mostrarCatalogo(const Equipo equipos[], int cantidad);`

- **Parámetros:** `equipos[]` es un arreglo constante, de solo lectura; `cantidad` indica cuántos equipos se han capturado.
- **Retorno:** `void`; muestra la información.
- **Responsabilidad:** verifica si el catálogo contiene registros. Si los hay, muestra una tabla con la información de los equipos; de lo contrario, informa que el catálogo está vacío.

### `mostrarEquipo`

**Prototipo:** `void mostrarEquipo(const Equipo *equipo);`

- **Parámetro:** `equipo` es un apuntador constante a un equipo específico.
- **Retorno:** `void`.
- **Responsabilidad:** imprime la información completa de un equipo localizado mediante una búsqueda, incluyendo nombre, código, unidades disponibles e historial de movimientos.

### `categoriaValida`

**Prototipo:** `int categoriaValida(const char categoria[]);`

- **Parámetro:** `categoria` es la cadena ingresada por el usuario.
- **Retorno:** devuelve `1` si coincide exactamente con una categoría permitida y `0` en caso contrario.
- **Responsabilidad:** comprueba que la categoría sea `Computo`, `Medición` o `Electrónica`.

### `codigoExiste`

**Prototipo:** `int codigoExiste(const Equipo equipos[], int cantidad, int codigo);`

- **Parámetros:** `equipos[]` es el catálogo de solo lectura; `cantidad` indica cuántos registros hay; `codigo` es el identificador que se desea verificar.
- **Retorno:** devuelve `1` si el código ya existe y `0` si no está registrado.
- **Responsabilidad:** busca si el código proporcionado ya aparece en el catálogo, garantizando que no haya códigos duplicados.

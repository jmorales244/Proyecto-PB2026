# Vazquez Bernardino Jonas — Transacciones del inventario

**Integrante:** Vazquez Bernardino Jonas  
**Código a su cargo:** `prestamos.h`, `prestamos.c`

## 3. Marco teórico: apuntadores

Todas las variables de un programa necesitan un espacio en memoria. Un apuntador es una variable que almacena la dirección de memoria de otra variable; en lugar de guardar directamente un valor, guarda dónde se encuentra ese valor.

### Operadores básicos

| Operador | Nombre | Función | Ejemplo |
|---|---|---|---|
| `&` | Dirección de | Obtiene la dirección de una variable. | `p = &x;` |
| `*` | Indirección o desreferencia | Accede al valor guardado en la dirección a la que apunta el apuntador. | `*p = 5;` |

Si un apuntador no apunta a una dirección válida, se puede inicializar con `NULL`. Es importante verificar que no sea `NULL` antes de desreferenciarlo.

### Paso por valor y paso por referencia

En C los parámetros se pasan por valor: la función recibe una copia. Si se necesita modificar el contenido original, se pasa su dirección mediante un apuntador; la función accede al dato original a través de ese apuntador.

### Operador `->`

Cuando un apuntador señala a una estructura, el operador `->` permite acceder a sus campos.

```c
Equipo *equipo;

(*equipo).disponibles;
equipo->disponibles;
```

- `.` se utiliza cuando se tiene directamente la estructura.
- `->` se utiliza cuando se tiene un apuntador a la estructura.

El operador `->` es una forma más clara de escribir `(*apuntador).campo`.

### Apuntadores constantes

| Declaración | Significado | ¿Puede cambiar el dato? | ¿Puede cambiar a dónde apunta? |
|---|---|---:|---:|
| `const Equipo *p` | Apuntador a dato constante | No | Sí |
| `Equipo *const p` | Apuntador constante | Sí | No |
| `const Equipo *const p` | Apuntador constante a dato constante | No | No |

El uso común de `const Equipo *p` es en funciones que solo necesitan consultar una estructura, por ejemplo para mostrarla. Las operaciones de préstamo y devolución sí requieren modificar el equipo, por lo que reciben `Equipo *`.

## 6. Documentación de funciones del módulo

### `registrarPrestamo`

**Prototipo:** `int registrarPrestamo(Equipo *equipo, int semana, int cantidad);`

- **Parámetros:** `equipo` apunta al registro que se va a prestar; `semana` indica la semana del préstamo (1 a `SEMANAS`); `cantidad` es el número de unidades que se prestarán.
- **Retorno:** `1` si el préstamo se registró; `0` si fue rechazado.
- **Responsabilidad:** valida las condiciones y, si todas son correctas, resta unidades de `disponibles`, suma unidades a `prestados` y acumula el movimiento en la semana correspondiente. Si se rechaza, el equipo permanece sin cambios.

### `registrarDevolucion`

**Prototipo:** `int registrarDevolucion(Equipo *equipo, int semana, int cantidad);`

- **Parámetros:** `equipo` apunta al registro al que se devolverán unidades; `semana` indica la semana de devolución; `cantidad` es el número de unidades devueltas.
- **Retorno:** `1` si la devolución se registró; `0` si fue rechazada.
- **Responsabilidad:** valida las condiciones y, si son correctas, incrementa las unidades disponibles, disminuye las unidades prestadas y acumula la devolución en la matriz de movimientos. La cantidad no puede superar las unidades actualmente prestadas.

### `procesarPrestamo`

**Prototipo:** `void procesarPrestamo(Equipo equipos[], int cantidad);`

- **Parámetros:** el arreglo de equipos y la cantidad de registros.
- **Retorno:** `void`; informa el resultado en pantalla.
- **Responsabilidad:** solicita el código del equipo, semana y unidades. Busca el equipo mediante `buscarCodigoLineal()`, que devuelve un apuntador al elemento del arreglo o `NULL`, y llama a `registrarPrestamo()`. Si los datos son inválidos, cancela la operación sin afectar el inventario.

### `procesarDevolucion`

**Prototipo:** `void procesarDevolucion(Equipo equipos[], int cantidad);`

- **Parámetros:** el arreglo de equipos y la cantidad de registros.
- **Retorno:** `void`; informa el resultado en pantalla.
- **Responsabilidad:** realiza el proceso equivalente al préstamo, pero para devoluciones. Solicita los datos, localiza el equipo y llama a `registrarDevolucion()` para determinar si se acepta o rechaza la operación.

Las funciones se separan en dos niveles: las funciones de registro contienen las reglas de la operación y no interactúan con el usuario; las funciones de proceso se encargan de la entrada y salida. Esto permite probar las reglas de manera individual y mantiene el código organizado.

## 7. Uso de apuntadores en préstamo y devolución

### ¿Por qué `Equipo *` y no `Equipo`?

Si `registrarPrestamo()` recibiera un `Equipo` por valor, trabajaría sobre una copia completa de la estructura. Las modificaciones se perderían al terminar la función y el equipo real del arreglo no cambiaría.

Al recibir `Equipo *`, la función obtiene la dirección del registro original. Cada asignación realizada con `->` modifica directamente el inventario, sin copiar toda la estructura, incluyendo el nombre y la matriz de movimientos.

### Cómo se obtiene el apuntador

El apuntador se obtiene mediante la función de búsqueda:

```c
equipo = buscarCodigoLineal(equipos, cantidad, codigo);

if (equipo == NULL) {
    /* El equipo no fue localizado */
}

registrarPrestamo(equipo, semana, unidades);
```

`buscarCodigoLineal()` devuelve la dirección del elemento del arreglo donde se encuentra el código. Si no lo encuentra, devuelve `NULL`. El mismo apuntador se pasa a `registrarPrestamo()` o `registrarDevolucion()`, de modo que las funciones trabajan sobre el mismo registro.

### Uso de `->`

Dentro de las transacciones, `equipo` es un apuntador y sus campos se modifican mediante el operador flecha:

```c
equipo->disponibles -= cantidad;
equipo->prestados += cantidad;
equipo->movimientos[semana - 1][COL_PRESTAMOS] += cantidad;
```

### Verificación de `NULL`

Las funciones verifican que `equipo` no sea `NULL` antes de acceder a sus campos. Esta comprobación evita desreferenciar un apuntador nulo.

## 9. Condiciones de integridad

Las condiciones se validan antes de modificar el registro y en el siguiente orden:

| # | Condición | Aplica a | Qué evita |
|---|---|---|---|
| 1 | `equipo != NULL` | Préstamo y devolución | Desreferenciar un apuntador nulo o un equipo inexistente. |
| 2 | La semana está entre 1 y `SEMANAS` (`semanaValida()`). | Préstamo y devolución | Escribir fuera de los límites de la matriz de movimientos. |
| 3 | `cantidad > 0` | Préstamo y devolución | Operaciones vacías o negativas. |
| 4a | `cantidad <= equipo->disponibles` | Préstamo | Restar más unidades de las disponibles. |
| 4b | `cantidad <= equipo->prestados` | Devolución | Devolver más unidades de las que están prestadas. |

Todos los `return 0` se ejecutan antes de cualquier asignación. Solo se modifica el equipo cuando todas las condiciones se cumplen. Por lo tanto, una operación rechazada no modifica ningún campo.

Además:

- `disponibles` y `prestados` deben permanecer mayores o iguales a cero.
- `disponibles + prestados` debe mantenerse igual a `total`.
- Los movimientos semanales solo se acumulan cuando la operación se realiza correctamente.
- `equipoEsConsistente()` en `reportes.c` comprueba las invariantes después de las pruebas.

### Valor de retorno

Las funciones devuelven `1` para indicar éxito y `0` para indicar rechazo. Esto permite evaluar el resultado mediante condiciones como `if (registrarPrestamo(...))`.

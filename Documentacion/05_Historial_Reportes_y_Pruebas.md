# Juárez Nájera Oscar Giovanni — Historial, reportes y pruebas

**Integrante:** Juárez Nájera Oscar Giovanni  
**Código a su cargo:** `reportes.h`, `reportes.c`

## 9. Condiciones de integridad utilizadas para controlar los préstamos y devoluciones

La revisión de que los datos tengan sentido se realiza principalmente en `equipoEsConsistente()`. El resultado final se muestra en el reporte general dentro de `generarResumen()`. El propósito es evitar que el programa trabaje con información incoherente, como cantidades negativas o valores que no coinciden entre las existencias registradas y los movimientos semanales.

### Funcionamiento de `equipoEsConsistente()`

Al revisar un equipo, la función recorre todas las semanas y acumula por separado el total de unidades prestadas y el total de unidades devueltas. Después evalúa cuatro condiciones unidas mediante operadores lógicos de conjunción; todas deben cumplirse para que la función devuelva `1`. Si alguna falla, devuelve `0`.

Las cuatro condiciones son:

1. `disponibles >= 0`: no puede haber menos de cero unidades disponibles.
2. `prestados >= 0`: no puede haber menos de cero unidades prestadas.
3. `disponibles + prestados == total`: las unidades disponibles y prestadas deben sumar exactamente el total registrado.
4. `prestamos acumulados - devoluciones acumuladas == prestados`: la diferencia entre todas las unidades prestadas y devueltas debe coincidir con las unidades que actualmente aparecen como prestadas.

### Verificación en `generarResumen()`

Mientras `generarResumen()` recorre el arreglo de equipos para obtener las estadísticas generales, llama a `equipoEsConsistente()` para revisar cada registro. Cada vez que la revisión devuelve falso, aumenta el contador `inconsistentes`.

Al final del reporte, si el contador es cero, se imprime que la verificación es correcta para todos los equipos. Si hay registros que no cumplen las condiciones, se muestra un error y la cantidad de equipos inconsistentes.

## 10. Resultados de las pruebas realizadas

Se realizaron pruebas para comprobar la consulta individual del historial, la generación del reporte general y la detección de errores de integridad.

### Consulta del historial

Cuando se consulta un equipo existente, `procesarHistorial()` recibe un código entero válido, utiliza `buscarCodigoLineal()` para localizar el registro y llama a `mostrarHistorial()`. En pantalla se muestran los datos básicos del equipo, una tabla con las cuatro semanas, las unidades prestadas y devueltas de cada semana, los totales de ambas columnas y las unidades que actualmente están prestadas. La consulta utiliza un apuntador constante para no modificar la información original.

También se probaron entradas que no eran enteros válidos y códigos que no estaban en el arreglo. Ante una entrada inválida, `leerNumero()` avisa y cancela la consulta. Cuando el código no existe, `buscarCodigoLineal()` devuelve `NULL` y se muestra un mensaje indicando que no se encontró el equipo. También se revisó el caso en que `mostrarHistorial()` recibe directamente un apuntador `NULL`, comprobando que lo detecta al inicio sin provocar un error de memoria.

### Pruebas de integridad

- **Escenario válido:** todos los equipos cumplieron las cuatro reglas de `equipoEsConsistente()`. La función devolvió `1` para cada equipo, el contador `inconsistentes` permaneció en cero y el reporte mostró que la verificación era correcta.
- **Escenario inválido:** se modificaron intencionalmente los valores de un equipo para que `disponibles + prestados` no coincidiera con `total`, o para que la diferencia entre préstamos y devoluciones no coincidiera con `prestados`. En este caso, `equipoEsConsistente()` devolvió `0`, aumentó el contador de inconsistentes y el reporte mostró un error con la cantidad de equipos afectados.

### Pruebas del reporte general

Se probó `generarResumen()` con varios equipos de distintas categorías y movimientos distribuidos en varias semanas. Se comprobó que se acumularan correctamente:

- Las unidades totales, disponibles y prestadas de todo el catálogo.
- La cantidad de tipos de equipo por categoría, mediante comparaciones con `strcmp()`.
- La matriz de resumen semanal, que suma los préstamos y devoluciones de todos los equipos por semana.

## 11. Evidencias de ejecución

El documento final del equipo incluye las siguientes evidencias compartidas:

- **Figura 1:** Registro inicial y visualización del catálogo de equipos.
- **Figura 2:** Registro exitoso de préstamos.
- **Figura 3:** Registro y validación de devoluciones.
- **Figura 4:** Reporte general del inventario.
- **Figura 5:** Búsqueda lineal por código.
- **Figura 6:** Validación y ordenamiento por inserción.
- **Figuras 7.1, 7.2 y 7.3:** Ordenamiento del catálogo y búsqueda binaria.
- **Figura 8:** Búsqueda de equipos por nombre.

## Alcance del contenido de esta sección

En el documento final, la parte de Oscar desarrolla las condiciones de integridad, la validación del historial y los resultados de las pruebas del reporte general. No se añadió una documentación individual de prototipos de `reportes.h/.c` porque esa descripción no aparece desarrollada en su sección del PDF.

# TP 7 — Complejidad espacial y temporal

## 1. Decidir si la palabra de la derecha es el reverso de la izquierda

Se toma `Σ = {a, b}` y se interpreta `w⁻¹` como la palabra `w` escrita al revés. La letra `c` separa ambas mitades y `X` marca los símbolos ya comparados.

1. Desde el comienzo, salta las marcas `X` y toma la primera letra sin marcar a la izquierda de `c`. La reemplaza por `X` y recuerda si era `a` o `b` en el estado.
2. Cruza `c` y llega al blanco de la derecha. Desde ahí retrocede sobre las marcas `X` hasta encontrar la última letra sin marcar. Si coincide con la que recordó, la marca y vuelve al comienzo. Si falta o difiere, rechaza.
3. Cuando ya marcó todas las letras de la izquierda, cruza `c` y acepta si hasta el blanco de la derecha encuentra únicamente marcas `X`.

**Espacio.** La máquina reutiliza las celdas de entrada para las marcas y visita como máximo los dos blancos contiguos, uno de cada lado. Para una entrada válida con `w` no vacía, visita exactamente `m + 2` celdas. La cantidad de celdas visitadas fuera de la entrada está acotada por una constante.

**Tiempo.** Para una entrada válida de longitud `m = 2k + 1`, con `k = |w|`, cada una de las `k` comparaciones hace `2m + 2` movimientos entre la ida al blanco derecho y el regreso al comienzo. La verificación final hace `m + 1` movimientos. En total son `k(2m + 2) + m + 1 = m(m + 1)` movimientos. En una entrada inválida la máquina también hace como máximo una comparación por cada letra de la izquierda, con un recorrido lineal por comparación.

Ejemplos: acepta `c`, `aca` y `abcba`. Rechaza la cadena vacía, `abcab`, `acaa` y `cc`.

## 2. Agregar un bloque `ab`

1. Recorre la cadena alternando entre un estado que espera `a` y otro que espera `b`.
2. Si llega al primer blanco después de un bloque completo, escribe `a` allí y `b` en la celda siguiente. La cadena vacía corresponde a `n = 0` y produce `ab`. Si la entrada rompe el patrón o termina con una `a` suelta, rechaza.
3. Retrocede hasta el blanco de la izquierda y mueve el cabezal a la primera letra del resultado.

**Espacio.** Para una entrada válida de longitud `m = 2n`, visita exactamente `m + 3` celdas. Son las `m` de entrada, las dos donde agrega `ab` y el blanco de la izquierda. Fuera de la entrada visita tres celdas, dos de ellas usadas en la salida.

**Tiempo.** Hace `m` movimientos para leer la entrada, dos para agregar el bloque y `m + 2` para volver a la primera letra. En total hace `2m + 4 = 4n + 4` movimientos sobre una entrada válida. Una entrada inválida se rechaza durante el recorrido inicial.

Ejemplos: `ε → ab`, `ab → abab` y `abab → ababab`. Rechaza `a`, `aba` y `ba`.

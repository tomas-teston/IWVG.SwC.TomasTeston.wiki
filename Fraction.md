La clase Fraction maneja dos variables: `numerator` (Integer) y `denominator` (Integer)

A continuación se detallan las tareas a realizar:
## isPropia
1. Añadir un nuevo método:
   * Nombre de método: `isPropia`
   * Función: Devuelva true si `numerator` < `denominator`. Devuelva false en caso contrario.

2. Crear el test `testIsPropia` en FracciónTest
   * Asegurarse de tener creado un objeto de tipo `Fraction` llamado `propiaFraction` al comienzo del test que sea cumpla la condición de fracción propia.
   * Comprobará que el método devuelve `true`.

## isImpropia
1. Añadir un nuevo método:
   * Nombre del método: `isImpropia`
   * Función: Devuelva true si `numerator` > `denominator`. Devuelva false en caso contrario.

2. Crear un nuevo test en `FraccionTest`
   * Nombre: `testIsImpropia` 
   * Asegurarse de tener creado un objeto de tipo `Fraction` llamado `impropiaFraction` al comienzo del test que sea cumpla la condición de fracción impropia.
   * Comprobará que el método devuelve `true`.

## isEquivalente
1. Crear un nuevo método nuevo:
   * Nombre del método: `isEquivalent`
   * Variables de entrada: recibe una variable `fraction` de tipo `Fraction`. 
   * Función: Devuelve `true` si la fracción que recibe como parámetro es equivalente a la almacenada en el propio objeto. NOTA: Dos fracciones son equivalentes cuando el producto de extremos es igual al producto de medios.

2. Crear un nuevo test en `FraccionTest`
   * Nombre: `testIsEquivalent`
   * Asegurarse de tener creado dos objetos de tipo `Fraction` llamados `fraction` y `equivalentFraction` al comienzo del test que sea cumpla la condición de que ambas sean equivalentes.
   * Función: Devuelve `true` para este caso.


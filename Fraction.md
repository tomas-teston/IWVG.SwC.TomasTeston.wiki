La clase Fraction maneja dos variables: `numerator` (Integer) y `denominator` (Integer)

A continuación se detallan las tareas a realizar:
## isPropia
1. Añadir un nuevo método:
   * **Nombre de método:** `isPropia`.
   * **Parámetros de entrada:** Ninguno.
   * **Función:** Comprobar si una fracción es propia. 
   * **Devolución:** Devuelva true si `numerator` < `denominator`. Devuelva false en caso contrario.

2. Crear el test `testIsPropia` en `FracciónTest`
   * **Prerrequisitos:** Asegurarse de tener creado un objeto de tipo `Fraction` llamado `propiaFraction` al comienzo del test.
   * **Objetivo:** Comprobar si una fracción es propia.
   * **Comprobación:** Comprobar si devuelve `true` en el caso de que la fracción es propia `false` en el caso contrario.

## isImpropia
1. Añadir un nuevo método:
   * **Nombre del método:** `isImpropia`.
   * **Parámetros de entrada:** Ninguno.
   * **Función:** Comprobar si una fracción es impropia.
   * **Devolución:** Devuelva true si `numerator` > `denominator`. Devuelva false en caso contrario.

2. Crear el test `testIsImpropia` en `FraccionTest`
   * **Prerrequisitos:** Asegurarse de tener creado un objeto de tipo  `Fraction` llamado `propiaFraction` al comienzo del test.
   * **Objetivo:** Comprobar si una fracción es impropia.
   * **Comprobación:** Comprobar si devuelve `true` en el caso de que la fracción es impropia y `false` en el caso contrario. 

## isEquivalent
1. Crear un nuevo método nuevo:
   * **Nombre del método:** `isEquivalent`
   * **Parámetros de entrada:** Recibe un parámetro con nombre `fraction` de tipo `Fraction`. 
   * **Función:** Comprobar si una función es equivalente a otra.
   * **Devolución:** Devuelve `true` si la fracción que recibe como parámetro es equivalente a la almacenada en el propio objeto. NOTA: Dos fracciones son equivalentes cuando el producto de extremos es igual al producto de medios.

2. Crear un nuevo test `testIsEquivalent` en `FraccionTest`
   * **Prerrequisitos:** Asegurarse de tener creado dos objetos de tipo `Fraction` llamados `fraction` y `equivalentFraction` al comienzo del test que sea cumpla la condición de que ambas sean equivalentes.
   * **Objetivo:** Comprobar que la fracción `Fraction` y `equivalentFraction` son equivalentes.
   * **Comprobación:** Devuelve `true` en el caso de que las fracciones sean equivalentes, y `false` en caso contrario.


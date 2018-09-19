La clase Fraction tiene dos atributos que son: `numerador` y `denominador` de tipo entero.
En esta clase se añadirán los métodos `isPropia`, `isImpropia`, `isEquivalente`.

## isPropia
1. Añadir el método `isPropia`
    * **Parámetros de entrada**: void.
    * **Desarrollo**: Una fracción es propia si `numerador` < `denominador`.
    * **Retorno**: boolean.

1. Añadir test `testIsPropia` en `FractionTest`
    * **Prerrequisitos**: Verificar que existe un objeto de tipo `Fraction` instanciado correctamente.
    * **Desarrollo**: utilizar el método `isPropia`.
    * **Retorno**: Comprobar si la fracción es propia.

## isImpropia
1. Añadir el método `isImpropia`
    * **Parámetros de entrada**: void.
    * **Desarrollo**: Una fracción es impropia si `numerador` > `denominador`.
    * **Retorno**: boolean.

1. Añadir test `testIsImpropia` en `FractionTest`
    * **Prerrequisitos**: Verificar que existe un objeto de tipo `Fraction` instanciado correctamente.
    * **Desarrollo**: utilizar el método `isImpropia`.
    * **Retorno**: Comprobar que la fracción es impropia.

## isEquivalente
1. Añadir el método `isEquivalente`
    * **Parámetros de entrada**: recibe un objeto de tipo `Fraction`.
    * **Desarrollo**: **Dos fracciones son equivalentes cuando el producto de extremos es igual al producto de medios**.
    * **Retorno**: boolean si las dos fracciones son equivalentes.

1. Añadir test `testIsEquivalente` en `FractionTest`
    * **Prerrequisitos**: Verificar que existe dos objetos de tipo `Fraction` instanciados correctamente que cumplan la condición que sean equivalentes.
    * **Desarrollo**: utilizar el método `isEquivalente` con los dos objetos creados anteriormente.
    * **Retorno**: Comprobar que las fracciones no son equivalentes.

1. Añadir test `testIsNotEquivalente` en `FractionTest`
    * **Prerrequisitos**: Verificar que existe dos objetos de tipo `Fraction` instanciados correctamente que no cumplan la condición que sean equivalentes.
    * **Desarrollo**: utilizar el método `isEquivalente` con los dos objetos creados anteriormente.
    * **Retorno**: Comprobar que las fracciones no son equivalentes.
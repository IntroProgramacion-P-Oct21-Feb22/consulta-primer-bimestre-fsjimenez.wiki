
# Lenguaje de Programación Python
## Concepto
Python es un lenguaje de Programación interpretado, de tipado dinámico, cuya filosofía destaca en una sintaxis que favorezca a un código legible. Además Python es un lenguaje de programación multiparadigma y multiplataforma, dicho de manera sencilla, Python es:
***

**Interpretado:** Porque se ejecuta sin necesidad de ser procesado por el compilador y se detectan los errores en tiempo de ejecución.


**De tipado dinámico:** Porque las variables se comprueban en tiempo de ejecución.


**Multiplataforma:** Porque está disponible para plataformas Windows, Linux o MAC.

**Multiparadigma:** Porque soporta programación funcional, programación imperativa y programación orientada a objetos.
***


Cuando se programa en Python, es necesario tener un editor de texto o un entorno de desarrollo integrado (IDE), donde se escribirá el código que se ejecutará más adelante para ver la funcionalidad del programa.

Algunos ejemplos de editores son:

* Sublime Text
* PyCharm
* PyDev


Una característica importante de Python es la resolución dinámica de nombres; es decir, lo que enlaza un método y un nombre de variable durante la ejecución del programa (también llamado enlace dinámico de métodos).

Otro objetivo del diseño del lenguaje es la facilidad de extensión. Se pueden escribir nuevos módulos fácilmente en C o C++. Python puede incluirse en aplicaciones que necesitan una interfaz programable.

Aunque la programación en Python podría considerarse en algunas situaciones hostil a la programación funcional tradicional del Lisp, existen bastantes analogías entre Python y los lenguajes minimalistas de la familia Lisp como puede ser Scheme.

## Sintaxis

Python está destinado a ser un lenguaje de fácil lectura. Su formato es visualmente ordenado y, a menudo, usa palabras clave en inglés donde otros idiomas usan puntuación. A diferencia de muchos otros lenguajes, no utiliza corchetes para delimitar bloques y se permiten puntos y coma después de las declaraciones, pero rara vez, si es que alguna vez, se utilizan. Tiene menos excepciones sintácticas y casos especiales que C o Pascal.

Diseñado para ser leído con facilidad, una de sus características es el uso de palabras donde otros lenguajes utilizarían símbolos. Por ejemplo, los operadores lógicos !, || y && en Python se escriben not, or y and, respectivamente. Curiosamente el lenguaje Pascal es junto con COBOL uno de los lenguajes con muy clara sintaxis y ambos son de la década del 70. La idea del código claro y legible no es algo nuevo. 

El contenido de los bloques de código (bucles, funciones, clases, etc.) es delimitado mediante espacios o tabuladores, conocidos como indentación, antes de cada línea de órdenes pertenecientes al bloque.27​ Python se diferencia así de otros lenguajes de programación que mantienen como costumbre declarar los bloques mediante un conjunto de caracteres, normalmente entre llaves {}.28​29​ Se pueden utilizar tanto espacios como tabuladores para sangrar el código, pero se recomienda no mezclarlos.

**Ejemplo:**

def factorial(x):

    assert x >= 0 and x % 1 == 0, "x debe ser un entero mayor o igual a 0."
    if x == 0:
        return 1
    else:
        return x * factorial(x - 1)

# Pamela Alvarado - 7690-25-16439

## Diferencias entre IF - ELSE y SWITCH
La principal diferencia entre If - Else y Switch radica en su propósito y estructura. If - Else se utiliza para ejecutar diferentes bloques de código basados en una condición booleana, mientras que Switch se usa para seleccionar un bloque de código de entre múltiples opciones basadas en el valor de una expresión. En resumen, If - Else es para condiciones y Switch para casos. 

- If - Else:

Condicional:
Evalúa una expresión booleana para determinar qué bloque de código ejecutar. 

1. Flexibilidad:
Permite usar operadores lógicos (como &&, ||, etc.) para crear condiciones más complejas. 
Dos opciones:
Generalmente, se utiliza para bifurcar entre dos posibles caminos de ejecución. 
2. Anidación:
Se pueden anidar múltiples If - Else If - Else para manejar múltiples condiciones. 

- Switch:

    Evaluación de casos:
    Selecciona un bloque de código basándose en el valor de una variable, que debe ser un tipo de dato compatible con Switch (como entero, carácter, etc.). 

1. Múltiples opciones:
Permite manejar un gran número de casos de manera clara y organizada. 
2. Eficiencia:
En algunos casos, Switch puede ser más eficiente que una cadena larga de If - Else anidados, especialmente cuando se trata de comparar un valor con múltiples valores fijos. 
3. Estructura:
Utiliza la palabra clave case para definir cada caso y la palabra clave default para el caso por defecto. 

En resumen:

    If - Else es ideal para condiciones que involucran expresiones booleanas y para tomar decisiones entre dos opciones. 

    Switch es más adecuado para seleccionar un bloque de código entre múltiples opciones basadas en el valor de una variable, especialmente cuando hay muchos casos posibles. 

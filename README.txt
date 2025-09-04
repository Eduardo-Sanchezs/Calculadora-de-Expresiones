📐 Calculadora de Expresiones con Variables

Este proyecto es una calculadora interactiva en HTML, CSS y JavaScript que permite evaluar expresiones matemáticas con variables.

El usuario puede definir variables, escribir una expresión con operadores aritméticos y obtener el resultado automáticamente.

🚀 Características

✅ Soporte para variables personalizadas (a = 3; b = 5; c = 10)

✅ Evaluación de expresiones aritméticas con operadores:

+ suma

- resta

* multiplicación

/ división

^ potencia

DIV división entera

MOD módulo (residuo)

✅ Manejo de paréntesis

✅ Detección de errores comunes:

Variables no definidas

Paréntesis desbalanceados

Asignaciones inválidas

Operadores mal escritos

✅ Interfaz sencilla con resultado inmediato

⚙️ Funcionamiento

El programa se basa en tres pasos principales:

Asignación de variables
El usuario define variables en el área de texto, por ejemplo:

a = 3;
b = 2;
c = 5


Escritura de la expresión
El usuario introduce una expresión como:

a * (b + c) - 4 DIV 2


Evaluación paso a paso

La expresión se convierte en tokens (números, variables, operadores).

Se transforma a notación polaca inversa (RPN) usando el algoritmo Shunting Yard.

Se evalúa en base al entorno de variables definidas.

Se muestra el resultado en pantalla.

📂 Estructura del proyecto
📁 calculadora
 ├── index.html   # Página principal con estilos y funcionalidad
 ├── README.md    # Documentación del proyecto


Todo el programa está contenido en un único archivo index.html para mayor simplicidad.

🖥️ Ejemplo de uso
Variables definidas:
a = 3; b = 2; c = 1; d = 8; e = 4

Expresión:
a * (b + c) + c * (d + e)

Resultado mostrado:
Resultado = 23

🛠️ Tecnologías utilizadas

HTML5 → estructura de la aplicación

CSS3 → estilos visuales

JavaScript (Vanilla) → lógica de la calculadora (tokenización, RPN, evaluación)
**Bitácora de clases de organización y diseño de computadoras**
# Sesión 1
### Introducción a la Materia y Dinámica de Clase
Se realizó la presentación de la materia, donde el profesor nos explicó cómo trabajaríamos en clase. Además, se nos proporcionó información sobre la rúbrica de evaluación, que incluye un 30% para el examen, un 20% para las evidencias grupales, un 20% para las evidencias individuales y un 30% para los equipos. Durante la dinámica de clase, el profesor se presentó y tuvimos la oportunidad de hablar sobre nosotros mismos y nuestras escuelas de procedencia.

# Sesión2
### Fundamentos de Computación: Hardware, Software y Componentes Esenciales

**Hardware:**
El hardware se refiere a todos los componentes físicos o materiales que constituyen una computadora o un sistema informático. Esto incluye componentes como la CPU (Unidad Central de Procesamiento), la memoria (RAM, caché, ROM), los buses de comunicación, los dispositivos de almacenamiento y más.

**Software**:
El software consiste en un conjunto de reglas o programas que proporcionan instrucciones a una computadora para realizar tareas específicas. Esto incluye sistemas operativos, aplicaciones y programas que hacen posible que la computadora realice funciones específicas.

**Partes de una Computadora:**

CPU: La CPU es el cerebro de la computadora y realiza el procesamiento de datos.
Memoria: La memoria permite el acceso a datos almacenados a corto plazo, incluyendo RAM, caché y ROM.
Buses: Estos son conductores compartidos que conectan las unidades de una computadora y permiten la transferencia de información.
Datos: Se encarga de transmitir datos entre componentes de una computadora o red.
Control: Administra la forma en que se ejecutan los procesos y permite al procesador enviar comandos.
Concepto de Workstation:
Las Workstation son equipos altamente sofisticados diseñados para tareas especializadas que requieren un alto rendimiento. Son ideales para actividades que demandan potencia de procesamiento.

**Concepto de Servidor:**
Los servidores son sistemas dedicados que proporcionan recursos, datos, servicios o programas a otros ordenadores (clientes) a través de una red. Son esenciales para la gestión de información y servicios en una red.

**Raspberry Pi, Sniffercat y Huntercat:**

Raspberry Pi: Es una computadora de bajo costo, del tamaño de una tarjeta de crédito, que se utiliza para diversas aplicaciones y proyectos.
Sniffercat: Ofrece una vista completa de la actividad OTT en términos de audiencia, inventario e ingresos a través de una arquitectura moderna y escalable.
Huntercat: Es un detector de skimmers que ayuda a prevenir fraudes con tarjetas electrónicas al escanear las bandas magnéticas.
Definición de una Computadora:
Una computadora, también conocida como ordenador, es una máquina electrónica digital programable que ejecuta una serie de comandos para procesar datos de entrada y proporcionar información a través de unidades de salida.
# Sesión 3:
### Conversión entre Sistemas Numéricos y Concepto de Palabra en el CPU
En la tercera sesión, exploramos dos temas fundamentales: la conversión entre sistemas numéricos binarios y decimales, y el concepto de "palabra" en el CPU:
Sistema Numérico Binario:
El sistema binario es una base numérica que utiliza solo dos cifras: 0 y 1. En este sistema, cada posición representa una potencia de 2. Por ejemplo, el número binario "1111" se convierte a decimal sumando las potencias de 2 correspondientes:2^0 + 2^1 + 2^3 = 1 + 2 + 8 = 11.

**Sistema Numérico Decimal:**
El sistema decimal es el sistema numérico que usamos comúnmente y se compone de diez cifras: 0 al 9.

**Conversión de Binario a Decimal:**
Para convertir un número binario a decimal, numeramos los dígitos de derecha a izquierda comenzando desde cero, asignando la correspondiente potencia base 2 a cada número y sumando las potencias.

**Conversión de Decimal a Binario:**
Para convertir un número decimal a binario, dividimos el número decimal entre dos y anotamos el residuo (0 si es par, 1 si es impar) en una columna a la derecha. Repetimos este proceso hasta que el cociente sea 0 y luego leemos los residuos de abajo hacia arriba.

**Concepto de Palabra en el CPU:**
La "palabra" en el CPU se refiere a un conjunto de bits que el procesador puede manejar como una unidad indivisible en sus operaciones. La longitud de una palabra puede variar según la arquitectura de la CPU, pero generalmente se refiere a la cantidad de bits que se pueden procesar simultáneamente. El procesador realiza operaciones y cálculos en función de las palabras que maneja.
# Sesión 4:
### Iniciación a Python y Operaciones Básicas
En la cuarta sesión, se proporcionó una introducción rápida a Python 3, que incluyó ejercicios prácticos. A continuación, se presentan algunos conceptos clave que se cubrieron:

Asignación: Se demostró cómo asignar valores a variables y cómo realizar operaciones básicas con ellas, como suma, resta, multiplicación y división.

Ejemplo:

python
Copy code
a = 14
b = 4
suma = a + b
resta = a - b
multiplicacion = a * b
division = a / b
print(suma)
print(resta)
print(multiplicacion)
print(division)
If: Se introdujo la estructura condicional "if", que permite que un programa tome decisiones basadas en si una condición es verdadera o falsa.

While: Se explicó cómo usar la estructura de control "while" para repetir una instrucción o un bloque de instrucciones mientras una expresión especificada sea verdadera.
# Sesión 5:
### Operadores y Evaluación Lógica

**Operadores Aritméticos:**

Suma (+)
Resta (-)
Multiplicación (*)
División (/)
Potencia (^)
Redondeo de números a enteros ()

**Operadores de Comparación:**

Menor que (<)
Mayor que (>)
Menor o igual que (<=)
Mayor o igual que (>=)
"Indiferencia" (<>) (a veces se usa como "!=")
Igualdad (=)

**Operadores Lógicos:**

Y lógico (AND)
Negación lógica (NOT)
O lógico (OR)
Además, se mencionó el concepto de tablas de verdad como una herramienta para determinar si una expresión lógica es siempre verdadera (V), a veces verdadera (V) o nunca verdadera (F) en función de sus componentes lógicos. Estos conceptos son fundamentales en matemáticas y lógica, 

# Sesión 6:
### Álgebra Booleana y Compuertas Lógicas

En esta sexta sesión, exploramos el álgebra booleana y su relación con la creación de funciones lógicas utilizadas para modelar circuitos electrónicos. A continuación, se describen los conceptos clave abordados en esta sesión:

**Álgebra Booleana:**
El álgebra booleana es un formalismo que se utiliza para crear funciones lógicas que relacionan una variable binaria de salida con una o más variables de entrada. Su aplicación principal es en la modelación de circuitos electrónicos.

**Tablas de Verdad:**
Las tablas de verdad son una herramienta fundamental en la lógica y el álgebra booleana. Se utilizan para determinar si una fórmula lógica es siempre verdadera (V), a veces verdadera (V) o nunca verdadera (F) en función de sus entradas.

**Compuertas Lógicas:**
Las compuertas lógicas son circuitos electrónicos integrados diseñados para manipular señales y obtener un comportamiento específico entre ellas. Las compuertas lógicas más comunes incluyen:

_AND_: Esta compuerta devuelve un valor verdadero (1) solo cuando todas sus entradas son verdaderas (1). Se representa como AB, A.B o A^B.

_OR_: La compuerta OR devuelve un valor verdadero (1) si al menos una de sus entradas es verdadera (1). Se representa como A + B.

NOT_: _La compuerta NOT se utiliza para invertir el valor lógico de una entrada. Si la entrada es verdadera (1), la salida es falsa (0) y viceversa. Se representa como NOT A o Ā.

Estos conceptos son esenciales para comprender la lógica subyacente en la electrónica digital y la creación de circuitos que realizan operaciones lógicas específicas.

# Sesión 7:
### Explorando Circuitos Virtuales con un Simulador
En la séptima sesión, nos adentramos en el mundo de los circuitos electrónicos utilizando un simulador. Fue una experiencia virtual emocionante. El profesor nos guió a través del uso del simulador de protoboard y realizamos diferentes ejercicios prácticos directamente en nuestras computadoras.

**Como actividad interesante, nos desafió a crear dos tipos de circuitos:** un comparador y un sumador. La parte divertida fue que pudimos añadir luces LED y interruptores virtuales a nuestros circuitos en la pantalla de la computadora.

(_Durante el curso, se produjeron algunas situaciones inesperadas que llevaron a una modificación en el número de sesiones planificadas. En dos ocasiones, el profesor no pudo asistir debido a problemas de salud, lo que resultó en la cancelación de dos sesiones programadas. Además, en una tercera sesión, inicialmente destinada a resolver dudas, no se mencionó la posibilidad de salir si no teníamos preguntas. Finalmente, la cuarta sesión estaba reservada para nuestro examen, que fue administrado a través de la plataforma Kahoot. Después de completar el examen, la clase llegó a su fin._

_En la bitácora, solo se registraron 7 de las 11 sesiones programadas debido a que opté por omitir mi participación en las otras 4 sesiones._)
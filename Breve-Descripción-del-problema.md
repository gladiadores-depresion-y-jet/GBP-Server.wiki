Se debe implementar un juego donde un gladiador debe atravesar una zona de intimidación para poder
ingresar en el coliseo. Este juego está ambientado en la antigua Roma y debe ser implementado como una
aplicación desktop en C++ y en el sistema operativo Linux.Es una aplicación cliente-servidor, donde el cliente
debe manejar toda la lógica del sistema y el cliente solamente es de despliegue.
El juego debe gestionar dos poblaciones de gladiadores, de las cuales, en cada iteración del juego, debe tomar
el gladiador con mejores características de cada población y hacerlos atravesar la zona de intimidación.
La Zona de Intimidación
La Zona de Intimidación es una cuadrícula de tamaño 10 x 10. El juego, por cada partida iteración, debe
colocar de manera aleatoria obstáculos que reduzcan la resistencia de cada uno de los gladiadores. La Zona
de Intimidación tiene un único punto de ingreso y un único punto de salida. El punto de entrada debe ser la
esquina superior izquierda y la salida debe ser la esquina inferior derecha.
Para recorrer la zona de intimidación un gladiador debe utilizar el algoritmo Pathfinding A* y el otro debe
utilizar el algoritmo de Backtracking.
Los Obstáculos
Los obstáculos en la Zona de Intimidación corresponden a torres que lanzan flechas que disminuyen la
resistencia de los Gladiadores que atraviesan la Zona de Intimidación. Existen tres tipos de obstáculos:

- Flechas sencillas: reducen una unidad de resistencia y tienen un alcance de una celda alrededor.
-  Flechas con fuego: reduce el doble de las flechas sencillas y tienen un alcance de dos celdas
alrededor.
- Flechas con explosivos: reduce el doble de las flechas con fuego y tienen un alcance de dos celdas
alrededor.
Por cada iteración el juego debe colocar tres obstáculos (cualquiera de los tres tipos). Los gladiadores se ven

afectados por estos obstáculos al pasar por cualquiera de las celdas alrededor (dependiendo del alcance de
los tipos de obstáculos). No se debe permitir poner obstáculos cuando el juego determine que no existe al
menos una ruta para llegar al final de la zona de intimidación.
Cada tres iteraciones se debe permitir que los obstáculos se muevan de lugar. Es decir, durante esa iteración
las torres se deben mover (una posición por cada movimiento de los gladiadores) y cada paso que den los
gladiadores debe encontrar la ruta de acuerdo al nuevo acomodo de los obstáculos.
Los Gladiadores
Cada generación de Gladiadores selecciona los individuos con las mejores características. Se debe
implementar un algoritmo genético sobre las dos poblaciones. La forma de calcular el mejor gladiador queda a
criterio de cada grupo.
Los estudiantes deben definir cada elemento del algoritmo genético y explicarlo adecuadamente en la
documentación.

Cada Gladiador debe tener al menos los siguientes atributos:

- Identificador único
- Edad
- Probabilidad de supervivencia en la siguiente generación
- Generaciones esperadas de supervivencia (estimado)
- Inteligencia emocional
- Condición física
- Fuerza en tronco superior
- Fuerza en tronco inferior
- Resistencia (debe calcularlo utilizando los atributos edad, inteligencia emocional, condición física,
fuerza en tronco superior, fuerza en tronco inferior y cualquier otro atributo que considere necesario
agregar).
Los Gladiadores

El juego debe mostrar las siguientes estadísticas:

- Atributos de cada uno de los dos gladiadores seleccionados
- Tiempo que tardó cada gladiador para encontrar la ruta hacia la entrada al coliseo.
- Gráfico que permita describir el avance genético a través de las generaciones.

Fin del juego
El juego termina cuando alguno de los gladiadores logre llegar al final de la zona de intimidación.
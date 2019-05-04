## Yo como usuario quiero que un gladiador utilice el algoritmo de pathfinding para encontrar la salida del laberinto.

- Crear tablero
- Crear gladiador
- Crear pathfinding

## Yo como usuario quiero que un gladiador utilice el algoritmo de backtraking para encontrar la salida del laberinto.

- Crear algoritmo de backtraking  

## Yo como usuario quiero que la simulación utilice un algoritmo genetico para seleccionar al mejor gladiador de cada población.

- Crear objeto gladiador
- Crear la población
- Definir las caracteristicas
- Definir como calcular la resistencia
- Definir como cruzar a los individuos
- Definir como calcular el fitness
- Definir las probabilides de mutación e inversión
- Funcion para ordenar de acuerdo al fitness
- Crear algoritmo que relaciona todas las funciones

## Yo como usuario quiero que visualizar el movimiento de los gladiadores por el mapa.

- Crear interfaz gráfica 
- Crear gladiador gráfico
- Crear función de movimiento
- Establecer comunicación con el servidor
- Crear función que lee las posiciones y las setea al gladiador

## Yo como usuario quiero que cada iteración se creen al menos 3 torres nuevas y se coloquen de manera aleatoria. 

- Crear objeto torre lógica
- Crear objeto torre gráfica
- Enviar información de las torres y posición al cliente
- Reproducir la información del servidor en la interfaz gráfica

## Yo como usuario quiero que las torretas sean capaces de dañar al gladiador con flechas. 

- Definir cuando una torre va a atacar 
- Definir puntos de daño
- Probabilidad de criticos
- Introducir las torretas a una posición aleatoria de la matriz

## Yo como usuario quiero visualizar una ventana dónde se entienda que el juego ha finalizado , esta ventana es abierta cuando un gladiador logra llegar a la entrada del coliseo. 

- Calcular algoritmos de busqueda
- Definir cuando el gladiador ha llegado al punto final
- Crear ventanta de fin de juego

## Yo como usuario quiero que solo exista un punto de entrada y un punto de salida en el mapa.

- Definir punto de entrada
- Definir punto de salida

## Yo como usuario quiero que los gladiadores contengan ciertos tipos de características que los definan.

- Crear los atributos del gladiador

## Yo como usuario quiero visualizar las características de cada gladiador seleccionado.

- Enviar información del servidor al cliente
- Mostrar en la interfaz gráfica la información suministrada por el servidor 
- Establecer conexión entre el arduino y c++
- Definir forma de mostrar la información en el arduino
- Enviar atributos del servidor al arduino

## Yo como usuario quiero que exista siempre almenos una ruta para que el gladiador logre salir del laberinto.

- Función que selecciona las posiciones aleatorias de las torres en la matriz
- Calcular con el backtraking si existe alguna ruta para llegar al punto final


## Yo como usuario quiero que cada torre tenga un alcance de disparo diferente. 

- Definir los alcances de cada torre
- Algoritmo para recorrer las casillas adyacentes a una torre y detectar una intersección

## Yo como usuario quiero visualizar las flechas que lanzan las torretas.

- Crear flecha gráfica 
- Crear animación de disparo

## Yo como usuario quiero visualizar el tiempo que duró cada algoritmo en enconrar la ruta de salida.

- Función para calcular el tiempo de cada algoritmo
- Enviar información del tiempo del servidor al cliente
- Mostrar en el la interfaz los datos de tiempo que envia el servidor

## Yo como usuario quiero que cada generación se seleccione al mejor gladiador.

- Función para entontrar al mejor gladiador de acuerdo al fitness

## Yo como usuario quiero visualizar un gráfico de avance genetico.

- Función que promedia los datos de cada generación
- Guardar información en alguna estructura
- Enviar información al cliente 
- Crear ventana del gráfico del avance generacional
- Mostrar información recibida por el servidor

## Yo como usuario quiero que cada tres turnos las torres sean capaces de moverse un espacio cada vez que el gladiador también de un paso.

- Crear contador para saber en que turno mover las torres
- Crear función para el movimiento de las torres
- Recalcular la ruta en cada movimiento de torres 
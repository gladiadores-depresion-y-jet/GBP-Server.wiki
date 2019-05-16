##  PathFinding

Este algoritmo se implementó a partir de multiples funciones listadas a continuación:


-AstarFindPath: Función principal del algoritmo, esta integra las demás funciones listadas adelante para finalmente concretar la ejecución del mismo.

		
-getHCost:Método para calcular el factor H de una celda determinada.


-getGCost: Método para calcular el factor G de una celda determinada.

		
-lowestF: Método para determinar cual celda delimitada en una lista tiene el menor factor F.

	
Una vez tomadas todas estas funciones en cuenta, podemos proceder a mostrar la funcionalidad del algoritmo. 
Inicialmente el algoritmo determina cuales son las celdas donde empieza y termina el laberinto o área a recorrer, posterior a esto, se procede a generar dos listas enlazadas, open y closed, estas con el fin de llevar el control de cuales celdas se están analizando y cuales ya fueron tomadas en cuenta. 
Una vez definidas las variables iniciales, se procede a iniciar el algoritmo como tal, este se encuentra definido de manera iterativa dentro de un ciclo while por lo cual, el proceso descrito a continuación se repite hasta cumplir con la condición de parada, que en este caso es la llegada al nodo final previamente definido. 
Para comenzar, el algoritmo toma la lista open y define para cada uno de sus elementos los factores de costo G y H, una vez hecho esto, se procede a determinar el nodo dentro de la lista con el menor factor F, este se añade a la lista de closed ,si este nodo no representa el final del camino, se procede a analizar los vecinos de este mismo, en caso contrario se detiene la ejecucion y e marca el camino a seguir. 
Para los vecinos del nodo se deben considerar varias condiciones para proceder con el analisis listadas a continuación:

	
- El vecino no puede ser un obstaculo, en caso contrario,no se tomará en cuenta para el analisis realizado por el algoritmo.


- El vecino no debe estar en la lista closed, de ser así,significa que ya fue analizado.
-Aparte de las condiciones anteriores, el vecino debe no estar listado en la lista de open o debe de representar un camino más corto al nodo inicial para ser tomado en cuenta.
	
Para todos los vecinos que cumplan las condiciones anteriores se procede a calcular sus vecinos y sus respectivos factores de costo G y H, luego de esto, se establece el padre del vecino considerado, este será el nodo current del cual se obtuvo que el vecino en consideración es vecino.
Finalmente, si el vecino no está listado en open, se procede a añadir el mismo a open y se prosigue a analizar el resto de vecinos que cumplen las condiciones previamente listadas.
	
	
##  Backtraking

El algoritmo se implementó de manera recursiva, este se apoya en una única función recursiva que retorna un valor booleano positivo en caso de haber encontrado un camino al objetivo, está función se denomina BackTrackingSolver y funciona de la siguiente manera: 

		
La función BackTrackingSolver recibe los parametros de inicio y final que delimintan la solución. 

Inicilmente se agrega la celda inicial al camino de la solución, si la celda inicial es igual a la final, se retorna un true, de lo contrario se establecen los vecinos de la celda inicial y se procede a analizar los mismos. 
Si el vecino analizado no es parte del camino de la solución y el vecino no es un obstaculo, se procede a aplicar la función de 				  			
BackTrackingSolver sobre el mismo, si la misma retorna true, se establece el nodo inicial como padre del vecino anaizado y se retorna un true, de lo contrario se procede a analizar al siguiente vecino que cumpla con las condiciones. 
Si ninguno de los vecinos lleva a la solución, se retorna un false, lo cual indica que no existe un camino para atravesar el laberinto


## Genetic

El algoritmo se implementa utilizando las siguientes clases:

- Gladiator
- Population
- Fitness
- Algorithm

## Gladiator

Esta clase es la encargada de almacenar toda la información de un gladiador incluido su **fitness** que es un dato número que refleja que tan optimo es un individuo de ser seleccionado para su reproducción , el cual será utilizado para identificar al individuo como el mejor , esta función de fitness se calcula por medio de las funciones que posee la clase fitness, la clase gladiador también posee un atributo llamada **genes** que es un vector que almacena la información acerca del gladiador, estos luego serán utilizados por la clase algorithm para poder mezclar los datos a la hora de cruzar, mutar e invertir a los gladiadores.
La clase gladiador también posee un atributo **resistentia** que es calculado cada vez que los atributos generales de este son cambiados y este calculo se obtiene promediando los atributos del gladiador y dividiendo este promedio entre un número que va a depender de la edad del gladiador , entre más lejos se encuentre de la edad optima entonces este divisor será más grande por lo que su resistencia será menor.

## Population

Contiene un vector de tipo Gladiador,este vector se llena con un máximo de cien gladiadores, si es la primera generación de gladiadores entonces estos se inicializaran con atributos de manera aleatoria y esta será la población inicial, en cada iteración del algoritmo los gladiadores son cruzados produciendo una nueva generación de individuos, este vector luego será ordenado por la clase algorithm que acomoda a los individuos de mayor a menor dependiendo de su fitness esto con el fin de sacar a los mejores gladiadores que quedarán al inicio del vector y estos serán los que se crucen para poder crear una nueva generacio e introducirla nuevamente a la población, la clase población solo se encarga de insertar individuos nuevos y obtener individuos que se encuentren en cierto indice del vector.

## Fitness

Es la clase que posee el método para calcular el fitness , este método toma los atributos del gladiador y los divide todos entre un número máximo que seria noventa y nueve , esto dará como resultado un valor flotante que se sumará a una variable , como los atributos del gladiador son cinco y la edad entonces cuando estos atributos alcancen el valor máximo de noventa y nueve cada división dará un valor de "uno" sumando así al flotante un "cinco" , luego para la edad ese "uno" se calcula de la siguiente manera , si el individuo se encuentra en la edad optima que es de 25 - 40 entonces le suma un "uno" a la variable , por otro lado si la edad del individuo se encuentra entre 0 y 24 entonces se toma la edad y se divide entre 25 sumando asi un flotante que será menor entre menos edad tenga el individuo. Si la edad está en valores entre 40 y 99 entonces se toma el número 40 y se divide entre la edad del individuo dando así un flotante menor entre mayor sea la edad del individuo.

## Algorithm 

Este algoritmo es el principal y se utiliza principalmente a la clase población, los principales métodos de esta clase son los siguientes:

- EnvolvePopulation: Utiliza el método sort par acomodar la lista y luego toma a los primeros cinco elementos de la lista que serán objetos gladiador. Estos gladiadores son lo que se utilizaran para cruzar, mutar e invertir y retornar un gladiador final que será luego agregado a una nueva población, luego se agregarán a esta nueva población noventa de los gladiadores viejos.

- Sort: Acomoda al vector de población de mayor a menor según el fitness de cada gladiador.

- CrossOver: Recibe como parametros a dos objetos de tipo gladiador , crea un nuevo gladiador y a este le setea un atributo de genes que contiene información de los genes de los dos objetos parametro , luego de esto retorna al nuevo gladiador.

- Mutate: Toma como parametro a un objeto Gladiador , crea un número random y si este número en la probabilidad de mutación (que es un vector con números) entonces algún valor del vector de genes es modificado y se recalcula la resistencia del gladiador además de setear los nuevos atributos.

- Inversion: Toma como parametro a un objeto Gladiador , crea un número random y si este número en la probabilidad de inversion(que es solo un número) entonces se toman los genes del gladiador y se invierten sus valores y se vuelve a recalcular la resistencia del gladiador.

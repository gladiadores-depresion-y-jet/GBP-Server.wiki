# PathFinding
Algoritmo de pathfinding A*

Este algoritmo se implementó a partir de multiples funciones listadas a continuación:

        -AstarFindPath: Función principal del algoritmo, esta integra las demás funciones listadas adelante para finalmente concretar la ejecución del mismo.
        -getHCost:Método para calcular el factor H de una celda determinada.
        -getGCost: Método para calcular el factor G de una celda determinada.
        -lowestF: Método para determinar cual celda delimitada en una lista tiene el menor factor F.

	Una vez tomadas todas estas funciones en cuenta, podemos proceder a mostrar la funcionalidad del algoritmo. Inicialmente el algoritmo determina cuales son las celdas donde empieza y termina el laberinto o área a recorrer, posterior a esto, se procede a generar dos listas enlazadas, open y closed, estas con el fin de llevar el control de cuales celdas se están analizando y cuales ya fueron tomadas en cuenta. Una vez definidas las variables iniciales, se procede a iniciar el algoritmo como tal, este se encuentra definido de manera iterativa dentro de un ciclo while por lo cual, el proceso descrito a continuación se repite hasta cumplir con la condición de parada, que en este caso es la llegada al nodo final previamente definido. Para comenzar, el algoritmo toma la lista open y define para cada uno de sus elementos los factores de costo G y H, una vez hecho esto, se procede a determinar el nodo dentro de la lista con el menor factor F, este se añade a la lista de closed ,si este nodo no representa el final del camino, se procede a analizar los vecinos de este mismo, en caso contrario se detiene la ejecucion y e marca el camino a seguir. Para los vecinos del nodo se deben considerar varias condiciones para proceder con el 		analisis listadas a continuación:

		-El vecino no puede ser un obstaculo, en caso contrario,no se tomará en cuenta para el analisis realizado por el 			algoritmo.

		- El vecino no debe estar en la lista closed, de ser así,significa que ya fue analizado.	

		-Aparte de las condiciones anteriores, el vecino debe no estar listado en la lista de open o debe de representar un 			camino más corto al nodo inicial para ser tomado en cuenta.
	
	Para todos los vecinos que cumplan las condiciones anteriores se procede a calcular sus vecinos y sus respectivos factores de costo G y H, luego de esto, se establece el padre del vecino considerado, este será el nodo current del cual se obtuvo que el vecino en consideración es vecino.Finalmente, si el vecino no está listado en open, se procede a añadir el mismo a open y se prosigue a analizar el resto de vecinos que cumplen las condiciones previamente listadas.
	
	

# Backtraking


El algoritmo se implementó de manera recursiva, este se apoya en una única función recursiva que retorna un valor booleano positivo en caso de haber encontrado un camino al objetivo, está función se denomina BackTrackingSolver y funciona de la siguiente manera: 

		
La función BackTrackingSolver recibe los parametros de inicio y final que delimintan la solución. 

Inicilmente se agrega la celda inicial al camino de la solución, si la celda inicial es igual a la final, se retorna un true, de lo contrario se establecen los vecinos de la celda inicial y se procede a analizar los mismos. 
Si el vecino analizado no es parte del camino de la solución y el vecino no es un obstaculo, se procede a aplicar la función de 				  			
BackTrackingSolver sobre el mismo, si la misma retorna true, se establece el nodo inicial como padre del vecino anaizado y se retorna un true, de lo contrario se procede a analizar al siguiente vecino que cumpla con las condiciones. 
Si ninguno de los vecinos lleva a la solución, se retorna un false, lo cual indica que no existe un camino para atravesar el laberinto


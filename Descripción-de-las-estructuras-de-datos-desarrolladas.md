# Grafo
La estructura de datos desarrollada fue el grafo, este grafo se programo por medio de listas de python donde la clase grafo almacena una lista de vertices que contiene el grafo, el numero de vertices que contiene, y una lista de los pesos de las aristas. Cada vértice del grafo representa un nodo del circuito y los elementos del circuito son las aristas. El peso de las arista esta relacionado con el valor de resistencia o el valor de voltaje. 

En la clase Vertice se encuentra el id del nodo, y un diccionario donde la clave es el id del nodo se encuentra relacionado y el valor es el id del elemento del circuito.

A continuación se mostrara los metodos destables de la clase Vertice:

* agregarVecino: agrega una relacion del nodo actual con otro nodo que recibe como parametro
* obtenerConexiones: regresa todas las conecciones del grafo.
* obtenerId: regresa el id del vertice
* obtenerpeso: regresa los pesos de las conecciones.

A continuación se mostrara los metodos destables de la clase Grafo:
* agregarVertice() : agrega un vertice
* obtenerVertice(): regresa el vertice
* agregarArista(): agrega una nueva arista entre los nodos
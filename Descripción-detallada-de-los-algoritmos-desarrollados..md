# Algoritmos Desarrollados

Los descables en este proyecto son los algoritmos de ordenamiento de selection insertion sort y  shell sort. Estos se encargan de ordenar la lista de elementos del circuito, con el numero asignado a cada componente del circuito. Dichos algortimos al ser del tipo sort estos modifica el arreglo orginal. Estos dos algoritmos se encuentran en la clase de Ordenamiento. 

## Insertion Sort

Este algoritmo comienza a ordenar a patir del elemento 2 del arreglo, donde se escoge un elemento y se compara con sus antecesores de cual es el menor, el algoritmo pasa al siguiente elemento hasta que se el elemento selecionado llegue a 0 o encuentre otro elemento que sea menor a el. Debido a la forma de como el algoritmo realiza el ordenamiento el arreglo se puede dividir en dos sublistas (ver imagen de abajo), una lista "ordenada" (parte gris)y otra lista "desordenada" (parte blanca).

 ![image](https://user-images.githubusercontent.com/62664256/106294625-00ab6580-6215-11eb-8f45-02ac392871e5.png)

## Shell Sort

Este algortimo tiene una variable el cual se llama k, k es un numero que indica el espacio entre el elemento seleccionado y el elemento en comprar, este valor inicia con n/2, donde n es el numero de elementos del arreglo. (El valor de k es entero, si sucede k es racional este se rondea al numero de abajo). El algortimo realiza comparaciones de cual elemento es el menor, por ejemplo si si elemento seleccionado es menor al elemento que se esta comparando no se realiza ningun cambio, pero si al contrario el elemento seleccionado es mayor este realiza un cambio de posicion con el otro elemento. El algoritmo cambia el valor de k cuando se ha recorrido todos los elementos y no se haya realizado ningun cambio entre los elmentos, el nuevo valor de k se calcula como k = k/2, repitiendo asi el proceso hasta el valor de k sea igual 0. Cuando el valor de k = 0, el arreglo se enucnetra ordenado.

![image](https://user-images.githubusercontent.com/62664256/106297611-8086ff00-6218-11eb-83a8-a031355b8bb3.png)
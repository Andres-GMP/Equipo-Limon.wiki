## Métodos
![Alt text](https://cdn.discordapp.com/attachments/880855919892791336/918390110360338482/BARRA.gif) 
###  ArbolBinario();

> - Método constructor de la clase ArbolBinario

###  ArbolBinario(Nodo raiz);

> -  Método constructor de la clase ArbolBinario que recibe como parametro un objeto tipo Nodo (para más información de la clase nodo [**clic aqui**](https://github.com/Andres-GMP/Equipo-Limon/wiki/Nodo.java))

###  Nodo raizArbol();

> -  Método que retorna el nodo que el árbol tenga como raiz.

### esVacio();

> - Método que retorna un booleano dependiendo si el árbol contiene o no nodos, midiendo desde el nodo raiz

### nuevoArbol(Nodo ramaIzdo, Trabajador valor, Nodo ramaDcho);

> - Este método crea un nuevo subarbol con los valores necesarios para el Nodo.

### inOrden();

> - Método para mostrar los elementos en inOrden desde cualquier otra clase

### inOrden(Nodo r);

Método para mostrar los elementos de manera IRD

![gif](https://1.bp.blogspot.com/-3eyb_lG39c8/XdR4g-VJZuI/AAAAAAAABBA/VZMYfELL-jo2pHtwCnYn4fKClG6TPOuOQCNcBGAsYHQ/s1600/3gwffq.gif)

### preOrden(); 

> - Método para mostrar los elementos en preOrden desde cualquier otra clase

### preOrden(Nodo r);

Método para mostrar los elementos de la manera RID

![gif](https://1.bp.blogspot.com/-bBst3bI1r3I/XdR4g79hjuI/AAAAAAAABA8/TRxj7ejsekUFKC7OfsX4kgTIgXDbZIVUwCNcBGAsYHQ/s1600/3gwfc5.gif)

### postOrden();

> - Método para mostrar los elementos en postOrden desde cualquier otra clase

### postOrden(Nodo r); 

Método para mostrar los elementos de la manera IDR

![gif ](https://1.bp.blogspot.com/-fH5ZPD0wnhY/XdR4qIbToJI/AAAAAAAABBE/qqj4mQJ23HM0irqCnfUJhsNxO6kn-PQ5QCNcBGAsYHQ/s1600/3gwfkm.gif)

### Nodo busqueda(int datoBusqueda);

> - Método para realizar una busqueda a través de los nodos hasta encontrar el nodo correcto, retornará su información a manera de Nodo.

### modificar(int datoBusqueda, Trabajador empleado);

> - Este método realiza una busqueda a través del id del trabajador e intercambia el Trabajador que se encuentra en ese Nodo por el antes ingresado.

### agregarNodo(Trabajador newData)

> - Método que agrega objetos Trabajador a manera de Nodo al árbol

### Nodo eliminarNodo(int datoEliminar);

Este método elimina un nodo del árbol y los hijos de este los reingresa dándole otra estructura al árbol.

> De esta manera elimina un Nodo hoja

![eliminar](https://user-images.githubusercontent.com/92224971/145425052-5d16fb6a-b718-42a8-ba53-478eda0c2a0a.gif)

>De esta manera elimina un Nodo hijo con descendencia

![eliminar](https://user-images.githubusercontent.com/92224971/145434610-6c22db3d-f02b-4f24-b7bc-515326972b78.gif)






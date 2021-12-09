## Métodos
![Alt text](https://cdn.discordapp.com/attachments/880855919892791336/918390110360338482/BARRA.gif) 

### Nodo();
> - Constructor vacío de Nodo

### Nodo(Trabajador valor);
> - Constructor para inicializar data de Nodo

### Nodo(Nodo ramaIzqdo, Trabajador valor, Nodo ramaDcho);
> - Constructor para inicializar data de Nodo y sus dos enlaces

### insertar(Trabajador newData);
> - Método para insertar un trabajador al árbol 

### Trabajador valorNodo();
> - Método que retorna el Trabajador que tiene el nodo como data

### Nodo subarbolIzqdo();
> - Método que retorna el subarbolIzqdo

### Nodo subarbolDecho();
> - Método que retorna el subarbolDecho

### nuevoValor(Trabajador valor);
> - Método que asigna el valor al Nodo

### ramaIzqdo(Nodo izq);
> - Método que asigna la rama izquierda

### ramaDcho(Nodo der);
> - Método que asigna la rama derecha

### Nodo clone();

> - Este método crea un clon del Nodo, para evitar guardar las referencias que contiene cada uno de sus hijos, es usado para eliminar sin necesidad de eliminar todos los demás sub-árboles (revise el apartado [eliminarNodo();](https://github.com/Andres-GMP/Equipo-Limon/wiki/ArbolBinario.java#nodo-eliminarnodoint-datoeliminar) ).
Lo que hace es crear instancias locales del Nodo al que se estaba apuntando y retorna un clon de este.

![clon](https://hips.hearstapps.com/hmg-prod.s3.amazonaws.com/images/spiderman-meme-1545383498.jpg?resize=480:*)
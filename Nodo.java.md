## Métodos
![Alt text](https://cdn.discordapp.com/attachments/880855919892791336/918390110360338482/BARRA.gif) 

### Nodo();

### Nodo(Trabajador valor);

### Nodo(Nodo ramaIzqdo, Trabajador valor, Nodo ramaDcho);

### insertar(Trabajador newData);

### Trabajador valorNodo();

### Nodo subarbolIzqdo();

### Nodo subarbolDecho();

### nuevoValor(Trabajador valor);

### ramaIzqdo(Nodo izq);

### ramaDcho(Nodo der);

### Nodo clone();

> - Este método crea un clon del Nodo, para evitar guardar las referencias que contiene cada uno de sus hijos, es usado para eliminar sin necesidad de eliminar todos los demás sub-árboles (revise el apartado [eliminarNodo();](https://github.com/Andres-GMP/Equipo-Limon/wiki/ArbolBinario.java#nodo-eliminarnodoint-datoeliminar) ).
Lo que hace es crear instancias locales del Nodo al que se estaba apuntando y retorna un clon de este.

![clon](https://hips.hearstapps.com/hmg-prod.s3.amazonaws.com/images/spiderman-meme-1545383498.jpg?resize=480:*)
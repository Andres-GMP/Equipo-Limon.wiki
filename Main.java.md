• Esta usa los elementos de las demás clases, invocando los métodos del paquete. Hace el control total, despliega un menú y a partir de ahí te da acceso a los métodos con una interfaz amigable para el usuario a través de la terminal. 

## Métodos
![ Alt text](https://cdn.discordapp.com/attachments/880855919892791336/918390110360338482/BARRA.gif) 

### Main(String[] args);

> - Método que contiene el diseño del menú que se despliega en la terminal.

### editar(int id);

> - Método que despliega el menú de editar, usa algunos métodos de la clase de [ArbolBinario.java](https://github.com/Andres-GMP/Equipo-Limon/wiki/ArbolBinario.java) en este caso lo hace parra acceder directamente al método [modificar(Trabajador);](https://github.com/Andres-GMP/Equipo-Limon/wiki/ArbolBinario.java#modificarint-datobusqueda-trabajador-empleado) de manera interactiva.

### boolean respuesta();

> - Método para realizar una pregunta, solo despliega un mini menú para que se visualice si desea responder entre SI o NO. <a href="https://emoji.gg/emoji/6830-corgi-confused"><img src="https://emoji.gg/assets/emoji/6830-corgi-confused.png" width="64px" height="64px" alt="Corgi_Confused"> 

### trabajdoresPrueba();

> - Este método crea un árbol binario de búsqueda de prueba con 7 elementos tipo Trabajador.

<img src="https://user-images.githubusercontent.com/92224971/145462591-26bb3394-618f-49b0-9319-afe23ebea80f.png" width="400" height="500" /> 

### Representacion debug: Nodos de Trabajador donde los empleados registrados se encuentran organizados en un árbol (Raiz, hijos izq, hijos der)
<img src="https://user-images.githubusercontent.com/92224971/145463365-842e5cb0-2be7-4628-8077-714a4fb4fe86.png" width="600" height="500" />


**_Descripción de algoritmos:_**

Se creó primeramente la clase principal, llamada "CircuitDesigner", con el fin de poder trabajar las operaciones deceadas para con el programa, como lo es la implementacion de las compuertas lógicas dentro de la interfaz, así como la unión de estas por medio de líneas y puntos específicos en cada compuerta, que definen una acción a realizar especifica dependiendo de la compuerta que se esté utilizando.

Se creó una clase, llamada "Table", con el fin de realizar una interfaz secundaria que mostrará los cálculos de las tablas de verdad del circuito en cuestión. Además se añadieron 2 botones, uno botón para poder regresar a la interfaz principal en caso de que el usuario decee continuar con la edición del circuito, y otro con el fin de poder guardar el diseño creado, junto con su tabla de verdad en una base de datos, para lo que se implementó el uso y manipulación de archivos Json.

Se hizo un diseño llamativo del programa, para que el usuario se sienta a gusto a la hora de utilizar la interfaz.

Se decidió crear una interfaz de bienvenida al programa con la que se le da el aspecto para una agradable primera impresión de parte del usuario, la cuál esta vinculada, a travez de un boton llamado "START SIMULATING", a la interfaz principal.

Se hizo uso de una lista enlazada para poder agrupar las imagenes de los conectores lógicos y así poder utilizar cuantos objetos del mismo tipo se deceen. Además se utilizó una clase "Nodo" para referencias cada nodo en la lista implementada.
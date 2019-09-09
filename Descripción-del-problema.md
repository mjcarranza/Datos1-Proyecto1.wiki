Implementar una aplicación que permite la edición de diagramas lógicos construidos a partir de compuertas lógicas ofrecidas por el sistema y otras construcciones pre construidas por los usuarios. 

Los componentes básicos ofrecidos por este sistema son:

AND, NAND, OR, NOR, NOT, XOR, XNOR

La aplicación permite al usuario arrastrar y conectar las compuertas disponibles. La salida de una compuerta se puede convertir en la entrada de otra. Es decir, las compuertas se pueden interconectar entre sí.

Las entradas se etiquetan con una i<número> y las salidas con una o<número>. Todas las líneas deberán tener asociado un color aleatorio. Una vez terminado el sistema podrá calcular la tabla de verdad del circuito y decir cuál sería el resultado que enviará con determinadas entradas. 

El modelo creado por el usuario, puede guardarse como un nuevo componente en la paleta de compuertas de la aplicación

El programa debe ser capaz de realizar la simulación de la salida para una determinada entrada. El usuario insertar los valores para las entradas y se calcula el resultado que daría el circuito.

Para representar el estado del circuito en memoria, el estudiante debe diseñar una lista que permita representar las compuertas y sus interconexiones. Es decir, conforme se agregan compuertas al diseño, se agrega un nuevo nodo en una lista. Dicho nodo puede tener uno o más enlaces a otros nodos dependiendo de las conexiones que soporta dicha compuerta.


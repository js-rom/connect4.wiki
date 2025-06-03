## Enfoque
El objetivo de esta versión es aplicar el patrón fachada enb los controladores para que las vistas no tengan que aceptar a todos los controladores.

## Diseño
El patrón fachada se aplica a través de la nueva clase connect4.controllers.Logic que encapsula a los controladores para ofrecer una interfaz única a la vista. Con este cambio, la vista no tendrá que añadir un nuevo controlador y todos quedarán encapsulados en la clase Logic, obteniendo así un código más limpio.

## Problemas
- Las vistas tiene el control de flujo de ejecución del juego. A continuación comentamos diferentes motivos de porqué no es adecuado:
  - Un mismo flujo de ejecución puede no encajar para diferentes vistas. De hecho, en esta solución nos hemos visto obligados a utilizar el patrón comand para poder encajar el flujo de ejecución en el paquete graphics.
  - Si el flujo de ejecución no está en la lógica no podemos heredar de él, por lo que tendremos que **repetir el código** del flujo de ejecución en cada una de las diferentes vistas.
  - Con el tiempo se ha podido comporbar que poner el control de flujo de ejecución en las vistas crea dificultades en los proyectos. Por ello se suele usar el **[Patrón Vista Achicada](https://github.com/js-rom/connect4/wiki/Definiciones#patr%C3%B3n-vista-achicada)** el cual concibe a las vistas como una simle pasarela que sabe mucho de una tecnología y nada más, no manipulan nada.
- ~~Las vistas conocen a todos los controladores.~~ Este problema desaparece al encapsular los controladores en la fachada.
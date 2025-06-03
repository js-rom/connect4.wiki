# Requisitos 1. *Machine*

* Funcionalidad: **Jugador persona, máquina aleatorio y máquina con inteligencia artificial**
* Interfaz: **Gráfica y Texto**
* Distribución: **Standalone**
* Persistencia: **No**

## Enfoque

El objetivo de esta versión es aplicar el patrón fachada enb los controladores para que las vistas no tengan que aceptar a todos los controladores.

  - Arquitectura Documento/Vista mediante **Patrón de Vista Separada**  
    * **Patrón Template Method (Factory Method)**, para clases principales  
    * **Patrón Model View Presenter**, para incluir controllers 
    * **Patrón Facade**, para clases principales

## Diseño

El patrón fachada se aplica a través de la nueva clase connect4.controllers.Logic que encapsula a los controladores para ofrecer una interfaz única a la vista. Con este cambio, la vista no tendrá que añadir un nuevo controlador y todos quedarán encapsulados en la clase Logic, obteniendo así un código más limpio. Aunque el problema no ha desaparecido, solo lo hemos movido de lugar. Si tuviesemos una clase Logic con 240 atributos y 240 creaciones de controladores esta solución tampoco sería mantenible.

#### connect4 Package

![image](https://github.com/user-attachments/assets/be3884fc-526a-4667-a1c3-275eafb80d0d)


#### connect4.controllers Package

![image](https://github.com/user-attachments/assets/0badb0d6-c8d4-45b9-9478-b0e0e5c4d1cb)


#### connect4.views.views Package

![image](https://github.com/user-attachments/assets/ddc52c5a-e146-497c-ad34-7638a9563237)

#### connect4.views.console Package

![Package_connect4.views.console]

![image](https://github.com/user-attachments/assets/24c10ef3-8659-42bc-8e1a-e0e86f844b3d)



#### connect4.views.graphics Package

![image](https://github.com/user-attachments/assets/9fa27d71-e703-4665-ab26-317e01e8ed0c)

#### connect4.models Package

![image](https://github.com/user-attachments/assets/fc2646ab-f9e2-4398-9e83-132028d63363)

#### connect4.types Package

![image](https://github.com/user-attachments/assets/68c066d0-0266-426f-a4f5-7f03addaead4)

#### connect4.utils Package

![image](https://github.com/user-attachments/assets/6a038551-a786-4268-bbff-f2261e6529dd)

## Problemas

- Las vistas tiene el control de flujo de ejecución del juego. A continuación comentamos diferentes motivos de porqué no es adecuado:
  - Un mismo flujo de ejecución puede no encajar para diferentes vistas. De hecho, en esta solución nos hemos visto obligados a utilizar el patrón comand para poder encajar el flujo de ejecución en el paquete graphics.
  - Si el flujo de ejecución no está en la lógica no podemos heredar de él, por lo que tendremos que **repetir el código** del flujo de ejecución en cada una de las diferentes vistas.
  - Con el tiempo se ha podido comporbar que poner el control de flujo de ejecución en las vistas crea dificultades en los proyectos. Por ello se suele usar el **[Patrón Vista Achicada](https://github.com/js-rom/connect4/wiki/Definiciones#patr%C3%B3n-vista-achicada)** el cual concibe a las vistas como una simle pasarela que sabe mucho de una tecnología y nada más, no manipulan nada.
- ~~Las vistas conocen a todos los controladores.~~ Este problema desaparece al encapsular los controladores en la fachada.
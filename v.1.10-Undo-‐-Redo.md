## Requisitos 2. *undo-redo*

* Funcionalidad: 
  * **Jugador persona, máquina aleatorio y máquina con inteligencia artificial**
  * **undo - redo**
* Interfaz: **Gráfica y Texto**
* Distribución: **Standalone**
* Persistencia: **No**

## Vista de Lógica/Diseño

- Modelo/Vista/Presentador con Presentador del Modelo con Vista Achicada
  - Patrón Command, para el menú
  - Patrón Facade, para multicontroladores y sesión
  - Patrón Memento, para la funcionalidad undo/redo

## Enfoque

En esta versión se añade la funcionalidad de deshacer y rehacer movimientos, disponible tanto para jugadores humanos como para jugadores máquina, y accesible desde ambas interfaces: consola y gráfica.

## Diseño

La nueva funcionalidad de deshacer y rehacer movimientos se ha implementado utilizando el patrón de diseño Memento.

**Cambios en el paquete `connect4.models`:**

- Se introduce la clase `Registry`, responsable de gestionar una lista de objetos `Memento` generados por `Game`. Esta clase almacena los diferentes estados por los que pasa el juego y permite restaurar el estado del juego a cualquier punto anterior o posterior.
- Se crea la fachada `Session`, que centraliza la gestión del estado en memoria de la aplicación mediante una interfaz común. Esta fachada agrupa y delega responsabilidades en las clases `Game`, `Registry` y `State`.

**Cambios en el paquete `connect4.controllers`:**

- Se incorporan nuevos controladores para gestionar la funcionalidad de deshacer y rehacer. Se diferencian entre controladores principales, que implementan la interfaz `AcceptorController` y pueden actuar como fachada de controladores secundarios, agrupando así diferentes casos de uso bajo una una misma interfaz.

## connect4 Package

![connect4 connect4](https://github.com/user-attachments/assets/7c6c941b-a890-409a-bb04-f6efc9dd1703)

## connect4.controllers Package

![connect4 connect4 controllers](https://github.com/user-attachments/assets/e2b25846-8eb6-478c-89ec-37c189b96d55)

## connect4.views.views Package

![connect4 connect4 views](https://github.com/user-attachments/assets/0464da22-adc1-45a3-8f44-3424135d5e71)

## connect4.views.console Package

![connect4 connect4 console console](https://github.com/user-attachments/assets/0b6c826f-0332-4d1c-87a3-f7f9f2651db9)
4.views.console Package

## connect4.views.graphics Package

![connect4 connect4 views graphics](https://github.com/user-attachments/assets/c011ea77-e1ed-45c0-ae14-36fcc294c4be)

## connect4.models Package

![connect4 connect4 models](https://github.com/user-attachments/assets/69939b49-46d7-410f-a0d6-949b9fa3bb0d)

## connect4.types Package

![connect4 connect4 types](https://github.com/user-attachments/assets/1b939e57-4cd0-4d9c-829e-9240d4ec3f84)

## connect4.utils Package

![utils](https://github.com/user-attachments/assets/e23f35e7-eeb7-4511-b6f4-851a8b6f249c)

# Vista de Desarrollo/Implementación

# Vista de Despliegue/Física

# Vista de Procesos

- No hay concurrencia

# Calidad del Software



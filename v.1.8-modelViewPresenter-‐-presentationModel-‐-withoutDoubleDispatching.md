# Requisitos 2. *Gráficos*

* Funcionalidad: **Jugador persona, máquina aleatorio y máquina con inteligencia artificial**
* Interfaz: **Gráfica y Texto**
* Distribución: **Standalone**
* Persistencia: **No**

## Enfoque

Esta versión pretende achicar la vista quitándole la responsabilidad del control de flujo de ejecución del juego.

El "patrón vista achicada", también conocido como "Humble Object Pattern", busca minimizar la responsabilidad de las vistas (la parte de la aplicación que muestra la interfaz al usuario) para facilitar su prueba y mantenimiento. Al achicar la vista, se concentran las funcionalidades de la vista en la lógica de la aplicación, permitiendo que la vista se encargue solo de la presentación.

  - Arquitectura Modelo/Vista/Presentador con Presentador del Modelo con Vista Achicada

## Soluciones de diseño a la versión v.1.7

- ~~Vistas con DRY en la lógica de control.~~
El control de flujo de ejecución del juego es gestionado ahora por lo controladores. El bucle sigue estando en la vista, pero la responsabilidad de cómo cambiar el estado de juego está implementada en los controladores. Las vistas simplemente quedan a la espera de qué controlador va a llegar y actuarán en consecuencia. Aplicación del patrón **Presentador del Modelo con Vista Achicada**

- ~~Clase Logic no adecuada por número de parámetros y creación de controladores.~~
Pasamos de tener potencialemnte 240 atributos en una clase a tener un solo Map.


## Diseño

#### connect4 Package

![connect4 connect4](https://github.com/user-attachments/assets/29522768-914d-4ece-b4a9-03e6e1303ffb)

#### connect4.controllers Package

![connect4 connect4 controllers](https://github.com/user-attachments/assets/5440eb5d-7548-43f2-9a6e-473547e47fb4)

#### connect4.views.views Package

![connect4 connect4 views](https://github.com/user-attachments/assets/d53739e6-8945-49a2-a4ff-7edf8bed5062)

#### connect4.views.console Package

![connect4 connect4 console console](https://github.com/user-attachments/assets/0bcdaf78-80e2-46dc-9922-d99cced96166)

#### connect4.views.graphics Package

![connect4 connect4 views graphics](https://github.com/user-attachments/assets/2fcd1f27-70be-49a0-8f22-7f56c319c06e)

#### connect4.models Package

![connect4 connect4 models](https://github.com/user-attachments/assets/ecd82533-7b56-41d8-93b0-1e7ef332fbfc)

#### connect4.types Package

![connect4 connect4 types](https://github.com/user-attachments/assets/1e7d78fe-396e-4a73-a878-d809c4fea550)

#### connect4.utils Package

![utils](https://github.com/user-attachments/assets/a8b5a0fb-7394-4a4e-97cc-a475c801e29f)

## Problemas de diseño de la versión v.1.8

- Violación del Principio de Sustitución de Barbara Liskov.
En connect4.ConsoleConnect4 y connect4.GraphicsConnect4 estamos preguntado por el tipo de un objeto polimórfico en una **estructura de control de flujo de ejecución** para en función del tipo hacer una cosa u otra.

```java

if (logic.getController() instanceof StartController) {
    graphicsView.start((StartController) logic.getController());
} else {
    if (logic.getController() instanceof PlayController) {
        graphicsView.play((PlayController) logic.getController());
    } else {
        graphicsView.resume((ResumeController) logic.getController());
    }
}

```

>Lo que se quiere aquí es algo como la siguiente propiedad de sustitución: si para cada objeto oT de un tipo T, hay un objeto oS de tipo S tal que para todo progama P definido en términos de T, el comportamiento de P no cambia cuando oT es sustituido por oS, entonces S es un subtipo de T
— Barbara Liskov
A behavioral notion of subtyping. ACM Transactions on Programming Languages and Systems (TOPLAS). Volume 16. Issue 6 (November 1994). pp. 1811. 1841

- incurre en cambios divergentes para atender con una nueva rama en cada clase cliente que hay que localizar por toda la aplicación

- rompe el principio Open/Close con cambios en el interior de los métodos del cliente

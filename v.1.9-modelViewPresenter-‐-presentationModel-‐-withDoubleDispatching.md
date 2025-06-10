# Requisitos 2. *Gráficos*

* Funcionalidad: **Jugador persona, máquina aleatorio y máquina con inteligencia artificial**
* Interfaz: **Gráfica y Texto**
* Distribución: **Standalone**
* Persistencia: **No**

## Enfoque

Esta versión pretende evitar preguntar por el tipo para abrir distintas ramas de sentencias alternativas para tratar cada tipo de clase derivada.

  - Arquitectura Modelo/Vista/Presentador con Presentador del Modelo con Vista Achicada

## Soluciones de diseño a la versión v.1.8

- ~~Violación del Principio de Sustitución de Barbara Liskov.~~

Esta versión evita preguntar por el tipo para abrir distintas ramas de sentencias alternativas para tratar cada tipo de clase derivada.

Solución aplicando la técnica del doble despacho:
- La jerarquía de clases no conoce directamente a los clientes sino que conoce únicamente a una interfaz que cumple todo cliente que visita la jerarquía, visitador genérico (controllers.ControllerVisitor).

``` java

public interface ControllerVisitor {
    
    void visit(StartController startController);

    void visit(PlayController playController);

    boolean visit(ResumeController resumeController);
}

```
- La nueva clase derivada debe redefinir el método aceptar para no ser abstracta enviando un mensaje visitar auto-pasandose por parámetro

``` java
public class StartController extends Controller {

    //...

    @Override
    public void accept(ControllerVisitor controllerVisitor) {
        controllerVisitor.visit(this);
    }

}

```
- Los cambios están guiados por el compilador porque cada clase cliente debe definir un nuevo método visitar para la nueva clase derivada

```java

public class ConsoleView implements View, ControllerVisitor {

    // ...

    @Override
    public void visit(StartController startController) {
        this.start(startController);
    }

    @Override
    public void visit(PlayController playController) {
        this.play(playController);
    }

    @Override
    public boolean visit(ResumeController resumeController) {
        return this.resume(resumeController);
    }

}

```

Consecuencias:

- No viola el Principio de Sustitución de Liskov preguntando por el tipo de objeto polimórfico

```java

public class ConsoleConnect4 extends Connect4 {

    protected void playGames() {
        do {
            if (logic.getController() != null) {
                logic.getController().accept((ConsoleView)this.getView());
            }
        } while (logic.getController() != null);
    }

    // ...
}    
```
- No incurre en cambios divergentes para atender con una nueva rama en cada clase cliente
- No rompe el principio Open/Close con cambios en el interior de los métodos del cliente
- Con "leve" intimidad inapropiada con ciclos dentro del mismo paquete entre todas las clases de la jerarquía con la interfaz de los clientes, que no requiere pruebas ni comprensión porque no aporta código de implementación
- Bajo acoplamiento según tienden a crecer los clientes porque no todas las clases de la jerarquía conocen a todas las clases de clientes, solo conocen a la interfaz de todos los clientes

## Diseño

#### connect4 Package

![connect4 connect4](https://github.com/user-attachments/assets/8397ff14-308c-4f91-a359-d6da63118caf)

#### connect4.controllers Package

![connect4 connect4 controllers](https://github.com/user-attachments/assets/9d8937a7-c399-415b-8fdc-8d7aca79aaae)

#### connect4.views.views Package

![connect4 connect4 views](https://github.com/user-attachments/assets/822d4878-d158-4e27-b9e7-e884c78a4d22)

#### connect4.views.console Package

![connect4 connect4 console console](https://github.com/user-attachments/assets/4c7cb49f-f3c0-4ba7-bffb-c7c0926fa0a5)

#### connect4.views.graphics Package

![connect4 connect4 views graphics](https://github.com/user-attachments/assets/a7335978-c11b-4f29-ab3e-ce5b4b26aec7)

#### connect4.models Package

![connect4 connect4 models](https://github.com/user-attachments/assets/3b935b6d-2f9b-436e-862c-1291abb82ea1)

#### connect4.types Package

![connect4 connect4 types](https://github.com/user-attachments/assets/c612f745-c576-44dd-b182-7c36926ec040)

#### connect4.utils Package

![utils](https://github.com/user-attachments/assets/eb113338-4ac8-46a9-9ff6-ffec5158e803)

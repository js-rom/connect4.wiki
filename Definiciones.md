# Patrón vista achicada

El "patrón vista achicada", también conocido como "Humple View Pattern", busca minimizar la responsabilidad de las vistas (la parte de la aplicación que muestra la interfaz al usuario) para facilitar su prueba y mantenimiento. Al achicar la vista, se concentran las funcionalidades de la vista en la lógica de la aplicación, permitiendo que la vista se encargue solo de la presentación. 

¿Por qué se utiliza?

**Facilita la creación de tests unitarios:**
Al reducir la lógica dentro de la vista, se hace más sencillo testear la lógica de la aplicación en sí, lo que ayuda a garantizar que la aplicación funcione correctamente. 

**Mejora la mantenibilidad:**
La vista se vuelve más simple y fácil de entender, lo que facilita la modificación y el mantenimiento del código. 

**Reduce el acoplamiento:**
Al minimizar la responsabilidad de la vista, se reduce el acoplamiento entre las vistas y el resto de la aplicación, lo que hace que las modificaciones en una parte de la aplicación tengan menos impacto en otras partes. 

¿Cómo se implementa?

1. Delegación de la lógica:
Las vistas no deben encargarse de la lógica de la aplicación, como la gestión de datos, la validación de la entrada del usuario o la interacción con la base de datos. Esta lógica debe ser manejada por un controlador o servicio.

2. Utilización de una capa de datos (modelo):
Para que la vista tenga acceso a los datos que necesita, se utiliza una capa de datos (modelo) que se encarga de obtener y manipular los datos. La vista no interactúa directamente con la base de datos o la lógica de la aplicación.

3. Actualización de la vista:
Cuando la lógica de la aplicación necesita actualizar la vista, puede hacerlo a través de una capa de presentación o un evento. La vista se encargará de actualizar su interfaz para reflejar los cambios en los datos. 

En resumen, el patrón de vista achicada es una técnica que ayuda a simplificar la vista, haciendo que sea más fácil de probar, mantener y modificar. Al delegar la lógica y las funcionalidades de la vista a otras partes de la aplicación, se crea una arquitectura más flexible y eficiente. 

# Prácticas TDS: nuevos ejercicios de patrones de diseño

**Lenguaje de programación:** Java 17 o superior  
**Entorno de desarrollo:** Maven  
**Tipo de aplicación:** Aplicación de consola

## 1. Objetivos

El objetivo de estos ejercicios es continuar trabajando con patrones de diseño mediante la evolución de la aplicación Java **Gestor de tareas** proporcionada como proyecto inicial.

Cada ejercicio debe resolverse partiendo de una copia independiente del proyecto base. No es necesario implementar los ejercicios de forma acumulativa ni incorporar las soluciones de otros ejercicios.

En cada caso, será necesario analizar el nuevo requisito, identificar el problema de diseño que plantea e implementar una solución basada en el patrón correspondiente.

Se pretende que el alumno sea capaz de:

- Identificar problemas habituales de diseño en aplicaciones software.
- Reconocer situaciones en las que resulta conveniente aplicar patrones de comportamiento.
- Comprender la estructura y las responsabilidades de los participantes de cada patrón.
- Implementar patrones de diseño utilizando Java.

## 2. Proyecto inicial: Gestor de tareas

Se proporciona una aplicación Java denominada **Gestor de tareas**, cuya finalidad es permitir la gestión básica de tareas personales.

La aplicación permite crear tareas, consultar las existentes, marcarlas como completadas y eliminarlas. También permite consultar el número de tareas pendientes.

Cada tarea contiene:

- Identificador, generado automáticamente.
- Título.
- Descripción.
- Prioridad (BAJA, MEDIA o ALTA).
- Estado de finalización.
- Fecha límite opcional.

La aplicación está implementada como programa de consola y mantiene la información en memoria durante la ejecución. El proyecto utiliza Java 17 y Maven, sin necesidad de incorporar bibliotecas externas.

## 3. Ejercicios de ampliación de requisitos

### Ejercicio. Ejecutar y deshacer operaciones sobre tareas

Se desea ampliar la aplicación para que las operaciones realizadas sobre las tareas puedan encapsularse como objetos independientes.

En la versión actual, las operaciones de creación, finalización y eliminación se invocan directamente sobre `GestorTareas`. Se desea introducir un mecanismo que permita representar cada operación como una solicitud independiente, de manera que pueda ejecutarse desde distintos puntos de la aplicación y mantenerse un historial de operaciones.

Inicialmente, se deberán contemplar las siguientes operaciones:

- Crear una tarea.
- Completar una tarea existente.
- Eliminar una tarea existente.

Además, se desea incorporar la posibilidad de deshacer la última operación ejecutada. Por ejemplo, si se elimina una tarea, al deshacer la operación la tarea deberá volver a estar disponible en el gestor. Si se deshace la creación de una tarea, esta deberá desaparecer del gestor.

**Se pide:**

1. Analizar el problema e identificar el patrón de diseño que permite encapsular solicitudes como objetos.
2. Implementar una clase que invoque operaciones para ejecutarlas y mantenga un historial de las operaciones realizadas.
3. Incorporar en la clase invocadora una operación para deshacer la última operación ejecutada.
4. Modificar `Main` para ejecutar varias operaciones y demostrar que es posible deshacerlas.

**Consideraciones:**

- La clase `GestorTareas` debe seguir siendo responsable de la lógica de gestión de tareas.
- El invocador no debe conocer los detalles de implementación de cada operación.
- El historial seguirá una política LIFO: se deshace primero la última operación ejecutada.

### Ejercicio. Notificación de acontecimientos 

Se desea ampliar la aplicación para que otros componentes puedan reaccionar automáticamente cuando se produzcan acontecimientos durante la gestión de las tareas (en `GestorTareas`).

Inicialmente, se consideran los siguientes acontecimientos:

- Se crea una nueva tarea.
- Se completa una tarea.
- Se elimina una tarea.

Se desea que la aplicación pueda disponer de distintos componentes interesados en estos acontecimientos. Por ejemplo:

- Un componente que muestre mensajes informativos por consola.
- Un componente que mantenga estadísticas sobre el número de tareas creadas, completadas y eliminadas.
- Otros componentes que puedan incorporarse en el futuro..

El gestor de tareas no debe conocer las clases concretas que reaccionan a los acontecimientos. Además, deberá ser posible registrar nuevos componentes interesados y dejar de notificar a aquellos que ya no estén suscritos.

**Se pide:**

1. Analizar el problema e identificar el patrón de diseño que permite establecer una relación de suscripción entre un objeto y varios objetos interesados en sus cambios.
2. Modificar `GestorTareas` para que notifique los acontecimientos después de realizar correctamente las operaciones correspondientes.
3. Implementar al menos dos componentes concretos que deben ser notificados de los acontecimientos:
   - Un componente que muestre mensajes informativos por consola.
   - Un componente que contabilice los acontecimientos recibidos y muestre un resumen por consola.
4. Modificar `Main` para registrar varios componentes que desean ser notificados, para después realizar operaciones sobre tareas y entonces comprobar que todos reciben las notificaciones correspondientes.
5. Comprobar que, al cancelar la suscripción de uno de los dos componente, este deja de recibir nuevos acontecimientos.

**Consideraciones:**

- `GestorTareas` no debe depender de las implementaciones concretas de los componentes que deben ser notificados.
- Las notificaciones deben producirse únicamente cuando la operación se haya realizado correctamente.
- Completar una tarea que ya estaba completada no debe generar una segunda notificación de finalización.

### Ejercicio. Generación de informes mediante un algoritmo común

Se desea incorporar a la aplicación la posibilidad de generar diferentes tipos de informes sobre las tareas registradas.

Todos los informes deberán seguir una estructura común:

1. Mostrar una cabecera identificativa.
2. Seleccionar las tareas que se incluirán en el informe.
3. Recorrer las tareas seleccionadas y generar la representación correspondiente de cada una.
4. Mostrar un resumen final con información sobre el contenido del informe.

Sin embargo, algunos pasos pueden variar según el tipo de informe. Por ejemplo:

- **Informe detallado:** incluye todas las tareas y muestra identificador, título, prioridad, estado y descripción.
- **Informe de tareas pendientes:** incluye únicamente las tareas que todavía no se han completado y muestra identificador, título y prioridad.

Se desea evitar duplicar el algoritmo general de generación de informes. Cada tipo de informe deberá poder personalizar los pasos que sean diferentes, manteniendo un flujo común.

**Se pide:**

1. Analizar el problema e identificar el patrón de diseño.
2. Implementar las clases que soporten el informe detallado y el informe de tares pendientes.
3. Modificar `Main` para generar ambos informes a partir de un mismo conjunto de tareas.

**Consideraciones:**

- No es necesario generar ficheros; los informes se mostrarán por consola.

### Ejercicio. Gestión del ciclo de vida de una tarea

Se desea ampliar el modelo de tareas para representar de forma más precisa su ciclo de vida. Actualmente, una tarea únicamente puede estar pendiente o completada. Se desea incorporar un estado intermedio que indique que la tarea se encuentra en ejecución.

Los estados que deberá contemplar la aplicación son:

- **Pendiente:** la tarea todavía no se ha comenzado.
- **En progreso:** la tarea ha comenzado, pero todavía no ha finalizado.
- **Completada:** la tarea ha finalizado.

Las nuevas operaciones disponibles en la tarea son:

- Iniciar una tarea.
- Completar una tarea.
- Reabrir una tarea, devolviéndola al estado pendiente.

No todas las operaciones tienen sentido en todos los estados. Por ejemplo, iniciar una tarea que ya está completada no debería estar permitido. Se desea evitar análisis de casos en las operaciones de `Tarea` o `GestorTareas` basados en el estado de la tarea.

**Se pide:**

1. Analizar el problema e identificar el patrón de diseño que permite que un objeto modifique su comportamiento cuando cambia su estado interno.
2. Modificar `GestorTareas` para proporcionar operaciones que permitan iniciar, completar y reabrir tareas.
3. Modificar `Main` para demostrar diferentes transiciones y comprobar el comportamiento de las operaciones no permitidas.

**Consideraciones:**

- La clase `Tarea` no debe implementar un análisis de condiciones que compruebe su estado para decidir cómo actuar en cada operación.
- Se deberá permitir el siguiente flujo: pendiente → en progreso → completada.
- También se permitirá reabrir una tarea en progreso o completada, devolviéndola al estado pendiente.
- Iniciar una tarea completada deberá rechazarse mediante una excepción o un mecanismo equivalente claramente documentado.
- El método `isCompletada()` podrá mantenerse como operación de consulta para facilitar la compatibilidad con el resto de la aplicación.

### Ejercicio. Selección de criterios de ordenación de tareas

Se desea ampliar la aplicación para permitir consultar las tareas utilizando diferentes criterios de ordenación. En función de las necesidades del usuario, las tareas podrán ordenarse por:

- Prioridad, mostrando primero las tareas de prioridad ALTA, después MEDIA y finalmente BAJA.
- Título, siguiendo el orden alfabético, sin distinguir entre mayúsculas y minúsculas.
- Fecha límite, mostrando primero las tareas con una fecha más próxima. Las tareas que no tengan fecha límite deberán aparecer al final.

Se desea que el criterio de ordenación pueda seleccionarse y cambiarse durante la ejecución de la aplicación, sin tener que modificar la clase `GestorTareas` ni introducir en ella condiciones específicas para cada criterio.

**Se pide:**

1. Analizar el problema e identificar el patrón de diseño que permite encapsular diferentes algoritmos bajo una misma interfaz e intercambiarlos.
2. Implementar las tres estrategias de ordenación indicadas previamente: por prioridad, por título y por fecha límite.
3. Implementar una clase de contexto, por ejemplo `ServicioConsultaTareas`, que mantenga una referencia al criterio de ordenación seleccionado y aplique dicha ordenación.
4. Permitir cambiar el criterio de ordenación durante la ejecución.
5. Modificar `Main` para crear varias tareas y mostrar el resultado de aplicar cada uno de los criterios.
6. Comprobar que la ordenación no modifica el orden de la colección interna mantenida por `GestorTareas`.

**Consideraciones:**

- El resultado de una ordenación debe devolver una nueva lista ordenada, sin modificar la colección original del gestor.
- Para la ordenación por fecha límite, las tareas sin fecha deberán situarse al final.
- No se debe resolver el ejercicio mediante una única operación con múltiples condiciones que seleccione internamente un criterio de ordenación.


## 4. Recomendaciones generales

- Cada ejercicio debe desarrollarse sobre una copia independiente del proyecto inicial base.
- Se recomienda analizar primero el problema de diseño antes de comenzar a modificar el código.
- La solución debe utilizar adecuadamente los mecanismos de abstracción, composición y polimorfismo de Java.
- Se debe evitar introducir complejidad innecesaria o utilizar patrones de diseño cuando no aporten una mejora real.
- Se valorará especialmente que la solución facilite la incorporación de nuevos requisitos sin necesidad de modificar las clases existentes.
- El código deberá estar organizado en paquetes y mantener una separación adecuada entre el modelo de dominio, la lógica de aplicación y los mecanismos de interacción.

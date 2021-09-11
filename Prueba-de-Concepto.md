# Diagrama de Caso de Uso
![](https://cdn.discordapp.com/attachments/828784442293485578/884618293871267901/casos-de-uso.png)

* El invitado ingresa a la home y puede ver todas las aulas existentes.
* El invitado selecciona un aula e ingresa a la misma para ver las tareas disponibles.
* El invitado realiza una tarea de un aula.
* El invitado ve el progreso que tuvo al realizar la tarea de esa aula.

## Entrar a sala como invitado

### Descripcion
Un invitado puede ver las aulas, ingresar y realizar una tarea.

### Implementacion
![](https://cdn.discordapp.com/attachments/828784442293485578/886258726682640394/arquitectura.png)

### Frontend
El usuario se encontrará con una vista de aulas disponibles y podrá ingresar a una y completar una tarea.
* **GuestClassroomService**: Este hará un llamado HTTP GET al servidor de backend al path ```/api/classrooms/```, y traerá todo las aulas disponibles.
* **GuestLessonService**: Luego hace un llamado HTTP POST al servidor de backend al path ```/api/lessons/{classroomId}/{lessonId}```, enviando la tarea correspondiente para dicha aula.
* Una vez realizado estas peticiones se actualiza la barra de progreso del alumno.

### Backend
* **GuestClassroomRestController**: Esta clase está encargada de retornar los llamados al path ```/api/classrooms/```, Devolviendo todas las **GuestClassroom** disponibles para Guest.
* **GuestLessonRestController**: Esta clase está encargada de escuchar los llamados a todos los métodos dentro del path ```/api/lessons/{classroomId}/{lessonId}```, Luego, le pedirá a ese objeto que se transforme a uno de dominio, **GuestLesson**. El cual actualizará el progreso de la lección para esa aula.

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
![](https://cdn.discordapp.com/attachments/857713768498855938/890406326172274708/arquitectura.png)

### Frontend
El usuario se encontrará con una vista de aulas disponibles y podrá ingresar a una, luego a una lección, ver y completar una tarea.
* **ClassroomService**: Este hará un llamado HTTP GET al servidor de backend al path ```/api/classrooms/```, y traerá todo las aulas disponibles.
* **LessonService**: Luego hace un llamado HTTP GET al servidor de backend al path ```/api/lessons/{classroomId}```, y traerá todas las lessons de esa aula.
* **TaskService**: Luego hace un llamado HTTP GET al servidor de backend al path ```/api/tasks/{lessonId}```, y traerá todas las tasks correspondientes a una lessson.
* Para resolver una tarea la conexión se lleva a cabo por medio del **LessonService** el cual hace un llamado HTTP POST al servidor de backend al path ```/api/lessons/{classroomId}/{lessonId}``` el cual contendrá en el body al listado de tasks con sus respuestas para que el backend se encargue de persistirlo y actualizar el progreso del alumno.

### Backend
* **ClassroomRestController**: Esta clase está encargada de retornar los llamados al path ```/api/classrooms/```, Devolviendo todas las **Classroom** disponibles para Guest.
* **LessonRestController**: Esta clase está encargada de escuchar los llamados a todos los GET y POST dentro del path ```/api/lessons/{classroomId}```. Además es quién expondrá el endpoint ```/api/lessons/{classroomId}/{lessonId}``` para completar las tasks.
* **TaskRestControler**: Esta clase está encargada de escuchar los llamados al path ```/api/tasks/{lessonId}``` que devolverán todas las tasks correspondientes a una lesson.

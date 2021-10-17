# Diagrama de Caso de Uso
## Diagrama STUDENT
![](https://media.discordapp.net/attachments/828784442293485578/896450699934715945/caso-de-uso-student.drawio.png)

### Con el tipo de cuenta STUDENT
* El usuario se loguea con username y password
* El usuario ingresa a la home y puede ver todas las aulas existentes.
* El usuario selecciona un aula e ingresa a la misma para ver las lecciones disponibles.
* El usuario selecciona una leccion e ingresa a la misma para ver las tareas disponibles.
* El usuario realiza una tarea de una lección.
* El usuario ve el progreso que tuvo al realizar la tarea y la nota de evaluación de esa tarea.

## Diagrama TEACHER
![](https://media.discordapp.net/attachments/828784442293485578/896450744062996510/caso-de-uso-teacher-do.2.drawio.png?width=768&height=473)

### Con el tipo de cuenta TEACHER
* El usuario se loguea con username y password
* El usuario ingresa a la home y puede ver todas las aulas existentes.
* El usuario selecciona un aula e ingresa a la misma para ver las lecciones disponibles, agregar nuevas lecciones.
* El usuario selecciona una leccion e ingresa a la misma para ver las tareas disponibles, agregar nuevas tareas.

## Entrar a sala como usuario registrado

### Descripcion
Un usuario puede ver las aulas, lecciones, tareas, ingresar y realizar una tarea.

### Implementacion
![](https://media.discordapp.net/attachments/828784442293485578/896492294025392208/arquitectura-Entrega_1.png?width=768&height=473)

### Frontend
El usuario se encontrará con un login donde solicita username y password al ingresar verá la vista de aulas disponibles y podrá ingresar a una, luego a una lección, ver y completar una tarea.
* **UserService**: Este hará un llamado HTTP GET al servidor de backend al path ```/login/```, y traerá todo la información del usuario disponible.
* **ClassroomService**: Este hará un llamado HTTP GET al servidor de backend al path ```/api/classrooms/{accountId}```, y traerá todo las aulas disponibles.
* **LessonService**: Luego hace un llamado HTTP GET al servidor de backend al path ```/api/lessons/{classroomId}```, y traerá todas las lessons de esa aula.
* **TaskService**: Luego hace un llamado HTTP GET al servidor de backend al path ```/api/tasks/{lessonId}```, y traerá todas las tasks correspondientes a una lessson con información limitada para un STUDENT.
* **TaskService**: Luego hace un llamado HTTP GET al servidor de backend al path ```/api/tasks/{lessonId}/{accountId}```, y traerá todas las tasks correspondientes a una lessson con la informacion disponible para el tipo de cuenta de TEACHER.
* Para resolver una tarea la conexión se lleva a cabo por medio del **LessonService** el cual hace un llamado HTTP POST al servidor de backend al path ```/api/lessons/{classroomId}/{lessonId}``` el cual contendrá en el body al listado de tasks con sus respuestas para que el backend se encargue de persistirlo y actualizar el progreso del alumno.

### Backend
* **UserRestController**: Esta clase está encargada de retornar los llamados al path ```/login/```, Devolviendo todas las **User** token y la información del usuario logeado.
* **ClassroomRestController**: Esta clase está encargada de retornar los llamados al path ```/api/classrooms/```, Devolviendo todas las **Classroom** disponibles para el usuario.
* **LessonRestController**: Esta clase está encargada de escuchar los llamados a todos los GET y POST dentro del path ```/api/lessons/{classroomId}```. Además es quién expondrá el endpoint ```/api/lessons/{classroomId}/{lessonId}``` para completar las tasks.
* **TaskRestControler**: Esta clase está encargada de escuchar los llamados al path ```/api/tasks/{lessonId}``` que devolverán todas las tasks correspondientes a una lesson.


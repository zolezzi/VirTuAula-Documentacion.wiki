# Diagrama de Caso de Uso
## Diagrama STUDENT
![](https://cdn.discordapp.com/attachments/857713768498855938/901338552418308136/caso-de-uso-student.png)

### Con el tipo de cuenta STUDENT
* El usuario se loguea con username y password
* El usuario ingresa a la home y puede ver todas las aulas existentes.
* El usuario selecciona un aula e ingresa a la misma para ver las lecciones disponibles.
* El usuario selecciona una leccion e ingresa a la misma para ver las tareas disponibles.
* El usuario realiza una tarea de una lección.
* El usuario ve el progreso que tuvo al realizar la tarea y la nota de evaluación de esa tarea.
* El usuario gana experiencia al resolver una tarea.

## Diagrama TEACHER
![](https://cdn.discordapp.com/attachments/857713768498855938/901338564426629120/caso-de-uso-teacher.png)

### Con el tipo de cuenta TEACHER
* El usuario se loguea con username y password
* El usuario ingresa a la home y puede ver todas las aulas existentes.
* El usuario selecciona un aula e ingresa a la misma para ver las lecciones disponibles, agregar nuevas lecciones.
* El usuario selecciona una leccion e ingresa a la misma para ver las tareas disponibles, agregar nuevas tareas.
* El usuario crea una classroom con nombre y descripcion solo para sus alumnos y si mismo
* El usuario puede crear una cuenta al loguearse por primera vez.

## Entrar a sala como usuario registrado

### Descripcion
Un usuario puede ver las aulas, lecciones, tareas, ingresar y realizar una tarea.

### Implementacion
![](https://cdn.discordapp.com/attachments/857713768498855938/901333037042786364/unknown.png)

### Frontend
El usuario con cuenta TEACHER, luego de loguearse tendrá la posibilidad de crear una classroom:
* **ClassroomService**: Este hará un llamado HTTP POST al servidor de backend al path ```/api/classrooms/create/{accountId}```, y en el body se enviará la classroom que se quiere agregar, con un nombre y una descripción.
* **ClassroomService**: Este hará un llamado HTTP GET al servidor de backend al path ```/api/classrooms/{accountId}```, y traerá todo las aulas disponibles. Incluida la clase que acabamos de crear.

### Backend
* **ClassroomRestController**: Esta clase está encargada de retornar los llamados al path ```/api/classrooms/create/{accountId}```, Permitiendo la creación de una classroom, la cual llegara en el body del request POST.
* **AccountService**: Esta clase está encargada buscar al Teacher con ese accountId.
* **ClassroomService**: Esta clase está encargada crear la classroom, asociarle el Teacher al cual pertenece el accountId, para que luego solo aparezcan las classrooms correspondientes para ese teacher.

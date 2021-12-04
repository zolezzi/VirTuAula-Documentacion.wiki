# Diagrama de Caso de Uso
## Diagrama PLAYER
![](https://media.discordapp.net/attachments/908789372759978018/908796397116063774/user-story-player.png)

### Con el tipo de cuenta PLAYER
* El usuario ya logueado.
* El usuario el usuario completa una missión.
* El usuario gana experiencia.
* El usuario sube de nivel.
* El usuario obtiene un nuevo beneficio.
* El usuario ve que aumentó su progreso y el nuevo nivel

## Diagrama LEADER
![](https://media.discordapp.net/attachments/908789372759978018/908790650122690570/user-story-teacher.png?width=743&height=473)

### Con el tipo de cuenta LEADER
* El usuario ya ingresado
* El usuario ingresa a la sección de jugadores.
* El usuario hace click para cargar archivo con información de los nuevos jugadores
* El usuario ve preview de carga de los datos de los jugadores
* El usuario enviará la información para agregar los nuevos jugadores.
* El usuario verá mensaje de carga de jugadores completa.

## Carga de nuevos jugadores.

### Descripcion
Un usuario puede ver las partidas, campañas, misiones, ingresar y realizar una misión.

### Implementacion
![](https://media.discordapp.net/attachments/908789372759978018/908826246698401822/arquitectura-diagram-user-story-insert-players-Entrega_3.drawio.png?width=812&height=473)

### Frontend
El usuario con cuenta LEADER, luego de loguearse tendrá la posibilidad de agregar nuevos players:
* **AccountService**: Este hará un llamado HTTP POST al servidor de backend al path ```/api/account/upload-file-players/{accountId}```, y en el body se enviará el MultipartFile con la data de players que se quiere agregar, con un nombre, apellido, email, DNI.

### Backend
* **AccountRestController**: Esta clase está encargada de retornar los llamados al path ```/api/account/upload-file-players/{accountId}```, Permitiendo la creación de una lista de jugadores (players), la cual llegará en el body del request POST con un formato de MultipartFile .
* **AccountService**: Esta clase está encargada buscar al Leader con ese accountId.
* **AccountService**: Esta clase está encargada crear cada cuenta si es validad o no fue creada anteriormente, luego asociarle el Leader al cual pertenece el accountId, y crear los USER con el cual se loguee el nuevo player, cada usuaio tendrá como usuario y contraseña incial su DNI. para que luego aparezcan las partidas correspondientes que le asignó su Leader.

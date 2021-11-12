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
![](https://cdn.discordapp.com/attachments/857713768498855938/901333037042786364/unknown.png)

### Frontend
El usuario con cuenta LEADER, luego de loguearse tendrá la posibilidad de crear un new game:
* **NewGameService**: Este hará un llamado HTTP POST al servidor de backend al path ```/api/new-games/create/{accountId}```, y en el body se enviará la newGame que se quiere agregar, con un nombre y una descripción.
* **NewGameService**: Este hará un llamado HTTP GET al servidor de backend al path ```/api/new-games/{accountId}```, y traerá todo las partidas disponibles. Incluida la clase que acabamos de crear.

### Backend
* **NewGameRestController**: Esta clase está encargada de retornar los llamados al path ```/api/new-games/create/{accountId}```, Permitiendo la creación de una partida (new game), la cual llegará en el body del request POST.
* **AccountService**: Esta clase está encargada buscar al Leader con ese accountId.
* **NewGameService**: Esta clase está encargada crear la partida, asociarle el Leader al cual pertenece el accountId, para que luego solo aparezcan las partidass correspondientes para ese Leader.

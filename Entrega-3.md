# Diagrama de Caso de Uso
## Diagrama PLAYER
![](https://cdn.discordapp.com/attachments/857713768498855938/901338552418308136/caso-de-uso-student.png)

### Con el tipo de cuenta PLAYER
* El usuario se loguea con username y password
* El usuario ingresa a la home y puede ver todas las partidas existentes.
* El usuario selecciona una partida e ingresa a la misma para ver las campañas disponibles.
* El usuario selecciona una campaña e ingresa a la misma para ver las misiones disponibles.
* El usuario realiza una misión de una campaña.
* El usuario ve el progreso que tuvo al realizar la misión y el puntaje de esa misión.
* El usuario gana experiencia al resolver una misión.

## Diagrama LEADER
![](https://cdn.discordapp.com/attachments/857713768498855938/901338564426629120/caso-de-uso-teacher.png)

### Con el tipo de cuenta LEADER
* El usuario se loguea con username y password
* El usuario ingresa a la home y puede ver todas las partidas existentes.
* El usuario selecciona una partida e ingresa a la misma para ver las campañas disponibles, agregar nuevas campañas.
* El usuario selecciona una campaña e ingresa a la misma para ver las misiones disponibles, agregar nuevas misiones.
* El usuario crea una partida con nombre y descripcion solo para sus jugadores y si mismo
* El usuario puede crear una cuenta al loguearse por primera vez.

## Entrar a sala como usuario registrado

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

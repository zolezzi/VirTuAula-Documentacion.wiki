# Diagrama de Caso de Uso
## Diagrama INVITADO
![](https://cdn.discordapp.com/attachments/857713768498855938/916604199238795295/casos-de-uso-Invitado.png?width=743&height=473)

### Con el tipo de cuenta INVITADO
* Puede visualizar una vista publica con información de la página.

## Diagrama PLAYER
![](https://cdn.discordapp.com/attachments/857713768498855938/916604199440113694/casos-de-uso-Player.png?width=743&height=473)

### Con el tipo de cuenta PLAYER
* Puede rehacer una mission con baja calificación
* Puede Visualizar Beneficios
* Puede visualizar Recompensas

## Diagrama LEADER
![](https://cdn.discordapp.com/attachments/857713768498855938/916604199637250058/casos-de-uso-Leader.png?width=743&height=473)

### Con el tipo de cuenta LEADER
* Puede corregir una mission.

## Corrección de mission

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

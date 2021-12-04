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

## Vista de Teams

### Descripcion
Un usuario puede ver las partidas, campañas, misiones, ingresar y realizar una misión.

### Implementacion
![](https://cdn.discordapp.com/attachments/857713768498855938/916605938662780928/arquitectura-Entrega_4.png?width=812&height=473)

### Frontend
El usuario con cuenta LEADER, luego de loguearse tendrá la posibilidad de ver los Teams que le pertenecen:
* **TeamsService**: Este hará un llamado HTTP GET al servidor de backend al path ```/api/teams/{accountId}```, el servicio respondera con el listado de teams para ese Leader.
### Backend
* **TeamRestController**: Esta clase está encargada de retornar los llamados al path ```/api/teams/{accountId}```, Retornando el listado de teams para ese Leader.
* **AccountService**: Esta clase está encargada de buscar al Leader con ese accountId.
* **TeamService**: Esta clase está encargada buscar los Teams de ese Leader.

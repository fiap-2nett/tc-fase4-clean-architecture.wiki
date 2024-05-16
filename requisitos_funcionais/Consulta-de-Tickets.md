## Requisitos para Consulta de Tickets

**[RF06]** O sistema deve permitir a opção de consulta de ticket por meio de seu código.

**[RF07]** Caso o código do ticket informado em RF06 não seja válido, 
o sistema deverá retornar o código HTTP 404 - Not Found juntamente com uma mensagem de erro.

**[RF08]** O sistema deve permitir que um usuário logado consiga ver todos os tickets que já
submeteu e, em caso de usuários do com perfil "Analista", também poderá visualizar aqueles 
atribuídos a ele.

Abaixo vemos a lista de tickets.:
![Tickets](https://github.com/fiap-2nett/tc-fase4-clean-architecture/wiki/images/screens/tickets.png)


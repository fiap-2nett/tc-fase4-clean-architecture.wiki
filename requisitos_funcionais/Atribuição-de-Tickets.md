## Requisitos para Atribuição de Tickets

**[RF12]** Usuários com perfil "Administrador" podem atribuir tickets a um outro usuário - desde que este possua o perfil "Analista" e o status do ticket seja "Novo", "Atribuído", "Em Andamento" e/ou "Em Espera". 

**[RF13]** Usuários com role "Analista" podem atribuir tickets a si mesmos, desde que este 
possua os seguintes status: "Novo".

**[RF14]** Caso o ticket não seja válido conforme descrito em RF12 e RF13, o sistema deverá 
retornar o código HTTP 404 - Not Found, juntamente com uma mensagem de erro.

**[RF15]** No descrito em RF12, caso o usuário informado não seja válido, o sistema 
deverá retornar o código HTTP 404 - Not Found, juntamente com uma mensagem de erro.

**[RF16]** Caso o usuário que solicitou a atribuição do ticket não se enquadre no descrito em RF12 e RF13, o sistema deverá retornar como resposta o código HTTP 403 - Forbidden, juntamente com uma mensagem de erro.

**[RF17]** Caso os usuários descritos em RF13 solicitem a atribuição de um ticket que possua status diferente dos permitidos, o sistema deverá retornar como resposta o código HTTP 403 - Forbidden, juntamente com uma mensagem de erro.

Vide tela de atribuição de Tickets para outro analista, seguido da tela de auto atribuição de Tickets.:

![AssignTo](https://github.com/fiap-2nett/tc-fase4-clean-architecture/wiki/images/screens/assignTo.png)
![AssignToMe](https://github.com/fiap-2nett/tc-fase4-clean-architecture/wiki/images/screens/assignToMe.png)






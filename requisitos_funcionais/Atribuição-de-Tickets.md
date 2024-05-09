## Requisitos para Atribuição de Tickets

**[RF12]** Usuários com perfil “Administrador” podem atribuir tickets a um outro usuário - desde que este possua o perfil
“Analista” e o status do ticket seja “Novo”, “Atribuído”, “Em Andamento” e/ou “Em Espera”. 
Para tanto, deve ser fornecido o código do ticket e o ID do usuário.

**[RF13]** Usuários com role “Analista” podem atribuir tickets a si mesmos, desde que este 
possua os seguintes status: “Novo”. Para tanto, deve ser fornecido o código do ticket.

**[RF14]** Caso o código do ticket não seja válido conforme descrito em RF12 e RF13, o sistema deverá 
retornar o código HTTP 404 - Not Found, juntamente com uma mensagem de erro.

**[RF15]** No descrito em RF12, caso o ID do usuário informado não seja válido, o sistema 
deverá retornar o código HTTP 404 - Not Found, juntamente com uma mensagem de erro.

**[RF16]** Caso o usuário que solicitou a atribuição do ticket não se enquadre no descrito em RF12 e RF13, 
o sistema deverá retornar como resposta o código HTTP 403 - Forbidden, juntamente com uma mensagem de erro.

**[RF17]** Caso os usuários descritos em RF13 solicitem a atribuição de um ticket que possua status diferente 
dos permitidos, o sistema deverá retornar como resposta o código HTTP 403 - Forbidden, 
juntamente com uma mensagem de erro.






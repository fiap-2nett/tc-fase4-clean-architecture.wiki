## Requisitos para Cancelamento dos Tickets

**[RF22]** O sistema deverá permitir o cancelamento de tickets pelos seguintes usuários: 
1. Quem o submeteu; 
2. Usuários com perfil "Administrador" e 
3. O "Analista" ao qual o ticket foi atribuído. 

**[RF23]** Para cancelamento do ticket, deve ser obrigatoriamente informado o motivo do cancelamento e o código do ticket.

**[RF24]** Caso o usuário que solicitou o cancelamento do ticket não se enquadre no descrito 
em RF22, o sistema deverá retornar como resposta o código HTTP 403 - Forbidden, 
juntamente com uma mensagem de erro.

**[RF25]** Caso o código do ticket informado em RF23 não seja válido, o sistema deverá retornar o código HTTP 404 - Not Found juntamente com uma mensagem de erro.

**[RF26]** Caso o motivo do cancelamento não seja informado, a requisição deverá retornar 
como resposta o código HTTP 400 - Bad Request, juntamente com uma mensagem de erro 
indicando a obrigatoriedade do campo.

**[RF30]** Usuários com perfil "Administrador" podem cancelar tickets que não estão atribuídos a si, desde que respeitado o exposto em RF27.

Abaixo temos a tela de cancelamento de tickets.:

![Cancel](https://github.com/fiap-2nett/tc-fase4-clean-architecture/wiki/images/screens/cancel.png)



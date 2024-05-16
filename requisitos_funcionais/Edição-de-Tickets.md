## Requisitos para Edição de Tickets

**[RF09]** Por meio do código do ticket, o sistema deverá permitir que o usuário 
que o submeteu possa alterar os seguintes campos: Descrição e Categoria.

**[RF10]** Caso o código do ticket não seja válido, o sistema deverá retornar 
o código HTTP 404 - Not Found, juntamente com uma mensagem de erro.

**[RF11]** Para a alteração dos campos "Descrição" e "Categoria", se o solicitante 
da alteração não for o usuário que criou o ticket, o sistema deverá retornar o 
código HTTP 403 - Forbidden.

Vide tela de edição de tickets abaixo.:

![Edit](https://github.com/fiap-2nett/tc-fase4-clean-architecture/wiki/images/screens/edit.png)

## Requisitos para Alteração de Status dos Tickets

**[RF18]** Usuários com perfil "Analista" podem alterar o status de tickets que foram atribuídos a eles, desde que o status atual seja diferente de "Cancelado" ou "Concluído". 

**[RF19]** Caso os usuários descritos RF18 solicitem a alteração de status de um ticket que já está com o status "Cancelado" ou "Concluído", o sistema deverá retornar como resposta o código HTTP 403 - Forbidden, juntamente com uma mensagem de erro.

**[RF20]** A nenhum usuário é permitida a alteração do status de um ticket para "Novo". 

**[RF21]** Caso algum usuário tente realizar a ação descrita em RF20, o sistema deverá retornar como resposta o código HTTP 403 - Forbidden, juntamente com uma mensagem de erro.

[2.5.1 Cancelamento de Tickets](https://github.com/fiap-2nett/tc-fase4-clean-architecture/wiki/Cancelamento-de-Tickets)

[2.5.2 Conclusão de Tickets](https://github.com/fiap-2nett/tc-fase4-clean-architecture/wiki/Conclus%C3%A3o-de-Tickets)

Vide imagem da tela de edição de Status.:

![ChangeStatus](https://github.com/fiap-2nett/tc-fase4-clean-architecture/wiki/images/screens/changeStatus.png)
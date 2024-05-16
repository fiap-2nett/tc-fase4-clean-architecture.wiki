## Requisitos para Conclusão dos Tickets

**[RF27]** O sistema não deverá permitir a conclusão de tickets que estejam 
com status "Novo". Antes de serem concluídos, estes precisam ser atribuídos 
a um analista responsável.

**[RF28]** O sistema deverá permitir a conclusão de tickets pelos usuários com 
perfil de "Analista", desde que este seja o responsável pelo ticket em questão.

**[RF29]** Caso o usuário que solicitou a conclusão do ticket não se enquadre no descrito em RF28, o sistema deverá retornar como resposta o código HTTP 403 - Forbidden, 
juntamente com uma mensagem de erro.

**[RF31]** Caso o usuário - seja de perfil "Analista" ou "Administrador" - tente concluir 
um ticket que se enquadre no descrito em RF27, o sistema deverá retornar como resposta 
o código HTTP 403 - Forbidden, juntamente com uma mensagem de erro.

**[RF32]** Tickets com status "Cancelado" não podem ter seu status alterado para "Concluído".

**[RF33]** Caso o usuário tente concluir um ticket que se enquadre no descrito em RF32, 
o sistema deverá retornar como resposta o código HTTP 403 - Forbidden, 
juntamente com uma mensagem de erro.

Abaixo tela de conclusão de tickets.:

![Complete](https://github.com/fiap-2nett/tc-fase4-clean-architecture/wiki/images/screens/complete.png)


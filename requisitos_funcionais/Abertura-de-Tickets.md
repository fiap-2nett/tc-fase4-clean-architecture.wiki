## Requisitos para Abertura de Tickets

**[RF01]** O sistema devería permitir a abertura de um 
ticket por um usuário devidamente autorizado e autenticado.

**[RF02]** O código do ticket será gerado automaticamente pelo sistema.

**[RF03]** O sistema deve permitir a abertura do ticket apenas se os 
dados a seguir estiverem devidamente preenchidos: Categoria e Descrição.

**[RF04]** Caso os itens informados no RF3 não estejam preenchidos 
corretamente, a requisição deverá retornar como resposta o 
código HTTP 400 - Bad Request, juntamente com uma mensagem de 
erro indicando a obrigatoriedade dos campos.

**[RF05]** Em caso de sucesso na submissão do ticket, o sistema 
deverá retornar o código do mesmo.

Temos abaixo a tela para abertura de Tickets.:
![AberturaTickets](https://github.com/fiap-2nett/tc-fase4-clean-architecture/wiki/images/screens/openTickets.png)
## Requisitos N�o Funcionais

### 3.1 Usabilidade

**[RNF01]** A API deve ser documentada e a ferramenta utilizada ser� o Swagger. 

**[RNF02]** O sistema deve possuir mensagens de erro claras e expl�citas, visando facilitar a aprendizagem e,
consequentemente, a usabilidade do sistema.

### 3.2 Seguran�a

**[RNF03]** Determinadas fun��es precisam de autentica��o pr�via do usu�rio. Os usu�rios devem se autenticar com 
login e senha previamente cadastrados.

**[RNF04]** A autentica��o ser� feita por token.

**[RNF05]** O sistema dever� permitir que o mesmo seja audit�vel com o emprego de logs.

### 3.3 Desempenho

**[RNF06]** O sistema deve ser r�pido, permitindo que o usu�rio realize as fun��es desejadas.

### 3.4  Requisitos de Processo

**[RNF07]** O sistema deve ser desenvolvido em .NET na vers�o 7 com a  linguagem C#.

**[RNF08]** O sistema deve ser desenvolvido observando padr�o de projeto DDD, em todas as camadas e suas responsabilidades.

**[RNF09]** O sistema deve ter conex�o com um banco de dados SQL Server.


Abaixo temos uma visualização do Swagger.:

![Swagger](images/screens/swagger.png)
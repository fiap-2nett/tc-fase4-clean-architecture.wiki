## Requisitos Não Funcionais

### 3.1 Usabilidade

**[RNF01]** A API deve ser documentada e a ferramenta utilizada será o Swagger. 

**[RNF02]** O sistema deve possuir mensagens de erro claras e explícitas, visando facilitar a aprendizagem e,
consequentemente, a usabilidade do sistema.

### 3.2 Segurança

**[RNF03]** Determinadas funções precisam de autenticação prévia do usuário. Os usuários devem se autenticar com 
login e senha previamente cadastrados.

**[RNF04]** A autenticação será feita por token.

**[RNF05]** O sistema deverá permitir que o mesmo seja auditável com o emprego de logs.

### 3.3 Desempenho

**[RNF06]** O sistema deve ser rápido, permitindo que o usuário realize as funções desejadas.

### 3.4  Requisitos de Processo

**[RNF07]** O sistema deve ser desenvolvido em .NET na versão 7 com a  linguagem C#.

**[RNF08]** O sistema deve ser desenvolvido observando padrão de projeto DDD, em todas as camadas e suas responsabilidades.

**[RNF09]** O sistema deve ter conexão com um banco de dados SQL Server.


Abaixo temos uma visualização do Swagger.:

![Swagger](https://github.com/fiap-2nett/tc-fase4-clean-architecture/wiki/images/screens/swagger.png)
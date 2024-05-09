## Termos Gerais

| Termo         | Descrição     |
| ------------- | ------------- |
| RNF           | Requisito Não-Funcional  |
| RN            | Requisito Funcional  |
| HTTP          | Hypertext Transfer Protocol  |

## Perfil

| Termo         | Descrição     |
| ------------- | ------------- |
| Geral         | Perfil que descreve os usuários comuns do sistema, ou seja, aqueles sem poder de administrador e de analista. Podem abrir tickets, bem como editar e cancelar aqueles que criaram.|
| Administrador | Perfil responsável pela organização, coordenação e controle dos tickets. Pode acessar quaisquer tickets do sistema, gerados por ele ou não. Pode atribuir tickets a terceiros, bem como cancelá-los, quando considerar pertinente.|
| Analista      | Perfil que faz a tratativa dos tickets. Pode acessar os tickets que gerou e aqueles que lhe foram atribuídos. É de sua responsabilidade a resolução do ticket, bem como atualizações sobre seu andamento.|

## Status

| Termo         | Descrição     |
| ------------- | ------------- |
| Novo          | É atribuído ao ticket somente no momento de sua criação. |
| Atribuído     | Quando o ticket é atribuído a um um usuário com perfil tipo “Analista”. |
| Em andamento  | Marca o início do processo de tratativa. Significa que o usuário responsável por aquele ticket já está trabalhando em sua resolução.  |
| Em espera     | Status que indica que o tratamento do ticket está aguardando um input externo, ou seja, que não pode ser realizado pelo analista responsável pelo seu tratamento. |
| Concluído     | Ticket finalizado.  |
| Cancelado     | Status atribuído em caso de requisição do usuário que o criou, o analista responsável ou do usuário administrador.  |
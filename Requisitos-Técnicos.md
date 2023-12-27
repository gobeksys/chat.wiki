# Requisitos técnicos

## Arquitetura
O sistema deve ser desenvolvido em uma arquitetura cliente-servidor.
O backend deve ser desenvolvido em Node.js.
O frontend deve ser desenvolvido em ReactJS.
## Banco de dados
O sistema deve usar o banco de dados MongoDB para armazenar os dados dos usuários.
## Segurança
O sistema deve usar autenticação e autorização para proteger os dados dos usuários.
## Desempenho
O sistema deve ser capaz de suportar um número de usuários simultâneos.
## Scalabilidade
O sistema deve ser escalável para suportar um número crescente de usuários.

Exemplos de como esses requisitos serão implementados:

### Arquitetura
O backend será implementado usando o framework ExpressJS.
O frontend será implementado usando o framework React.
### Banco de dados
O MongoDB será configurado para armazenar os dados dos usuários, e será utilizado no Atlas, na nuvem, em um cluster.
### Segurança
O sistema usará o Passport.js para implementar a autenticação.
O sistema usará o JSONWT para implementar a autorização.
### Desempenho
O sistema usará o Socket.io para enviar e receber mensagens em tempo real.
### Scalabilidade
O sistema usará o Docker e Docker composer para gerenciar a infraestrutura, 1 docker para frontend e 1 docker para backend.
### Testes
O sistema usará testes de unidade integrados ao pipeline na hora do push, utilizando Jenkings para o CI/CD.
### Documentação
O sistema será documentado para facilitar o uso e a manutenção. Utilizando Swagger.io para a API e diagrama de modelos de dados para o banco.
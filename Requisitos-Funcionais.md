# Requisitos funcionais

### Cadastro de usuários
O usuário deve poder se cadastrar no sistema fornecendo seu nome, username e senha.
O username deve ser único.
A senha deve ter pelo menos 8 caracteres e conter pelo menos uma letra maiúscula, uma letra minúscula, um número e um símbolo.
### Login de usuários
O usuário deve poder fazer login no sistema fornecendo seu username e senha.
### Envio de mensagens
O usuário deve poder enviar mensagens para outros usuários.
A mensagem deve conter um texto.
### Recebimento de mensagens
O usuário deve poder receber mensagens de outros usuários.
As mensagens recebidas devem ser exibidas na interface do usuário.
### Criação de salas
O usuário deve poder criar salas para conversar com outros usuários.
### Notificação de novas mensagens
O usuário deve ser notificado quando receber novas mensagens.
### Armazenanamento de mensagens
As mensagens devem ser armazenadas no banco de dados para que possam ser acessadas posteriormente.

Exemplos de como esses requisitos serão implementados:

### Cadastro de usuários
O backend pode usar o modelo User para armazenar os dados dos usuários.
O frontend pode fornecer um formulário para o usuário preencher seus dados de cadastro.
### Login de usuários
O backend pode usar o modelo User para verificar as credenciais do usuário.
O frontend pode exibir uma mensagem de erro se as credenciais estiverem incorretas.
### Envio de mensagens
O backend pode usar o Socket.io para enviar a mensagem para todos os usuários conectados na mesma sala.
O frontend pode exibir uma mensagem de confirmação se a mensagem foi enviada com sucesso.
### Recebimento de mensagens
O backend pode usar o Socket.io para receber as mensagens enviadas por outros usuários.
O frontend pode exibir as mensagens recebidas na interface do usuário.


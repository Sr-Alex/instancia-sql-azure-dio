# instancia-sql-azure-dio
Pondo em prática os conceitos aprendidos na trilha Configurando uma instância de Banco de Dados na Azure


## Criar Banco de Dados na Azure

1. Entrar no Portal e iniciar a criação:
   
*  Faça login no Portal do Azure;
*  No menu lateral, selecione Azure SQL;
*  Clique em + Create, escolha o tipo Single instance e depois Create na tela do Azure SQL Managed Instance.

2. Preencha os campos obrigatórios:

*  Subscription: selecione sua assinatura;
*  Resource group: escolha um existente ou crie um novo;
*  Managed Instance name: digite um nome válido;
*  Region: defina a região do Azure;
*  Authentication method: SQL Authentication com login e senha.

3. Aba Networking:

*  Selecione ou crie uma virtual network e sub-rede com delegação para Managed Instance;
*  Se habilitar o endpoint público, configure "Allow access from".

4. Aba Review + create:
   
*  Verifique todas as configurações e clique em Create;
*  Monitore o progresso via ícone de notificações no portal e acesse detalhes em caso de acompanhamento.

REALIZA LOGIN  	
Nome Caso de Uso	Realiza login 
Ator Principal	Contratante
Resumo	Este caso de uso permite que os usuários realizem o login na plataforma
Pré-Condições	Usuários cadastrados na plataforma
Pós-Condições	
Fluxo Principal
Ações do Ator	Ações do Sistema
Selecionar a opção de Sign In	
	1.	O sistema apresenta uma tela solicitando usuário e senha.
2.	Usuário digita usuário e senha, depois clica em Sign In	
	3.	Direciona para a home page
Fluxo Alternativo 1 
Ações do Ator	Ações do Sistema
1. Selecionar a opção de Sign In	
	2. O sistema apresenta uma tela solicitando usuário e senha.
3.  Usuário digita usuário e senha, depois clica em Sign In	
	4.Informa que senha ou usuário está errado


3.2.	REALIZA CADASTRO – CONTRATDO
Nome Caso de Uso	Realiza cadastro
Ator Principal	Contratante
Resumo	Este caso de uso permite que o Contratante se cadastre na plataforma
Pré-Condições	
Pós-Condições	Cadastrar o(s) Contratante(es)
Fluxo Principal
Ações do Ator	Ações do Sistema
1.	Selecionar a opção de Sign Up	
	2.	O sistema apresenta um formulário com as informações necessárias
	
3.	Preenche o formulário 	
	4.	Administrador apresenta o cadastro
Fluxo Alternativo 1 – CPF Inválido
Ações do Ator	Ações do Sistema
1. Selecionar a opção de Sign Up	
	2. O sistema apresenta os dados para serem cadastrados 
3.  Preenche o formulário 	
	4. Informa CPF inválido
5. Informa novo CPF	
Fluxo Alternativo 2 – Altera dados Cadastrais
Ações do Ator	Ações do Sistema
1. Selecionar a opção de Sign Up	
	2. O sistema apresenta os dados para serem cadastrados 
3.  Altera os dados 	
	4. Salva os novos dados
4.3 REALIZA CADASTRO – CONTRANTE
Nome Caso de Uso	Realiza cadastro
Ator Principal	Contrante
Resumo	Este caso de uso permite que o Contratante se cadastre na plataforma
Pré-Condições	
Pós-Condições	Cadastrar o(s) cliente(s)
Fluxo Principal
Ações do Ator	Ações do Sistema
1.	Selecionar a opção de Sign Up	
	2.	O sistema apresenta um formulário com as informações necessárias
	
3.	Preenche o formulário 	
	4.	Administrador apresenta o cadastro
Fluxo Alternativo 1 - CPF Inválido
Ações do Ator	Ações do Sistema
1. Selecionar a opção de Sign Up	
	2. O sistema apresenta os dados para serem cadastrados 
3.  Preenche o formulário 	
	4. Informa CPF inválido
5. Informa novo CPF	
Fluxo Alternativo 2 – Altera dados Cadastrais
Ações do Ator	Ações do Sistema
1. Selecionar a opção de Sign Up	
	2. O sistema apresenta os dados para serem cadastrados 
3.  Altera os dados 	
	4. Salva os novos dados


4.4 SOLICITA ORÇAMENTO 

Nome Caso de Uso	Solicita orçamento
Ator Principal	Contratante/Contratante/Administrador
Resumo	O contratante solicita o serviço necessitado
Pré-Condições	O Cliente precisa estar cadastrado, haver serviços disponíveis
Pós-Condições	Aprovação de orçamento
Fluxo Principal
Ações dos Atores	Ações do Sistema
1.	Contratante visualiza serviços disponíveis e escolhe o que o atende	
	2.	Encaminha solicitação para três profissionais cadastrados considerando as regras de negócio
	3.	Gera ranking de contratados 
4.	Contratante aprova o orçamento	
5.	Contratante assina o contrato	
6.	Contratante realiza o pagamento de 20% do valor	
7.	Contratante realiza atendimento presencial conforme agendamento	
8.	Ao fim do serviço, o Contratante gera o relatório do atendimento	
	9.	Disponibiliza relatório para ambas as partes
10.	Contratante concorda com a finalização.	
	11.	Gera informações para pagamento
12.	Realiza pagamento	
13.	Contratante e Contratante respondem pesquisa de satisfação	
Fluxo Alternativo 1 – Questionamento Contratante
Ações do Ator	Ações do Sistema
1. Contratante questiona o Contratante sobre detalhes do serviço	
	2. Notifica o Contratante sobre solicitação e informa prazo de 24hrs para resposta 
3.  Contratante responde o contratante  	
4.  Contratante aprova ou recusa orçamento	
	5. Informa o Contratante
Fluxo Alternativo 2 – Discordância relatório
Ações do Ator	Ações do Sistema
1. Contratante discorda com a finalização do serviço e envia justificativa	
	3. Gera ticket de discordância
	2. Notifica o Contratante sobre solicitação 
	3. Direciona discordância para o administrador
4. Administrador intermedia a discordância com ambas as partes.	
5. Administrador encerra o ticket após tratativa 	
	6. Muda estado do ticket


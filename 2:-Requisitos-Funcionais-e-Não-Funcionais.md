## Conceito<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Os requisitos levantados seguem o modelo FURPS que é um acrônimo que representa um modelo para classificação de atributos de qualidade de software, conhecidos como requisitos funcionais e não-funcionais.<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Esses requisitos são divididos em 5 grupos, sendo Funcionalidade, Usabilidade, Confiabilidade, Desempenho e Suportabilidade.<br/> 
<br/> 

## Requisitos Funcionais dos Aplicativos<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Foi realizado o levantamento com o cliente, que é a parte interessada, sobre as funcionalidades necessárias para os aplicativos.<br/>
<br/>

> ### Permissões para o App
> **Identificador:**	Permissões para o aplicativo<br/>
> **Descrição:**	No primeiro acesso deve-se solicitar autorização para acessar o Bluetooth, Fazer chamadas telefônicas e Enviar mensagens, sendo que o primeiro é obrigatório, e, não autorizando, o aplicativo não abre, já os demais apenas irá informar que ninguém será comunicado em caso de emergência.<br/>
> **Interesses relacionados:**	RF - Emparelhar<br/>
<br/>

> ### Identificação
> **Identificador:**	Identificação do paciente<br/>
> **Descrição:**	No primeiro acesso deve-se solicitar autorização para acessar o Bluetooth, a Localização (GPS), Fazer chamadas telefônicas, Enviar mensagens e Exibir Notificações, sendo que o primeiro é obrigatório, e, não autorizando, o aplicativo não abre, já o segundo irá avisar que não será possível ligar para emergência e nem informar a localização ao contatos, e os demais apenas irão informar que ninguém será comunicado em caso de emergência e nem serão exibidas as notificações.<br/>
> **Interesses relacionados:**	RF - Atribuir Dispositivos<br/>
<br/>

> ### Emparelhar
> **Identificador:**	Emparelhar dispositivos<br/>
> **Descrição:**	Após finalizar a identificação, o aplicativo deve emparelhar com os dispositivos antes de continuar.<br/>
> **Interesses relacionados:**	RF – Permissões do App<br/>
<br/>
			
> ### Primeiros Contatos
> **Identificador:**	Cadastrar primeiros contatos e emergência<br/>
> **Descrição:**	Após emparelhar com os dispositivos, o aplicativo deve abrir a tela de Contatos para que estes sejam cadastrados.<br/>
> **Interesses relacionados:**	RF - Contatos<br/>
<br/>
	
> ### Monitoramento
> **Identificador:**	Monitoramento<br/>
> **Descrição:**	Exibir as informações e os valores registrados pelos dispositivos de monitoramento, indicando qual o estado de saúde, sendo Estável, Alterado, ou Crítico e também exibir histórico de monitoramento conforme filtro configurado pelo usuário.<br/>
> **Interesses relacionados:**	RF - Permissões para o App<br/>
<br/>

> ### Contatos
> **Identificador:**	Cadastrar contatos e emergência<br/>
> **Descrição:**	Cadastrar os números da Emergência e dos Contatos que serão avisados em caso de saúde Crítica e perda de conexão, sendo o máximo de 2 contatos.<br/>
Para o número de Emergência já deve estar sugerido o 192, porém com possibilidade de alteração.<br/>
> **Interesses relacionados:**	RF - Primeiros Contatos<br/>
<br/>
			
> ### Alertas de Saúde
> **Identificador:**	Alertar sobre anormalidade de saúde<br/>
> **Descrição:**	Deve aparecer uma notificação em destaque caso os valores estejam na faixa Alterado ou Crítico.<br/>
> **Interesses relacionados:**	RF - Comunicar Emergência<br/>
<br/>

> ### Alertas de Conexão
> **Identificador:**	Alertar a perda de conexão<br/>
> **Descrição:**	Deve aparecer uma notificação em destaque caso perca a conexão com algum dispositivo.<br/>
> **Interesses relacionados:**	RF - Comunicar problema de Monitoramento<br/>
<br/>

> ### Comunicar Emergência
> **Identificador:**	Comunicar Emergência<br/>
> **Descrição:**	Deve aparecer uma notificação em destaque quando o estado de saúde estiver Crítico e este permanecendo sem intervenção do usuário por mais de 1 minuto, deve-se primeiro enviar mensagens SMS para os Contatos cadastrados e para a Clínica, além de enviar notificação para o Sistema da Clínica e ligar para a Emergência. E após finalizar a ligação com a Emergência, deve ligar para os Contatos cadastrados por ordem de cadastro.<br/>
As ligações deverão ser por voz e para a Emergência as respostas devem seguir o treinamento sugerido pelo Ministério da Saúde* para os atendentes (
*https://g1.globo.com/pr/parana/noticia/2019/01/07/entenda-como-deve-ser-o-atendimento-por-telefone-em-casos-de-urgencia-e-emergencia.ghtml).<br/>
> **Interesses relacionados:**	RF - Alertas de Saúde e RF - Receber Emergência<br/>
<br/>

> ### Comunicar problema de Monitoramento
> **Identificador:**	Comunicar problema de conexão com os dispositivos<br/>
> **Descrição:**	Deve aparecer uma notificação em destaque caso perca a conexão com algum dispositivo e não tendo reação do usuário em 1 minuto, deve-se primeiro enviar mensagens SMS para os Contatos cadastrados e depois ligar para eles, respeitando a ordem de cadastro.<br/>
As ligações deverão ser por voz.<br/>
> **Interesses relacionados:**	RF - Alertas de Conexão<br/>
<br/>

> ### Agendamentos
> **Identificador:**	Agendamentos com a Clínica.<br/>
> **Descrição:**	Nesta tela deve ter as opções de Agendar, Alterar e Remover agendamentos de Consultas, Exames e Cirurgias, sendo que cada solicitação deve enviar uma notificação para o Sistema da Clínica e informar o usuário que deve aguardar retorno de confirmação.<br/>
> **Interesses relacionados:**	RF – Lembretes e RF - Confirmar Agendamentos<br/>
<br/>

> ### Lembretes
> **Identificador:**	Alertas para medicamentos e agendamentos<br/>
> **Descrição:**	Nesta tela deve ter as opções de lembretes para o uso de medicamentos e agendamentos do usuário direto com a Clínica ou outras locais como consultórios ou exames externos por exemplo.<br/>
O usuário deve poder configurar som de alarme e 2 avisos com antecedência para cada lembrete.<br/>
Os agendamentos realizados pelo aplicativo, já devem constar nos lembretes automaticamente.<br/>
> **Interesses relacionados:**	RF – Agendamentos<br/>
<br/>

## Requisitos Funcionais do Sistema da Clínica<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Foi realizado o levantamento com o cliente sobre as funcionalidades necessárias para o Sistema da Clínica.<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Esses requisitos são apenas para análise da integração entre os sistemas, uma vez que as personalizações são de responsabilidade do seu desenvolvedor.<br/>
<br/>

> ### Cadastro de Dispositivos
> **Identificador:**	Cadastrar Dispositivos de monitoramento<br/>
> **Descrição:**	Cadastrar todos os dispositivos de monitoramento para que esses possam ser atribuídos aos pacientes.<br/>
Os cadastros devem conter, além da marca e do modelo, o código único de cada dispositivo (IMEI) e o Mac Address do Bluetooth, salvando esses dados no Banco de dados cloud.<br/>
> **Interesses relacionados:**	RF - Atribuir Dispositivos<br/>
<br/>

> ### Atribuir Dispositivos
> **Identificador:**	Atribuir Dispositivos aos pacientes<br/>
> **Descrição:**	Atribuir os dispositivos cadastrados aos pacientes e gerar o código de acesso para o aplicativo<br/>
> **Interesses relacionados:**	RF - Cadastro de Dispositivos e RF - Identificação<br/>
<br/>

> ### Enviar dados para cloud
> **Identificador:**	Enviar dados para o Banco de Dados cloud<br/>
> **Descrição:**	Ao atribuir os dispositivos para um paciente, os dados básicos do paciente devem ser enviados para o Banco de dados Cloud, incluindo o código de acesso gerado e os dispositivos atribuídos a ele.<br/>
> **Interesses relacionados:**	RF - Atribuir Dispositivos<br/>
<br/>

> ### Receber Emergência
> **Identificador:**	Receber Alertas de emergência<br/>
> **Descrição:**	Quando o aplicativo enviar um alerta de Emergência, deve exibir um pop-up informando a ocorrência com os dados do paciente.<br/>
> **Interesses relacionados:**	RF - Comunicar Emergência<br/>
<br/>

> ### Confirmar Agendamentos
> **Identificador:**	Confirmar Agendamentos<br/>
> **Descrição:**	Quando o aplicativo enviar um evento de agendamento, o sistema deve alertar sobre a solicitação e deixar pendente na tela de agendamentos.<br/>
> **Interesses relacionados:**	RF - Agendamentos<br/>
<br/>

> ### Relatório de Monitoramentos
> **Identificador:**	Ler dados de Monitoramento dos Pacientes<br/>
> **Descrição:**	Os profissionais da saúde devem ter acesso aos dados de monitoramentos dos Pacientes.<br/>
> **Interesses relacionados:**	RF - Monitoramento<br/>
<br/>

## Requisitos Não Funcionais<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Foi realizado junto ao cliente o levantamento sobre os requisitos não funcionais necessários para o projeto<br/>
<br/>

> ### Identificador:	Usuários simultâneos
> **Atributos:**	Desempenho<br/>
> **Descrição:**	Os dados de monitoramento de todos os pacientes monitorados devem ser enviados para o Banco de dados cloud, a cada 1 minuto ou a cada alteração do estado de saúde, sendo que quando ocorrer problema no envio, esses dados devem ser acumulados e adicionados no próximo envio.<br/>
>  **Interesses relacionados:**	Nenhum<br/>
> **Partes interessadas:**
> * Cliente<br/>
> * Testadores (QA (Quality assurance))<br/>
<br/>

> ### Identificador:	Plataformas Mobile
> **Atributos:**	Compatibilidade<br/>
> **Descrição:**	Devem ser desenvolvidos Apps para os sistemas Android e iOS<br/>
> **Interesses relacionados:**	Nenhum<br/>
> **Partes interessadas:**
> * Cliente
> * Testadores (QA)<br/>
<br/>

> ### Identificador:	Desenvolvimento
> **Atributos:**	Manutenibilidade<br/>
> **Descrição:**	O sistema deve ser desenvolvido em linguagens de programação consolidadas e de amplo uso, além de seguir as boas práticas como SOLID e o uso correto de Padrões arquiteturais, para que seja de fácil manutenção.<br/>
> **Interesses relacionados:**	Nenhum<br/>
> **Partes interessadas:**
> * Cliente
> * Desenvolvedores<br/>
<br/>

> ### Identificador:	Comunicar Emergência
> **Atributos:**	Disponibilidade<br/>
> **Descrição:**	Deve ter uma disponibilidade de 99,999% (5,26 minutos por ano de indisponibilidade) para ter uma indisponibilidade anual baixíssima.<br/>
> **Interesses relacionados:**	Nenhum<br/>
> **Partes interessadas:**
> * Cliente
> * Arquiteto
> * Testadores (QA)<br/>
<br/>

> ### Identificador:	Entrega de Dados
> **Atributos:**	Confiabilidade<br/>
> **Descrição:**	Deve garantir a entrega dos eventos de avisos de Emergência por tratar-se de um item crítico.<br/>
> **Interesses relacionados:**	Nenhum<br/>
> **Partes interessadas:**
> * Cliente
> * Arquiteto
> * Testadores (QA)<br/>
<br/>

> ### Identificador:	Interface simplificada e acessibilidade
> **Atributos:**	Usabilidade<br/>
> **Descrição:**	Por se tratar de um aplicativo de saúde, o seu uso deve ser facilitado, considerando também o uso por pessoas portadoras de deficiência (Acessibilidade).<br/>
> **Interesses relacionados:**	Nenhum <br/>
> **Partes interessadas:**
> * Cliente
> * Testadores (QA)
> * Usuários<br/>
<br/>

> ### Identificador:	LGPD
> **Atributos:**	Segurança<br/>
> **Descrição:**	Deve-se evitar a gravação e a transação de dados sensíveis, porém caso seja necessário, utilizar criptografia para não expor esses dados.<br/>
> **Interesses relacionados:**	Nenhum<br/>
> **Partes interessadas:**
> * Cliente
> * Arquiteto<br/>
<br/>

## Conclusão
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Conforme o levantamento realizado com o cliente, os **Requisitos Funcionais** elencados foram:
### Aplicativos
* Permissões para o aplicativo
* Identificação do paciente
* Emparelhar dispositivos
* Cadastrar primeiros contatos e emergência
* Monitoramento
* Cadastrar contatos e emergência
* Alertar sobre anormalidade de saúde
* Alertar a perda de conexão
* Comunicar Emergência
* Comunicar problema de conexão com os dispositivos
* Agendamentos com a Clínica.
* Alertas para medicamentos e agendamentos<br/>
### Sistema da clínica
* Cadastrar Dispositivos de monitoramento<br/>
* Atribuir Dispositivos aos pacientes<br/>
* Enviar dados para o Banco de Dados cloud<br/>
* Receber Alertas de emergência<br/>
* Confirmar Agendamentos<br/>
* Ler dados de Monitoramento dos Pacientes<br/>
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; E os **Requisitos Não Funcionais** levantados apresentaram a necessidade de atenção para os seguintes atributos:
* Desempenho
* Compatibilidade
* Manutenibilidade
* Disponibilidade
* Confiabilidade
* Usabilidade
* Segurança
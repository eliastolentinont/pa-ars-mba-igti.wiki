## Conceito
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; O Registro de Decisão de Arquitetura (ADR), é um modelo onde tudo que foi apresentado, conversado e decidido fica compilado nos seguintes tópicos:<br/>
* **Título:** Nome para o este registro<br/>
* **Status:** Qual é o status, como proposto, aceito, rejeitado, preterido, substituído etc.?<br/>
* **Contexto:** Qual é o problema que estamos vendo que está motivando essa decisão ou mudança?<br/>
* **Decisões:** Qual é a mudança que estamos propondo e/ou fazendo?<br/>
* **Consequências:** O que se torna mais fácil ou mais difícil de fazer por causa dessa mudança?<br/>
<br/>

> ### Permissões para o App
> **Identificador:**	Permissões para o aplicativo<br/>
> **Descrição:**	No primeiro acesso deve-se solicitar autorização para acessar o Bluetooth, Fazer chamadas telefônicas e Enviar mensagens, sendo que o primeiro é obrigatório, e, não autorizando, o aplicativo não abre, já os demais apenas irá informar que ninguém será comunicado em caso de emergência.<br/>
> **Interesses relacionados:**	RF - Emparelhar<br/>
<br/>

> ### Permissões para o aplicativo
> **Status**<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Aceito<br/>
> **Contexto**<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; É necessário solicitar autorização para acessar o Bluetooth, a Localização (GPS), Fazer chamadas telefônicas, Enviar mensagens e Exibir Notificações, para que seja possível usar o aplicativo e também usufruir de todas as suas funcionalidades.<br/>
> **Decisões**<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Será verificado se as permissões descritas foram concedidas ao iniciar o aplicativo, pois em caso contrário serão tomadas as seguintes medidas:<br/>
> * Caso o acesso ao Bluetooth seja negado, o usuário será avisado de que não poderá prosseguir se não autorizar e o aplicativo será encerrado;<br/>
> * Já se o acesso a Localização (GPS) for negado, o usuário será avisado de que não será possível ligar para emergência e nem informar sua localização aos contatos;<br/>
> * E caso o acesso a Fazer chamadas telefônica, Enviar mensagens ou Exibir Notificações sejam negados, o usuário será avisado que ninguém será comunicado em caso de emergência e nem haverá notificação.<br/><br/>
> **Consequências**<br/>
É necessário ter um conhecimento avançado de permissões dos sistemas Android e iOS para garantir a verificação correta das permissões.<br/>
<br/>

> ### Identificação do paciente
Status
Aceito
Contexto
No primeiro acesso, após ter concedido ao menos a permissão ao Bluetooth o usuário deverá informar um código fornecido pela Clínica e sua data de nascimento, para que sejam sincronizados os dispositivos                   pré-cadastrados que irá utilizar.
Decisões
O Sistema da Clínica precisa gerar um Código Único (Hash) para o paciente a ser monitorado e este ao ser digitado, juntamente com a Data de Nascimento e aceito os Termos de Uso, o aplicativo deverá consultar a Base de Dados para verificar as informações e autorizar sua utilização, sincronizando seus respectivos dispositivos.
Consequências
Sem a efetivação completa dos cadastros tanto do Paciente quanto dos Dispositivos no Sistema da Clínica, para ser enviado ao Saúde Online, não será possível realizar o devido acesso ao Aplicativo e nem aos respectivos Dispositivos de monitoramento.

> ### Emparelhar dispositivos
Status
Aceito
Contexto
O aplicativo deve emparelhar com os dispositivos antes de continuar.
Decisões
Deve-se ter acesso a documentação de todos os modelos de dispositivos utilizados para garantir a compatibilidade de conexão.
Consequências
Sem acesso as estas documentações, poderá haver falhas na comunicação com os dispositivos via Bluetooth.


> ### Monitoramento
Status
Aceito
Contexto
O aplicativo deve ler e apresentar os dados dos dispositivos conectados.
Decisões
Deve-se ter acesso a documentação de todos os modelos de dispositivos utilizados para desenvolver o DTO dos dados.
Consequências
Sem o acesso a estas documentações, poderá haver falha na interpretação dos dados recebidos via Bluetooth.

> ### Cadastrar Contatos e Emergência
Status
Aceito
Contexto
O usuário deve cadastrar os números da Emergência e dos Contatos que serão avisados em caso de saúde Crítica e perda de conexão, sendo o máximo de 2 contatos e para o número de Emergência já deve estar sugerido o 192, porém com possibilidade de alteração.
Decisões
No primeiro acesso deve-se pedir os dados dos Contatos e também deve-se ter uma opção para alterar estes dados posteriormente.
Em caso de recusa de cadastro no primeiro acesso, deve-se exibir o aviso de que ninguém será avisado em caso de Emergência.
Consequências
Sem o cadastro dos Contatos não será possível uma comunicação em caso de Emergência.
Os números dos Contatos devem estar cadastrados corretamente no padrão para que não tenha problema na ligação automática, sendo necessário a utilização de máscara e a validação desses números.

> ### Alertar sobre Anormalidade de Saúde e Perda de Conexão
Status
Aceito
Contexto
O aplicativo deve exibir Alertas em caso de Anormalidade de Saúde do Paciente ou Perda de Conexão com pelo menos um dispositivo.
Decisões
Deve-se usar alerta visual e sonoro de maneira que incomode o usuário para que este tenha ciência do problema ocorrido.
Consequências
É necessário ter um conhecimento avançado de notificações e alarmes dos sistemas Android e iOS para garantir a comunicação correta e eficiente dos avisos.

> ### Comunicar Emergência e problema de Conexão com os Dispositivos
Status
Aceito
Contexto
Após 1 minuto de alerta de Anormalidade de Saúde ou Perda de Conexão, sem a intervenção do usuário, o sistema deve, no primeiro caso, comunicar a Emergência, os Contatos cadastrados e a Clínica, através do envio de SMSs, Evento e Ligações telefônicas, e, no segundo caso, comunicar os Contatos cadastrados através de SMSs e Ligações telefônicas.
Decisões
Primeiro devem ser enviados os SMSs para os Contatos, depois o Evento para a Clínica e por último deve realizar as ligações telefônicas para a Emergência e Contatos, que deverão ser por voz, sendo que para a Emergência a fala deve seguir as respostas do treinamento sugerido pelo Ministério da Saúde* para os atendentes de emergência (https://g1.globo.com/pr/parana/noticia/2019/01/07/entenda-como-deve-ser-o-atendimento-por-telefone-em-casos-de-urgencia-e-emergencia.ghtml) e para os Contatos informar o Nome do Paciente, o Estado de Saúde e sua Localização.

Consequências
É necessário ter um conhecimento avançado em APIs cognitivas para mobile, realização de Chamadas Telefônicas e envio de SMSs para evitar falhas de comunicação.

> ### Agendamentos com a Clínica
Status
Aceito
Contexto
O aplicativo deve ter as opções de Agendamento, Alteração e Cancelamento de Consultas, Exames e Cirurgias, informando o Paciente de que deve aguardar confirmação após cada solicitação para evitar transtornos.
Em caso de Cancelamento por parte da Clínica, o Sistema deve informar a API de integração para que o Paciente seja avisado.
Após a Confirmação ou Cancelamento, o Aplicativo deve criar um lembrete para o paciente na opção Lembretes.
Decisões
Após cada solicitação do usuário, o sistema deve tanto incluir ou alterar na Base de Dados, quanto enviar Evento para a Clínica.
O Sistema da Clínica deve exibir Alerta de Solicitação de Agendamento e Incluir na sua Agenda com o status de Pendente de Confirmação.
O Aplicativo deve realizar a busca de confirmação na base de dados a cada 2 minutos para informar o usuário sobre o seu status.
O Sistema da Clínica deve devolver a Confirmação ou informar um Cancelamento através da API de integração.
Consequências
A implementação incorreta poderá ocasionar transtornos e descontentamentos dos Pacientes.



> ### Alertas para medicamentos e agendamentos
Status
Aceito
Contexto
O aplicativo deve ter a opção de criar Lembretes para utilização de Medicamentos e Agendamentos, com a Clínica ou em outro local.
O usuário deve poder configurar som de alarme e 2 avisos com antecedências distintas para cada lembrete.
Decisões
Após cada Inclusão ou Alteração nos Alertas, o sistema deve incluir ou alterar na Base de Dados esta informação e verificar se a Exibição de Notificação está permitida, para informar ao usuário em caso negativo de que não será exibido o Alerta.
Consequências
Caso o usuário não receba as notificações corretamente, o mesmo pode sofrer por falta de Medicação ou perder os seus Agendamentos.

> ### Cadastros de Pacientes e demais dados para monitoramento
Status
Aceito
Contexto
Deve-se cadastrar ou atualizar, no Sistema da Clínica, os dados descritos no Diagrama de Entidades-Relacionamento do Sistema da Clínica e enviar para o Sistema de monitoramento através da API de Integração, a fim de que este esteja disponível para utilização pelo usuário do Aplicativo.
Decisões
Após a inclusão ou alteração dos dados necessários para o Monitoramento dos Pacientes, chamar a API de Integração para que a Base de Dados esteja atualizada para de garantir um Monitoramento correto.
O campo cod_monitoramento é um Hash dos dados cadastrados.
Consequências
Caso os dados não estejam atualizados, o Monitoramento pode não ocorrer, falhar ou resultar em valores errados sobre a Saúde dos Pacientes.

> ### Usuários simultâneos
Status
Aceito
Contexto
Deve-se considerar uma quantidade expressiva de envio de dados simultâneos para o sistema.
Decisões
Analisar na decisão de provedor e serviço Cloud a elasticidade adequada para suportar o recebimento de informações.
Consequências
Uma decisão inadequada pode ocasionar lentidão, paralisação ou perda de dados no tráfego das informações.

> ### Plataformas Mobile e Desenvolvimento
Status
Aceito
Contexto
Deve-se considerar o desenvolvimento para sistemas Android e iOs, além de IDE e Padrões bem definidos para garantir compatibilidade e manutenibilidade do sistema.
Decisões
Será utilizado o Xamarin no Visual Studio para o desenvolvimento dos aplicativos, boas práticas com o princípio SOLID, Clean Code e uso correto de Padrões arquiteturais.
Consequências
É necessário conhecimento em Visual Studio, Xamarin, SOLID, Clean Code e Padrões arquiteturais para desenvolver os aplicativos.


> ### Disponibilidade e Confiabilidade
Status
Aceito
Contexto
Por se tratar de um serviço essencial, deve-se considerar uma alta disponibilidade do sistema e garantia na entrega dos Eventos de avisos de Emergência.
Decisões
Será considerado uma disponibilidade de 99,999% (5,26 minutos por ano de indisponibilidade) na contratação dos serviços do provedor Cloud para se ter uma indisponibilidade anual baixíssima.
Consequências
Disponibilidade baixa pode causar atraso no processamento das informações e nas comunicações, prejudicando assim os avisos de emergências e consequentemente podendo levar a complicações do estado de saúde dos Pacientes.

> ### Interface Simplificada e Acessibilidade
Status
Aceito
Contexto
Por se tratar de um aplicativo de saúde, a interface do Aplicativo deve ser de fácil usabilidade, inclusive para pessoas portadoras de deficiência (Acessibilidade).
Decisões
Será considerado no desenvolvimento a aplicação dos conceitos de UI (User Interface) e UX (User Experience) para que o Aplicativo seja de fácil usabilidade e acessível a pessoas com deficiência.
Consequências
Necessário profissionais com conhecimento em UX e UI para o desenvolvimento dos Aplicativos.


> ### Segurança das Informações (LGPD) Proteção de Dados Pessoais e Sensíveis
Status
Aceito
Contexto
	É necessário criptografar dados Pessoais e Sensíveis tanto no Tráfego das informações, quanto no Banco de Dados e nos Smartphones dos Usuários, a fim de garantir a Segurança das informações.
Decisões
Os dados entre os Aplicativos e o Sistema deverão trafegar por Protocolo HTTPS com certificado TLS para garantir a segurança.
Os dados entre os Sistemas deverão trafegar por meio de VPNs para garantir a segurança.
Os Campos das seguintes Entidades que deverão ser criptografados no Banco de Dados são:
•	Paciente: nome.
•	Contatos: contato1_nome, contato1_numero, contato1_email, contato2_nome, contato2_numero e contato2_email.
Esses campos também deverão estar criptografados nos Smartphones dos usuários.
Para criptografia serão utilizadas as seguintes bibliotecas:
•	Banco de dados: SQLiteCrypt
•	Android: Security
•	iOS: CryptoKit
Consequências
É necessário ter conhecimento em segurança da informação para uma configuração e implantação correta, evitando o vazamento de informações.


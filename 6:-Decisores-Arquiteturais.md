## Conceito
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; O Registro de Decisão de Arquitetura (ADR), é um modelo onde tudo que foi apresentado, conversado e decidido fica compilado nos seguintes tópicos:<br/>
* **Título:** Nome para o este registro<br/>
* **Status:** Qual é o status, como proposto, aceito, rejeitado, preterido, substituído etc.?<br/>
* **Contexto:** Qual é o problema que estamos vendo que está motivando essa decisão ou mudança?<br/>
* **Decisões:** Qual é a mudança que estamos propondo e/ou fazendo?<br/>
* **Consequências:** O que se torna mais fácil ou mais difícil de fazer por causa dessa mudança?<br/>
<br/>

## Decisores Arquiteturais
> ### Permissões para o aplicativo
> **Status**<br/>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Aceito<br/>
> **Contexto**<br/>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; É necessário solicitar autorização para acessar o Bluetooth, a Localização (GPS), Fazer chamadas telefônicas, Enviar mensagens e Exibir Notificações, para que seja possível usar o aplicativo e também usufruir de todas as suas funcionalidades.<br/>
> **Decisões**<br/>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Será verificado se as permissões descritas foram concedidas ao iniciar o aplicativo, pois em caso contrário serão tomadas as seguintes medidas:
> * Caso o acesso ao Bluetooth seja negado, o usuário será avisado de que não poderá prosseguir se não autorizar e o aplicativo será encerrado;<br/>
> * Já se o acesso a Localização (GPS) for negado, o usuário será avisado de que não será possível ligar para emergência e nem informar sua localização aos contatos;<br/>
> * E caso o acesso a Fazer chamadas telefônica, Enviar mensagens ou Exibir Notificações sejam negados, o usuário será avisado que ninguém será comunicado em caso de emergência e nem haverá notificação.<br/>
>
> **Consequências**<br/>
É necessário ter um conhecimento avançado de permissões dos sistemas Android e iOS para garantir a verificação correta das permissões.<br/>
<br/>

> ### Identificação do paciente
> **Status**<br/>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Aceito<br/>
> **Contexto**<br/>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; No primeiro acesso, após ter concedido ao menos a permissão ao Bluetooth o usuário deverá informar um código fornecido pela Clínica e sua data de nascimento, para que sejam sincronizados os dispositivos pré-cadastrados que irá utilizar.<br/>
> **Decisões**<br/>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; O Sistema da Clínica precisa gerar um Código Único (Hash) para o paciente a ser monitorado e este ao ser digitado, juntamente com a Data de Nascimento e aceito os Termos de Uso, o aplicativo deverá consultar a Base de Dados para verificar as informações e autorizar sua utilização, sincronizando seus respectivos dispositivos.<br/>
> **Consequências**<br/>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Sem a efetivação completa dos cadastros tanto do Paciente quanto dos Dispositivos no Sistema da Clínica, para ser enviado ao Saúde Online, não será possível realizar o devido acesso ao Aplicativo e nem aos respectivos Dispositivos de monitoramento.<br/>
<br/>

> ### Emparelhar dispositivos
> **Status**<br/>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Aceito<br/>
> **Contexto**<br/>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; O aplicativo deve emparelhar com os dispositivos antes de continuar.<br/>
> **Decisões**<br/>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Deve-se ter acesso a documentação de todos os modelos de dispositivos utilizados para garantir a compatibilidade de conexão.<br/>
> **Consequências**<br/>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Sem acesso as estas documentações, poderá haver falhas na comunicação com os dispositivos via Bluetooth.<br/>
<br/>

> ### Monitoramento
> **Status**<br/>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Aceito<br/>
> **Contexto**<br/>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; O aplicativo deve ler e apresentar os dados dos dispositivos conectados.<br/>
> **Decisões**<br/>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Deve-se ter acesso a documentação de todos os modelos de dispositivos utilizados para desenvolver o DTO dos dados.<br/>
> **Consequências**<br/>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Sem o acesso a estas documentações, poderá haver falha na interpretação dos dados recebidos via Bluetooth.<br/>
<br/>

> ### Cadastrar Contatos e Emergência
> **Status**<br/>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Aceito<br/>
> **Contexto**<br/>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; O usuário deve cadastrar os números da Emergência e dos Contatos que serão avisados em caso de saúde Crítica e perda de conexão, sendo o máximo de 2 contatos e para o número de Emergência já deve estar sugerido o 192, porém com possibilidade de alteração.<br/>
> **Decisões**<br/>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; No primeiro acesso deve-se pedir os dados dos Contatos e também deve-se ter uma opção para alterar estes dados posteriormente.<br/>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Em caso de recusa de cadastro no primeiro acesso, deve-se exibir o aviso de que ninguém será avisado em caso de Emergência.<br/>
> **Consequências**<br/>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Sem o cadastro dos Contatos não será possível uma comunicação em caso de Emergência.<br/>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Os números dos Contatos devem estar cadastrados corretamente no padrão para que não tenha problema na ligação automática, sendo necessário a utilização de máscara e a validação desses números.<br/>
<br/>

> ### Alertar sobre Anormalidade de Saúde e Perda de Conexão
> **Status**<br/>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Aceito<br/>
> **Contexto**<br/>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; O aplicativo deve exibir Alertas em caso de Anormalidade de Saúde do Paciente ou Perda de Conexão com pelo menos um dispositivo.<br/>
> **Decisões**<br/>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Deve-se usar alerta visual e sonoro de maneira que incomode o usuário para que este tenha ciência do problema ocorrido.<br/>
> **Consequências**<br/>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; É necessário ter um conhecimento avançado de notificações e alarmes dos sistemas Android e iOS para garantir a comunicação correta e eficiente dos avisos.<br/>
<br/>

> ### Comunicar Emergência e problema de Conexão com os Dispositivos
> **Status**<br/>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Aceito<br/>
> **Contexto**<br/>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Após 1 minuto de alerta de Anormalidade de Saúde ou Perda de Conexão, sem a intervenção do usuário, o sistema deve, no primeiro caso, comunicar a Emergência, os Contatos cadastrados e a Clínica, através do envio de SMSs, Evento e Ligações telefônicas, e, no segundo caso, comunicar os Contatos cadastrados através de SMSs e Ligações telefônicas.<br/>
> **Decisões**<br/>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Primeiro devem ser enviados os SMSs para os Contatos, depois o Evento para a Clínica e por último deve realizar as ligações telefônicas para a Emergência e Contatos, que deverão ser por voz, sendo que para a Emergência a fala deve seguir as respostas do treinamento sugerido pelo Ministério da Saúde* para os atendentes de emergência (https://g1.globo.com/pr/parana/noticia/2019/01/07/entenda-como-deve-ser-o-atendimento-por-telefone-em-casos-de-urgencia-e-emergencia.ghtml) e para os Contatos informar o Nome do Paciente, o Estado de Saúde e sua Localização.<br/>
> **Consequências**<br/>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; É necessário ter um conhecimento avançado em APIs cognitivas para mobile, realização de Chamadas Telefônicas e envio de SMSs para evitar falhas de comunicação.<br/>
<br/>

> ### Agendamentos com a Clínica
> **Status**<br/>
Aceito<br/>
> **Contexto**<br/>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; O aplicativo deve ter as opções de Agendamento, Alteração e Cancelamento de Consultas, Exames e Cirurgias, informando o Paciente de que deve aguardar confirmação após cada solicitação para evitar transtornos.<br/>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Em caso de Cancelamento por parte da Clínica, o Sistema deve informar a API de integração para que o Paciente seja avisado.<br/>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Após a Confirmação ou Cancelamento, o Aplicativo deve criar um lembrete para o paciente na opção Lembretes.<br/>
> **Decisões**<br/>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Após cada solicitação do usuário, o sistema deve tanto incluir ou alterar na Base de Dados, quanto enviar Evento para a Clínica.<br/>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; O Sistema da Clínica deve exibir Alerta de Solicitação de Agendamento e Incluir na sua Agenda com o status de Pendente de Confirmação.<br/>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; O Aplicativo deve realizar a busca de confirmação na base de dados a cada 2 minutos para informar o usuário sobre o seu status.<br/>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; O Sistema da Clínica deve devolver a Confirmação ou informar um Cancelamento através da API de integração.<br/>
> **Consequências**<br/>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; A implementação incorreta poderá ocasionar transtornos e descontentamentos dos Pacientes.<br/>
<br/>

> ### Alertas para medicamentos e agendamentos
> **Status**<br/>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Aceito<br/>
> **Contexto**<br/>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; O aplicativo deve ter a opção de criar Lembretes para utilização de Medicamentos e Agendamentos, com a Clínica ou em outro local.<br/>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; O usuário deve poder configurar som de alarme e 2 avisos com antecedências distintas para cada lembrete.<br/>
> **Decisões**<br/>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Após cada Inclusão ou Alteração nos Alertas, o sistema deve incluir ou alterar na Base de Dados esta informação e verificar se a Exibição de Notificação está permitida, para informar ao usuário em caso negativo de que não será exibido o Alerta.<br/>
> **Consequências**<br/>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Caso o usuário não receba as notificações corretamente, o mesmo pode sofrer por falta de Medicação ou perder os seus Agendamentos.<br/>
<br/>

> ### Cadastros de Pacientes e demais dados para monitoramento
> **Status**<br/>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Aceito<br/>
> **Contexto**<br/>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Deve-se cadastrar ou atualizar, no Sistema da Clínica, os dados descritos no Diagrama de Entidades-Relacionamento do Sistema da Clínica e enviar para o Sistema de monitoramento através da API de Integração, a fim de que este esteja disponível para utilização pelo usuário do Aplicativo.<br/>
> **Decisões**<br/>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Após a inclusão ou alteração dos dados necessários para o Monitoramento dos Pacientes, chamar a API de Integração para que a Base de Dados esteja atualizada para de garantir um Monitoramento correto.<br/>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; O campo cod_monitoramento é um Hash dos dados cadastrados.<br/>
> **Consequências**<br/>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Caso os dados não estejam atualizados, o Monitoramento pode não ocorrer, falhar ou resultar em valores errados sobre a Saúde dos Pacientes.<br/>
<br/>

> ### Usuários simultâneos
> **Status**<br/>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Aceito<br/>
> **Contexto**<br/>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Deve-se considerar uma quantidade expressiva de envio de dados simultâneos para o sistema.<br/>
> **Decisões**<br/>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Analisar na decisão de provedor e serviço Cloud a elasticidade adequada para suportar o recebimento de informações.<br/>
> **Consequências**<br/>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Uma decisão inadequada pode ocasionar lentidão, paralisação ou perda de dados no tráfego das informações.<br/>
<br/>

> ### Plataformas Mobile e Desenvolvimento
> **Status**<br/>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Aceito<br/>
> **Contexto**<br/>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Deve-se considerar o desenvolvimento para sistemas Android e iOs, além de IDE e Padrões bem definidos para garantir compatibilidade e manutenibilidade do sistema.<br/>
> **Decisões**<br/>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Será utilizado o Xamarin no Visual Studio para o desenvolvimento dos aplicativos, boas práticas com o princípio SOLID, Clean Code e uso correto de Padrões arquiteturais.<br/>
> **Consequências**<br/>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; É necessário conhecimento em Visual Studio, Xamarin, SOLID, Clean Code e Padrões arquiteturais para desenvolver os aplicativos.<br/>
<br/>

> ### Disponibilidade e Confiabilidade
> **Status**<br/>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Aceito<br/>
> **Contexto**<br/>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Por se tratar de um serviço essencial, deve-se considerar uma alta disponibilidade do sistema e garantia na entrega dos Eventos de avisos de Emergência.<br/>
> **Decisões**<br/>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Será considerado uma disponibilidade de 99,999% (5,26 minutos por ano de indisponibilidade) na contratação dos serviços do provedor Cloud para se ter uma indisponibilidade anual baixíssima.<br/>
> **Consequências**<br/>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Disponibilidade baixa pode causar atraso no processamento das informações e nas comunicações, prejudicando assim os avisos de emergências e consequentemente podendo levar a complicações do estado de saúde dos Pacientes.<br/>
<br/>

> ### Interface Simplificada e Acessibilidade
> **Status**<br/>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Aceito<br/>
> **Contexto**<br/>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Por se tratar de um aplicativo de saúde, a interface do Aplicativo deve ser de fácil usabilidade, inclusive para pessoas portadoras de deficiência (Acessibilidade).<br/>
> **Decisões**<br/>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Será considerado no desenvolvimento a aplicação dos conceitos de UI (User Interface) e UX (User Experience) para que o Aplicativo seja de fácil usabilidade e acessível a pessoas com deficiência.<br/>
> **Consequências**<br/>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Necessário profissionais com conhecimento em UX e UI para o desenvolvimento dos Aplicativos.<br/>
<br/>

> ### Segurança das Informações (LGPD) Proteção de Dados Pessoais e Sensíveis
> **Status**<br/>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Aceito<br/>
> **Contexto**<br/>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; É necessário criptografar dados Pessoais e Sensíveis tanto no Tráfego das informações, quanto no Banco de Dados e nos Smartphones dos Usuários, a fim de garantir a Segurança das informações.<br/>
> **Decisões**<br/>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Os dados entre os Aplicativos e o Sistema deverão trafegar por Protocolo HTTPS com certificado TLS para garantir a segurança.<br/>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Os dados entre os Sistemas deverão trafegar por meio de VPNs para garantir a segurança.<br/><br/>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Os Campos das seguintes Entidades que deverão ser criptografados no Banco de Dados são:
> * Paciente: nome.
> * Contatos: contato1_nome, contato1_numero, contato1_email, contato2_nome, contato2_numero e contato2_email.<br/>
> Esses campos também deverão estar criptografados nos Smartphones dos usuários.<br/><br/>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Para criptografia serão utilizadas as seguintes bibliotecas:
> * Banco de dados: SQLiteCrypt
> * Android: Security
> * iOS: CryptoKit
>
> **Consequências**<br/>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; É necessário ter conhecimento em segurança da informação para uma configuração e implantação correta, evitando o vazamento de informações.
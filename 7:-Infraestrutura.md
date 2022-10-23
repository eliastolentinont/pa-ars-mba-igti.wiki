## Infraestrutura
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Baseado em todos os requisitos levantados e nas decisões arquiteturais, foi desenvolvido, o diagrama com toda a infraestrutura necessária para o desenvolvimento do sistema.<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Nessa infraestrutura ficaram demonstrados os seguintes tópicos:
* As APIs que são acessadas individualmente através de uma API Gateway e utilizam REST e gRPC;
* A utilização do padrão Circuit Breaker para evitar falhas em cascata se algum serviço apresentar lentidão;
* A integração com o Sistema da Clínica realizada através de uma VPN entre os provedores Cloud;
* A segurança do tráfego dos dados com a aplicação do protocolo HTTPS e de certificado TLS para a comunicação entre os Smartphones e o Sistema;
* O uso de Eventos para garantir a entrega dos dados no caso de uma Emergência;
* A Encriptação dos dados Pessoais e Sensíveis tanto nos Smartphones quanto no Banco de dados.
<br/>

## Diagrama
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Através do diagrama desenvolvido, podemos observar todos os itens necessários que foram definidos tanto para a Infraestrutura do Sistema Saúde Online, que ficará na Azure, quanto para sua integração com o Sistema da Clínica que se encontra nos servidores da AWS:<br/>

![image](https://user-images.githubusercontent.com/97892626/197369080-7a13205e-7fab-4b96-a745-ca1643552a81.png)<br/>

1. Chamada da API que Salva e Recupera informações sobre o Monitoramento de um Paciente.
2. Chamada da API que Salva e Recupera informações, além de Enviar solicitações, relacionados a Agendamentos com a Clínica.
3. Chamada da API que Envia através de Eventos e registra no Banco de Dados, chamados de Emergência.
4. Eventos gerados pelas APIs de Agendamento e Emergência que são enviados para o sistema da Clínica.
5. Requisições feitas pelo Sistema da Clínica ao Sistema de Saúde Online.
6. Comunicação entre VPNs para fechar a conexão entre os Sistemas, garantindo assim maior segurança das informações.
7. Informações sendo Salvas ou Recuperadas pelo Sistema da Clínica.
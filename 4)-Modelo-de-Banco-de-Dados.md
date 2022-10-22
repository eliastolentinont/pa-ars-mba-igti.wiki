## Modelo de Banco de Dados

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Para a definição do modelo de Banco de dados a ser utilizado, foi aplicado um checklist, onde é possível determinar qual o modelo mais indicado para o sistema ou para cada microsserviço.<br/>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; A escolha é feita através de alguns critérios que são elencados de acordo com as características da aplicação ou do microsserviço, demonstrando assim a mais recomendada.<br/>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Aplicando-se o checklist, foi apontado que o modelo mais indicado para utilizar no desenvolvimento do sistema é um Banco de dados **Documental**.<br/>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Esse modelo de Banco de dados é do tipo **NoSQL**, que tem como algumas vantagens a flexibilidade, onde cada documento pode possuir campos diferentes, e a escalabilidade, que permite serem armazenados em clusters de hardware.<br/>
![image](https://user-images.githubusercontent.com/97892626/197361581-6ff7e81c-c1d1-49c9-a3aa-5647b693eaa4.png)

<br/>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Comparando as opções desse modelo de banco de dados, temos o *MongoDB*, o *Azure Cosmos DB*, e o *DynamoDB* da AWS.<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Analisando o requisito disponibilidade, que foi uma premissa relacionada nos requisitos Não Funcionais, com o valor mínimo de 99,999% (5,26 minutos por ano de indisponibilidade), encontramos o Azure Cosmos DB e o DynamoDB da AWS.<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; E ao analisar o requisito custo, o **Azure Cosmos DB** foi o escolhido pois tem o valor de US$ 23,36 ao mês contra US$ 26,14 do DynamoDB (configurações padrão).
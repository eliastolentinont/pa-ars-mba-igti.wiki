## Conceito
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Foi utilizado o Modelo **“C4 Model”** que representa de forma gráfica a arquitetura de um software ou solução, tanto para concepção quanto para a documentação.<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; O nome “C4” vem dos quatro “níveis” de diagramas, sendo eles Contexto, Containers, Componentes e Código.<br/>
![image](https://user-images.githubusercontent.com/97892626/197361777-34e629dd-ad15-473c-a2a7-19435ae32d50.png)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Fonte: [https://c4model.com/](https://c4model.com/)<br/>
<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Todos os níveis estão relacionados, sendo que o de Código é derivado de Componentes, que é derivado de Containers que por sua vez é derivado do Contexto.<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Este modelo foi considerado por se tratar de uma maneira simples e eficaz de demonstrar a arquitetura de um software ou solução em diferentes níveis de abstração para diversos públicos.<br/>
<br/>

## Contexto do software
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Utilizando o Diagrama de Contexto do C4 Model, descreve-se em um alto nível de abstração o sistema, indicando suas principais responsabilidades, os principais usuários e as dependências.<br/>
![image](https://user-images.githubusercontent.com/97892626/197362433-6cac40c7-d747-43dc-8622-5c0e31cb9710.png)<br/>
<br/>

## Containers do software
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; O nível de container amplia o sistema Saúde Online e mostra os aplicativos, os containers, os microsserviços e o armazenamentos de dados, que compõem esse sistema de software.<br/>
![image](https://user-images.githubusercontent.com/97892626/197362462-d39ec438-d774-4cb3-aed8-6670d0fa493e.png)<br/>
<br/>

## Componentes do software
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; O diagrama de componentes amplia o container do App Mobile para mostrar os componentes que serão chamados através dele.<br/>
Esses componentes devem mapear para abstrações reais nas bases dos códigos.<br/>

![image](https://user-images.githubusercontent.com/97892626/197362469-6215a397-0953-43d9-9315-d81ea0e91671.png)<br/>
<br/>

## Componente Eventos
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Para os Eventos que precisam ser enviados, foram comparados os valores do Event Grid da Azure e do EventBridge da AWS.<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; O Event Grid da Azure foi o escolhido pois tem o valor de US$ 0,60 por milhão de operações, enquanto o EventBridge da AWS tem o valor de US$ 1,00 pela mesma quantidade.

## Estilo arquitetural<br/>
&nbsp;&nbsp;&nbsp; Para a definição do Estilo arquitetural foram considerados os seguintes aspectos relacionados aos Requisitos Funcionais:<br/>
* **Comunicar Emergência** é uma parte crítica do sistema, pois necessita comunicar imediatamente ao sistema da Clínica o evento ocorrido;<br/>
* **Monitoramento** necessita de alta disponibilidade para salvar os dados de monitoramento dos pacientes.<br/>
&nbsp;&nbsp;&nbsp; Desta forma é necessário que os serviços sejam separados, para que em caso de falhas não seja afetado todo o sistema.<br/>
<br/>

## Conclusão
&nbsp;&nbsp;&nbsp; Devido essa criticidade e para evitar interrupções no serviço de Monitoramento quando forem realizadas atualizações no sistema, a solução será desenvolvida no estilo de **Microsserviços**.<br/>
<br/>
&nbsp;&nbsp;&nbsp; Microsserviços e um padrão que se baseia em múltiplos serviços e componentes para desenvolver uma estrutura modular, permitindo escalabilidade e independência dos módulos, que podem usar diferentes linguagens de programação.<br/>
<br/>

![Microservice_Architecture](https://user-images.githubusercontent.com/97892626/197361207-00332654-10b8-4e7a-af7a-d48b45f25b63.png)

Fonte: [https://microservices.io/patterns/microservices.html](https://microservices.io/patterns/microservices.html)
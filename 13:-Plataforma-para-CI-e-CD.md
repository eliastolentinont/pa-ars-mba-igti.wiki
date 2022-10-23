## Plataforma para CI/CD
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; A plataforma de CI/CD (Integração Contínua / Entrega Contínua) será o Azure DevOps que, além de contar com todas as ferramentas necessárias, ainda tem o Azure Board que ajuda no gerenciamento da execução do projeto através do modelo escolhido que é o Agile.<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Dessa maneira fica tudo centralizado, tanto o desenvolvimento quanto o gerenciamento e as métricas (telemetria).<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Em diversos casos o Azure Devops pode ainda dispensar a gestão através da tradicional GMUD (Gestão de Mudanças) devido as ferramentas disponíveis.<br/>

## Diagrama
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Através do Azure DevOps será utilizado o Azure Boards para gerenciar o projeto, o Visual Studio para o desenvolvimento, o Repository(Git) para armazenamento centralizado dos códigos fonte, o Pipelines para os Pull Requests (PR), Continous Integration (CI) e Continous Development (CD), verificando-se a qualidade do código, fazendo os testes de unidade e integração, antes de se fazer os PR, as publicações e os Deploys do sistema nos ambientes de DEV, HML e PROD e com segurança através do Key Vault.<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; E para monitorar e analisar os ambientes através da telemetria, serão utilizados o Application Insigths, o Azure Monitor e o Log Analytics, auxiliando na avaliação, principalmente de Performance e Disponibilidade da aplicação a fim de ter uma rastreabilidade e identificar problemas proativamente para se definir uma melhor solução a ser aplicada.<br/>
![image](https://user-images.githubusercontent.com/97892626/197369832-618551e5-55ac-42dd-9181-0251e881abc0.png)

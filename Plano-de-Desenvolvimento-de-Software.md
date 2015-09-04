# **Plano de Desenvolvimento de Software**

##  ***SiMCTA***
   
### **Versão 1.0**

### Histórico da Revisão
Data|Versão|Descrição|Autor
-----|------|---------|-------
03/09/2015|1.0|Criação do documento|Emilie Morais
04/09/2015|1.0|Adição da organização da equipe|Emilie Morais

#### 1.                  Introdução
Esse documento apresenta uma visão geral acerca do projeto de desenvolvimento do SiMCTA.

##### 1.1               Finalidade
A finalidade deste documento é definir o projeto em alguns aspectos comuns em projetos de desenvolvimento, para que todos os interessados tenham conhecimento desses aspectos em uma visão unificada.

##### 1.2               Escopo
Para este plano foram considerados os seguintes aspectos:
* Processo de desenvolvimento utilizado: Processo Unificado Ágil (AUP);
* Definições gerais de projeto;
* Visão. 


##### 1.3               Definições, Acrônimos e Abreviações
Consultar [Documento de Visão](https://github.com/italopaiva/SiMCTA/wiki/Documento-de-Vis%C3%A3o), seção Glossário.

##### 1.4               Referências
[Documento de Visão](https://github.com/italopaiva/SiMCTA/wiki/Documento-de-Vis%C3%A3o)

##### 1.5               Visão Geral
Os aspectos, presentes nesse documento, definidos para o projeto são:
* Visão geral do projeto;
* Organização do projeto;
* Processo de gerenciamento;
* Controle e monitoramento do projeto.

#### 2.                  Visão Geral do Projeto
##### 2.1               Finalidade, Escopo e Objetivos do Projeto
O projeto tem como objetivo desenvolver um sistema de matrículas para o Centro de Treinamento Automotivo, que se trata de uma escola de cursos técnicos na área automotiva. 

##### 2.2               Suposições e Restrições
Esse projeto possui uma restrição de prazo, pois tem uma data final determinada. 
##### 2.3               Produtos Liberados do Projeto
Como entregáveis do projeto temos os seguintes artefatos:
	
* Documento de Visão;
* Regras de Negócio;
* Especificações de caso de uso;
* Planos de Iterações;
* Modelo de Domínio;
* Documento de Arquitetura;
* Diagrama de Sequência;
* Diagrama de Classes;

##### 2.4               Evolução do Plano de Desenvolvimento de Software
Esse plano será revisado e refinado, quando necessário, ao final de cada iteração.

#### 3.                  Organização do Projeto
##### 3.1               Estrutura Organizacional
A equipe de trabalho do projeto é estruturada de modo a permitir que todos do grupo trabalhem igualmente. Assim foi definido que a cada iteração terá uma dupla de gerentes que ficará responsável por planejar, acompanhar e verificar a iteração. Essa estrutura pode ser vista na imagem seguinte.

![estrutura](https://lh3.googleusercontent.com/Ozu0DM5t1Nazp9xOeGbYEdoZdRUOdlTS6tqQgiDyqmRqutPi4zadzEOsS-sYuePM9sjx-d0kj7J9YJE=w1338-h534)
##### 3.2               Interfaces Externas
O projeto possui uma interface de comunicação externa com a interessada no projeto Milene Serrado, que é responsável por monitorar e acompanhar o projeto, dessa forma A aprovação do projeto é realizada por ela.

##### 3.3               Papéis e Responsabilidades
Pessoa|Papéis no AUP
------------ | -------------
Emilie Morais|Agile Modeler, Gerente de Configuração, Escritor técnico, Desenvolvedor e Testador
Edson Gomes|Agile Modeler, Gerente de Configuração, Escritor técnico, Desenvolvedor e Testador
Hugo Martins|Agile Modeler, Gerente de Configuração, Escritor técnico, Desenvolvedor e Testador
Ítalo Paiva|Agile Modeler, Gerente de Configuração, Escritor técnico, Desenvolvedor e Testador
Milene Serrano|Interessada

#### 4.                  Processo de Gerenciamento
Nessa seção estão descritos alguns tópicos em relação ao projeto, como estimativas do projeto, plano de fases, releases, marcos e iterações e também os recursos utilizados.	
##### 4.1               Estimativas do Projeto
![prazo](https://lh6.googleusercontent.com/uXgEb--ygM4u3iZ9odVIFbMPa_907n14ioE-zB0K9pfHWqVDMjWKaiOn3dYVjH_rpsY3nJizy8SlJZg=w1338-h534)
#### 4.2               Plano do Projeto
O projeto está dividido em iterações e cada iteração é divida em quatro fases de acordo com o processo utilizado. As fases são: Concepção, Elaboração, Construção e Transição. Também foram determinadas Releases  e alguns marcos de verificação por parte de uma das interessadas no projeto.

##### 4.2.1          Plano de Fase
**	·  gráfico de Gantt mostrando a alocação do tempo para as iterações ou fases do projeto**
##### 4.2.2     Releases     

Release|Características|Data
-------|---------------|----
1|Gerenciamento dos cursos, Gerenciamento dos pacotes,Gerenciamento dos alunos|26/10
2|Alocação dos professores, Situação acadêmica do aluno, Gerenciamento das turmas|23/11

##### 4.2.3          Objetivos das Iterações

Iteração|Casos de Uso|Objetivos
-------|---------------|------------------------------------------------------------------------------------------
1|UC01- Cadastrar curso|Produzir os artefatos da fase de Concepção e iniciar alguns artefatos da fase de Elaboração
1|UC02 - Alterar curso|Produzir incremento de software
1|UC03 - Consultar curso
1|UC04 - Excluir curso
2|UC05 - Cadastrar pacote|Refinar os artefatos da fase de Concepção e produzir artefatos da fase de Elaboração
2|UC06 - Alterar pacote|Produzir incremento de software
2|UC07 - Consultar pacote|Integrar incremento de software
2|UC08 - Excluir pacote|
2|UC09 - Incluir curso ao pacote

##### 4.2.4          Programação do Projeto
Marcos de verificação do projeto por parte da interessada Milene Serrano:
		
Descrição|Data
---------|-----
Marco 1|14/09
Marco 2|09/10
Marco 3|26/10
Entrega final|23/11
	
##### 4.2.5          Recursos do Projeto
 Os recursos humanos do projeto consistem em uma equipe é formada por quatro integrantes:

*  Emilie Morais
*  Edson Gomes
*  Hugo Martins
*  Ítalo Paiva

Os recursos físicos serão os computadores pessoais  de cada membro da equipe.

##### 4.3               Controle e Monitoramento do Projeto
Nessa seção estão descritos os aspectos a serem monitorados e controlados no projeto.

·        **Gerenciamento de Requisitos:**

O gerenciamento de requisitos será realizado através do sistema de issues do GitHub, sua utilização está melhor explicada na gerência de configuração.

·         **Controle de Programação:** 

Para padronização do desenvolvimento do sistema, o código-fonte do sistema deve seguir a [folha de estilo]**(COLOCAR LINK)** definida. 

O controle do desenvolvimento também será realizado através da gerência de configuração definida.

·         **Controle de Qualidade: **

O controle de qualidade do código será feito através da cobertura de código, considerando um nível mínimo aceitável de 80%. 

·         **Gerenciamento de Riscos: **

Classificação de probabilidade (Alta, Média, Baixa)|Classificação de impacto (Alto, Médio, Baixo)|Impacto e Descrição do Risco|Estratégia de Diminuição e/ou Plano de Contingência|Ação a ser tomada
-------------|-----------------|----------------|-----------------|-------------------
Baixa|Alto|Integrante da equipe sair do projeto|Motivar a equipe|Realocar equipe nas tarefas considerando o novo número de integrantes
Média|Alto|Falha no cumprimento dos prazos de entrega|Deixar um tempo (dias) na iteração de reserva para eventuais atrasos
Baixa|Médio|Mudança do escopo ao longo do desenvolvimento do projeto|Deixar um tempo (dias) na iteração de reserva para eventuais mudanças|Procurar revisar o escopo definido a cada iteração realizada para alocar da melhor forma possível o escopo adaptado nas iterações.

·        ** Gerenciamento de Configuração: **

A Gerência de configuração do projeto pode ser vista no [Plano de Gerenciamento da Configuração]** (colocar link)**.
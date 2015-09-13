# **Documento de Arquitetura de Software**

##  ***SiMCTA***
   
### **Versão 1.0**

### Histórico da Revisão
Data|Versão|Descrição|Autor
-----|------|---------|-------
06/09/2015|1.0|Criação do documento|Emilie Morais


#### 1.                  Introdução
Esse documento apresenta uma visão acerca da arquitetura de software utilizada para o desenvolvimento do SiMCTA.
##### 1.1               Finalidade
A finalidade do documento de arquitetura é apresentar uma visão acerca da arquitetura a ser utilizada de modo a estabelecer um padrão de projeto e possibilitar uma melhor modularização e manutenabilidade para o SiMCTA.
##### 1.2               Escopo
Esse documento trata de elementos arquiteturais e leva em consideração as especificações do casos de uso e o diagrama de classes.
	
##### 1.3               Definições, Acrônimos e Abreviações

##### 1.4               Referências
[Casos de Uso](Iteração-1#casos-de-uso)

[Diagrama de Classes](Diagrama-de-Classes-1)

##### 1.5               Visão Geral

Nesse documento é apresentada a representação da arquitetura, suas metas e restrições, as diferentes visões, como: caso de uso, lógica, de processos, de implantação, de implementação e de dados. Também são apresentadas as relações entre a arquitetura e o desempenho e entre a arquitetura e a qualidade.

#### 2.                  Representação da Arquitetura


Para o SiMCTA a arquitetura proposta é a de quatro camadas, sendo: _Model, View, Controller_ e _DAO_. 

A camada _Model_ é responsável por estabelecer o modelo que representa a classe, dessa forma, contém seus atributos, ela se comunica diretamente apenas com a camada _Controller_.

A camada _Controller_ é responsável por processar as informações provenientes da _View_, ou seja, solicitadas pelo usuário, utilizando ou alterando dados da _Model_. Essa camada também estabelece comunicação com o banco de dados por intermédio da camada _DAO_.

Dessa forma, a camada _DAO_ (Data Access Object) é responsável por comunicar diretamente com o banco de dados. Na imagem abaixo pode ser vista a estrutura de comunicação estabelecida entre as camadas.
 
![arquitetura](http://i.imgur.com/Qf8ePeV.png)

#### 3.                  Metas e Restrições de Arquitetura

A arquitetura escolhida permite ao sistema uma maior modularização, facilitando a manutenção do software e a integração com futuros módulos previstos.

O sistema deve ser implementado utilizando a linguagem Java e o banco de dados MySQL.

#### 4.                  Visão de Casos de Uso
Os casos de uso selecionados para a definição da arquitetura foram os casos de uso alocados para a 
[1ª iteração](Iteração-1) do projeto.

ID|Caso de Uso
---|---------------------
UC01| Cadastrar Curso
UC02| Alterar Curso
UC03| Consultar Curso
UC04| Alterar Status Curso


##### 4.1               Realizações de Casos de Uso
**[Esta seção ilustra o funcionamento do software, apresentando algumas realizações (ou cenários) de casos de uso selecionadas e explica como os diversos elementos do modelo de design contribuem para a respectiva funcionalidade.]**

#### 5.                  Visão Lógica

O usuário estabelece comunicação com a _View_ na qual requisita algum tipo de ação do sistema, assim a _View_ solicita para a _Controller_ a ação requerida. A _Controller_ processa as informações 
através da comunicação com a _Model_ e com a _DAO_ e retorna o resultado para a _View_ apresentando para o usuário.

##### 5.1               Visão Geral
Para a arquitetura definida os pacotes devem ser estruturados conforme a imagem abaixo.
![Imgur](http://i.imgur.com/MH0MAch.png)

#### 8.                  Visão de Implementação

##### 8.1              Camadas

Foram elaborados dois diagramas de classes, apenas para as camadas _Model_ e _DAO_.
###### 8.2.1 _Model_
![Imgur](http://i.imgur.com/V9n1YIR.png)

###### 8.2.2 _DAO_

![Imgur](http://i.imgur.com/HymU0r7.png)










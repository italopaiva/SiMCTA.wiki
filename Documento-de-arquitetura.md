
# **Documento de Arquitetura de Software**

##  ***SiMCTA***

### **Versão 2.0**

### Histórico da Revisão
Data|Versão|Descrição|Autor
-----|------|---------|-------
06/09/2015|1.0|Criação do documento|Emilie Morais
26/09/2015|1.5|Atualização da definição da arquitetura e diagramas de classes| Ítalo Paiva
21/11/2015|2.0|Atualização do documento | Ítalo Paiva


#### 1.                  Introdução
Esse documento apresenta uma visão acerca da arquitetura de software utilizada para o desenvolvimento do SiMCTA.
##### 1.1               Finalidade
A finalidade do documento de arquitetura é apresentar uma visão acerca da arquitetura a ser utilizada de modo a estabelecer um padrão de projeto e possibilitar uma melhor modularização e manutenabilidade para o SiMCTA.
##### 1.2               Escopo
Esse documento trata de elementos arquiteturais e leva em consideração as especificações do casos de uso e o diagrama de classes.

##### 1.3               Referências
[Casos de Uso](Iteração-1#casos-de-uso)

[Diagrama de Classes](Diagrama-de-Classes-1)

##### 1.4               Visão Geral

Nesse documento é apresentada a representação da arquitetura, suas metas e restrições, as diferentes visões, como: caso de uso, lógica, de implantação, de implementação e de dados.

#### 2.                  Representação da Arquitetura


Para o SiMCTA é proposta uma arquitetura de quatro camadas, sendo elas: _Model, View, Controller_ e _DAO_.

A camada _Model_ é responsável por estabelecer o domínio da aplicação na solução proposta, contendo as regras de negócio inerentes ao contexto. Ela se comunica diretamente apenas com as camadas _Controller_ e _DAO_.

A camada _Controller_ é responsável por processar as informações provenientes da _View_, ou seja, solicitadas pelo usuário, controlando o fluxo da aplicação e utilizando ou alterando dados da _Model_. Essa camada também estabelece comunicação com o banco de dados por intermédio da camada _DAO_.

Dessa forma, a camada _DAO_ (Data Access Object) é responsável por comunicar diretamente com o banco de dados. Na imagem abaixo pode ser vista a estrutura de comunicação estabelecida entre as camadas.

![arquitetura](http://i.imgur.com/hJJkSJH.png)

#### 3.                  Metas e Restrições de Arquitetura

A arquitetura escolhida permite ao sistema uma maior modularização, facilitando a manutenção do software e a integração com futuros módulos previstos.

O sistema deve ser implementado utilizando a linguagem Java e o banco de dados MySQL.

#### 4.                  Visão de Casos de Uso
Os casos de uso selecionados para a definição da arquitetura foram os casos de uso alocados para a
[1ª iteração](Iteração-1) e [2ª iteração](Iteração-2) do projeto.

ID|Caso de Uso
---|---------------------
UC01| Cadastrar Curso
UC02| Alterar Curso
UC03| Consultar Curso
UC04| Alterar Status do Curso
UC05| Cadastrar pacote
UC06| Alterar pacote
UC07| Consultar pacote
UC08| Alterar Status do Pacote


##### 4.1               Realizações de Casos de Uso
Os [diagramas de sequência](Diagramas-de-sequência-para-a-iteração-1) dos casos de uso permitem a visualização do comportamento da comunicação entre as camadas.

#### 5.                  Visão Lógica

O usuário estabelece comunicação com a _View_, a qual requisita algum tipo de ação do sistema, assim a _View_ solicita para a _Controller_ a ação requerida. A _Controller_ processa as informações
através da comunicação com a _Model_ e com a _DAO_, esta que se comunica com o banco de dados, e retorna o resultado para a _View_ apresentando para o usuário.

A camada _View_ deve conter apenas as classes responsáveis pelos componentes gráficos e visuais de interação com o usuário. As classes desta camada só se comunicam com as classes da camada _Controller_, enviando requisições, e com as classes do pacote _Datatype_ para a criação de tipos de dados simples.

A camada _Controller_ contém as classes responsáveis por receber as requisições das classes da _View_ e para se comunicar com as classes das camadas _Model_ e _DAO_. Esta camada pode se comunicar com todas as classes das outras camadas, de modo estabelecer o fluxo da aplicação.

A camada _Model_ contém as classes que representam o domínio da aplicação, contendo as regras de negócio implementadas. As classes desta camada podem se comunicar com as classes da camada _Controller_ e com as classes do pacote _Datatype_ para a criação de tipos de dados que serão incorporados nos modelos.

A camada de _DAO_ contém as classes de comunicação com o banco de dados para a persistência e recuperação dos dados. As classes desta camada podem se comunicar com as classes da camada _Controller_, devolvendo status de operações ou resultados de consultas, e com as classes da camada _Model_ para criar os objetos que serão retornados em consultas.

##### 5.1               Visão Geral

A imagem abaixo exemplifica as comunicações entre as camadas elucidadas acima.

![diagrama-pacotes](http://i.imgur.com/up5ROxT.png)

#### 6.                  Visão de Implementação

###### 6.1 _Model_

###### Pacote Model - Geral
![Diagrama-model-geral-4-iteracao](http://i.imgur.com/cW9bFPw.png)

###### Pacote Model - Específico
![Diagrama-de-Model-Iteração-6](http://imgur.com/A0AVgj2.png)

###### 6.2 _DAO_

![Imgur](http://i.imgur.com/QO3Orx2.png)

###### 6.3 _View_

A modelagem das classes da camada de View destacam o uso dos Padrões de Projeto **_Decorator_** e **_Template_** **_Method_**.

![Diagrama-de-View-Iteração-4](http://i.imgur.com/6NBeU5v.png)

###### 6.4 _Controller_

A modelagem seguinte apresenta uma solução utilizando uma indireção aplicada com o padrão **_Template_** **_Method_** em uma herança incompleta para as classes responsáveis pela matrícula do aluno em curso.

![Diagrama-controller-4-iteracao](http://i.imgur.com/55uFgDc.png)

#### 7.    Visão de dados

### Modelo conceitual

![der-6](http://imgur.com/mrvwQB1.png)

### Modelo lógico

![de-6](http://imgur.com/zqt51j4.png)

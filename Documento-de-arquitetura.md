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
	A finalidade do documento de arquitetura é estabelecer uma visão acerca da estrutura do SiMCTA.
##### 1.2               Escopo
	...SiMCTA
	
##### 1.3               Definições, Acrônimos e Abreviações

##### 1.4               Referências

##### 1.5               Visão Geral

Nesse documento é apresentada a representação da arquitetura, suas metas e restrições, as diferentes visões, como: caso de uso, lógica, de processos, de implantação, de implementação e de dados. Também são apresentadas as relações entre a arquitetura e o desempenho e entre a arquitetura e a qualidade.

#### 2.                  Representação da Arquitetura


Para o SiMCTA a arquitetura proposta é a de quatro camadas, sendo: _Model, View, Controller_ e _DAO_. 

A camada _Model_ é responsável por estabelecer o modelo que representa a classe, dessa forma, contém seus atributos, ela se comunica diretamente apenas com a camada _Controller_.

A camada _Controller_ é responsável por processar as informações provenientes da _View_, ou seja, solicitadas pelo usuário, utilizando ou alterando dados da _Model_. Essa camada também estabelece comunicação com o banco de dados por intermédio da camada _DAO_.

Dessa forma, a camada _DAO_ (Data Access Object) é responsável por comunicar diretamente com o banco de dados. Na imagem abaixo pode ser vista a estrutura de comunicação estabelecida entre as camadas.
 
![arquitetura](http://i.imgur.com/Qf8ePeV.png)
3.                  Metas e Restrições de Arquitetura
[Esta seção descreve os requisitos de software e os objetivos que têm um impacto significativo na arquitetura, como proteção, segurança, privacidade, uso de um produto desenvolvido internamente e adquirido pronto para ser usado, portabilidade, distribuição e reutilização. Ela também captura as restrições especiais que podem ser aplicáveis: estratégia de design e implementação, ferramentas de desenvolvimento, estrutura das equipes, cronograma, código-fonte legado e assim por diante.]
4.                  Visão de Casos de Uso
[Esta seção lista os casos de uso ou cenários do modelo de casos de uso se eles representam uma funcionalidade central e significativa do sistema final ou se têm uma ampla cobertura de arquitetura, ou seja, se experimentam muitos elementos arquiteturais ou se enfatizam ou ilustram um determinado ponto frágil da arquitetura.]
4.1               Realizações de Casos de Uso
[Esta seção ilustra o funcionamento do software, apresentando algumas realizações (ou cenários) de casos de uso selecionadas e explica como os diversos elementos do modelo de design contribuem para a respectiva funcionalidade.]
5.                  Visão Lógica
[Esta seção descreve as partes significativas do ponto de vista da arquitetura do modelo de design, como sua divisão em subsistemas e pacotes. Além disso, para cada pacote significativo, ela mostra sua divisão em classes e utilitários de classe. Apresente as classes significativas do ponto de vista da arquitetura e descreva suas responsabilidades, bem como alguns relacionamentos, operações e atributos de grande importância.]
5.1               Visão Geral
[Esta subseção descreve toda a decomposição do modelo de design em termos de camadas e de hierarquia de pacotes.]
5.2               Pacotes de Design Significativos do Ponto de Vista da Arquitetura
[Para cada pacote significativo, inclua uma subseção com o respectivo nome, uma breve descrição e um diagrama com todos os pacotes e classes significativos nele contidos.
Para cada classe significativa no pacote, inclua o respectivo nome, uma breve descrição e, opcionalmente, uma descrição de algumas de suas responsabilidades, operações e atributos mais importantes.]
6.                  Visão de Processos
[Esta seção descreve a decomposição do sistema em processos leves (threads simples de controle) e processos pesados (agrupamentos de processos leves). Organize a seção em grupos de processos que se comunicam ou interagem. Descreva os modos principais de comunicação entre processos, como transmissão de mensagens e interrupções.]
7.                  Visão de Implantação
[Esta seção descreve uma ou mais configurações da rede física (hardware) na qual o software é implantado e executado. Ela é uma visão do Modelo de Implantação. Para cada configuração, ela deve indicar no mínimo os nós físicos (computadores, CPUs) que executam o software e as respectivas interconexões (barramento, LAN, ponto a ponto e assim por diante.) Inclua também um mapeamento dos processos da Visão de Processos nos nós físicos.]
8.                  Visão de Implementação
[Esta seção descreve a estrutura geral do modelo de implementação, a divisão do software em camadas e subsistemas no modelo de implementação e todos os componentes significativos do ponto de vista da arquitetura.]
8.1               Visão Geral
[Esta subseção nomeia e define as diversas camadas e o seu conteúdo, as regras que determinam a inclusão em uma camada específica e as fronteiras entre as camadas. Inclua um diagrama de componentes que mostre os relacionamentos entre as camadas. ]
8.2               Camadas
[Para cada camada, inclua uma subseção com o respectivo nome, uma lista dos subsistemas localizados na camada e um diagrama de componentes.]
9.                  Visão de Dados (opcional)
[Uma descrição da perspectiva de armazenamento de dados persistentes do sistema. Esta seção será opcional se os dados persistentes forem poucos ou inexistentes ou se a conversão entre o Modelo de Design e o Modelo de Dados for trivial.]
10.             Tamanho e Desempenho
[Uma descrição das principais características de dimensionamento do software que têm um impacto na arquitetura, bem como as restrições do desempenho desejado.]
11.             Qualidade
[Uma descrição de como a arquitetura do software contribui para todos os recursos (exceto a funcionalidade) do sistema: extensibilidade, confiabilidade, portabilidade e assim por diante. Se essas características tiverem significado especial, como, por exemplo, implicações de proteção, segurança ou privacidade, elas devem ser claramente delineadas.]
 Artefatos >  Conjunto de Artefatos de Análise e Design >  Documento de Arquitetura de Software >  rup_sad.htm

#SiMCTA
##Plano de Iteração
 
### Versão 1.0
### Histórico da Revisão
Data|Versão|Descrição|Autor
-----|------|---------|-------
28/09/2015|1.0|Criação do documento|Emilie Morais

#### 1.                  Introdução
Esse documento descreve o planejamento da Iteração 3 do SiMCTA.

##### 1.1               Finalidade
A finalidade desse plano é definir os principais aspectos considerados no planejamento da terceira iteração.

##### 1.2               Escopo
O projeto SiMCTA está fazendo uso do Processo Unificado Ágil (AUP), para isso o desenvolvimento do projeto está dividido em iterações e o escopo desse documento é a definição da iteração de número 3.

##### 1.3               Definições, Acrônimos e Abreviações
Consultar [Glossário](Glossário).

##### 1.4               Referências
Esse plano de iteração utilizou como referência os seguintes documentos:
* [Documento de Visão](https://github.com/italopaiva/SiMCTA/wiki/Documento-de-Vis%C3%A3o);
* [Plano de Desenvolvimento de Software](https://github.com/italopaiva/SiMCTA/wiki/Plano-de-Desenvolvimento-de-Software).


##### 1.5               Visão Geral
O plano está organizado nos seguintes aspectos:
* Plano: Descreve os marcos e tarefas para a iteração.
* Recursos: Os recursos necessários para a realização da iteração; 
* Casos de Uso: Os casos de uso alocados para a iteração.
* Critérios de Avaliação: Os critérios que serão avaliados ao final da iteração.


#### 2.                  Plano
![Cronograma](http://i.imgur.com/VsekG9n.png)

#### 3.                  Recursos
Serão utilizados todos os recursos alocados para o projeto, definidos no  [Plano de Desenvolvimento de Software](https://github.com/italopaiva/SiMCTA/wiki/Plano-de-Desenvolvimento-de-Software).

#### 4.                  Casos de Uso
[UC09 - Matricular aluno](UC09---Matricular-Aluno)

[UC10 - Alterar aluno](UC10---Alterar-Aluno)

[UC11 - Consultar aluno](UC11---Consultar-Aluno)

[UC12 - Registrar pagamento](UC12---Registrar-pagamento)

[UC13 - Alterar Status do aluno](UC13--- Alterar-Status-do-aluno)

#### 5. Débitos da iteração passada

* Finalizar o caso de uso UC06 - Alterar pacote;
* Finalizar o caso de uso UC08 - Alterar Status do pacote;
* Implementar caso de uso UC07 - Consultar pacote;
* Débito de teste do UC04 - Alterar Status do Curso;

#### 6.                  Critérios de Avaliação
Serão realizados testes unitários criados a partir dos [Casos de Teste](Documento-de-Casos-de-teste-iteração-3).
Será verificada a cobertura de teste, que deve estar com no mínimo 80%.
Também serão realizados testes funcionais pelo cliente para validação do incremento.
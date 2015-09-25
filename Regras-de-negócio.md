# **Regras de Negócio**

##  ***SiMCTA***
   
### **Versão 1.0**

### Histórico da Revisão
Data|Versão|Descrição|Autor
-----|------|---------|-------
04/09/2015|1.0|Criação do documento|Hugo Martins

#### 1.                  Introdução

Esse documento descreve todas as regras de negócio referentes ao Centro de Treinamento Automotivo (CTA). 

##### 1.1               Finalidade

As regras de negócio aqui descritas tem como finalidade repassar para a equipe que irá implementar o software de modo que suas funcionalidades estejam de acordo com as regras e normas da escola de modo que seja mantida a forma com que a escola organiza seus processos de trabalho.
##### 1.2               Escopo

Para este plano foram considerados os aspectos da Visão do sistema.

##### 1.3               Referências

[Documento de Visão](Documento-de-Visão)

##### 1.4               Visão Geral

Este documento apresenta todas as regras de negócio que devem compor o produto e elas estão divididas em categorias que compõem o sistema.

#### 2.                  Definições
Nesta seção serão listadas as regras de negócios que devem ser atribuídas ao sistema para o seu correto funcionamento. Cada Regra de negócio está identificada por um código denominado RN e o número da mesma. 

##### Cursos

ID| Descrição
-----|----------------------------------------------------------------
RN01|Os cursos devem conter os seguintes atributos: Nome do curso, Descrição do curso, Valor do curso e Duração do curso (vide [Tabela dos campos do curso](Regras-de-negócio#tabela-dos-campos-do-curso)).
RN02|Todos os campos são obrigatórios para o cadastro de um curso.
RN03|O nome do curso não pode ser alterado. 

##### Tabela dos campos do curso:
Campo| Formato| Obrigatoriedade| Valor
-----------|----------------|-----------------|-----------------------
Nome|Texto|Sim| - 
Descrição|Texto|Sim| - 
Valor|Número|Sim| Padrão: 0000,00 
Duração|Número|Sim| Padrão: 00

##### Pacotes
ID| Descrição
-----|----------------------------------------------------------------
RN04|O formulário dos pacotes deve conter os seguintes campos: Cursos do pacote, Nome do pacote e Valor do pacote(Os formatos de nome e valor são iguais aos formatos de nome e valor dos cursos, vide [Tabela dos campos do curso](Regras-de-negócio#tabela-dos-campos-do-curso)).
RN05|Todos os campos são obrigatórios para o cadastro de um pacote.
RN06|Não existe um número limitado de cursos por pacote.
RN07|O registro do pacote deve conter os dados preenchidos pelo usuário e a duração do pacote calculada a partir dos cursos que o compõem.
RN08|Não é permitido alterar a duração do pacote.

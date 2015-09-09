# **Regras de Negócio**

##  ***SiMCTA***
   
### **Versão 1.0**

### Histórico da Revisão
Data|Versão|Descrição|Autor
-----|------|---------|-------
04/09/2015|1.0|Criação do documento|Hugo Martins

#### 1.                  Introdução

Esse documento descreve todas as regras de negócio referentes ao Centro de Treinamento Automotivo (CTA). Essas regras de negócio devem ser levadas em consideração no momento de implementação do software para não ferir as regras e normas da escola de modo que seja mantida a forma com que a escola organiza seus negócios.

##### 1.1               Finalidade


##### 1.2               Escopo

Para este plano foram considerados os aspectos da Visão do projeto.

##### 1.3               Referências

[Documento de Visão](Documento-de-Visão)

##### 1.4               Visão Geral

Este documento apresenta todas as regras de negócio que devem compor o produto.

#### 2.                  Definições
Nesta seção serão listadas as regras de negócios que devem ser atribuídas ao sistema para o seu correto funcionamento. Cada Regra de negócio está identificada por um código denominado RN e o número da mesma. 

##### Cursos

ID| Descrição
-----|----------------------------------------------------------------
RN01|O cadastro dos cursos devem conter os seguintes campos: Nome do curso, Descrição do curso, Valor do curso e Duração do curso.
RN02|Todos os campos do cadastro do curso devem ser preenchidos.
RN03|O campo de Valor do curso deve ser no formato de moeda.
RN04|O nome do curso não pode ser alterado. 
RN05|O curso não é excluído definitivamente do sistema. Caso for solicitada a exclusão de algum curso, este será desativado, mas seus dados ainda permanecerão em registro.

##### Tabela dos campos do curso:
Campo| Formato| Obrigatoriedade| Valor
-----------|----------------|-----------------|-----------------------
Nome|Texto|Sim| - 
Descrição|Texto|Sim| - 
Valor|Número|Sim| Padrão: 0000,00 
Duração|Número|Sim| Padrão: 00

##### Turmas
ID| Descrição
-----|----------------------------------------------------------------
RN06|Quando um curso estiver sendo ministrado, o sistema não pode permitir a criação de outra turma do mesmo curso no mesmo turno. Isso só será permitido quando o período dessa turma for finalizada.
RN07|O código da turma dos cursos devem seguir a nomenclatura que é formada pela abreviação do nome do curso (03 letras), o turno, o mês e o ano da ocorrência do curso (SOM MA MM/AA).
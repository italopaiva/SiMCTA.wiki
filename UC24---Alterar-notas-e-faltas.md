# **Especificação de Caso de Uso - Alterar notas e faltas dos alunos da turma**

##  ***SiMCTA***

### **Versão 1.0**

### Histórico da Revisão
Data|Versão|Descrição|Autor
-----|------|---------|-------
22/11/2015| 1.0 | Especificação do caso de uso | Emilie Morais

#### 1. Caso de Uso: UC24 - Alterar notas e faltas dos alunos da turma

##### 1.1 Breve Descrição

Este caso de uso permite ao Funcionário alterar as notas e faltas dos alunos em uma turma para que algum erro cometido seja corrigido.

##### 1.2 Escopo
Sistema SiMCTA

##### 1.3 Nível
Objetivo do usuário

##### 1.4 Ator Principal
Funcionário: representa o Secretário e o Diretor. 

#### 2. Pré-Condições

As notas e faltas de cada aluno devem estar registradas.

#### 3. Pós-Condições

As notas, faltas e situação dos alunos devem estar atualizadas.

#### 4. Fluxo de Eventos
##### 4.1 Fluxo Básico
Ator | Sistema
-----|----
1. Seleciona a turma desejada. | 
 | 2. Apresenta os dados da turma.
3. Seleciona a opção que permite alterar as notas e faltas dos alunos da turma. | 
 | 4. Apresenta os alunos daquela turma e suas notas e faltas.
5. Altera as notas e/ou faltas do aluno desejado. [\[RN22\]\[RN23\]\[RN24\]\[RN25\]](Regras-de-negócio#situa%C3%A7%C3%A3o-acad%C3%AAmica-do-aluno) [\[FE01\]](UC22---Fechar-turma#42-fluxo-de-exce%C3%A7%C3%A3o)|
 | 6. Atualiza os dados da situação acadêmica dos alunos da turma.
 | 7. Informa que a atualização foi feita com sucesso com sucesso.

##### 4.2 Fluxo de Exceção

**FE01**: No passo 6 do fluxo principal o sistema atualiza os dados da situação acadêmica. Caso houver algum dado preenchido incorretamente, o sistema apresenta uma mensagem informando o ocorrido e volta para o passo 5 do fluxo principal.
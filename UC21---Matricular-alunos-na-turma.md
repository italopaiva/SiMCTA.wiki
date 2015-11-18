# **Especificação de Caso de Uso - Matricular alunos na turma**

##  ***SiMCTA***

### **Versão 1.0**

### Histórico da Revisão
Data|Versão|Descrição|Autor
-----|------|---------|-------
18/11/2015| 1.0 | Especificação do caso de uso | Ítalo Paiva

#### 1. Caso de Uso: UC21 - Matricular alunos na turma

##### 1.1 Breve Descrição

Este caso de uso permite ao Funcionário matricular alunos em uma turma para indicar em qual turma de um determinado curso o aluno está cursando.

##### 1.2 Escopo
Sistema SiMCTA

##### 1.3 Nível
Objetivo do usuário

##### 1.4 Ator Principal
Funcionário: representa o Secretário e o Diretor. 

#### 2. Pré-Condições

A turma deve estar ativa.

#### 3. Pós-Condições

Os alunos selecionados devem estar associados à turma escolhida.

#### 4. Fluxo de Eventos
##### 4.1 Fluxo Básico
Ator | Sistema
-----|----
1. Seleciona a turma desejada. | 
 | 2. Apresenta os dados da turma.
3. Seleciona a opção que permite matricular alunos nas turmas. | 
 | 4. Apresenta os alunos ativos do curso daquela turma [\[RN21\] ](Regras-de-negócio#regras-para-os-campos-da-turma) [\[FE01\]](UC21---Matricular-alunos-na-turma#42-fluxo-de-exce%C3%A7%C3%A3o).
5. Seleciona os alunos que deseja matricular na turma. |
 | 6. Matricula os alunos selecionados na turma.
 | 7. Informa que os alunos foram matriculados com sucesso.

##### 4.2 Fluxo de Exceção

**FE01**: No passo 4 do fluxo principal o sistema busca e apresenta os alunos do curso da turma que estão ativos. Caso não houver nenhum aluno ativo para aquele curso, o sistema apresenta uma mensagem informando o ocorrido e volta para o passo 2 do fluxo principal.
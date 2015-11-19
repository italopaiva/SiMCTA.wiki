# **Especificação de Caso de Uso - Fechar turma**

##  ***SiMCTA***

### **Versão 1.0**

### Histórico da Revisão
Data|Versão|Descrição|Autor
-----|------|---------|-------
19/11/2015| 1.0 | Especificação do caso de uso | Emilie Morais

#### 1. Caso de Uso: UC22 - Fechar turma

##### 1.1 Breve Descrição

Este caso de uso permite ao Funcionário fechar uma turma para indicar que a turma foi encerrada e para registrar as notas e faltas dos alunos.

##### 1.2 Escopo
Sistema SiMCTA

##### 1.3 Nível
Objetivo do usuário

##### 1.4 Ator Principal
Funcionário: representa o Secretário e o Diretor. 

#### 2. Pré-Condições

A turma deve estar aberta.

#### 3. Pós-Condições

A turma deve estar fechada.

#### 4. Fluxo de Eventos
##### 4.1 Fluxo Básico
Ator | Sistema
-----|----
1. Seleciona a turma desejada. | 
 | 2. Apresenta os dados da turma.
3. Seleciona a opção que permite fechar a turma. | 
 | 4. Apresenta os alunos ativos daquela turma.
5. Registra as notas e faltas de cada aluno. |
6. Confirma o fechamento da turma. | 
 | 7. Informa que a turma foi fechada com sucesso.

##### 4.2 Fluxo de Exceção

**FE01**: No passo 4 do fluxo principal o sistema busca e apresenta os alunos do curso da turma que estão ativos. Caso não houver nenhum aluno ativo para aquele curso, o sistema apresenta uma mensagem informando o ocorrido e volta para o passo 2 do fluxo principal.
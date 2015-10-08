# **Especificação de caso de Uso - Consultar Aluno**

##  ***SiMCTA***

### **Versão 1.0**

### Histórico da Revisão
Data|Versão|Descrição|Autor
-----|------|---------|-------
07/10/2015| 1.0 | Especificação do caso de uso | Emilie Morais

#### 1. Caso de Uso: UC11 - Consultar Aluno

##### 1.1 Breve Descrição
Este caso de uso permite ao Funcionário consultar um aluno matriculado para visualizar as informações sobre o aluno.

##### 1.2 Escopo
Sistema SiMCTA
##### 1.3 Nível
Objetivo do usuário
##### 1.4 Ator Principal
Funcionário: representa o Secretário e o Diretor. 

#### 2. Pré-Condições
Não há.

#### 3. Pós-Condições
Não há.

#### 4. Fluxo de Eventos
##### 4.1 Fluxo Básico
Ator | Sistema
-----|----
1. Seleciona opção que permite a consulta de um aluno. | 
2. Digita o nome do aluno a ser consultado. [FE01]|
 | 3. Exibe lista de alunos com o nome digitado.
4. Escolhe o aluno a ser visto através da lista. |
 | 5. Exibe os dados do aluno escolhido.

##### 4.2 Fluxo de Exceção

**FE01**- Aluno não encontrado

O sistema exibe uma mensagem informando que o aluno não foi encontrado e volta para o passo 2 do fluxo principal.  
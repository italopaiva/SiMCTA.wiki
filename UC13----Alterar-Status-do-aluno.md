# **Especificação de caso de Uso - Alterar Status do Aluno**

##  ***SiMCTA***
   
### **Versão 1.0**

### Histórico da Revisão
Data|Versão|Descrição|Autor
-----|------|---------|-------
07/10/2015| 1.0 | Especificação do caso de uso |Emilie Morais 

#### 1. Caso de Uso: UC13 - Alterar Status do Aluno

##### 1.1 Breve Descrição
Este caso de uso permite ao Funcionário desativar ou ativar um aluno para indicar se o aluno está fazendo um curso no momento ou não.
##### 1.2 Escopo
Sistema SiMCTA
##### 1.3 Nível
Objetivo do usuário
##### 1.4 Ator Principal
Funcionário.
#### 2. Pré-Condições

#### 3. Pós-Condições
Aluno ativado ou desativado.

#### 4. Fluxo de Eventos
##### 4.1 Fluxo Básico
Ator | Sistema
-----|----
 | 1. Executa o comportamento do caso de uso [Consultar Aluno](UC11---Consultar-aluno) [FA01]
2. Seleciona a opção que permite desativar o aluno. |
 | 4. Pede uma confirmação da desativação do aluno.
6. Confirma desativação do aluno. |
 | 7. Informa a desativação do aluno. 

##### 4.2 Fluxos Alternativos
FA01 - Ativar aluno

Ator | Sistema
-----|----
1 Seleciona opção que permite ativar o aluno. |
 | 2 Pede uma confirmação da ativação do aluno.
3 Confirma ativação do aluno. |
 | 4 Informa a ativação do aluno. 

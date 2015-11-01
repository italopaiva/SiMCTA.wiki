# **Especificação de caso de Uso - Abrir Turma**

##  ***SiMCTA***
   
### **Versão 1.0**

### Histórico da Revisão
Data|Versão|Descrição|Autor
-----|------|---------|-------
22/10/2015| 1.0 |Criação da especificação | Emilie Morais

#### 1. Caso de Uso: UC18 - Abrir Turma

##### 1.1 Breve Descrição
Este caso de uso permite ao Funcionário abrir uma turma para prover aulas de um curso para os alunos.

##### 1.2 Escopo
Sistema SiMCTA
##### 1.3 Nível
Objetivo do usuário
##### 1.4 Ator Principal
Funcionário.
#### 2. Pré-Condições
Não há pré-condições.
#### 3. Pós-Condições
A turma deve estar aberta.

#### 4. Fluxo de Eventos
##### 4.1 Fluxo Básico
Ator | Sistema
-----|----
 1. Seleciona a opção que permite abrir uma turma| 
 | 2. Apresenta os campos necessários para abrir uma nova turma. [\[RN15\] \[RN17\]](Regras-de-negócio#turmas)
 3. Informa os dados requeridos. [\[RN15\]](Regras-de-negócio#turmas)|
  | 4. Valida os dados informados. [\[RN15\] \[RN17\]](Regras-de-negócio#regras-para-os-campos-da-turma)[\[FE01\]](UC18---Abrir-turma#42-fluxo-de-exce%C3%A7%C3%A3o)
  | 5. Gera o código identificador e a data de término e apresenta esses dados. [\[RN16\]\[RN18\]](Regras-de-negócio#turmas)
 | 6. Registra a nova turma. 
 | 7. Informa que a turma foi aberta com sucesso.
 
##### 4.2 Fluxo de Exceção

**FE01**: No passo 6 do fluxo principal o sistema verifica os dados informados. Caso algum campo não atenda às Regras de Negócio [\[RN15\]](Regras-de-negócio#turmas), o sistema exibe uma mensagem informando o erro ocorrido e volta ao passo 2 do fluxo principal.
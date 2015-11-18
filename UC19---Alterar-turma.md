# **Especificação de caso de Uso - Alterar Turma**

##  ***SiMCTA***
   
### **Versão 1.0**

### Histórico da Revisão
Data|Versão|Descrição|Autor
-----|------|---------|-------
05/11/2015| 1.0 |Criação da especificação | Ítalo Paiva

#### 1. Caso de Uso: UC19 - Alterar Turma

##### 1.1 Breve Descrição
Este caso de uso permite ao Funcionário alterar uma turma para poder atualizar as informações de uma turma já criada.

##### 1.2 Escopo
Sistema SiMCTA
##### 1.3 Nível
Objetivo do usuário
##### 1.4 Ator Principal
Funcionário.
#### 2. Pré-Condições
Não há pré-condições.
#### 3. Pós-Condições
Os novos dados da turma devem estar salvos.

#### 4. Fluxo de Eventos
##### 4.1 Fluxo Básico
Ator | Sistema
-----|----
 | 1. Executa o comportamento do UC20 - Consultar turma.
 2. Seleciona a opção que permite alterar uma turma| 
 | 3. Apresenta os campos da turma com os valores atuais. [\[RN15\]](Regras-de-negócio#turmas)
 4. Altera os dados desejados. [\[RN15\] \[RN19\]](Regras-de-negócio#turmas)|
  | 5. Valida os dados informados. [\[RN15\] \[RN17\]](Regras-de-negócio#regras-para-os-campos-da-turma)[\[FE01\]](UC19---Alterar-turma#42-fluxo-de-exce%C3%A7%C3%A3o)
 | 6. Registra os novos dados da turma. 
 | 7. Informa que os dados da turma foram alterados com sucesso.
 
##### 4.2 Fluxo de Exceção

**FE01**: No passo 6 do fluxo principal o sistema verifica os dados informados. Caso algum campo não atenda à Regra de Negócio [\[RN15\]](Regras-de-negócio#turmas), o sistema exibe uma mensagem informando o erro ocorrido e volta ao passo 2 do fluxo principal.
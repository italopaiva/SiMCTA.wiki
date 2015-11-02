# **Especificação de caso de Uso - Alterar Status do Aluno**

##  ***SiMCTA***
   
### **Versão 1.0**

### Histórico da Revisão
Data|Versão|Descrição|Autor
-----|------|---------|-------
01/11/2015| 1.0 | Especificação do caso de uso | Ítalo Paiva

#### 1. Caso de Uso: UC17 - Alterar Status do Professor

##### 1.1 Breve Descrição
Este caso de uso permite ao Funcionário desativar ou ativar um professor para indicar se o professor está ativo na empresa ou não.
##### 1.2 Escopo
Sistema SiMCTA
##### 1.3 Nível
Objetivo do usuário
##### 1.4 Ator Principal
Funcionário.
#### 2. Pré-Condições

#### 3. Pós-Condições
Professor ativado ou desativado no sistema.

#### 4. Fluxo de Eventos
##### 4.1 Fluxo Básico
Ator | Sistema
-----|----
 | 1. Executa o comportamento do caso de uso [Consultar Professor](UC16---Consultar-Professor) [FA01]
2. Seleciona a opção que permite desativar o professor. |
 | 3. Solicita uma confirmação da desativação do professor.
4. Confirma desativação do professor. |
 | 5. Informa a desativação do professor. 

##### 4.2 Fluxos Alternativos
FA01 - Ativar professor

Ator | Sistema
-----|----
1. Seleciona opção que permite ativar o professor. |
 | 2. Solicita uma confirmação da ativação do professor.
3. Confirma ativação do professor. |
 | 4. Informa a ativação do professor. 

# **Especificação de caso de Uso - Consultar Professor**

##  ***SiMCTA***

### **Versão 1.0**

### Histórico da Revisão
Data|Versão|Descrição|Autor
-----|------|---------|-------
24/10/2015| 1.0 | Especificação do caso de uso | Emilie Morais

#### 1. Caso de Uso: UC16 - Consultar Professor

##### 1.1 Breve Descrição
Este caso de uso permite ao Funcionário consultar um professor cadastrado para visualizar as informações sobre ele.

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
1. Seleciona opção que permite a visualização dos professores. |
 | 2. Exibe os professores cadastrados que estão ativos. [\[FA01\]](UC16---Consultar-Professor#42-fluxo-alternativo)
3. Escolhe o professor a ser visto através da lista. |
 | 4. Exibe os dados do professor escolhido.

##### 4.2 Fluxo Alternativo

**FA01**- Pesquisa de um professor

Ator | Sistema
-----|----
1. Digita o nome do professor a ser consultado. [\[FE01\]](UC16---Consultar-Professor#43-fluxo-de-exce%C3%A7%C3%A3o)|
 | 2. Exibe lista de professores com o nome digitado.
 | 3. Volta para o passo 3 do fluxo básico

##### 4.3 Fluxo de Exceção

**FE01**- Professor não encontrado

O sistema exibe uma mensagem informando que o professor não foi encontrado e volta para o passo 2 do fluxo principal.  
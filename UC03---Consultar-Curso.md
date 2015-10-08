# **Especificação de caso de Uso - Consultar Curso**

##  ***SiMCTA***

### **Versão 1.0**

### Histórico da Revisão
Data|Versão|Descrição|Autor
-----|------|---------|-------
08/09/2015| 1.0 | Modelagem inicial do caso de uso | Edson Gomes e Hugo Martins
10/09/2015| 1.1 | Adição do fluxo alternativo | Emilie Morais
07/09/2015|1.2| Ajuste no fluxo básica para corresponder a mudança solicitada|Emilie Morais

#### 1. Caso de Uso: UC03 - Consultar Curso

##### 1.1 Breve Descrição
Este caso de uso permite ao Funcionário consultar um curso já cadastrado para visualizar os cursos existentes.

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
1. Seleciona opção que permite a consulta de um curso. | 
 | 2. Exibe lista de cursos cadastrados. [FA01]
3. Escolhe o curso a ser consultado através da lista. |
 | 4. Exibe os dados do curso escolhido.

##### 4.2 Fluxos Alternativos

**FA01-** Acessa o curso pela lista

2a. Ator digita o nome do curso a ser consultado. [FE01]

2b. Sistema apresenta lista filtrada de acordo com o nome digitado

2c. Volta para o passo 5 do fluxo básico.

##### 4.3 Fluxo de Exceção

**FE01**- Curso não encontrado

O sistema exibe uma mensagem informando que o curso não foi encontrado e volta para o passo 2 do fluxo principal.  
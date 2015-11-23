# **Especificação de caso de Uso - Consultar turma**

##  ***SiMCTA***

### **Versão 1.0**

### Histórico da Revisão
Data|Versão|Descrição|Autor
-----|------|---------|-------
22/11/2015| 1.0 | Especificação do caso de uso | Edson Gomes

#### 1. Caso de Uso: UC20 - Consultar turma

##### 1.1 Breve Descrição
Este caso de uso permite ao Funcionário consultar uma turma já cadastrada.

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
 1. Seleciona opção que permite consultar as turmas.| 
 | 2. Sistema exibe as opções de busca.
 3. Usuário escolhe opção de busca, insere os dados para a busca e envia os dados.|
 | 4. Sistema exibe os resultados da busca. [FE01]

##### 4.2 Fluxo de Exceção

**FE01**- Turma não encontrada.

O sistema exibe uma mensagem informando que nenhuma turma foi encontrada.
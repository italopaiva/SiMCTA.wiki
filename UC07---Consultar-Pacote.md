# **Especificação de caso de Uso - Consultar Pacote**

##  ***SiMCTA***
   
### **Versão 1.0**

### Histórico da Revisão
Data|Versão|Descrição|Autor
-----|------|---------|-------
| 09/10/2015 | 1.0 | Especificação do Caso de Uso | Edson Gomes |  

#### 1. Caso de Uso: UC07 - Consultar Pacote

##### 1.1 Breve Descrição
Este caso de uso permite ao Funcionário consultar um pacote para visualizar as informações sobre o pacote.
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
----|----
 1. Seleciona opção que permite consultar um pacote ou listar os pacotes.|
 | 2. Exibe lista de pacotes cadastrados.
 3. Escolhe opção que permite visualizar os dados de um pacote.|
 | 4. Exibe os dados do pacote.

##### 4.2 Fluxos Alternativos

**FA01 – Pesquisar Curso**

Ator | Sistema
----|----
 1.1 Insere um nome ou parte do nome do(s) pacotes(s) que deseja consultar e seleciona a opção que permite pesquisar.|
 | 1.2 Pesquisa o nome do pacote e exibe uma lista com o(s) pacote(s) encontrado(s). [FE01]
 1.3 Escolhe opção que permite visualizar os dados do pacote.|
 | 4. Exibe os dados do pacote.

##### 4.3 Fluxo de Exceção
**FA01 – Pesquisa Não encontrou resultados**

1.2.1 – Sistema não encontra resultados para a pesquisa e exibe mensagem informando que não foram encontrados resultados para a pesquisa.

1.2.2 – Sistema apaga a tabela de resultados.
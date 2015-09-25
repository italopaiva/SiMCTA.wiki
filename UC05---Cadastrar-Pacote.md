# **Especificação de caso de Uso - Cadastrar Pacote**

##  ***SiMCTA***
   
### **Versão 1.0**

### Histórico da Revisão
Data|Versão|Descrição|Autor
-----|------|---------|-------
20/09/2015| 1.0 |Criação da especificação |Emilie Morais  
24/09/2015| 1.1 |Ajuste dos dados do pacote|Emilie Morais

#### 1. Caso de Uso: UC01 - Cadastrar Pacote

##### 1.1 Breve Descrição
Este caso de uso permite ao Diretor cadastrar um pacote de cursos para oferecer um conjunto de cursos com desconto.

##### 1.2 Escopo
Sistema SiMCTA
##### 1.3 Nível
Objetivo do usuário
##### 1.4 Ator Principal
Diretor
#### 2. Pré-Condições
Diretor estar autenticado.
#### 3. Pós-Condições
Novo Pacote registrado.

#### 4. Fluxo de Eventos
##### 4.1 Fluxo Básico
Ator | Sistema
-----|----
 1. Seleciona a opção que permite cadastrar um pacote.|
 | 2. Exibe os campos para cadastro do novo pacote.
 3. Insere os dados requeridos e confirma o cadastro. [\[RN04\]](Regras-de-negócio#pacotes) [\[RN05\]](Regras-de-negócio#pacotes) [\[RN06\]](Regras-de-negócio#pacotes)|
 |4. Valida os dados inseridos. [\[FE01\]](UC05---Cadastrar-Pacote#43-fluxo-de-exce%C3%A7%C3%A3o)
 |5. Registra o novo pacote com os dados preenchidos e com a duração calculada a partir dos cursos que compõem o pacote.  
 |6. Informa o registro do novo pacote.

##### 4.2 Fluxos Alternativos

Não há fluxos alternativos.

##### 4.3 Fluxo de Exceção

**FE01**: Dados incorretos
   Caso os dados sejam inválidos de acordo com a [RN04](Regras-de-negócio#pacotes) o sistema informa ao usuário sobre o dado incorreto e volta para o passo 3 do fluxo básico.
# **Especificação de caso de Uso - Alterar Status do Curso**

##  ***SiMCTA***
   
### **Versão 1.0**

### Histórico da Revisão
Data|Versão|Descrição|Autor
-----|------|---------|-------
08/09/2015| 1.0 | Modelagem inicial do caso de uso | Edson Gomes e Hugo Martins

#### 1. Caso de Uso: UC04 - Alterar Status do Curso

##### 1.1 Breve Descrição
Este caso de uso permite ao Funcionário desativar ou ativar um curso para indicar disponibilidade do curso.

##### 1.2 Escopo
Sistema SiMCTA
##### 1.3 Nível
Objetivo do usuário
##### 1.4 Ator Principal
Funcionário: representa o Secretário e o Diretor.

#### 2. Pré-Condições

#### 3. Pós-Condições
Curso desativado ou ativado.

#### 4. Fluxo de Eventos
##### 4.1 Fluxo Básico
Ator | Sistema
-----|----
1. Seleciona opção de Desativar Curso. |
 | 2. Exibe lista de cursos cadastrados.
3. Escolhe o curso a ser desativado. |
 | 4. Exibe os dados do curso escolhido.
 | 5. Pede uma confirmação da desativação do curso.
6. Confirma desativação do curso. |
 | 7. Informa a desativação do curso. [RN05](Regras-de-negócio#cursos)

##### 4.2 Fluxos Alternativos
Ator | Sistema
-----|----
1. Seleciona opção de Ativar Curso. |
 | 2. Exibe lista de cursos desativados.
3. Escolhe o curso a ser ativado. |
 | 4. Exibe os dados do curso escolhido.
 | 5. Pede uma confirmação da ativação do curso.
6. Confirma ativação do curso. |
 | 7. Informa a ativação do curso. 

##### 4.3 Fluxo de Exceção

#### 5. Requisitos Especiais
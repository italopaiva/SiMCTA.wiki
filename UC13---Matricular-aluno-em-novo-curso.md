# **Especificação de caso de Uso - Matricular aluno em novo curso**

##  ***SiMCTA***

### **Versão 1.0**

### Histórico da Revisão
Data|Versão|Descrição|Autor
-----|------|---------|-------
09/10/2015| 1.0 | Especificação do caso de uso | Edson Gomes

#### 1. Caso de Uso: UC13 - Matricular Aluno em novo curso

##### 1.1 Breve Descrição
Este caso de uso permite ao Funcionário cadastrar um aluno já matriculado em um novo curso.

##### 1.2 Escopo
Sistema SiMCTA
##### 1.3 Nível
Objetivo do usuário
##### 1.4 Ator Principal
Funcionário: representa o Secretário e o Diretor. 

#### 2. Pré-Condições
Usuário já encontrou o aluno por meio do Caso de Uso Consultar Aluno.

#### 3. Pós-Condições
Não há.

#### 4. Fluxo de Eventos
##### 4.1 Fluxo Básico
Ator | Sistema
-----|----
 1. Seleciona opção que permite matricular aluno em um novo curso.| 
 | 2. Sistema exibe os cursos disponíveis para matrícula.
 3. Escolhe o(s) curso(s) e confirma a matrícula.[FE01] |
 | 4. Exibe mensagem confirmando a matrícula.

##### 4.2 Fluxo de Exceção

**FE01**- Matrícula não realizada

O sistema exibe uma mensagem informando que a matrícula não pode ser efetuada em razão de algum erro. 
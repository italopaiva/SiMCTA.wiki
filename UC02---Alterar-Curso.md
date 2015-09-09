# **Especificação de caso de Uso - Alterar Curso**

##  ***SiMCTA***
   
### **Versão 1.0**

### Histórico da Revisão
Data|Versão|Descrição|Autor
-----|------|---------|-------
08/09/2015| 1.0 | Modelagem inicial do caso de uso | Edson Gomes e Hugo Martins

#### 1. Caso de Uso: UC02 - Alterar Curso

##### 1.1 Breve Descrição
Este caso de uso tem a finalidade de alterar um curso já cadastrado.

##### 1.2 Escopo
Sistema SiMCTA
##### 1.3 Nível
Objetivo do usuário
##### 1.4 Ator Principal
Funcionário
##### 1.5 Interessados e Interesses
Funcionário: deseja alterar os dados dos cursos para mantê-los atualizados.

Dono da Empresa: deseja ter seus cursos sempre atualizados para melhor geri-los.

#### 2. Pré-Condições
Usuário logado e identificado.
#### 3. Pós-Condições
Pelo menos um curso já registrado.

#### 4. Fluxo de Eventos
##### 4.1 Fluxo Básico
Ator | Sistema
-----|----
1. Seleciona opção de Alterar Curso. |
 | 2. Exibe lista de cursos cadastrados.
3. Escolhe o curso a ser alterado. |
 | 4. Exibe formulário já preenchido com os dados do curso escolhido.
5. Preenche o formulário e solicita a alteração dos dados. [RN04](Regras-de-negócio#cursos) |
 | 4. Verifica os dados informados.
 | 5. Altera os dados do curso.
 | 6. Informa que o curso foi alterado.

##### 4.2 Fluxos Alternativos
##### 4.3 Fluxo de Exceção

#### 5. Requisitos Especiais

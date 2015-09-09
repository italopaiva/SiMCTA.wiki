# **Especificação de caso de Uso - Excluir Curso**

##  ***SiMCTA***
   
### **Versão 1.0**

### Histórico da Revisão
Data|Versão|Descrição|Autor
-----|------|---------|-------
08/09/2015| 1.0 | Modelagem inicial do caso de uso | Edson Gomes e Hugo Martins

#### 1. Caso de Uso: UC03 - Consultar Curso

##### 1.1 Breve Descrição
Este caso de uso tem a finalidade de excluir um curso.

##### 1.2 Escopo
Sistema SiMCTA
##### 1.3 Nível
Objetivo do usuário
##### 1.4 Ator Principal
Funcionário
##### 1.5 Interessados e Interesses
Funcionário: deseja excluir um curso cadastrado para manter o catálogo de cursos sempre atualizados.

Dono da Empresa: deseja ter seus cursos sempre atualizados para melhor geri-los.

#### 2. Pré-Condições
Usuário logado e identificado.
#### 3. Pós-Condições
Pelo menos um curso já registrado.

#### 4. Fluxo de Eventos
##### 4.1 Fluxo Básico
Ator | Sistema
-----|----
1. Seleciona opção de Excluir Curso. |
 | 2. Exibe lista de cursos cadastrados.
3. Escolhe o curso a ser excluído. |
 | 4. Exibe os dados do curso escolhido.
 | 5. Pede uma confirmação da exclusão do curso.
6. Confirma exclusão do curso. |
 | 7. Informa a exclusão do curso. [RN05](Regras-de-negócio#cursos)

##### 4.2 Fluxos Alternativos
##### 4.3 Fluxo de Exceção

#### 5. Requisitos Especiais
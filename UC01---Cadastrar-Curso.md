# **Especificação de caso de Uso - Cadastrar Curso**

##  ***SiMCTA***
   
### **Versão 1.0**

### Histórico da Revisão
Data|Versão|Descrição|Autor
-----|------|---------|-------
08/09/2015| 1.0 | Modelagem inicial do caso de uso | Edson Gomes e Hugo Martins

#### 1. Caso de Uso: UC01 - Cadastrar Curso

##### 1.1 Breve Descrição
Este caso de uso permite ao funcionário cadastrar um novo curso para manter os dados dos cursos existentes da escola no sistema.

##### 1.2 Escopo
Sistema SiMCTA
##### 1.3 Nível
Objetivo do usuário
##### 1.4 Ator Principal
Funcionário
##### 1.5 Interessados e Interesses
Funcionário: deseja cadastrar as informações dos curso para melhorar e organizar seu trabalho.

Dono da Empresa: deseja ter seus cursos catalogados para melhor geri-los.

#### 2. Pré-Condições
Usuário logado e identificado.
#### 3. Pós-Condições
Novo curso registrado.

#### 4. Fluxo de Eventos
##### 4.1 Fluxo Básico
Ator | Sistema
-----|----
1. Seleciona opção de Cadastrar Curso. |
 | 2. Exibe formulário para preenchimento dos dados do curso. [RN01](Regras-de-negócio#cursos)
3. Preenche o formulário e solicita o registro dos dados. |
 | 4. Verifica os dados informados.
 | 5. Registra os dados do curso. [RN02](Regras-de-negócio#cursos)
 | 6. Informa que o curso foi registrado.

##### 4.2 Fluxos Alternativos
##### 4.3 Fluxo de Exceção

#### 5. Requisitos Especiais



 
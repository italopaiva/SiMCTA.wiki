# **Especificação de caso de Uso - Alterar Aluno**

##  ***SiMCTA***
   
### **Versão 1.0**

### Histórico da Revisão
Data|Versão|Descrição|Autor
-----|------|---------|-------
08/10/15| 1.0 | Criação do documento | Hugo Martins

#### 1. Caso de Uso: UC10 - Alterar Aluno

##### 1.1 Breve Descrição

Este caso de uso permite ao Diretor alterar as informações de um aluno para manter atualizada as informações do aluno no sistema.

##### 1.2 Escopo
Sistema SiMCTA
##### 1.3 Nível
Objetivo do usuário
##### 1.4 Ator Principal
Diretor.
#### 2. Pré-Condições

O Diretor deve estar corretamente autenticado no sistema.

#### 3. Pós-Condições
As informações desejadas do aluno devem ter sido alteradas com sucesso.
#### 4. Fluxo de Eventos
##### 4.1 Fluxo Básico
Ator | Sistema
-----|----
1. Seleciona opção que permite a alteração dos dados do aluno. |
 | 2. Exibe os dados atuais do aluno escolhido.
3. Preenche os novos dados e solicita a alteração dos dados do aluno. [ [RN13] ](Regras-de-negócio#alunos) |
 | 4. Verifica os dados informados. [ [RN09] [RN13] ](Regras-de-negócio#alunos)[FE01]
 | 5. Altera os dados do aluno.
 | 6. Informa que o aluno foi alterado.

##### 4.2 Fluxos Alternativos

Não há fluxos alternativos.

##### 4.3 Fluxo de Exceção

**FE01** - No passo 4 do fluxo principal o sistema verifica os dados informados. Caso algum campo não atenda à Regra de Negócio [RN09 e RN13](Regras-de-negócio#alunos), o sistema exibe uma mensagem informando o erro ocorrido e volta ao passo 2 do fluxo principal.

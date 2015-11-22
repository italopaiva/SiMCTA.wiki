# **Especificação de Caso de Uso - Alterar senha do diretor**

##  ***SiMCTA***

### **Versão 1.0**

### Histórico da Revisão
Data|Versão|Descrição|Autor
-----|------|---------|-------
22/11/2015| 1.0 | Especificação do caso de uso | Ítalo Paiva

#### 1. Caso de Uso: UC23 - Alterar senha do diretor

##### 1.1 Breve Descrição

Este caso de uso permite que o Diretor altere sua senha pessoal para mantê-la sempre atualizada.

##### 1.2 Escopo
Sistema SiMCTA

##### 1.3 Nível
Objetivo do usuário

##### 1.4 Ator Principal
Diretor. 

#### 2. Pré-Condições

Uma senha inicial deve estar registrada.

#### 3. Pós-Condições

A nova senha deve estar ativa e funcionando.

#### 4. Fluxo de Eventos
##### 4.1 Fluxo Básico
Ator | Sistema
-----|----
1. Seleciona a opção que permite a troca de senha. |
 | 2. Solicita autenticação do diretor por meio da senha atual.
3. Informa a senha e confirma.|
 | 4. Valida a senha informada. [\[RN28\]](Regras-de-negócio#autentica%C3%A7%C3%A3o-do-diretor)[FE01]
 | 5. Apresenta os campos "Senha atual" e "Nova senha" para preenchimento.
6. Preenche os dados e solicita a alteração da senha.|
 | 7. Valida a senha atual e atualiza a senha. [\[RN28\]](Regras-de-negócio#autentica%C3%A7%C3%A3o-do-diretor)[FE02]
 | 8. Informa que a senha foi alterada com sucesso. 

##### 4.2 Fluxo de Exceção

**FE01**: No passo 4 do fluxo principal o sistema valida a senha informada. Caso a senha divirja da registrada, o sistema informa o ocorrido e volta ao passo 2 do fluxo principal.

**FE02**: No passo 7 do fluxo principal o sistema valida as senhas informadas seguindo a [\[RN28\]](Regras-de-negócio#autentica%C3%A7%C3%A3o-do-diretor). Caso a senha divirja da registrada ou o tamanho seja inválido, o sistema informa o ocorrido e volta ao passo 5 do fluxo principal.

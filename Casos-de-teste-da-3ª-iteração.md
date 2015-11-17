### **Versão 1.2**

### Histórico da Revisão
Data|Versão|Descrição|Autor
-----|------|---------|-------
10/09/2015|1.0|Criação do documento| Hugo Martins

* ###[UC09: Matricular Aluno](UC09---Matricular-Aluno)
  * ####**CT028_00:** Cadastrar aluno com todos os dados preenchidos corretamente.
    **Descrição:** Este caso de teste tem por objetivo testar se o sistema está cadastrando corretamente   um aluno quando todos os campos são preenchidos corretamente.

    **Pré-condições:** Todos os campos preenchidos corretamente.

    **Pós-condições:** O sistema exibirá uma mensagem indicando que o aluno foi cadastrado com sucesso.

    **Dados requeridos:** nome do aluno, CPF do aluno, RG do aluno (órgão emissor, unidade federativa), data de nascimento do aluno, endereço do aluno (logradouro, número, cidade, cep), ao menos um número de telefone, nome do mãe do aluno.

  * ####**CT029_00:** Cadastrar aluno sem o preenchimento do campo do nome do aluno.
    **Descrição:** Este caso de teste tem por objetivo testar se o sistema está permitindo o cadastro do aluno com o campo do nome do aluno em branco.

    **Pré-condições:**Campo do nome do aluno em branco e os demais campos preenchidos corretamente.

    **Pós-condições:** O sistema exibirá uma mensagem indicando que o aluno não foi cadastrado com sucesso, pois existe um ou mais campos em branco.

    **Dados requeridos:** CPF do aluno, RG do aluno (órgão emissor, unidade federativa), data de nascimento do aluno, endereço do aluno (logradouro, número, cidade, cep), ao menos um número de telefone, nome do mãe do aluno.

  * ####**CT030_00:** Cadastrar aluno sem o preenchimento do campo do CPF do aluno.
    **Descrição:** Este caso de teste tem por objetivo testar se o sistema está permitindo o cadastro do aluno com o campo do CPF do aluno em branco.

    **Pré-condições:**Campo do CPF do aluno em branco e os demais campos preenchidos corretamente.

    **Pós-condições:** O sistema exibirá uma mensagem indicando que o aluno não foi cadastrado com sucesso, pois existe um ou mais campos em branco.

    **Dados requeridos:** nome do aluno, RG do aluno (órgão emissor, unidade federativa), data de nascimento do aluno, endereço do aluno (logradouro, número, cidade, cep), ao menos um número de telefone, nome do mãe do aluno.

  * ####**CT031_00:** Cadastrar aluno sem o preenchimento do campo do RG do aluno.
    **Descrição:** Este caso de teste tem por objetivo testar se o sistema está permitindo o cadastro do aluno com o campo do RG do aluno em branco.

    **Pré-condições:**Campo do RG do aluno em branco e os demais campos preenchidos corretamente.

    **Pós-condições:** O sistema exibirá uma mensagem indicando que o aluno não foi cadastrado com sucesso, pois existe um ou mais campos em branco.


    **Dados requeridos:** nome do aluno,CPF do aluno, órgão emissor, unidade federativa, data de nascimento do aluno, endereço do aluno (logradouro, número, cidade, cep), ao menos um número de telefone, nome do mãe do aluno.

  * ####**CT032_00:** Cadastrar aluno sem o preenchimento do campo do órgão emissor.
    **Descrição:** Este caso de teste tem por objetivo testar se o sistema está permitindo o cadastro do aluno com o campo do órgão emissor em branco.

    **Pré-condições:**Campo do órgão emissor em branco e os demais campos preenchidos corretamente.

    **Pós-condições:** O sistema exibirá uma mensagem indicando que o aluno não foi cadastrado com sucesso, pois existe um ou mais campos em branco.

    **Dados requeridos:** nome do aluno,CPF do aluno, RG do aluno, unidade federativa, data de nascimento do aluno, endereço do aluno (logradouro, número, cidade, cep), ao menos um número de telefone, nome do mãe do aluno.

  * ####**CT033_00:** Cadastrar aluno sem o preenchimento do campo da unidade federativa.
    **Descrição:** Este caso de teste tem por objetivo testar se o sistema está permitindo o cadastro do aluno com o campo da unidade federativa em branco.

    **Pré-condições:**Campo da unidade federativa em branco e os demais campos preenchidos corretamente.

    **Pós-condições:** O sistema exibirá uma mensagem indicando que o aluno não foi cadastrado com sucesso, pois existe um ou mais campos em branco.

    **Dados requeridos:** nome do aluno,CPF do aluno, RG do aluno, órgão emissor, data de nascimento do aluno, endereço do aluno (logradouro, número, cidade, cep), ao menos um número de telefone, nome do mãe do aluno.

  * ####**CT034_00:** Cadastrar aluno sem o preenchimento do campo da data de nascimento do aluno.
    **Descrição:** Este caso de teste tem por objetivo testar se o sistema está permitindo o cadastro do aluno com o campo da data de nascimento do aluno em branco.

    **Pré-condições:**Campo da data de nascimento do aluno em branco e os demais campos preenchidos corretamente.

    **Pós-condições:** O sistema exibirá uma mensagem indicando que o aluno não foi cadastrado com sucesso, pois existe um ou mais campos em branco.

    **Dados requeridos:** nome do aluno, CPF do aluno, RG do aluno (órgão emissor, unidade federativa), endereço do aluno (logradouro, número, cidade, cep), ao menos um número de telefone, nome do mãe do aluno.

  * ####**CT035_00:** Cadastrar aluno sem o preenchimento do campo logradouro.
    **Descrição:** Este caso de teste tem por objetivo testar se o sistema está permitindo o cadastro do aluno com o campo logradouro em branco.

    **Pré-condições:**Campo logradouro em branco e os demais campos preenchidos corretamente.

    **Pós-condições:** O sistema exibirá uma mensagem indicando que o aluno não foi cadastrado com sucesso, pois existe um ou mais campos em branco.

    **Dados requeridos:** nome do aluno, CPF do aluno, RG do aluno (órgão emissor, unidade federativa), data de nascimento do aluno, número do logradouro, cidade, cep), ao menos um número de telefone, nome do mãe do aluno.

  * ####**CT036_00:** Cadastrar aluno sem o preenchimento do campo do número do logradouro.
    **Descrição:** Este caso de teste tem por objetivo testar se o sistema está permitindo o cadastro do aluno com o campo do número do logradouro em branco.

    **Pré-condições:**Campo do número do logradouro em branco e os demais campos preenchidos corretamente.

    **Pós-condições:** O sistema exibirá uma mensagem indicando que o aluno não foi cadastrado com sucesso, pois existe um ou mais campos em branco.

    **Dados requeridos:** nome do aluno, CPF do aluno, RG do aluno (órgão emissor, unidade federativa), data de nascimento do aluno, logradouro (cidade, cep), ao menos um número de telefone, nome do mãe do aluno.

  * ####**CT037_00:** Cadastrar aluno sem o preenchimento do campo da cidade.
    **Descrição:** Este caso de teste tem por objetivo testar se o sistema está permitindo o cadastro do aluno com o campo da cidade em branco.

    **Pré-condições:**Campo da cidade. em branco e os demais campos preenchidos corretamente.

    **Pós-condições:** O sistema exibirá uma mensagem indicando que o aluno não foi cadastrado com sucesso, pois existe um ou mais campos em branco.

    **Dados requeridos:** nome do aluno, CPF do aluno, RG do aluno (órgão emissor, unidade federativa), data de nascimento do aluno, logradouro (número, cep), ao menos um número de telefone, nome do mãe do aluno.

  * ####**CT038_00:** Cadastrar aluno sem o preenchimento do campo do cep.
    **Descrição:** Este caso de teste tem por objetivo testar se o sistema está permitindo o cadastro do aluno com o campo do cep em branco.

    **Pré-condições:**Campo do cep em branco e os demais campos preenchidos corretamente.

    **Pós-condições:** O sistema exibirá uma mensagem indicando que o aluno não foi cadastrado com sucesso, pois existe um ou mais campos em branco.

    **Dados requeridos:** nome do aluno, CPF do aluno, RG do aluno (órgão emissor, unidade federativa), data de nascimento do aluno, logradouro (número, cidade), ao menos um número de telefone, nome do mãe do aluno.

  * ####**CT038_00:** Cadastrar aluno sem o preenchimento de ao menos um número de telefone.
    **Descrição:** Este caso de teste tem por objetivo testar se o sistema está permitindo o cadastro do aluno com nenhum campo de telefone preenchido.

    **Pré-condições:**Campo do cep em branco e os demais campos preenchidos corretamente.

    **Pós-condições:** O sistema exibirá uma mensagem indicando que o aluno não foi cadastrado com sucesso, pois existe um ou mais campos em branco.

    **Dados requeridos:** nome do aluno, CPF do aluno, RG do aluno (órgão emissor, unidade federativa), data de nascimento do aluno, logradouro (número, cidade), nome do mãe do aluno.

  * ####**CT039_00:** Cadastrar aluno sem o preenchimento do campo do nome da mãe do aluno.
    **Descrição:** Este caso de teste tem por objetivo testar se o sistema está permitindo o cadastro do aluno com o campo do nome da mãe do aluno em branco.

    **Pré-condições:**Campo do nome da mãe do aluno em branco e os demais campos preenchidos corretamente.

    **Pós-condições:** O sistema exibirá uma mensagem indicando que o aluno não foi cadastrado com sucesso, pois existe um ou mais campos em branco.

    **Dados requeridos:** nome do aluno, CPF do aluno, RG do aluno (órgão emissor, unidade federativa), data de nascimento do aluno, logradouro (número, cidade, cep).


* ### [UC10: Alterar Aluno](UC10---Alterar-Aluno)
  * #### **CT040_00:** Alterar nome do aluno.
    **Descrição:** Esse caso de teste tem por objetivo testar se o sistema está permitindo a alteração do nome do aluno.

    **Pré-condições:** Opção de alterar aluno ter sido selecionada.

    **Pós-condições:** O sistema deve exibir uma mensagem informando que o aluno foi alterado com sucesso.

    **Dados requeridos:** Nome do aluno.

  * #### **CT041_00:** Alterar data de nascimento do aluno.
    **Descrição:** Esse caso de teste tem por objetivo testar se o sistema está permitindo a alteração da data de nascimento do aluno.

    **Pré-condições:** Opção de alterar aluno ter sido selecionada.

    **Pós-condições:** O sistema deve exibir uma mensagem informando que o aluno foi alterado com sucesso.

    **Dados requeridos:** Data de nascimento do aluno.

  * #### **CT042_00:** Alterar telefone do aluno.
    **Descrição:** Esse caso de teste tem por objetivo testar se o sistema está permitindo a alteração do telefone do aluno.

    **Pré-condições:** Opção de alterar aluno ter sido selecionada.

    **Pós-condições:** O sistema deve exibir uma mensagem informando que o aluno foi alterado com sucesso.

    **Dados requeridos:** telefone do aluno.

  * #### **CT045_00:** Alterar logradouro.
    **Descrição:** Esse caso de teste tem por objetivo testar se o sistema está permitindo a alteração do logradouro do aluno.

    **Pré-condições:** Opção de alterar aluno ter sido selecionada.

    **Pós-condições:** O sistema deve exibir uma mensagem informando que o aluno foi alterado com sucesso.

    **Dados requeridos:** logradouro.



  * #### **CT046_00:** Alterar número do logradouro do aluno.
    **Descrição:** Esse caso de teste tem por objetivo testar se o sistema está permitindo a alteração do número do logradouro do aluno.

    **Pré-condições:** Opção de alterar aluno ter sido selecionada.

    **Pós-condições:** O sistema deve exibir uma mensagem informando que o aluno foi alterado com sucesso.

    **Dados requeridos:** número do logradouro do aluno.

  * #### **CT047_00:** Alterar cidade do aluno.
    **Descrição:** Esse caso de teste tem por objetivo testar se o sistema está permitindo a alteração da cidade do aluno.

    **Pré-condições:** Opção de alterar aluno ter sido selecionada.

    **Pós-condições:** O sistema deve exibir uma mensagem informando que o aluno foi alterado com sucesso.

    **Dados requeridos:** cidade do aluno.

  * #### **CT048_00:** Alterar cep.
    **Descrição:** Esse caso de teste tem por objetivo testar se o sistema está permitindo a alteração do cep do aluno.

    **Pré-condições:** Opção de alterar aluno ter sido selecionada.

    **Pós-condições:** O sistema deve exibir uma mensagem informando que o aluno foi alterado com sucesso.

    **Dados requeridos:** cep.

  * #### **CT048_00:** Alterar nome do pai do aluno.
    **Descrição:** Esse caso de teste tem por objetivo testar se o sistema está permitindo a alteração do nome do pai do aluno.

    **Pré-condições:** Opção de alterar aluno ter sido selecionada.

    **Pós-condições:** O sistema deve exibir uma mensagem informando que o aluno foi alterado com sucesso.

    **Dados requeridos:** nome do pai do aluno.

  * #### **CT048_00:** Alterar nome da mãe do aluno.
    **Descrição:** Esse caso de teste tem por objetivo testar se o sistema está permitindo a alteração do nome da mãe do aluno.

    **Pré-condições:** Opção de alterar aluno ter sido selecionada.

    **Pós-condições:** O sistema deve exibir uma mensagem informando que o aluno foi alterado com sucesso.

    **Dados requeridos:** nome da mãe do aluno.

* ### [UC11: Consultar Aluno](UC11---Consultar-Aluno)
  * #### **CT049_00:** Consultar aluno
    **Descrição:** Este caso de teste tem por objetivo testar se o sistema está pesquisando corretamente o aluno pelo nome.

    **Pré-condições:** Campo de consulta preenchido e a opção de consulta selecionada.

    **Pós-condições:** O sistema deve exibir uma pesquisa com os resultados encontrados.

    **Dados requeridos:** Campo de consulta.

  * #### **CT050_00:** Consultar aluno com o campo de consulta vazio
    **Descrição:** Este caso de teste tem por objetivo testar se o sistema está permitindo a consulta de alunos quando o campo de consulta estiver vazio.

    **Pré-condições:** Opção de consulta selecionada.

    **Pós-condições:** O sistema deve exibir uma mensagem informando que não foi possível realizar a consulta, pois o campo de consulta está vazio.

    **Dados requeridos:** Nenhum.

* ### [UC12: Alterar Status do Aluno](UC12---%20Alterar-Status-do-aluno)
  * #### **CT051_00:** Ativar aluno.
    **Descrição:** Este caso de teste tem por objetivo testar se o sistema está ativando aluno no sistema.

    **Pré-condições:** Aluno desejado ter sido selecionado e a opção de ativar aluno ter sido selecionada.

    **Pós-condições:** O sistema deve ativar o aluno selecionado do sistema.

    **Dados requeridos:** Nenhum.

  * #### **CT052_00:** Desativar aluno.
    **Descrição:** Este caso de teste tem por objetivo testar se o sistema está desativando aluno no sistema.

    **Pré-condições:** Aluno desejado ter sido selecionado e a opção de desativar aluno ter sido selecionada.

    **Pós-condições:** O sistema deve desativar o aluno selecionado do sistema.

    **Dados requeridos:** Nenhum.

* ### [UC13: Matricular Aluno em NOvo Curso](UC13---Matricular-aluno-em-novo-curso)
  * #### **CT053_00:** Matricular Aluno.
    **Descrição:** Este caso de teste tem por objetivo testar se o sistema está matriculando o aluno no novo curso.

    **Pré-condições:** Os cursos desejados devem ter sido selecionados.

    **Pós-condições:** O sistema deve matricular o aluno aos cursos selecionados.

    **Dados requeridos:** Nenhum.

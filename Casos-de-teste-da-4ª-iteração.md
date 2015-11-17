### **Versão 1.3**

### Histórico da Revisão
Data|Versão|Descrição|Autor
-----|------|---------|-------
15/10/2015|1.0|Criação do documento| Hugo Martins

* ###[UC14: Cadastrar Professor](UC14--Cadastrar-Professor)
  * ####**CT054_00:** Cadastrar professor com todos os dados preenchidos corretamente.
    **Descrição:** Este caso de teste tem por objetivo testar se o sistema está cadastrando corretamente   um professor quando todos os campos são preenchidos corretamente.

    **Pré-condições:** Todos os campos preenchidos corretamente.

    **Pós-condições:** O sistema exibirá uma mensagem indicando que o professor foi cadastrado com sucesso.

    **Dados requeridos:** nome do professor, CPF do professor, RG do professor (número do RG, órgão emissor, unidade federativa (UF)), data de nascimento do professor, endereço do professor (logradouro, número, cidade, cep), ao menos um número de telefone, nome do mãe do professor e qualificação profissional.

  * ####**CT055_00:** Cadastrar professor sem o preenchimento do campo no nome do professor.
    **Descrição:** Este caso de teste tem por objetivo testar se o sistema está permitindo o cadastro do professor com o campo do nome do professor em branco.

    **Pré-condições:** Campo do nome do professor em branco e os demais campos preenchidos corretamente.

    **Pós-condições:** O sistema exibirá uma mensagem indicando que o professor não foi cadastrado com sucesso, pois existe um ou mais campos em branco.

    **Dados requeridos:** CPF do professor, RG do professor (número do RG, órgão emissor, unidade federativa (UF)), data de nascimento do professor, endereço do professor (logradouro, número, cidade, cep), ao menos um número de telefone, nome do mãe do professor e qualificação profissional.

  * ####**CT056_00:** Cadastrar professor sem o preenchimento do campo do CPF do professor.
    **Descrição:** Este caso de teste tem por objetivo testar se o sistema está permitindo o cadastro do professor com o campo do CPF do professor em branco.

    **Pré-condições:** Campo do CPF do professor em branco e os demais campos preenchidos corretamente.

    **Pós-condições:** O sistema exibirá uma mensagem indicando que o professor não foi cadastrado com sucesso, pois existe um ou mais campos em branco.

    **Dados requeridos:** Nome do professor, RG do professor (número do RG, órgão emissor, unidade federativa (UF)), data de nascimento do professor, endereço do professor (logradouro, número, cidade, cep), ao menos um número de telefone, nome do mãe do professor e qualificação profissional.

  * ####**CT057_00:** Cadastrar professor sem o preenchimento do campo do número do RG do professor.
    **Descrição:** Este caso de teste tem por objetivo testar se o sistema está permitindo o cadastro do professor com o campo do número do RG do professor em branco.

    **Pré-condições:** Campo do número do RG do professor em branco e os demais campos preenchidos corretamente.

    **Pós-condições:** O sistema exibirá uma mensagem indicando que o professor não foi cadastrado com sucesso, pois existe um ou mais campos em branco.

    **Dados requeridos:** Nome do professor,CPF do professor, RG do professor (órgão emissor, unidade federativa (UF)), data de nascimento do professor, endereço do professor (logradouro, número, cidade, cep), ao menos um número de telefone, nome do mãe do professor e qualificação profissional.

  * ####**CT058_00:** Cadastrar professor sem o preenchimento do campo do órgão emissor do professor.
    **Descrição:** Este caso de teste tem por objetivo testar se o sistema está permitindo o cadastro do professor com o campo do órgão emissor do professor em branco.

    **Pré-condições:** Campo do órgão emissor do professor em branco e os demais campos preenchidos corretamente.

    **Pós-condições:** O sistema exibirá uma mensagem indicando que o professor não foi cadastrado com sucesso, pois existe um ou mais campos em branco.

    **Dados requeridos:** Nome do professor,CPF do professor, RG do professor (número do RG, unidade federativa (UF)), data de nascimento do professor, endereço do professor (logradouro, número, cidade, cep), ao menos um número de telefone, nome do mãe do professor e qualificação profissional.

  * ####**CT059_00:** Cadastrar professor sem o preenchimento do campo da unidade federativa do RG do professor.
    **Descrição:** Este caso de teste tem por objetivo testar se o sistema está permitindo o cadastro do professor com a unidade federativa do RG do professor em branco.

    **Pré-condições:** Campo da unidade federativa do RG do professor em branco e os demais campos preenchidos corretamente.

    **Pós-condições:** O sistema exibirá uma mensagem indicando que o professor não foi cadastrado com sucesso, pois existe um ou mais campos em branco.

    **Dados requeridos:** Nome do professor,CPF do professor, RG do professor (número do RG, órgão emissor), data de nascimento do professor, endereço do professor (logradouro, número, cidade, cep), ao menos um número de telefone, nome do mãe do professor e qualificação profissional.

  * ####**CT060_00:** Cadastrar professor sem o preenchimento do campo da data de nascimento do professor.
    **Descrição:** Este caso de teste tem por objetivo testar se o sistema está permitindo o cadastro do professor com a data de nascimento do professor em branco.

    **Pré-condições:** Campo da data de nascimento do professor em branco e os demais campos preenchidos corretamente.

    **Pós-condições:** O sistema exibirá uma mensagem indicando que o professor não foi cadastrado com sucesso, pois existe um ou mais campos em branco.

    **Dados requeridos:** Nome do professor,CPF do professor, RG do professor (número do RG, órgão emissor, unidade federativa), endereço do professor (logradouro, número, cidade, cep), ao menos um número de telefone, nome do mãe do professor e qualificação profissional.

  * ####**CT061_00:** Cadastrar professor sem o preenchimento do campo do logradouro endereço do professor.
    **Descrição:** Este caso de teste tem por objetivo testar se o sistema está permitindo o cadastro do professor com campo do logradouro endereço do professor em branco.

    **Pré-condições:** Campo do logradouro endereço do professor em branco e os demais campos preenchidos corretamente.

    **Pós-condições:** O sistema exibirá uma mensagem indicando que o professor não foi cadastrado com sucesso, pois existe um ou mais campos em branco.

    **Dados requeridos:** Nome do professor,CPF do professor, RG do professor (número do RG, órgão emissor, unidade federativa), data de nascimento, endereço do professor (número, cidade, cep), ao menos um número de telefone, nome do mãe do professor e qualificação profissional.

  * ####**CT062_00:** Cadastrar professor sem o preenchimento do campo do número do endereço do professor.
    **Descrição:** Este caso de teste tem por objetivo testar se o sistema está permitindo o cadastro do professor com campo do número do endereço do professor em branco.

    **Pré-condições:** Campo do número do endereço do professor em branco e os demais campos preenchidos corretamente.

    **Pós-condições:** O sistema exibirá uma mensagem indicando que o professor não foi cadastrado com sucesso, pois existe um ou mais campos em branco.

    **Dados requeridos:** Nome do professor,CPF do professor, RG do professor (número do RG, órgão emissor, unidade federativa), data de nascimento, endereço do professor (logradouro, cidade, cep), ao menos um número de telefone, nome do mãe do professor e qualificação profissional.

  * ####**CT063_00:** Cadastrar professor sem o preenchimento do campo da cidade do professor.
    **Descrição:** Este caso de teste tem por objetivo testar se o sistema está permitindo o cadastro do professor com campo da cidade do professor em branco.

    **Pré-condições:** Campo da cidade do professor em branco e os demais campos preenchidos corretamente.

    **Pós-condições:** O sistema exibirá uma mensagem indicando que o professor não foi cadastrado com sucesso, pois existe um ou mais campos em branco.

    **Dados requeridos:** Nome do professor,CPF do professor, RG do professor (número do RG, órgão emissor, unidade federativa), data de nascimento, endereço do professor (logradouro, número, cep), ao menos um número de telefone, nome do mãe do professor e qualificação profissional.

  * ####**CT064_00:** Cadastrar professor sem o preenchimento do campo do cep do professor.
    **Descrição:** Este caso de teste tem por objetivo testar se o sistema está permitindo o cadastro do professor com campo do cep do professor em branco.

    **Pré-condições:** Campo do cep do professor em branco e os demais campos preenchidos corretamente.

    **Pós-condições:** O sistema exibirá uma mensagem indicando que o professor não foi cadastrado com sucesso, pois existe um ou mais campos em branco.

    **Dados requeridos:** Nome do professor,CPF do professor, RG do professor (número do RG, órgão emissor, unidade federativa), data de nascimento, endereço do professor (logradouro, número, cidade), ao menos um número de telefone, nome do mãe do professor e qualificação profissional.

  * ####**CT065_00:** Cadastrar professor sem o preenchimento de ao menos um número de telefone do professor.
    **Descrição:** Este caso de teste tem por objetivo testar se o sistema está permitindo o cadastro do professor com campo dos telefones do professor em branco.

    **Pré-condições:** Campo dos telefones do professor em branco e os demais campos preenchidos corretamente.

    **Pós-condições:** O sistema exibirá uma mensagem indicando que o professor não foi cadastrado com sucesso, pois existe um ou mais campos em branco.

    **Dados requeridos:** Nome do professor,CPF do professor, RG do professor (número do RG, órgão emissor, unidade federativa), data de nascimento, endereço do professor (logradouro, número, cidade, cep), nome do mãe do professor e qualificação profissional.

  * ####**CT066_00:** Cadastrar professor sem o preenchimento do nome do mãe do professor.
    **Descrição:** Este caso de teste tem por objetivo testar se o sistema está permitindo o cadastro do professor com campo do nome do mãe do professor em branco.

    **Pré-condições:** Campo do nome do mãe do professor em branco e os demais campos preenchidos corretamente.

    **Pós-condições:** O sistema exibirá uma mensagem indicando que o professor não foi cadastrado com sucesso, pois existe um ou mais campos em branco.

    **Dados requeridos:** Nome do professor,CPF do professor, RG do professor (número do RG, órgão emissor, unidade federativa), data de nascimento, endereço do professor (logradouro, número, cidade, cep) e qualificação profissional.

  * ####**CT067_00:** Cadastrar professor sem o preenchimento da qualificação profissional do professor.
    **Descrição:** Este caso de teste tem por objetivo testar se o sistema está permitindo o cadastro do professor com campo da qualificação profissional do professor em branco.

    **Pré-condições:** Campo da qualificação profissional do professor em branco e os demais campos preenchidos corretamente.

    **Pós-condições:** O sistema exibirá uma mensagem indicando que o professor não foi cadastrado com sucesso, pois existe um ou mais campos em branco.

    **Dados requeridos:** Nome do professor,CPF do professor, RG do professor (número do RG, órgão emissor, unidade federativa), data de nascimento, endereço do professor (logradouro, número, cidade, cep) e nome da mãe.

* ###[UC15: Alterar Professor](UC15---Alterar-Professor)
  * #### **CT068_00:** Alterar nome do professor.
    **Descrição:** Esse caso de teste tem por objetivo testar se o sistema está permitindo a alteração do nome do professor.

    **Pré-condições:** Opção de alterar professor ter sido selecionada.

    **Pós-condições:** O sistema deve exibir uma mensagem informando que o professor foi alterado com sucesso.

    **Dados requeridos:** Nome do professor.

  * #### **CT069_00:** Alterar data de nascimento do professor.
    **Descrição:** Esse caso de teste tem por objetivo testar se o sistema está permitindo a alteração da data de nascimento do professor.

    **Pré-condições:** Opção de alterar professor ter sido selecionada.

    **Pós-condições:** O sistema deve exibir uma mensagem informando que o professor foi alterado com sucesso.

    **Dados requeridos:** Data de nascimento do professor.

  * #### **CT070_00:** Alterar telefone do professor.
    **Descrição:** Esse caso de teste tem por objetivo testar se o sistema está permitindo a alteração do telefone do professor.

    **Pré-condições:** Opção de alterar professor ter sido selecionada.

    **Pós-condições:** O sistema deve exibir uma mensagem informando que o professor foi alterado com sucesso.

    **Dados requeridos:** telefone do professor.

  * #### **CT071_00:** Alterar logradouro.
    **Descrição:** Esse caso de teste tem por objetivo testar se o sistema está permitindo a alteração do logradouro do professor.

    **Pré-condições:** Opção de alterar professor ter sido selecionada.

    **Pós-condições:** O sistema deve exibir uma mensagem informando que o professor foi alterado com sucesso.

    **Dados requeridos:** logradouro.



  * #### **CT072_00:** Alterar número do logradouro do professor.
    **Descrição:** Esse caso de teste tem por objetivo testar se o sistema está permitindo a alteração do número do logradouro do professor.

    **Pré-condições:** Opção de alterar professor ter sido selecionada.

    **Pós-condições:** O sistema deve exibir uma mensagem informando que o professor foi alterado com sucesso.

    **Dados requeridos:** número do logradouro do professor.

  * #### **CT073_00:** Alterar cidade do aluno.
    **Descrição:** Esse caso de teste tem por objetivo testar se o sistema está permitindo a alteração da cidade do professor.

    **Pré-condições:** Opção de alterar professor ter sido selecionada.

    **Pós-condições:** O sistema deve exibir uma mensagem informando que o professor foi alterado com sucesso.

    **Dados requeridos:** cidade do professor.

  * #### **CT074_00:** Alterar cep.
    **Descrição:** Esse caso de teste tem por objetivo testar se o sistema está permitindo a alteração do cep do professor.

    **Pré-condições:** Opção de alterar professor ter sido selecionada.

    **Pós-condições:** O sistema deve exibir uma mensagem informando que o professor foi alterado com sucesso.

    **Dados requeridos:** cep do professor.

  * #### **CT075_00:** Alterar nome do pai do professor.
    **Descrição:** Esse caso de teste tem por objetivo testar se o sistema está permitindo a alteração do nome do pai do professor.

    **Pré-condições:** Opção de alterar professor ter sido selecionada.

    **Pós-condições:** O sistema deve exibir uma mensagem informando que o professor foi alterado com sucesso.

    **Dados requeridos:** nome do pai do professor.

  * #### **CT076_00:** Alterar nome da mãe do professor.
    **Descrição:** Esse caso de teste tem por objetivo testar se o sistema está permitindo a alteração do nome da mãe do professor.

    **Pré-condições:** Opção de alterar professor ter sido selecionada.

    **Pós-condições:** O sistema deve exibir uma mensagem informando que o professor foi alterado com sucesso.

    **Dados requeridos:** nome da mãe do aluno.

* ###[UC16: Consultar Professor](UC16---Consultar-Professor)
  * #### **CT077_00:** Consultar professor.
    **Descrição:** Este caso de teste tem por objetivo testar se o sistema está pesquisando corretamente o professor pelo nome.

    **Pré-condições:** Campo de consulta preenchido e a opção de consulta selecionada.

    **Pós-condições:** O sistema deve exibir uma pesquisa com os resultados encontrados.

    **Dados requeridos:** Campo de consulta.

  * #### **CT078_00:** Consultar professor com o campo de consulta vazio
    **Descrição:** Este caso de teste tem por objetivo testar se o sistema está permitindo a consulta de professores quando o campo de consulta estiver vazio.

    **Pré-condições:** Opção de consulta selecionada.

    **Pós-condições:** O sistema deve exibir uma mensagem informando que não foi possível realizar a consulta, pois o campo de consulta está vazio.

    **Dados requeridos:** Nenhum


* ###[UC17: Alterar Status do Professor](UC17---Alterar-Status-do-Professor)
  * #### **CT079_00:** Ativar professor.
    **Descrição:** Este caso de teste tem por objetivo testar se o sistema está ativando o professor no sistema.

    **Pré-condições:** Professor desejado ter sido selecionado e a opção de ativar professor ter sido selecionada.

    **Pós-condições:** O sistema deve ativar o professor selecionado do sistema.

    **Dados requeridos:** Nenhum.

  * #### **CT080_00:** Desativar professor.
    **Descrição:** Este caso de teste tem por objetivo testar se o sistema está desativando o professor no sistema.

    **Pré-condições:** Professor desejado ter sido selecionado e a opção de desativar professor ter sido selecionada.

    **Pós-condições:** O sistema deve desativar o professor selecionado do sistema.

    **Dados requeridos:** Nenhum.

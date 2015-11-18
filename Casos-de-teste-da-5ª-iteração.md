### **Versão 1.4**

### Histórico da Revisão
Data|Versão|Descrição|Autor
-----|------|---------|-------
02/11/2015|1.0|Criação do documento| Hugo Martins

* ###[UC18: Abrir Turma](UC18---Abrir-turma)
  * ####**CT081_00:** Abrir turma com todos os dados preenchidos corretamente.
    **Descrição:** Este caso de teste tem por objetivo testar se o sistema está abrindo corretamente   uma turma quando todos os campos são preenchidos corretamente.

    **Pré-condições:** Todos os campos preenchidos corretamente.

    **Pós-condições:** O sistema exibirá uma mensagem indicando que a turma foi aberta com sucesso.

    **Dados requeridos:** nome do curso, nome do professor, turno e data de início.

  * ####**CT082_00:** Abrir turma sem o preenchimento do campo do nome do curso.
    **Descrição:** Este caso de teste tem por objetivo testar se o sistema está permitindo a abertura de uma turma com o campo do nome do curso em branco.

    **Pré-condições:** Campo do nome do curso em branco e os demais campos preenchidos corretamente.

    **Pós-condições:** O sistema exibirá uma mensagem indicando que a turma não foi aberta com sucesso, pois existe um ou mais campos em branco.

    **Dados requeridos:** nome do professor, turno e data de início.

  * ####**CT083_00:** Abrir turma sem o preenchimento do campo do nome do professor.
    **Descrição:** Este caso de teste tem por objetivo testar se o sistema está permitindo a abertura de uma turma com o campo do nome do professor em branco.

    **Pré-condições:** Campo do nome do professor em branco e os demais campos preenchidos corretamente.

    **Pós-condições:** O sistema exibirá uma mensagem indicando que a turma não foi aberta com sucesso, pois existe um ou mais campos em branco.

    **Dados requeridos:** nome do curso, turno e data de início.

  * ####**CT084_00:** Abrir turma sem o preenchimento do campo do turno.
    **Descrição:** Este caso de teste tem por objetivo testar se o sistema está permitindo a abertura de uma turma com o campo do turno em branco.

    **Pré-condições:** Campo do turno em branco e os demais campos preenchidos corretamente.

    **Pós-condições:** O sistema exibirá uma mensagem indicando que a turma não foi aberta com sucesso, pois existe um ou mais campos em branco.

    **Dados requeridos:** nome do curso,nome do professor e data de início.


  * ####**CT085_00:** Abrir turma sem o preenchimento do campo da data de início.
    **Descrição:** Este caso de teste tem por objetivo testar se o sistema está permitindo a abertura de uma turma com o campo da data de início em branco.

    **Pré-condições:** Campo da data de início em branco e os demais campos preenchidos corretamente.

    **Pós-condições:** O sistema exibirá uma mensagem indicando que a turma não foi aberta com sucesso, pois existe um ou mais campos em branco.

    **Dados requeridos:** nome do curso,nome do professor e turno.


* ###[UC19: Alterar Turma](UC19---Alterar-turma)
  * #### **CT086_00:** Alterar nome do curso.
    **Descrição:** Esse caso de teste tem por objetivo testar se o sistema está permitindo a alteração do nome do curso.

    **Pré-condições:** Opção de alterar curso ter sido selecionada.

    **Pós-condições:** O sistema deve exibir uma mensagem informando que o curso foi alterado com sucesso.

    **Dados requeridos:** Nome do curso.

   * #### **CT087_00:** Alterar nome do professor que vai ministrar o curso.
    **Descrição:** Esse caso de teste tem por objetivo testar se o sistema está permitindo a alteração do nome do professor que vai ministrar o curso.

    **Pré-condições:** Opção de alterar curso ter sido selecionada.

    **Pós-condições:** O sistema deve exibir uma mensagem informando que o curso foi alterado com sucesso.

    **Dados requeridos:** Nome do professor.

   * #### **CT088_00:** Alterar turno do curso.
    **Descrição:** Esse caso de teste tem por objetivo testar se o sistema está permitindo a alteração do turno do curso.

    **Pré-condições:** Opção de alterar curso ter sido selecionada.

    **Pós-condições:** O sistema deve exibir uma mensagem informando que o curso foi alterado com sucesso.

    **Dados requeridos:** Turno.

   * #### **CT089_00:** Alterar data de início do curso.
    **Descrição:** Esse caso de teste tem por objetivo testar se o sistema está permitindo a alteração da data de início do curso.

    **Pré-condições:** Opção de alterar curso ter sido selecionada.

    **Pós-condições:** O sistema deve exibir uma mensagem informando que o curso foi alterado com sucesso.

    **Dados requeridos:** Data de início.

* ###[UC20: Consultar Turma](UC20---Consultar-turma)
  * #### **CT090_00:** Consultar curso.
    **Descrição:** Este caso de teste tem por objetivo testar se o sistema está pesquisando corretamente o curso pelo nome.

    **Pré-condições:** Campo de consulta preenchido e a opção de consulta selecionada.

    **Pós-condições:** O sistema deve exibir uma pesquisa com os resultados encontrados.

    **Dados requeridos:** Campo de consulta.

  * #### **CT078_00:** Consultar curso com o campo de consulta vazio
    **Descrição:** Este caso de teste tem por objetivo testar se o sistema está permitindo a consulta de cursos quando o campo de consulta estiver vazio.

    **Pré-condições:** Opção de consulta selecionada.

    **Pós-condições:** O sistema deve exibir uma mensagem informando que não foi possível realizar a consulta, pois o campo de consulta está vazio.

    **Dados requeridos:** Nenhum

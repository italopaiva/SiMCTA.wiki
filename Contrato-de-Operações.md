## Contrato de Operações

### CO01
**Nome da Operação:** Matricular Aluno

**Referência Cruzada:** [Matricular Aluno](UC09---Matricular-Aluno), [Matricular aluno em novo curso](UC13---Matricular-aluno-em-novo-curso)

**Pré-condições:** Não há.

**Pós-condições:** 
* Uma instância *student* de Student (Aluno) é criada com seus dados básicos. [\[RN09\]](Regras-de-negócio#alunos)
* Uma instância *service* de Service (Serviço) é criada.
* Instâncias *package* de Package (Pacote) e/ou *course* de Course (Curso) são criadas com os pacote(s) e/ou curso(s) solicitados pelo aluno.
* Uma instância *serviceItem* de ServiceItem é criada para cada pacote e/ou curso solicitados.
* Os itens de serviço *serviceItem* são vinculados ao serviço *service*.
* O aluno *student* é vinculado ao serviço *service*.
* Uma instância *payment* de Payment (Pagamento) é criada e vinculada ao serviço *service*.
* O aluno *student* é salvo.
* O pagamento *payment* é salvo.
* O serviço *service* é salvo.

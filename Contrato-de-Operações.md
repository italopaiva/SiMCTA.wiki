## Contrato de Operações para a Iteração 3

**Nome da Operação:** Matricular Aluno

**Referência Cruzada:** [Matricular Aluno](UC09---Matricular-Aluno), [Registrar Pagamento](UC12---Registrar-Pagamento), [Matricular aluno em novo curso](UC14---Matricular-aluno-em-novo-curso)

**Pré-condições:** Não há.

**Pós-condições:** 
* Uma instância *student* de Student (Aluno) é criada com seus dados básicos. [\[RN09\]](Regras-de-negócio#alunos)
* O aluno *student* é salvo.
* Instâncias *package* de Package (Pacote) e/ou *course* de Course (Curso) são criadas com os pacote(s) e/ou curso(s) solicitados pelo aluno.
* Uma instância *service* de Service (Serviço) é criada com os pacote(s) e/ou curso(s) solicitados, vinculando os *packages* e *courses* ao serviço *service*.
* O aluno *student* é vinculado ao serviço *service*.
* O serviço *service* é salvo.
* Uma instância *enrollment* de Enrollment (Matrícula) é criada.
* O serviço contratado *service* é vinculado à matrícula *enrollment*.
* Uma instância *payment* de Payment (Pagamento) é criada e vinculada à matrícula *enrollment*.
* O pagamento *payment* é salvo.
* A matrícula *enrollment* é salva.
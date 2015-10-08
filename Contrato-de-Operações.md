## Contrato de Operações

### CO01
**Nome da Operação:** Matricular Aluno

**Referência Cruzada:** [Matricular Aluno](UC09---Matricular-Aluno), [Matricular aluno em novo curso](UC13---Matricular-aluno-em-novo-curso)

**Pré-condições:** Não há.

**Pós-condições:** 
* Uma instância *student* de Student (Aluno) é criada com seus dados básicos. [\[RN09\]](Regras-de-negócio#alunos)
* Instâncias *package* de Package (Pacote) e/ou *course* de Course (Curso) são criadas com os pacote(s) e/ou curso(s) solicitados pelo aluno.
* As instâncias *package* e *course* são vinculadas ao aluno *student*.
* Uma instância *enrollment* de Enrollment (Matrícula) é criada.
* O aluno *student* é vinculado à matrícula *enrollment*.
* Uma instância *payment* de Payment (Pagamento) é criada e vinculada à matrícula *enrollment*.
* O aluno *student* é salvo.
* O pagamento *payment* é salvo.
* A matrícula *enrollment* é salva.


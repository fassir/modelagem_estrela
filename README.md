# README — Montando o Star Schema (Foco: Professor) no Power BI

Este README descreve os passos para transformar o modelo relacional fornecido num esquema em estrela (star schema) focado na análise dos Professores, e traz exemplos de código DAX para criar as tabelas dimensão e a tabela fato dentro do Power BI (tabelas calculadas).

A estrutura do banco de dados segue a seguinte estrutura:

![1765066937444](image/README/1765066937444.png)

## Visão rápida

- Grain (granularidade) recomendado: 1 linha = um professor ministrando uma oferta de disciplina (oferta = disciplina + turma/semestre).
- Fontes (tabelas relacionais importadas no Power BI): `Departamento`, `Professor`, `Curso`, `Disciplina`, `Disciplina_Curso`, `Aluno`, `Matriculado`, `PreRequisitos*`.
- Não carregue dados individuais de alunos na fato — use agregados (ex.: `vagas_preenchidas`).

## Pré-requisitos

- Power BI Desktop (versão recente).
- Conectar/Importar as tabelas do banco: `Departamento`, `Professor`, `Curso`, `Disciplina`, `Disciplina_Curso`, `Aluno`, `Matriculado`:
  ```
  CREATE SCHEMA Universidade;
  USE Universidade;

  CREATE TABLE Departamento (
      idDepartamento INT PRIMARY KEY,
      Nome VARCHAR(45),
      Campus VARCHAR(45),
      idProfessor_coordenador INT
  );

  CREATE TABLE Professor (
      idProfessor INT PRIMARY KEY,
      Departamento_idDepartamento INT,
      FOREIGN KEY (Departamento_idDepartamento) REFERENCES Departamento(idDepartamento)
  );

  -- Coordenador do departamento é um professor
  ALTER TABLE Departamento
  ADD FOREIGN KEY (idProfessor_coordenador) REFERENCES Professor(idProfessor);

  CREATE TABLE Curso (
      idCurso INT PRIMARY KEY,
      Departamento_idDepartamento INT,
      FOREIGN KEY (Departamento_idDepartamento) REFERENCES Departamento(idDepartamento)
  );

  CREATE TABLE Disciplina (
      idDisciplina INT PRIMARY KEY,
      Professor_idProfessor INT,
      FOREIGN KEY (Professor_idProfessor) REFERENCES Professor(idProfessor)
  );

  CREATE TABLE Aluno (
      idAluno INT PRIMARY KEY
  );

  CREATE TABLE Matriculado (
      Aluno_idAluno INT,
      Disciplina_idDisciplina INT,
      PRIMARY KEY (Aluno_idAluno, Disciplina_idDisciplina),
      FOREIGN KEY (Aluno_idAluno) REFERENCES Aluno(idAluno),
      FOREIGN KEY (Disciplina_idDisciplina) REFERENCES Disciplina(idDisciplina)
  );

  CREATE TABLE Disciplina_Curso (
      Disciplina_idDisciplina INT,
      Curso_idCurso INT,
      PRIMARY KEY (Disciplina_idDisciplina, Curso_idCurso),
      FOREIGN KEY (Disciplina_idDisciplina) REFERENCES Disciplina(idDisciplina),
      FOREIGN KEY (Curso_idCurso) REFERENCES Curso(idCurso)
  );

  CREATE TABLE PreRequisitos (
      idPreRequisitos INT PRIMARY KEY
  );

  CREATE TABLE PreRequisitos_Disciplina (
      Disciplina_idDisciplina INT,
      PreRequisitos_idPreRequisitos INT,
      PRIMARY KEY (Disciplina_idDisciplina, PreRequisitos_idPreRequisitos),
      FOREIGN KEY (Disciplina_idDisciplina) REFERENCES Disciplina(idDisciplina),
      FOREIGN KEY (PreRequisitos_idPreRequisitos) REFERENCES PreRequisitos(idPreRequisitos)
  );

  ```

## Passo a passo (High level)

1. Em `Home` > `Get Data`, importe as tabelas do seu banco.
2. No painel `Model`, crie as relações conforme o diagrama relacional:

   - `Departamento[idDepartamento]` -> `Professor[Departamento_idDepartamento]`
   - `Professor[idProfessor]` -> `Departamento[idProfessor_coordenador]` (opcional)
   - `Departamento[idDepartamento]` -> `Curso[Departamento_idDepartamento]`
   - `Professor[idProfessor]` -> `Disciplina[Professor_idProfessor]`
   - `Disciplina[idDisciplina]` -> `Matriculado[Disciplina_idDisciplina]`
   - `Disciplina[idDisciplina]` -> `Disciplina_Curso[Disciplina_idDisciplina]`
   - `Curso[idCurso]` -> `Disciplina_Curso[Curso_idCurso]`
3. Marque a tabela de datas quando criada: `Modeling` > `Mark as date table` (escolher coluna `Date`).
4. Criar tabelas calculadas (DAX) para dimensões e fato — use os exemplos abaixo e adapte nomes de colunas conforme sua base.

---

## DAX: `Dim_Data` (tabela calendário)

Cole no `Modeling` > `New Table`:

```dax
Dim_Data =
ADDCOLUMNS(
    CALENDAR(DATE(2015,1,1), DATE(2030,12,31)),
    "DateKey", VALUE(FORMAT([Date],"yyyyMMdd")),
    "Day", DAY([Date]),
    "Month", MONTH([Date]),
    "Year", YEAR([Date]),
    "Quarter", QUARTER([Date]),
    "WeekOfYear", WEEKNUM([Date], 2),
    "DayOfWeek", WEEKDAY([Date], 2),
    "MonthName", FORMAT([Date], "MMMM"),
    "IsWorkday", IF(WEEKDAY([Date],2) <= 5, TRUE(), FALSE()),
    "AcademicSemester", IF(MONTH([Date]) <= 6, 1, 2),
    "AcademicYear", IF(MONTH([Date]) <= 6, CONCATENATE(YEAR([Date]), "/" & YEAR([Date])), CONCATENATE(YEAR([Date]), "/" & (YEAR([Date])+1)))
)
```

Observações:

- Ajuste o intervalo `CALENDAR` conforme seu histórico.
- `DateKey` é inteiro no formato `YYYYMMDD`.

---

## DAX: `Dim_Department`

```dax
Dim_Department =
SELECTCOLUMNS(
    DISTINCT(Departamento),
    "DepartmentKey", Departamento[idDepartamento],
    "Name", Departamento[Nome],
    "Campus", Departamento[Campus],
    "CoordinatorProfessorId", Departamento[idProfessor_coordenador]
)
```

## DAX: `Dim_Professor` (base minimal; enriquecer quando houver mais atributos)

```dax
Dim_Professor =
SELECTCOLUMNS(
    DISTINCT(Professor),
    "ProfessorKey", Professor[idProfessor],
    "DepartmentId", Professor[Departamento_idDepartamento]
)
```

## DAX: `Dim_Course`

```dax
Dim_Course =
SELECTCOLUMNS(
    DISTINCT(Curso),
    "CourseKey", Curso[idCurso],
    "DepartmentId", Curso[Departamento_idDepartamento]
)
```

## DAX: `Dim_Discipline`


```dax
Dim_Discipline =
SELECTCOLUMNS(
    DISTINCT(Disciplina),
    "DisciplineKey", Disciplina[idDisciplina],
    "ProfessorId", Disciplina[Professor_idProfessor]
)

```

## DAX `Dim_Student`

```
Dim_Student =
SELECTCOLUMNS(
    DISTINCT(Aluno),
    "StudentKey", Aluno[idAluno]
)
```




Se NÃO houver colunas de período, um caminho é inferir `Year` e `Semester` a partir de uma data de matrícula (se existir `Matriculado[DataMatricula]`) ou criar ofertas hipotéticas manualmente.

---

## DAX: `Fato_Matricula` (exemplo de agregação)

Este exemplo cria uma tabela fato agregada por  `Dim_Department`, `Dim_Professor`, `Dim_Course`, `Dim_Discipline`, `Dim_Student`

```dax
Fato_Matricula =
SUMMARIZECOLUMNS(
    Matriculado[Aluno_idAluno],
    Matriculado[Disciplina_idDisciplina],
    Disciplina[Professor_idProfessor],
    Disciplina_Curso[Curso_idCurso],
    "QtdAlunosMatriculados", COUNTROWS(Matriculado)
)

```
![1765068612860](image/README/1765068612860.png)

Observações importantes:

- `SUMMARIZECOLUMNS` respeita o contexto de relacionamento: para `CALCULATE(COUNTROWS(Matriculado))` funcionar corretamente, crie a relação `Matriculado[Disciplina_idDisciplina]` -> `Disciplina[idDisciplina]` no `Model`.
- Se `Disciplina` não tem `carga_horaria`, adicione esse atributo na fonte ou converta `creditos` em horas conforme regra local.
- Para registrar múltiplos tipos de data na fato (data_oferta, data_inicio_curso, data_contratacao), crie colunas FK apontando para `Dim_Data` (por exemplo: `OfferDateKey = LOOKUPVALUE(Dim_Data[DateKey], Dim_Data[Date], Disciplina[OfferDate])`).

---

## Relacionamentos recomendados (modelo estrela)

- `Dim_Professor[ProfessorKey]` 1 --- * `Fato_Matricula[Professor_idProfessor]` (ou `ProfessorKey` se você mapear a chave surrogada)
- `Dim_Course[CourseKey]` 1 --- * `Fato_Matricula[CourseKey]`
- `Dim_Department[DepartmentKey]` 1 --- * `Dim_Professor[DepartmentId]` (ou diretamente `Fato_Matricula` dependendo do design)
- `Dim_Discipline[DisciplineKey]` 1 --- * `Fato_Matricula[DisciplineKey]`
- `Dim_Student[StudentKey]` 1 --- * `Fato_Matricula[StudentKey]`
- `Dim_Data[DateKey]` 1 --- * `Fato_Matricula[EnrollmentDateKey]` (e outras chaves de data, se registrar datas na fato)

Configure relacionamentos em `Model` com direção adequada (normalmente single) e firme as chaves corretas.

---

## SCD (Slowly Changing Dimensions)

- Para `Dim_Professor` é recomendável avaliar SCD Type 2 (manter histórico de promoções, mudanças de departamento) se precisar de análises históricas fiéis.
- Power BI não gerencia SCD automaticamente: é comum aplicar SCD no processo ETL (Power Query ou no banco) antes de carregar as dimensões.

## Boas práticas e dicas

- Prefira criar dimensões como tabelas calculadas apenas quando for prático; para grandes volumes ou para políticas de historização, faça o ETL no banco ou no Power Query.
- Nomeie as chaves com sufixos `Key` para clareza (`ProfessorKey`, `CourseKey`, `DateKey`).
 - Documente o grain de `Fato_Matricula` em um metadado (descrição do modelo no Power BI ou README).
- Se for usar `Dim_Data` como date table, marque-a explicitamente e use `USERELATIONSHIP` em medidas se houver múltiplas datas na fato.

---

## Exemplos de medidas úteis (DAX)

```dax
TotalMatriculas = SUM(Fato_Matricula[QtdAlunosMatriculados])
CountMatriculas = COUNTROWS(Fato_Matricula)
MatriculasPorDisciplina = CALCULATE(
    SUM(Fato_Matricula[QtdAlunosMatriculados]),
    ALLEXCEPT(Fato_Matricula, Fato_Matricula[Disciplina_idDisciplina]
)
```




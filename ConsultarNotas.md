# **Sistema Acadêmico**

### Nome
Consultar Notas

### Descrição
Consultar notas dos alunos no sistema.

### Atores

* Alunos

### Pré Condições

[Cadastrar Aluno](https://github.com/Luca-Fenris/ERPS/wiki/CadastroAlunos)

[Cadastrar Turma](https://github.com/Luca-Fenris/ERPS/wiki/CadastroTurma)

[Enturmar Aluno](https://github.com/Luca-Fenris/ERPS/wiki/EnturmarAluno)

[Cadastrar Disciplina](https://github.com/Luca-Fenris/ERPS/wiki/CadastroDisciplinas)


### Fluxo Principal

1. Aluno acessa a tela de notas
1. Sistema mostra tela do aluno
1. Aluno seleciona turma desejada
1. Sistema vai exibir disciplinas  
1. Aluno seleciona a disciplina desejada
1. Sistema exibe tela de notas (boletim)
1. Validar RN1 (Validar aluno enturmado)
1. Sistema fecha a tela de notas

### Fluxo Alternativo

1. Aluno seleciona disciplina cujo não possui nota.
1. Deve esperar o lançamento de notas

### Estrutura de Dados

Consultar 

* TURMA
* ALUNO
* DATA
* DISCIPLINA

### Regras de Negócio

**RN1** Sistema deve consultar se o aluno está ativo. Sistema deve validar se professor fez lançamento de nota
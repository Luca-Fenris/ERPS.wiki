# **Sistema Acadêmico**

### Nome
Consultar Agenda de Avaliações

### Descrição
Consultar agenda de avaliações

### Atores

* Alunos
* Professor

### Pré Condições

[Cadastrar Aluno](https://github.com/Luca-Fenris/ERPS/wiki/CadastroAlunos)

[Cadastrar Turma](https://github.com/Luca-Fenris/ERPS/wiki/CadastroTurma)

[Enturmar Aluno](https://github.com/Luca-Fenris/ERPS/wiki/EnturmarAluno)

[Cadastrar Disciplina](https://github.com/Luca-Fenris/ERPS/wiki/CadastroDisciplinas)
  
[Cadastrar Professor](https://github.com/Luca-Fenris/ERPS/wiki/CadastroProfessores)

### Fluxo Principal

1. Aluno acessa a tela de avaliações
1. Sistema mostra tela de disciplinas 
1. Aluno seleciona disciplina desejada
1. Sistema exibe disciplinas e boletim
1. Aluno acessa o desejado (Podendo ver nota por disciplina ou o boletim geral)
1. Validar RN1 (Validar aluno enturmado)
1. Validar RN2 (Validar Disciplina existente)
1. Validar RN3 (Validar Nota existente)
1. Sistema fecha a tela de notas

### Fluxo Alternativo

* Aluno seleciona disciplina cujo não possui avaliações marcadas.

### Estrutura de Dados

Consultar 

* TURMA
* ALUNO
* DATA
* DISCIPLINA
* AVALIAÇÕES

### Regras de Negócio

**RN1** Sistema deve consultar se o aluno está ativo
Sistema deve validar se professor fez agendamento de avaliação
**RN2** Sistema deve validar se a disciplina é existente e ativa
**RN3** Sistema deve validar se a nota é existente 
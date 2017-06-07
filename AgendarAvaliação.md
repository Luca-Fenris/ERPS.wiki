# **Sistema Acadêmico**

### Nome
Agendar Avaliações

### Descrição
Agendar avaliações das turmas e disciplinas

### Atores

* Professor

### Pré Condições

 [Cadastrar Aluno](https://github.com/Luca-Fenris/ERPS/wiki/CadastroAlunos)

 [Cadastrar Turma](https://github.com/Luca-Fenris/ERPS/wiki/CadastroTurma)

 [Enturmar Aluno](https://github.com/Luca-Fenris/ERPS/wiki/EnturmarAluno)

 [Cadastrar Disciplina](https://github.com/Luca-Fenris/ERPS/wiki/CadastroDisciplinas)
  
 [Cadastrar Professor] (https://github.com/Luca-Fenris/ERPS/wiki/CadastroProfessores)


### Fluxo Principal

1. Professor acessa a tela de agendamento de avaliações
1. Sistema mostra tela de turmas
1. Professor seleciona turma desejada
1. Sistema exibe turmas e disciplinas (pois o professor pode dar aula em várias turmas e várias disciplinas)
1. Professor acessa o desejado e escolhe uma data
1. Validar RN1 (Validar turma existente
1. Validar RN2 (Validar Disciplina existente)
1. Validar RN3 (Validar a data dispónivel)
1. Sistema fecha a tela agendamento

### Fluxo Alternativo

1. Professor escolhe data cujo outro professor já está com avaliação agendada
1. Professor deve editar a data e modificar

### Estrutura de Dados

Agendar

* TURMA
* ALUNO
* DATA
* DISCIPLINA
* AVALIAÇÕES

### Regras de Negócio

**RN1** Sistema deve consultar se o aluno está ativo
Sistema deve validar se professor fez agendamento de avaliação
**RN2** Sistema deve validar se a disciplina é existente e ativa
**RN3** Sistema deve validar se a data está disponível para a avaliação naquela turma
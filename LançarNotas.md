# **Sistema Acadêmico**

### Nome
Lançar Notas de Trabalhos

### Descrição
Efetua o lançamento de notas dos alunos.

### Atores
* Professores

### Pré Condições

[Cadastrar Aluno](https://github.com/Luca-Fenris/ERPS/wiki/CadastroAlunos)

[Cadastrar Turma](https://github.com/Luca-Fenris/ERPS/wiki/CadastroTurma)

[Enturmar Aluno](https://github.com/Luca-Fenris/ERPS/wiki/EnturmarAluno)

[Cadastrar Disciplina](https://github.com/Luca-Fenris/ERPS/wiki/CadastroDisciplinas)
  
[Cadastrar Professor](https://github.com/Luca-Fenris/ERPS/wiki/CadastroProfessores)

### Fluxo Principal

1. Professor acessa a tela de Lançamento de notas
1. Sistema mostra a seleção de turmas (apenas do ano letivo atual)
1. Professor seleciona turma desejada
1. Sistema vai exibir alunos daquela turma 
1. Professor seleciona consulta de alunos
1. Sistema exibe tela de consulta de alunos daquele curso
1. Professor seleciona aluno(s) para lançamento de notas e clica no botão editar (para editar notas)
1. Validar RN1 (Validar se aluno ativo)
1. Sistema fecha a tela de lançamento de notas
1. Sistema vai atualizar a tela de lançamento
1. Sistema atualiza as notas por aluno

### Fluxo Alternativo

1. Professor seleciona um aluno não enturmado
1. O sistema exibe mensagem "Aluno não encontrado"
1. O sistema NÃO efetua lançamento de nota

### Estrutura de Dados
Lançamento

* TURMA
* ALUNO
* DATA
* PROFESSOR

### Regras de Negócio

**RN1** Sistema deve consultar se o aluno está ativo

**RN2** Se o aluno não estiver ativo, as notas não serão lançadas
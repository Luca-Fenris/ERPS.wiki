# **Sistema Acadêmico**

### Nome
Transferir aluno

### Descrição
Efetua a transferência do aluno de uma turma para outra.

### Atores
* Funcionário da secretaria
* Aluno

### Pré Condições

[Cadastrar Aluno](https://github.com/Luca-Fenris/ERPS/wiki/CadastroAlunos)

[Cadastrar Turma](https://github.com/Luca-Fenris/ERPS/wiki/CadastroTurma)

[Enturmar Aluno](https://github.com/Luca-Fenris/ERPS/wiki/EnturmarAluno)

### Fluxo Principal

1. Secretária acessa a tela de transferência
1. Sistema mostra a seleção de turmas (apenas do ano letivo atual)
1. Secretária seleciona turma desejada
1. Sistema vai exibir alunos já enturmados naquela turma (se houver)
1. Secretária seleciona consulta de alunos
1. Sistema exibe tela de consulta de alunos daquele curso
1. Usuário seleciona aluno(s) a serem transferidos e clica no botão transferir
1. Validar RN1 (Validar limite de alunos por turma)
1. Validar RN2 (Validar dependências da biblioteca)
1. Validar RN3 (Validar dependências financeiras)
1. Sistema fecha a tela de consulta de alunos
1. Sistema vai atualizar a tela de enturmação
1. Sistema atualiza o total de alunos matriculados

### Fluxo Alternativo

1. Secretária seleciona mais alunos do que permitido no cadastro da turma
1. O sistema exibe mensagem "Limite de turma ultrapassado"
1. O sistema NÃO efetua transferência

### Estrutura de Dados
Transferência

* TURMA
* ALUNO
* DATA
* FUNCIONÁRIO

### Regras de Negócio
**RN1** Validar limite de alunos por turma. Se o limite for ultrapassado, não permitir transferência

**RN2** Validar dependências da biblioteca

**RN3** Validar dependências financeiras

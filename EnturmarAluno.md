# **Sistema Acadêmico**

### Nome
Enturmar Aluno

### Descrição
Efetua a inclusão do aluno em uma turma.

### Atores
1. Secretaria

### Pré Condições
* [CadastroAluno](https://github.com/Luca-Fenris/ERPS/wiki/CadastroAlunos)
* [CadastroTurma](https://github.com/Luca-Fenris/ERPS/wiki/CadastroTurma)

### Fluxo Principal
1. Usuário acessa a tela de enturmação
1. Sistema mostra a seleção de turmas (apenas do ano letivo atual)
1. Usuário seleciona turma desejada
1. Sistema vai exibir alunos já enturmados naquela turma (se houver)
1. Usuário seleciona consulta de alunos
1. Sistema exibe tela de consulta de alunos daquele curso
1. Usuário seleciona aluno(s) a serem enturmados e clica no botão enturmar
1. Validar RN1 (Validar limite de alunos por turma)
1. Validar RN2 (Validar dependências da biblioteca)
1. Validar RN3 (Validar dependências financeiras)
1. Sistema fecha a tela de consulta de alunos
1. Sistema vai atualizar a tela de enturmação 13.Sistema atualiza o total de alunos matriculados

### Fluxo Alternativo
1. Usuário seleciona mais alunos do que permitido no cadastro da turma
1. O sistema exibe mensagem "Limite de turma ultrapassado"
1. O sistema NÃO efetua enturmação

### Estrutura de Dados
1. TURMA
1. ALUNO
1. DATA
1. FUNCIONARIO

### Regras de Negócio
**RN1** 
Validar limite de alunos por turma
Sistema deve consultar o limite de alunos por turma
Se o limite for ultrapassado, não permitir enturmação
**RN2**
Validar dependências da biblioteca
Sistema não deve permitir enturmação de alunos que possuem débitos na biblioteca
**RN3** 
Validar dependências financeiras
Sistema não deve permitir enturmação de alunos que possuem débitos financeiros
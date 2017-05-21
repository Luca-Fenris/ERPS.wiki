# **Sistema Acadêmico**

### Nome
Cadastro de Notas

### Descrição
Efetuar o cadastro de notas dos alunos

### Atores
1. Professores

### Pré Condições
1. Professor Cadastrado
1. Curso Cadastrado
1. Aluno Cadastrado
1. Aluno alocado em turma
1. Aluno alocado em disciplina

### Fluxo Principal
1. Usuário acessa o cadastro de notas
1. Sistema exibe alunos da disciplina
1. Usuário seleciona aluno
1. Sistema mostra tela de cadastro(Nota, regra de media)
1. Usuário preenche campos e clica em salvar
1. Sistema valida informações de acordo com regras:
1. Sistema exibe retorno

### Fluxo Alternativo
1. Fluxo A
1. Fluxo A

### Estrutura de Dados
1. Aluno
1. Nota
1. Regra de media

### Regras de Negócio
**RN1** Validar nota
O sistema deve validar se nota digitada é valida

**RN2** Validar media
O sistema deve realizar média do aluno de acordo com o cadastrado pelo professor
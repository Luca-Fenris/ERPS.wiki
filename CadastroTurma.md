# **Sistema Acadêmico**

### Nome
Cadastro de Turma

### Descrição
Efetuar o cadastro de turmas no sistema

### Atores
1. Funcionário Secretaria

### Pré Condições
1. Disciplina Cadastrada
1. Curso Cadastrado

### Fluxo Principal
1. Usuário acessa o cadastro de turma
1. Sistema exibe turmas cadastradas
1. Usuário seleciona opção incluir
1. Sistema mostra tela de cadastro(Nome, Turno, Curso, Disciplina)
1. Usuário preenche campos e clica em salvar
1. Sistema valida informações de acordo com regras:
1. Sistema exibe retorno

### Fluxo Alternativo
1. Fluxo A
1. Fluxo A

### Estrutura de Dados
1. Nome
1. Turno
1. Curso
1. Disciplina

### Regras de Negócio
**RN1** Validar o nome da turma
O sistema deve possuir somente um nome de turma, não podendo ter nomes repetidos

**RN2** Validar cadastro da turma
O sistema deve validar cadastros iguais, não podendo ter turmas iguais
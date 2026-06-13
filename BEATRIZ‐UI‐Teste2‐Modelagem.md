# Pergunta 12 - Modelagem
### Interface testada
Nova Consulta

(http://localhost:3000/home)
## Tecnica utilizada
Tabela de Decisao

condição/regra|ct1|ct2|ct3|ct4|ct5
---|---|----|----|----|---
r1-título preenchido|S|S|S|N|S
r2-tipo seleciona|S|S|N|S|S
r3-horario preenchido|S|S|S|S|N
r4-demais campos|S|N|S|S|S
resultado esperado|cadastrado|cadastrado|não cadastrado|não cadastrado|não cadastrado

***
#### Casos de testes derivados
ct1- todos os campos preenchidos
campo|valor
---|---
titulo|consulta com cardiologista
tipo|consulta
horario|10:00
medico/local|clinica toda vida
responsavel|irmao

resultado esperado: consulta cadastrada com sucesso

ct2- somente campos obrigatorios(titulo,tipo e horario)
campo|valor
---|---
titulo|exame de sangue
tipo|exame
horario|08:00
medico/local|(vazio)
responsavel|(vazio)

resultado esperado: consulta cadastrada com sucesso

ct3- tipo nao selecionado
campo|valor
---|---
titulo|consulta sem tipo
tipo|(nao selecionado)
horario|09:00

resultado esperado: cammpo tipo obrigatorio - nao cadastradao

ct4- titulo nao cadastrado
campo|valor
---|---
titulo|(vazio)
tipo|consulta
horario|09:00

resultado esperado: campo titulo obrigatorio - nao cadastrado

ct5- horario nao preenchido
campo|valor
---|---
titulo|consulta sem horario
tipo|consulta
horario|(vazio)

resultado esperado: campo horario obrigatorio - nao cadastrado

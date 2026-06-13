# Pergunta 9 — Modelagem do Teste de UI
### Interface testada
Tela de Cadastro (http://localhost:3000/cadastro)
### Tecnica utilizada
Tabela de Decisao

Condição/Regra|CT1|CT2|CT3|CT4|CT5
---|---|---|---|---|---
R1-nome preenchido|S|N|S|S|S
R2-email preenchido|S|S|N|S|S
R3-senha>=6caracteres|S|S|S|N|S
R4-senha preenchida|S|S|S|S|N
Resultado esperado|cadastro bem sucedido|não cadastrado|não cadastrado|não cadastrado|não cadastrado|não cadastrado

***
#### Casos de Teste Derivados
CT01 - cadastro com campos válidos
campo|valor
---|---
nome|ana costa
email|ana.costa@teste.com
senha|123456

Resultado esperado: Conta criada com sucesso.
CT02 - nome não preenchido
campo|valor
---|---
nome|(vazio)
email|sem.nome@teste.com
senha|123456

Resultado esperado: Campo nome obrigatorio — nao cadastrado.
CT3- email nao preenchido
campo|valor
---|---
nome|ana costa
email|(vazio)
senha|123456

Resultado esperado: Campo email obrigatorio — nao cadastrado.
CT4 - senha não preenchida
campo|valor
---|---
nome|ana costa
email|sem.senha@teste.com
senha|(vazio)

Resultado esperado: Campo senha obrigatorio — nao cadastrado.
CT5 - senha menor que 6 caracteres
campo|valor
---|---
nome|ana costa
email|senha.curta@teste.com
senha|12345

Resultado esperado: Senha invalida (minimo 6 caracteres) — nao cadastrado
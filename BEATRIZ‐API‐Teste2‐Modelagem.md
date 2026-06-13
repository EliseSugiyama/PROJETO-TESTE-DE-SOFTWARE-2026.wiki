# Pergunta 5 - Modelagem do Teste de API
### Técnica utilizada 
Particionamento de Equivalência
### Endpoint Testado
POST /api/usuario/cadastrar
### Casos de Teste
Caso de Teste | Partição | Descrição | Resultado Esperado
-- | -- | -- | --
CT1 | Válida | Criar usuário com todos os campos preenchidos | POST 201
CT2 | Inválida | Criar usuário sem nome | POST 400
CT3 | Inválida | Criar usuário sem email | POST 400
CT4 | Inválida | Criar usuário sem senha | POST 400
CT5 | Inválida | Criar usuário com senha menor que 6 caracteres | POST 400
***
#### CT1 – Usuário válido
```
{
  "nome": "Tiago",
  "email": "tiago@email.com",
  "senha": "123456"
}
```
Resultado esperado: POST 201
***
#### CT2 – Sem nome
```
{
  "email": "tiago@email.com",
  "senha": "123456"
}
```
Resultado esperado: POST 400
***
#### CT3 – Sem email
```
{
  "nome": "Tiago",
  "senha": "123456"
}
```
Resultado esperado: POST 400
***

CT4 – Sem senha
```
{
  "nome": "Tiago",
  "email": "tiago@email.com"
}
```
Resultado esperado: POST 400
***
CT5 – Senha menor que 6 caracteres
```
{
  "nome": "Raul",
  "email": "raul@email.com",
  "senha": "12345"
}
```
Resultado esperado: POST 400
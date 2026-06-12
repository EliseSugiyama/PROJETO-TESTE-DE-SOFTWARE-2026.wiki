# Pergunta 6 - Documentação de Endpoint
### Endpoint 
POST /api/usuario/cadastrar
### Descrição 
Responsável pelo cadastro de novos usuários no sistema
### Campos da Requisição
Campo | Tipo | Obrigatório
-- | -- | --
nome | string | Sim
email | string | Sim
senha | string | Sim

### Exemplo de Requisição
```
{
  "nome": "Tiago",
  "email": "tiago@email.com",
  "senha": "123456"
}
```
#### Respostas
201 – Usuário criado com sucesso
```
{
  "id_usuario": 1,
  "nome": "Tiago",
  "email": "tiago@email.com"
}
``` 
400 – Campos obrigatórios não preenchidos
```
{
  "erro": "Preencha todos os campos."
}
```
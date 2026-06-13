# Teste de API 1 — Documentação do Endpoint
## Endpoint
`PUT /api/usuario/atualizar/:id`

## Descrição
Responsável pela atualização dos campos `nome` e `subtitulo`.

## Campos da Requisição
| Campo | Tipo | Obrigatório |
| :---: | :---: | :---: |
| nome | STRING | Sim |
| funcao_subtitulo | STRING | Sim |

## Exemplo de Requisição
### CT01: Dados Atualizados
```json
PUT /api/usuario/atualizar/:1

{
    "nome": "Novo Nome",
    "funcao_subtitulo": "Cuidador"
}
```
****Resposta Esperada:**** `200 OK`
```json
{
    "sucesso": true
}
```

***

### CT02 — Sem Nome
```json
PUT /api/usuario/atualizar/1

{
  "nome": "",
  "funcao_subtitulo": "Função (ex.: Cuidador)" 
}
```
**Resultado esperado:** ```200 OK```
```json
{
    "sucesso": true
}
```
***

### CT03 — Sem Subtitulo
```json
PUT /api/usuario/atualizar/1

{
  "nome": "Novo Nome",
  "funcao_subtitulo": "" 
}
```
**Resultado esperado:** ```200 OK``` 
```json
{
    "sucesso": true
}
```
***

### CT04 — Sem Coluna Nome
```json
PUT /api/usuario/atualizar/1

{
  "funcao_subtitulo": "Cuidador"
}
```
**Resultado esperado:** ```500 Internal Server Error```
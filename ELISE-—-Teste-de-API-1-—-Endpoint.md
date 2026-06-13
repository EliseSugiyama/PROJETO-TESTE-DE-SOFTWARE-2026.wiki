# Teste de API 1 — Documentação do Endpoint
## Endpoint
`DELETE /api/consulta/:id`

## Descrição
Responsável pela exclusão de consultas no sistema

## Campos da Requisição
| Campo | Tipo | Obrigatório |
| :---: | :---: | :---: |
| id | INT | Sim |

## Exemplo de Requisição
```
DELETE /api/consulta/:1
```
****Resposta Esperada:**** `204 No Content`

***

```
DELETE /api/consulta/:9999
```
****Resposta Esperada:**** `404 Not Found`
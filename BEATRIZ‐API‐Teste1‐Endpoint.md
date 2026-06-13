# Pergunta 2 - Documentação do Endpoint
## Endpoint
POST /api/consulta/criar
### Descrição
Responsável pelo cadastro de novas consultas médicas
### Campos da Requisição
|Campo|Tipo|Obrigatório|
|---|---|---|
|usuario_id|integer|Sim|
|titulo|string|Sim|
|tipo|string|Sim|
|data_consulta|date|Sim|
|horario|string|Sim|
|medico_local|string|Não|
|responsavel|string|Não|
|tem_pendencias|boolean|Não|

### Exemplo de requisição
```
{
"usuario_id": 1,
"titulo": "Consulta com ortopedista",
"tipo": "Consulta",
"data_consulta": "2026-06-15",
"horario": "16:40",
"medico_local": "HRAM",
"responsavel": "pai",
"tem_pendencias": false
}
```
### Respostas
201 – Consulta criada com sucesso
```
{
"id": 1,
"mensagem": "Consulta criada com sucesso."
}

```
400 – Campos obrigatórios ausentes
```
{
"erro": "Campos obrigatórios: usuario_id, titulo, tipo, data_consulta, horario."
}
```

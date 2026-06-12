# Teste de API 1 — Documentação do Endpoint
 
## Endpoint
 
`PUT /consultas/:id/status`
 
## Descrição
 
Responsável por alterar o status de uma consulta cadastrada no sistema FamilyCare (RF3). Os status possíveis refletem o ciclo de vida de uma consulta médica: `agendada`, `confirmada`, `cancelada` e `realizada`.
 
---
 
## Requisição
 
### URL
 
```
PUT http://localhost:3000/consultas/:id/status
```
 
### Parâmetros de URL
 
| Parâmetro | Tipo    | Obrigatório | Descrição                      |
|-----------|---------|-------------|--------------------------------|
| `id`      | integer | Sim         | Identificador único da consulta |
 
### Headers
 
| Key            | Value              |
|----------------|--------------------|
| Content-Type   | application/json   |
| Authorization  | Bearer `{token}`   |
 
### Body
 
```json
{
  "status": "string"
}
```
 
| Campo    | Tipo   | Obrigatório | Valores aceitos                                   |
|----------|--------|-------------|---------------------------------------------------|
| `status` | string | Sim         | `agendada`, `confirmada`, `cancelada`, `realizada` |
 
---
 
## Respostas
 
### 200 — Status atualizado com sucesso
 
```json
{
  "status": "sucesso",
  "mensagem": "Status atualizado com sucesso",
  "dados": {
    "idConsulta": 1,
    "statusAnterior": "agendada",
    "statusAtual": "confirmada",
    "atualizadoEm": "2026-06-12T10:30:00Z"
  }
}
```
 
### 400 — Status inválido
 
```json
{
  "status": "erro",
  "mensagem": "Status inválido",
  "codigoErro": "STATUS_INVALIDO",
  "valoresPermitidos": ["agendada", "confirmada", "cancelada", "realizada"],
  "timestamp": "2026-06-12T10:30:00Z"
}
```
 
### 400 — Campo status ausente
 
```json
{
  "status": "erro",
  "mensagem": "Campo status é obrigatório",
  "codigoErro": "CAMPO_OBRIGATORIO",
  "timestamp": "2026-06-12T10:30:00Z"
}
```
 
### 404 — Consulta não encontrada
 
```json
{
  "status": "erro",
  "mensagem": "Consulta não encontrada",
  "codigoErro": "CONSULTA_NAO_ENCONTRADA",
  "timestamp": "2026-06-12T10:30:00Z"
}
```
 
### 401 — Não autorizado
 
```json
{
  "status": "erro",
  "mensagem": "Não autorizado",
  "codigoErro": "NAO_AUTORIZADO",
  "timestamp": "2026-06-12T10:30:00Z"
}
```
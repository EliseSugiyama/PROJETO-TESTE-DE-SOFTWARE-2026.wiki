# Teste de API 2 — Documentação do Endpoint
 
## Endpoint
 
`PUT /consultas/:id`
 
## Descrição
 
Responsável por editar os detalhes de uma consulta existente no sistema FamilyCare (RF2). Permite atualizar campos como data, horário, tipo, especialidade, nome do médico e indicação de exames pendentes.
 
---
 
## Requisição
 
### URL
 
```
PUT http://localhost:3000/consultas/:id
```
 
### Parâmetros de URL
 
| Parâmetro | Tipo    | Obrigatório | Descrição                       |
|-----------|---------|-------------|---------------------------------|
| `id`      | integer | Sim         | Identificador único da consulta |
 
### Headers
 
| Key           | Value              |
|---------------|--------------------|
| Content-Type  | application/json   |
| Authorization | Bearer `{token}`   |
 
### Body
 
```json
{
  "dataConsulta": "YYYY-MM-DD",
  "horario": "HH:MM",
  "tipo": "string",
  "especialidade": "string",
  "nomeMedico": "string",
  "examesPendentes": true
}
```
 
| Campo             | Tipo    | Obrigatório | Descrição                                     |
|-------------------|---------|-------------|-----------------------------------------------|
| `dataConsulta`    | string  | Sim         | Data da consulta no formato `YYYY-MM-DD`. Deve ser futura. |
| `horario`         | string  | Sim         | Horário no formato `HH:MM`                    |
| `tipo`            | string  | Não         | Tipo de consulta (ex: `retorno`, `primeira_vez`) |
| `especialidade`   | string  | Não         | Especialidade médica                          |
| `nomeMedico`      | string  | Não         | Nome do médico responsável                    |
| `examesPendentes` | boolean | Não         | Indica se há exames pendentes para a consulta |
 
---
 
## Respostas
 
### 200 — Consulta atualizada com sucesso
 
```json
{
  "status": "sucesso",
  "mensagem": "Consulta atualizada com sucesso",
  "dados": {
    "idConsulta": 1,
    "dataConsulta": "2026-06-13",
    "horario": "14:00",
    "tipo": "retorno",
    "especialidade": "Cardiologia",
    "nomeMedico": "Dr. Carlos Lima",
    "examesPendentes": false,
    "atualizadoEm": "2026-06-12T10:30:00Z"
  }
}
```
 
### 400 — Data deve ser futura
 
```json
{
  "status": "erro",
  "mensagem": "Data deve ser futura",
  "codigoErro": "DATA_PASSADA",
  "timestamp": "2026-06-12T10:30:00Z"
}
```
 
### 400 — Formato de data inválido
 
```json
{
  "status": "erro",
  "mensagem": "Formato de data inválido. Use YYYY-MM-DD",
  "codigoErro": "FORMATO_DATA_INVALIDO",
  "timestamp": "2026-06-12T10:30:00Z"
}
```
 
### 400 — Campo obrigatório ausente
 
```json
{
  "status": "erro",
  "mensagem": "Campo dataConsulta é obrigatório",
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
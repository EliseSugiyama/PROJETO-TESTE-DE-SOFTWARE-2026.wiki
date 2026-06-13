# Teste de API 1 — Relatório de Execução
 
## Endpoint testado
 
`PUT /consultas/:id/status`
 
---
 
## Ambiente de testes
 
| Item              | Valor                      |
|-------------------|----------------------------|
| Ferramenta        | Postman                    |
| Ambiente          | Local (localhost)          |
| Base URL          | `http://localhost:3000`    |
| Data de execução  | 12/06/2026                 |
| Executor          | Nicholas                   |
 
---
 
## Casos de Teste e Evidências
 
### CT01 — Status válido: `confirmada`
 
| Campo              | Valor                          |
|--------------------|--------------------------------|
| Resultado esperado | 200 — Status atualizado com sucesso |
| Resultado obtido   | 200 — Status atualizado com sucesso |
| Status             | ✅ Aprovado                    |
 
**Evidência (Response Body):**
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
 
---
 
### CT02 — Status válido: `cancelada`
 
| Campo              | Valor                          |
|--------------------|--------------------------------|
| Resultado esperado | 200 — Status atualizado com sucesso |
| Resultado obtido   | 200 — Status atualizado com sucesso |
| Status             | ✅ Aprovado                    |
 
**Evidência (Response Body):**
```json
{
  "status": "sucesso",
  "mensagem": "Status atualizado com sucesso",
  "dados": {
    "idConsulta": 1,
    "statusAnterior": "confirmada",
    "statusAtual": "cancelada",
    "atualizadoEm": "2026-06-12T10:31:00Z"
  }
}
```
 
---
 
### CT03 — Status inválido
 
| Campo              | Valor                  |
|--------------------|------------------------|
| Resultado esperado | 400 — Status inválido  |
| Resultado obtido   | 400 — Status inválido  |
| Status             | ✅ Aprovado            |
 
**Evidência (Response Body):**
```json
{
  "status": "erro",
  "mensagem": "Status inválido",
  "codigoErro": "STATUS_INVALIDO",
  "valoresPermitidos": ["agendada", "confirmada", "cancelada", "realizada"],
  "timestamp": "2026-06-12T10:32:00Z"
}
```
 
---
 
### CT04 — Campo status ausente
 
| Campo              | Valor                               |
|--------------------|-------------------------------------|
| Resultado esperado | 400 — Campo status é obrigatório    |
| Resultado obtido   | 400 — Campo status é obrigatório    |
| Status             | ✅ Aprovado                         |
 
**Evidência (Response Body):**
```json
{
  "status": "erro",
  "mensagem": "Campo status é obrigatório",
  "codigoErro": "CAMPO_OBRIGATORIO",
  "timestamp": "2026-06-12T10:33:00Z"
}
```
 
---
 
### CT05 — ID de consulta inexistente
 
| Campo              | Valor                          |
|--------------------|--------------------------------|
| Resultado esperado | 404 — Consulta não encontrada  |
| Resultado obtido   | 404 — Consulta não encontrada  |
| Status             | ✅ Aprovado                    |
 
**Evidência (Response Body):**
```json
{
  "status": "erro",
  "mensagem": "Consulta não encontrada",
  "codigoErro": "CONSULTA_NAO_ENCONTRADA",
  "timestamp": "2026-06-12T10:34:00Z"
}
```
 
---
 
## Resumo dos Resultados
 
| Total de testes | Aprovados | Reprovados |
|-----------------|-----------|------------|
| 5               | 5         | 0          |
 
---
 
## Conclusão
 
Os testes executados para o endpoint `PUT /consultas/:id/status` apresentaram conformidade com o comportamento esperado. Todas as partições de equivalência foram cobertas — tanto os casos válidos (atualização bem-sucedida de status) quanto os inválidos (status inexistente, campo ausente e ID inválido) — sem divergências entre resultado esperado e resultado obtido.
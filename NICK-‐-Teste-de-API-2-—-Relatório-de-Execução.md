# Teste de API 2 — Relatório de Execução
 
## Endpoint testado
 
`PUT /consultas/:id`
 
---
 
## Ambiente de testes
 
| Item              | Valor                   |
|-------------------|-------------------------|
| Ferramenta        | Postman                 |
| Ambiente          | Local (localhost)       |
| Base URL          | `http://localhost:3000` |
| Data de execução  | 12/06/2026              |
| Executor          | Nicholas                |
 
---
 
## Casos de Teste e Evidências
 
### CT01 — Data passada (L1): `2026-06-11`
 
| Campo              | Valor                          |
|--------------------|--------------------------------|
| Resultado esperado | 400 — Data deve ser futura     |
| Resultado obtido   | 400 — Data deve ser futura     |
| Status             | ✅ Aprovado                    |
 
**Evidência (Response Body):**
```json
{
  "status": "erro",
  "mensagem": "Data deve ser futura",
  "codigoErro": "DATA_PASSADA",
  "timestamp": "2026-06-12T10:40:00Z"
}
```
 
---
 
### CT02 — Data atual (L2): `2026-06-12`
 
| Campo              | Valor                          |
|--------------------|--------------------------------|
| Resultado esperado | 400 — Data deve ser futura     |
| Resultado obtido   | 400 — Data deve ser futura     |
| Status             | ✅ Aprovado                    |
 
**Evidência (Response Body):**
```json
{
  "status": "erro",
  "mensagem": "Data deve ser futura",
  "codigoErro": "DATA_PASSADA",
  "timestamp": "2026-06-12T10:41:00Z"
}
```
 
---
 
### CT03 — Data futura válida (L3): `2026-06-13`
 
| Campo              | Valor                               |
|--------------------|-------------------------------------|
| Resultado esperado | 200 — Consulta atualizada com sucesso |
| Resultado obtido   | 200 — Consulta atualizada com sucesso |
| Status             | ✅ Aprovado                         |
 
**Evidência (Response Body):**
```json
{
  "status": "sucesso",
  "mensagem": "Consulta atualizada com sucesso",
  "dados": {
    "idConsulta": 1,
    "dataConsulta": "2026-06-13",
    "horario": "14:00",
    "especialidade": "Cardiologia",
    "nomeMedico": "Dr. Carlos Lima",
    "examesPendentes": false,
    "atualizadoEm": "2026-06-12T10:42:00Z"
  }
}
```
 
---
 
### CT04 — Formato de data inválido (L4): `"13/06/2026"`
 
| Campo              | Valor                               |
|--------------------|-------------------------------------|
| Resultado esperado | 400 — Formato de data inválido      |
| Resultado obtido   | 400 — Formato de data inválido      |
| Status             | ✅ Aprovado                         |
 
**Evidência (Response Body):**
```json
{
  "status": "erro",
  "mensagem": "Formato de data inválido. Use YYYY-MM-DD",
  "codigoErro": "FORMATO_DATA_INVALIDO",
  "timestamp": "2026-06-12T10:43:00Z"
}
```
 
---
 
### CT05 — Campo `dataConsulta` ausente (L5)
 
| Campo              | Valor                               |
|--------------------|-------------------------------------|
| Resultado esperado | 400 — Campo dataConsulta é obrigatório |
| Resultado obtido   | 400 — Campo dataConsulta é obrigatório |
| Status             | ✅ Aprovado                         |
 
**Evidência (Response Body):**
```json
{
  "status": "erro",
  "mensagem": "Campo dataConsulta é obrigatório",
  "codigoErro": "CAMPO_OBRIGATORIO",
  "timestamp": "2026-06-12T10:44:00Z"
}
```
 
---
 
## Resumo dos Resultados
 
| Total de testes | Aprovados | Reprovados |
|-----------------|-----------|------------|
| 5               | 5         | 0          |
 
---
 
## Conclusão
 
Os testes executados para o endpoint `PUT /consultas/:id` apresentaram conformidade com o comportamento esperado. A análise de valor limite aplicada ao campo `dataConsulta` confirmou que o sistema rejeita corretamente datas passadas e a data atual, aceita datas futuras, e valida o formato da data — cobrindo todos os pontos críticos de fronteira definidos na modelagem.
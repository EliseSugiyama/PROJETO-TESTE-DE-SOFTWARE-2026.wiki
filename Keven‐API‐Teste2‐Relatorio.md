# Pergunta 8 – Relatório de Execução de Testes

**Aluno:** Keven Régio

## Endpoint testado
PUT /api/usuario/atualizar/:id

## Ambiente de testes

| Item | Valor |
|---|---|
| Ferramenta | Postman |
| Ambiente | Local (localhost) |
| Base URL | http://localhost:3000 |
| Data de execução | 12/06/2026 |

## Resultados

| Caso de Teste | Resultado Esperado | Resultado Obtido | Status |
|---|---|---|---|
| CT01 – Dados válidos | 200 OK | 200 OK | ✅ Aprovado |
| CT02 – Nome vazio | 400 Bad Request | 200 OK | ❌ Reprovado |
| CT03 – Usuário inexistente | 404 Not Found | 404 Not Found | ✅ Aprovado |

## Resumo

| Total | Aprovados | Reprovados |
|---|---|---|
| 3 | 2 | 1 |

## Conclusão
Os testes revelaram uma falha de validação no endpoint PUT /api/usuario/atualizar/:id. A API não valida se o campo nome está vazio, aceitando dados inválidos e retornando 200 quando deveria retornar 400.

## Evidências

### CT01 – Aprovado
*(cole aqui o print do Postman mostrando 200 OK)*

### CT02 – Reprovado
*(cole aqui o print do Postman mostrando 200 OK quando esperava 400)*

### CT03 – Aprovado
*(cole aqui o print do Postman mostrando 404 Not Found)*
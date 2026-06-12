# Pergunta 4 – Relatório de Execução de Testes

**Aluno:** Keven Régio

## Endpoint testado
POST /api/usuario/cadastrar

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
| CT01 – Dados válidos | 201 Created | 201 Created | ✅ Aprovado |
| CT02 – Email inválido | 400 Bad Request | 201 Created | ❌ Reprovado |
| CT03 – Senha curta | 400 Bad Request | 201 Created | ❌ Reprovado |

## Resumo

| Total | Aprovados | Reprovados |
|---|---|---|
| 3 | 1 | 2 |

## Conclusão
Os testes revelaram falhas de validação no endpoint. A API não valida o formato do e-mail nem o tamanho mínimo da senha, aceitando dados inválidos e retornando 201 quando deveria retornar 400.

## Evidências

### CT01 – Aprovado
*(cole aqui o print do Postman mostrando 201 Created)*

### CT02 – Reprovado
*(cole aqui o print do Postman mostrando 201 quando esperava 400)*

### CT03 – Reprovado
*(cole aqui o print do Postman mostrando 201 quando esperava 400)*
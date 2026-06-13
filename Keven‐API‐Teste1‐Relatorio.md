# Pergunta 4 – Relatório de Execução de Testes

**Aluno:** Keven Régio

## Endpoint testado
POST /api/usuario/login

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
| CT01 – Login válido | 200 OK | 200 OK | ✅ Aprovado |
| CT02 – Senha incorreta | 401 Unauthorized | 401 Unauthorized | ✅ Aprovado |
| CT03 – Email não cadastrado | 401 Unauthorized | 401 Unauthorized | ✅ Aprovado |

## Resumo

| Total | Aprovados | Reprovados |
|---|---|---|
| 3 | 3 | 0 |

## Conclusão
Os testes executados no endpoint POST /api/usuario/login apresentaram conformidade com o comportamento esperado, sem divergências entre resultado obtido e resultado esperado.

## Evidências

### CT01 – Login válido
*(cole aqui o print do Postman mostrando 200 OK)*

### CT02 – Senha incorreta
*(cole aqui o print do Postman mostrando 401 Unauthorized)*

### CT03 – Email não cadastrado
*(cole aqui o print do Postman mostrando 401 Unauthorized)*
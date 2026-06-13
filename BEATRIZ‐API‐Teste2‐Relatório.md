# Pergunta 8 - Relatório de execução
### Ambiente de Testes
Item | Valor
-- | --
Ferramenta | Postman
Ambiente | http://localhost:3000
Método | POST
Endpoint | /api/usuario/cadastrar

### Resultados
Caso | Resultado Esperado | Resultado Obtido | Status
-- | -- | -- | --
CT1 | POST 201 | POST 201 | Aprovado
CT2 | POST 400 | POST 400 | Aprovado
CT3 | POST 400 | POST 400 | Aprovado
CT4 | POST 400 | POST 400 | Aprovado
CT5 | POST 400 | POST 201 | Reprovado

<img width="1257" height="647" alt="Captura de tela 2026-06-12 150253" src="https://github.com/user-attachments/assets/d5910f50-d514-4f4f-8eaf-489b414679ed" />


#### Resumo 
Total de Testes | Aprovados | Reprovados
-- | -- | --
5 | 4 | 1
***
## Conclusão
Os testes realizados no endpoint de cadastro de usuários identificaram uma divergência entre o comportamento esperado e o comportamento obtido no caso CT5. O sistema permitiu o cadastro de um usuário com senha contendo menos de 6 caracteres, retornando código HTTP 201 quando era esperado HTTP 400. Os demais cenários apresentaram comportamento compatível com os resultados esperados.

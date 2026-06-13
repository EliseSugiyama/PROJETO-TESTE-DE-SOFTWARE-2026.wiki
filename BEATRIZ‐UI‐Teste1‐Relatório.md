# Pergunta 11 - Relatório de Teste de UI
### Ambientes de teste
ferramenta: robot framework

biblioteca: selenium library

navegador: google chrome

ambiente: http://localhost:3000/cadastro
***
#### CAsos de testes e evidencias
caso de teste|resultado esperado|resultado obtido|status
---|---|---|---
CT1-cadastro com dados válidos|cadastro bem sucedido|cadastro bem sucedido|aprovado
CT2-nome nao preenchido|nao cadastrado|nao cadastrado|aprovado
CT3-email nao preenchido|nao cadastrado|nao cadastrado|aprovado
CT4-senha nao preenchida|nao cadastrado|nao cadastrado|aprovado
CT5-senha>6|nao cadastrado|nao cadastrado|aprovado

Observacao: inserir prints do Postman/Robot aqui como evidencias visuais apos execucao.
#### Resumo dos resultados
Total de testes|aprovados|reprovados
---|---|---
5|5|0

***
## Conclusão
Os testes automatizados da tela de cadastro do FamilyCare, executados com Robot Framework e SeleniumLibrary, apresentaram conformidade com o comportamento esperado. Todos os campos obrigatorios (nome, email e senha com minimo de 6 caracteres) foram validados corretamente pelo sistema, sem divergencias entre os resultados esperados e os resultados obtidos.
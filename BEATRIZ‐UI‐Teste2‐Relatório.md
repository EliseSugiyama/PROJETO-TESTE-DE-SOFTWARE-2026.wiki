# Pergunta 14 - Relatório
## Ambiente de testes
ferramenta: robot framework

biblioteca: selenium library

navegador: google chrome

ambiente: http://localhost:3000/home
***
#### casos de teste e evidencia
caso de teste|resultado esperado|resultado obtido|status
---|---|---|---
ct1-todos os campos preenchidos|cadastrado|cadastrado|aprovado
ct2-campos minimos (titulol,tipo,horario)|cadastrado|cadastrado|aprovado
ct3-tipo nao selecionado|nao cadastrado|nao cadastrado|aprovado
ct4-titulo nao selecionado|nao cadastrado|nao cadastrado|aprovado
ct5-horario nao preenchido|nao cadastrado|nao cadastrado|aprovado

#### resumo dos resultados
total de testes|aprovados|reprovados
---|---|---
5|5|0

***
## Conclusão
Os testes automatizados do modal de criacao de consultas do FamilyCare, executados com Robot Framework e SeleniumLibrary, apresentaram conformidade com o comportamento esperado. A criacao com todos os campos (CT01), com campos minimos (CT02) e as validacoes de campos obrigatorios titulo (CT04), tipo (CT03) e horario (CT05) funcionaram corretamente, sem divergencias entre os resultados esperados e os resultados obtidos.
# Teste de Interface 2 — Relatório de Execução
 
## Funcionalidade testada
 
Edição dos detalhes da consulta (RF2)
 
---
 
## Ambiente de testes
 
| Item              | Valor                             |
|-------------------|-----------------------------------|
| Ferramenta        | Robot Framework + SeleniumLibrary |
| Navegador         | Google Chrome                     |
| Ambiente          | Local (localhost)                 |
| URL               | `http://localhost:3000`           |
| Data de execução  | 12/06/2026                        |
| Executor          | Nicholas                          |
 
---
 
## Comando de execução utilizado
 
```bash
robot teste_ui_2_editar_consulta.robot
```
 
---
 
## Casos de Teste e Evidências
 
### CT01 — Dados válidos completos
 
| Campo              | Valor                                   |
|--------------------|-----------------------------------------|
| Resultado esperado | Mensagem: Consulta atualizada com sucesso |
| Resultado obtido   | Mensagem: Consulta atualizada com sucesso |
| Status             | ✅ Aprovado                             |
 
**Evidência:** Com data `2026-06-20`, horário `14:00`, especialidade e nome do médico preenchidos, após clicar em Salvar o elemento `#mensagem` exibiu o texto esperado. O Robot Framework registrou `Element Text Should Be` com PASS em todos os assertions do caso.
 
---
 
### CT02 — Data passada
 
| Campo              | Valor                         |
|--------------------|-------------------------------|
| Resultado esperado | Erro: Data deve ser futura    |
| Resultado obtido   | Erro: Data deve ser futura    |
| Status             | ✅ Aprovado                   |
 
**Evidência:** Com data `2026-06-01`, após clicar em Salvar o elemento `#erroData` exibiu "Data deve ser futura". Assertion com PASS no log.
 
---
 
### CT03 — Data vazia
 
| Campo              | Valor                    |
|--------------------|--------------------------|
| Resultado esperado | Erro: Campo obrigatório  |
| Resultado obtido   | Erro: Campo obrigatório  |
| Status             | ✅ Aprovado              |
 
**Evidência:** Ao submeter o formulário com o campo data vazio, o elemento `#erroData` exibiu "Campo obrigatório". Assertion com PASS.
 
---
 
### CT04 — Horário inválido
 
| Campo              | Valor                    |
|--------------------|--------------------------|
| Resultado esperado | Erro: Horário inválido   |
| Resultado obtido   | Erro: Horário inválido   |
| Status             | ✅ Aprovado              |
 
**Evidência:** Com horário `25:99`, o elemento `#erroHorario` exibiu "Horário inválido" após tentativa de submissão. Assertion com PASS.
 
---
 
### CT05 — Horário vazio
 
| Campo              | Valor                    |
|--------------------|--------------------------|
| Resultado esperado | Erro: Campo obrigatório  |
| Resultado obtido   | Erro: Campo obrigatório  |
| Status             | ✅ Aprovado              |
 
**Evidência:** Com campo horário vazio, o elemento `#erroHorario` exibiu "Campo obrigatório". Assertion com PASS.
 
---
 
## Arquivos de Evidência da Execução
 
| Arquivo       | Descrição                              | Link                                                                                              |
|---------------|----------------------------------------|---------------------------------------------------------------------------------------------------|
| `report.html` | Resumo executivo da execução dos testes | [Abrir report.html](../PROJETO/testes/ui/resultado-ui-2/report.html) |
| `log.html`    | Log detalhado da execução              | [Abrir log.html](../PROJETO/testes/ui/resultado-ui-2/log.html)     |
| `output.xml`  | Resultado bruto dos testes             | [Abrir output.xml](../PROJETO/testes/ui/resultado-ui-2/output.xml) |
 
---
 
## Resumo dos Resultados
 
| Total de testes | Aprovados | Reprovados |
|-----------------|-----------|------------|
| 5               | 5         | 0          |
 
---
 
## Conclusão
 
Os testes automatizados de interface para a funcionalidade de edição de consulta foram executados com sucesso. As partições de equivalência aplicadas aos campos de data e horário cobriram corretamente os cenários de entrada válida, entrada inválida e campo obrigatório vazio, sem divergências entre os resultados esperados e os obtidos.
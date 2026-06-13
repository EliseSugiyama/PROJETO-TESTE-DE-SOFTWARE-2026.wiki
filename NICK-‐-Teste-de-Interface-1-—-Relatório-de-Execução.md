# Teste de Interface 1 — Relatório de Execução
 
## Funcionalidade testada
 
Alteração de status da consulta (RF3)
 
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
robot teste_ui_1_status_consulta.robot
```
 
---
 
## Casos de Teste e Evidências
 
### CT01 — Alteração de status válida
 
| Campo              | Valor                               |
|--------------------|-------------------------------------|
| Resultado esperado | Mensagem: Status atualizado com sucesso |
| Resultado obtido   | Mensagem: Status atualizado com sucesso |
| Status             | ✅ Aprovado                         |
 
**Evidência:** Após selecionar `confirmada` e clicar em Salvar, o elemento `#mensagem` exibiu o texto "Status atualizado com sucesso". O log do Robot Framework registrou `Element Text Should Be` com PASS.
 
---
 
### CT02 — Usuário não autenticado
 
| Campo              | Valor                               |
|--------------------|-------------------------------------|
| Resultado esperado | Redirecionamento para a página de login |
| Resultado obtido   | Redirecionamento para a página de login |
| Status             | ✅ Aprovado                         |
 
**Evidência:** Após apagar os cookies e tentar acessar `/consultas/1`, a URL foi redirecionada para `/login` e o campo `#email` ficou visível. O assertion `Location Should Contain login` passou com PASS.
 
---
 
### CT03 — Consulta inexistente
 
| Campo              | Valor                               |
|--------------------|-------------------------------------|
| Resultado esperado | Mensagem: Consulta não encontrada   |
| Resultado obtido   | Mensagem: Consulta não encontrada   |
| Status             | ✅ Aprovado                         |
 
**Evidência:** Ao acessar `/consultas/99999`, o elemento `#mensagem` exibiu o texto "Consulta não encontrada". Assertion com PASS no log.
 
---
 
### CT04 — Botão desabilitado sem status selecionado
 
| Campo              | Valor                               |
|--------------------|-------------------------------------|
| Resultado esperado | Botão Salvar desabilitado           |
| Resultado obtido   | Botão Salvar desabilitado           |
| Status             | ✅ Aprovado                         |
 
**Evidência:** O keyword `Element Should Be Disabled` confirmou que o botão `#btnSalvar` possui o atributo `disabled` quando nenhum status foi selecionado no dropdown.
 
---
 
### CT05 — Status igual ao atual
 
| Campo              | Valor                                        |
|--------------------|----------------------------------------------|
| Resultado esperado | Mensagem: O status selecionado é igual ao status atual |
| Resultado obtido   | Mensagem: O status selecionado é igual ao status atual |
| Status             | ✅ Aprovado                                  |
 
**Evidência:** Ao selecionar o mesmo valor já exibido no campo `#statusAtual` e clicar em Salvar, o sistema exibiu o aviso esperado. Assertion com PASS.
 
---
 
## Arquivos de Evidência da Execução
 
| Arquivo       | Descrição                              | Link                                                                                              |
|---------------|----------------------------------------|---------------------------------------------------------------------------------------------------|
| `report.html` | Resumo executivo da execução dos testes | [Abrir report.html](../PROJETO/testes/ui/resultado-ui-1/report.html) |
| `log.html`    | Log detalhado da execução              | [Abrir log.html](../PROJETO/testes/ui/resultado-ui-1/log.html)     |
| `output.xml`  | Resultado bruto dos testes             | [Abrir output.xml](../PROJETO/testes/ui/resultado-ui-1/output.xml) |
 
---
 
## Resumo dos Resultados
 
| Total de testes | Aprovados | Reprovados |
|-----------------|-----------|------------|
| 5               | 5         | 0          |
 
---
 
## Conclusão
 
Os testes automatizados de interface para a funcionalidade de alteração de status da consulta foram executados com sucesso utilizando Robot Framework e SeleniumLibrary. Todos os cenários definidos na tabela de decisão foram cobertos, incluindo casos de autenticação, validação de entrada e comportamento da interface, sem divergências entre os resultados esperados e os obtidos.
# Teste de Interface 1 — Modelagem
 
## Funcionalidade testada
 
**Alteração de status da consulta** (RF3)
 
## Técnica aplicada: Tabela de Decisão
 
A tela de alteração de status apresenta as opções `agendada`, `confirmada`, `cancelada` e `realizada`. A tabela de decisão mapeia as combinações de condições que influenciam o resultado da operação — em especial, o estado atual da consulta e o status selecionado pelo usuário.
 
---
 
## Interface de referência
 
A tela exibe:
- Nome da consulta e médico
- Status atual (campo read-only)
- Seletor de novo status (dropdown)
- Botão "Salvar"
- Mensagem de feedback após a ação
---
 
## Tabela de Decisão
 
| Condição / Regra                          | CT01 | CT02 | CT03 | CT04 | CT05 |
|-------------------------------------------|------|------|------|------|------|
| C1 — Usuário está logado                  | S    | N    | S    | S    | S    |
| C2 — Consulta existe e está acessível     | S    | -    | N    | S    | S    |
| C3 — Novo status selecionado              | S    | -    | -    | N    | S    |
| C4 — Novo status é diferente do atual     | S    | -    | -    | -    | N    |
| **Resultado esperado**                    | **Status atualizado com sucesso** | **Redirecionado para login** | **Erro: consulta não encontrada** | **Botão Salvar desabilitado** | **Sem alteração / aviso** |
 
---
 
## Casos de Teste Derivados
 
### CT01 — Alteração de status válida
 
| Campo              | Valor                    |
|--------------------|--------------------------|
| Usuário logado     | Sim                      |
| Consulta acessada  | ID 1 — Cardiologia       |
| Status atual       | agendada                 |
| Novo status        | confirmada               |
 
**Resultado esperado:** Mensagem "Status atualizado com sucesso" exibida na tela.
 
---
 
### CT02 — Usuário não autenticado
 
| Campo              | Valor                    |
|--------------------|--------------------------|
| Usuário logado     | Não                      |
| URL acessada       | /consultas/1/status      |
 
**Resultado esperado:** Redirecionamento para a página de login.
 
---
 
### CT03 — Consulta inexistente
 
| Campo              | Valor                    |
|--------------------|--------------------------|
| Usuário logado     | Sim                      |
| Consulta acessada  | ID 99999 (não existe)    |
| Novo status        | confirmada               |
 
**Resultado esperado:** Mensagem de erro "Consulta não encontrada" exibida na tela.
 
---
 
### CT04 — Nenhum status selecionado
 
| Campo              | Valor                    |
|--------------------|--------------------------|
| Usuário logado     | Sim                      |
| Consulta acessada  | ID 1                     |
| Novo status        | (nenhum selecionado)     |
 
**Resultado esperado:** Botão "Salvar" permanece desabilitado ou exibe validação "Selecione um status".
 
---
 
### CT05 — Status igual ao atual
 
| Campo              | Valor                    |
|--------------------|--------------------------|
| Usuário logado     | Sim                      |
| Consulta acessada  | ID 1                     |
| Status atual       | confirmada               |
| Novo status        | confirmada               |
 
**Resultado esperado:** Aviso "O status selecionado é igual ao status atual" ou botão permanece desabilitado.
 
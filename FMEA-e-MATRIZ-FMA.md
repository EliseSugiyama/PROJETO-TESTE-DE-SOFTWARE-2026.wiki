# Análise e Controle de Risco de Produto
 
## Tabela FMEA
 
| Função / Requisito | Modo de Falha | Efeito | Causa | S | O | D | RPN | Ação de Controle |
|--------------------|---------------|--------|-------|---|---|---|-----|------------------|
| RF2 – Editar consulta | Alterações na consulta não salvas após confirmação | Usuário acredita ter atualizado os dados mas a consulta permanece desatualizada; pode comparecer no horário ou local errado | Requisição de edição falha silenciosamente; ausência de tratamento da resposta da API no frontend | 8 | 4 | 5 | 160 | Teste de persistência (TF1): editar um campo da consulta, salvar e recarregar a tela para confirmar que o novo valor foi mantido |
| RF4 – Registrar tarefas médicas | Tarefa médica não exibida na listagem após ser criada | Cuidador não visualiza a tarefa recém-criada e pode deixar de executá-la | Falha na atualização do estado da listagem após criação; ausência de sincronização entre criação e exibição | 8 | 5 | 4 | 160 | Teste de integração (TF2): criar uma tarefa e verificar imediatamente que ela aparece na listagem do paciente correspondente |
| RF6 – Definir data e hora das tarefas | Data ou hora da tarefa salva incorretamente | Lembrete disparado no horário errado; cuidador perde o aviso de medicação ou procedimento | Ausência de validação dos valores de data e hora antes da persistência; campos aceitos sem verificação de formato ou domínio | 8 | 5 | 5 | 200 | Teste de validação de campos (TF3): inserir valores de data e hora e verificar que os dados exibidos após salvamento correspondem exatamente ao que foi digitado |
| RF7 – Enviar lembretes de tarefas | Lembrete de tarefa não enviado no horário agendado | Cuidador não recebe aviso de medicação, consulta ou procedimento; risco direto à saúde do paciente | Serviço de agendamento (scheduler) inativo ou tarefa removida da fila sem confirmação de envio | 9 | 4 | 5 | 180 | Teste de disparo de notificação (TF4): cadastrar tarefa com horário próximo e verificar o recebimento do lembrete pelo responsável no horário correto |
| RF3 – Alterar status da consulta | Transição de status inválida permitida (ex: "Cancelada" → "Confirmada") | Inconsistência no ciclo de vida da consulta; família recebe informação contraditória sobre o compromisso médico | Regras de transição implementadas apenas no frontend, sem validação no backend; requisição direta à API contorna as restrições | 6 | 5 | 5 | 150 | Teste de máquina de estados (TF5): tentar transições inválidas tanto pela interface quanto por requisição direta à API e verificar rejeição em ambos os casos |
| RF4 – Registrar tarefas médicas | Tarefas do paciente não exibidas na tela | Cuidadores e assistentes do paciente ficam sem acesso às tarefas médicas, podendo levar ao não cumprimento de medicamentos com horários rígidos, consultas ou procedimentos de urgência | Falha na consulta ao banco de dados ou erro de renderização da listagem; dados retornados pela API não chegam ao componente de exibição | 9 | 6 | 3 | 162 | Teste de renderização da listagem (TF6): verificar que todas as tarefas cadastradas para o paciente são exibidas corretamente na tela após o carregamento |
 
---

## Controle de Risco
 
Ações de controle baseadas em teste para os modos de falha identificados na análise FMEA.
 
---
 
***TF1 — Teste de persistência de edição***
 
**Modo de falha controlado:** Alterações na consulta não salvas após confirmação (RF2) — prioridade alta (S=8).
 
**Descrição:** Editar um campo da consulta (ex: nome do médico), salvar e recarregar a tela. Verificar que o valor atualizado é exibido e que a API retornou confirmação de sucesso (HTTP 200).
 
---
 
***TF2 — Teste de integração criação × listagem***
 
**Modo de falha controlado:** Tarefa médica não exibida na listagem após ser criada (RF4) — prioridade alta (S=8).
 
**Descrição:** Criar uma nova tarefa médica com todos os campos obrigatórios preenchidos e verificar imediatamente que ela aparece na listagem do paciente, sem necessidade de recarregar a página manualmente.
 
---
 
***TF3 — Teste de validação de data e hora***
 
**Modo de falha controlado:** Data ou hora da tarefa salva incorretamente (RF6) — prioridade alta (S=8).
 
**Descrição:** Inserir valores específicos de data e hora em uma tarefa, salvar e recarregar a tela. Verificar que os valores exibidos correspondem exatamente ao que foi digitado, sem alteração de formato ou valor.
 
---
 
***TF4 — Teste de disparo de lembrete***
 
**Modo de falha controlado:** Lembrete de tarefa não enviado no horário agendado (RF7) — prioridade alta (S=9).
 
**Descrição:** Cadastrar uma tarefa com horário próximo ao atual (em ambiente de teste) e verificar que o responsável recebe a notificação no horário correto. Verificar também que tarefas canceladas não geram lembrete.
 
---
 
***TF5 — Teste de transição de status***
 
**Modo de falha controlado:** Transição de status inválida permitida (RF3) — prioridade média (S=6).
 
**Descrição:** Tentar alterar o status de uma consulta para uma transição inválida (ex: "Cancelada" → "Confirmada") tanto pela interface quanto por requisição direta à API. Verificar que ambos rejeitam a operação e que o status original é mantido. Apesar do RPN de 150, a Severidade 6 indica efeito moderado ao usuário — a falha gera inconsistência de dados mas não representa risco direto à saúde do paciente, diferentemente dos modos de prioridade alta.
 
---
 
***TF6 — Teste de renderização da listagem de tarefas***
 
**Modo de falha controlado:** Tarefas do paciente não exibidas na tela (RF4) — prioridade alta (S=9).
 
**Descrição:** Com múltiplas tarefas cadastradas para um paciente, acessar a tela de tarefas e verificar que todas são exibidas corretamente após o carregamento. Testar também após recarregamento da página e com diferentes quantidades de tarefas cadastradas.

---
 
## Matriz FMEA — Severidade × Ocorrência
 
A matriz classifica os modos de falha com base na combinação entre Severidade e Ocorrência, seguindo a metodologia FMEA. A prioridade de ação é determinada principalmente pela Severidade, conforme orientação de Carpinetti (2016).
A matriz classifica os modos de falha conforme a zona de risco resultante da combinação entre Severidade e Ocorrência.

 
| Modo de Falha | S | O | RPN | Prioridade |
|---------------|---|---|-----|------------|
| Data/hora da tarefa salva incorretamente | 8 | 5 | 200 | Alta |
| Lembrete não enviado no horário agendado | 9 | 4 | 180 | Alta |
| Tarefas do paciente não exibidas na tela | 9 | 6 | 162 | Alta |
| Alterações na consulta não salvas | 8 | 4 | 160 | Alta |
| Tarefa não exibida após criação | 8 | 5 | 160 | Alta |
| Transição de status inválida permitida | 6 | 5 | 150 | Média |
 

Os modos classificados como prioridade alta concentram-se nos requisitos RF4 e RF7, que envolvem o registro e acompanhamento de tarefas médicas — funcionalidades de maior impacto direto ao paciente. O modo TF5 apresenta Severidade 6, indicando efeito moderado ao usuário, o que justifica prioridade média mesmo com RPN próximo aos demais.

---


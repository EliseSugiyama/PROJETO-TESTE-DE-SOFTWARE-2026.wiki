# Monitoramento: Rastreabilidade
 
## Índices
 
### Requisitos
 
| Código | Requisito |
|--------|-----------|
| R1 | RF2 — Editar consulta |
| R2 | RF3 — Alterar status da consulta |
| R3 | RF4 — Registrar tarefas médicas |
| R4 | RF6 — Definir data e hora das tarefas |
| R5 | RF7 — Enviar lembretes de tarefas |
 
### Modos de Falha
 
| Código | Modo de Falha |
|--------|---------------|
| F1 | Alterações na consulta não salvas após confirmação |
| F2 | Tarefa médica não exibida na listagem após ser criada |
| F3 | Data ou hora da tarefa salva incorretamente |
| F4 | Lembrete de tarefa não enviado no horário agendado |
| F5 | Transição de status inválida permitida |
| F6 | Tarefas do paciente não exibidas na tela |
 
### Testes de Aceite
 
| Código | Descrição |
|--------|-----------|
| T1 | Editar e salvar campos da consulta com sucesso |
| T2 | Alterar status da consulta por fluxo válido |
| T3 | Criar tarefa médica com todos os campos obrigatórios |
| T4 | Definir data e hora de tarefa e verificar exibição correta |
| T5 | Verificar recebimento de lembrete pelo responsável |
| T6 | Verificar listagem completa de tarefas do paciente |
 
### Testes de Controle de Falha
 
| Código | Modo de Falha Relacionado |
|--------|---------------------------|
| TF1 | F1 — Alterações não salvas |
| TF2 | F2 — Tarefa não exibida após criação |
| TF3 | F3 — Data/hora incorreta |
| TF4 | F4 — Lembrete não enviado |
| TF5 | F5 — Transição de status inválida |
| TF6 | F6 — Tarefas não exibidas na tela |
 
---
 
## Matriz de Rastreabilidade
 
**Estados:**
 
| Estado | Significado |
|--------|-------------|
| P | Pendente |
| C | Em construção |
| I | Implementado |
| A | Aprovado |
| R | Reprovado |
| - | Não se aplica |
 
### Testes de Aceite × Requisitos
 
| Teste | R1 | R2 | R3 | R4 | R5 |
|-------|----|----|----|----|-----|
| T1 | P | - | - | - | - |
| T2 | - | P | - | - | - |
| T3 | - | - | P | - | - |
| T4 | - | - | - | P | - |
| T5 | - | - | - | - | P |
| T6 | - | - | P | - | - |
 
### Testes de Controle × Modos de Falha
 
| Teste | F1 | F2 | F3 | F4 | F5 | F6 |
|-------|----|----|----|----|----|----|
| TF1 | P | - | - | - | - | - |
| TF2 | - | P | - | - | - | - |
| TF3 | - | - | P | - | - | - |
| TF4 | - | - | - | P | - | - |
| TF5 | - | - | - | - | P | - |
| TF6 | - | - | - | - | - | P |
 
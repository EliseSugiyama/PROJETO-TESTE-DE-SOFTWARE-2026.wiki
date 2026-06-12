# Teste de Interface 2 — Modelagem
 
## Funcionalidade testada
 
**Edição dos detalhes da consulta** (RF2)
 
## Técnica aplicada: Particionamento de Equivalência
 
O formulário de edição de consulta contém múltiplos campos. A técnica de particionamento de equivalência identifica classes de entradas válidas e inválidas para cada campo relevante, permitindo cobertura eficiente sem redundância.
 
---
 
## Interface de referência
 
O formulário de edição contém os campos:
- **Data da consulta** (obrigatório — deve ser futura)
- **Horário** (obrigatório — formato HH:MM)
- **Especialidade** (opcional)
- **Nome do médico** (opcional)
- **Exames pendentes** (checkbox)
- **Botão "Salvar alterações"**
---
 
## Partições de Equivalência
 
### Campo: Data da consulta
 
| Partição | Descrição                          | Resultado Esperado           |
|----------|------------------------------------|------------------------------|
| P1       | Data futura válida (`2026-06-20`)  | Formulário salvo com sucesso |
| P2       | Data passada (`2026-06-01`)        | Erro: data deve ser futura   |
| P3       | Campo vazio                        | Erro: campo obrigatório      |
 
### Campo: Horário
 
| Partição | Descrição                     | Resultado Esperado           |
|----------|-------------------------------|------------------------------|
| P4       | Horário válido (`14:00`)      | Formulário salvo com sucesso |
| P5       | Horário inválido (`25:99`)    | Erro: horário inválido       |
| P6       | Campo vazio                   | Erro: campo obrigatório      |
 
---
 
## Casos de Teste Derivados
 
### CT01 — Dados válidos completos (P1 + P4)
 
| Campo           | Valor            |
|-----------------|------------------|
| Data            | 2026-06-20       |
| Horário         | 14:00            |
| Especialidade   | Cardiologia      |
| Nome do médico  | Dr. Carlos Lima  |
| Exames pendentes| marcado          |
 
**Resultado esperado:** Mensagem "Consulta atualizada com sucesso" exibida.
 
---
 
### CT02 — Data passada (P2)
 
| Campo           | Valor            |
|-----------------|------------------|
| Data            | 2026-06-01       |
| Horário         | 14:00            |
 
**Resultado esperado:** Mensagem de validação "Data deve ser futura" exibida abaixo do campo.
 
---
 
### CT03 — Data vazia (P3)
 
| Campo           | Valor            |
|-----------------|------------------|
| Data            | (vazio)          |
| Horário         | 14:00            |
 
**Resultado esperado:** Mensagem de validação "Campo obrigatório" exibida abaixo do campo de data.
 
---
 
### CT04 — Horário inválido (P5)
 
| Campo           | Valor            |
|-----------------|------------------|
| Data            | 2026-06-20       |
| Horário         | 25:99            |
 
**Resultado esperado:** Mensagem de validação "Horário inválido" exibida abaixo do campo.
 
---
 
### CT05 — Horário vazio (P6)
 
| Campo           | Valor            |
|-----------------|------------------|
| Data            | 2026-06-20       |
| Horário         | (vazio)          |
 
**Resultado esperado:** Mensagem de validação "Campo obrigatório" exibida abaixo do campo de horário.
 
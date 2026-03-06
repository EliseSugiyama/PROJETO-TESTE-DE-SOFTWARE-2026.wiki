Os seguintes requisitos de Software foram identificados:

### RF1 - Visualizar detalhes da próxima consulta - Hdu1, RDN.

- Dado que o membro da família está logado no sistema
E existe uma consulta registrada para o paciente
Quando ele acessar a área de consultas
Então o sistema deve exibir os detalhes da próxima consulta.

### RF2 - Editar consulta - HdU2, RdN.

- Dado que existe uma consulta cadastrada
Quando o membro da família editar os detalhes da consulta
Então o sistema deve salvar as alterações realizadas.

### RF3 - Alterar status da consulta - HdU3, RdN.

- Dado que existe uma consulta registrada
Quando o membro da família alterar o status da consulta
Então o sistema deve atualizar o status da consulta no sistema.

### RF4 - Registrar tarefas médicas - RdN.

- Dado que o usuário está na tela de criação de tarefas
Quando ele registrar uma nova tarefa médica
Então o sistema deve salvar a tarefa para o paciente.

### RF5 - Alterar responsável - HdU4, RdN.

- Dado que existe uma consulta cadastrada
Quando o membro da família definir um novo responsável
Então o sistema deve atualizar o responsável pela consulta.

### RF6 - Definir data e hora das tarefas - RdN.

- Dado que o usuário está criando uma tarefa
Quando ele selecionar uma data e horário no calendário
Então o sistema deve registrar essas informações na tarefa.

### RF7 - Enviar lembretes de tarefas - RdN.

- Dado que existe uma tarefa cadastrada com data definida
Quando o horário da tarefa estiver próximo
Então o sistema deve enviar um lembrete ao responsável.

### RF8 - Permitir orientações de profissionais de saúde - RdN.

- Dado que o profissional de saúde está logado no sistema
Quando ele enviar uma orientação ao cuidador
Então o sistema deve registrar e exibir a orientação.

### RNF1 - Não Funcional – Limitação de diagnóstico.

- O sistema não deve realizar diagnósticos médicos.

### RNF2 - Não Funcional - Limitação de automação clínica.

- O sistema não deve automatizar decisões clínicas ou tratamentos.

### RNF3 - Não Funcional - Limitação de serviços externos.

- O sistema não deve realizar compras ou entregas de medicamentos.
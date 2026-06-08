# CT-001 — Cadastro com dados válidos

| Campo | Valor |
|---|---|
| **ID** | CT-001 |
| **Nome** | Cadastro com dados válidos |
| **Requisito(s)** | RF01 (cadastro de usuário) |
| **Técnica** | Partição de Equivalência |
| **Tipo** | Teste de Aceite |
| **Pré-condições** | Servidor rodando. Banco de dados acessível. O e-mail `novo@teste.com` não existe cadastrado. |
| **Dados de entrada** | nome: `Ana Costa` · email: `novo@teste.com` · senha: `senha123` |
| **Status** | Não executado |

### Passos
1. Acessar `http://localhost:3000/cadastro`
2. Preencher o campo **Nome Completo** com `Ana Costa`
3. Preencher o campo **E-mail** com `novo@teste.com`
4. Preencher o campo **Senha** com `senha123`
5. Clicar em **Criar Conta**

### Resultado Esperado
- O sistema envia `POST /api/usuario/cadastrar` com status `201 Created`
- O alerta exibe: _"Conta criada com sucesso! Faça login para continuar."_
- O usuário é redirecionado para a tela de login (`/`)
- O registro é persistido no banco na tabela `usuario`

### Resultado Obtido
_(preencher durante execução)_

### Observações
Classe válida: todos os campos obrigatórios preenchidos corretamente, e-mail inédito, senha com comprimento suficiente.

---

# CT-002 — Cadastro com e-mail já existente

| Campo | Valor |
|---|---|
| **ID** | CT-002 |
| **Nome** | Cadastro com e-mail já existente |
| **Requisito(s)** | RF01, RdN de unicidade de e-mail |
| **Técnica** | Partição de Equivalência |
| **Tipo** | Controle de Falha |
| **Pré-condições** | O e-mail `duplicado@teste.com` já existe cadastrado no banco. |
| **Dados de entrada** | nome: `João Silva` · email: `duplicado@teste.com` · senha: `abc123` |
| **Status** | Não executado |

### Passos
1. Acessar `http://localhost:3000/cadastro`
2. Preencher **Nome** com `João Silva`
3. Preencher **E-mail** com `duplicado@teste.com`
4. Preencher **Senha** com `abc123`
5. Clicar em **Criar Conta**

### Resultado Esperado
- O sistema retorna `409 Conflict`
- O alerta exibe: _"E-mail já cadastrado."_
- Nenhum registro duplicado é inserido no banco
- O usuário permanece na tela de cadastro

### Resultado Obtido
_(preencher durante execução)_

### Observações
Classe inválida: e-mail duplicado. O banco possui restrição `UNIQUE` na coluna `email`.

---

# CT-003 — Cadastro com senha abaixo do mínimo

| Campo | Valor |
|---|---|
| **ID** | CT-003 |
| **Nome** | Cadastro com senha abaixo do limite mínimo (5 caracteres) |
| **Requisito(s)** | RF01 |
| **Técnica** | Análise de Valor de Borda |
| **Tipo** | Controle de Falha |
| **Pré-condições** | Servidor rodando. E-mail `borda@teste.com` ainda não cadastrado. |
| **Dados de entrada** | nome: `Teste Borda` · email: `borda@teste.com` · senha: `12345` (5 caracteres — abaixo do mínimo de 6) |
| **Status** | Não executado |

### Passos
1. Acessar `http://localhost:3000/cadastro`
2. Preencher **Nome** com `Teste Borda`
3. Preencher **E-mail** com `borda@teste.com`
4. Preencher **Senha** com `12345`
5. Clicar em **Criar Conta**

### Resultado Esperado
- O atributo `minlength="6"` do HTML impede o envio do formulário
- O browser exibe mensagem de validação nativa: _"Use ao menos 6 caracteres"_ (ou equivalente)
- Nenhuma requisição é enviada ao servidor
- Nenhum registro é criado no banco

### Resultado Obtido
_(preencher durante execução)_

### Observações
Valor de borda inferior inválido: `5 < 6`. O campo `<input type="password" minlength="6">` deve bloquear o envio.

---

# CT-004 — Cadastro com senha no limite mínimo exato

| Campo | Valor |
|---|---|
| **ID** | CT-004 |
| **Nome** | Cadastro com senha exatamente no limite mínimo (6 caracteres) |
| **Requisito(s)** | RF01 |
| **Técnica** | Análise de Valor de Borda |
| **Tipo** | Teste de Aceite |
| **Pré-condições** | Servidor rodando. E-mail `borda2@teste.com` não existe. |
| **Dados de entrada** | nome: `Teste Borda` · email: `borda2@teste.com` · senha: `123456` (6 caracteres — no limite) |
| **Status** | Não executado |

### Passos
1. Acessar `http://localhost:3000/cadastro`
2. Preencher **Nome** com `Teste Borda`
3. Preencher **E-mail** com `borda2@teste.com`
4. Preencher **Senha** com `123456`
5. Clicar em **Criar Conta**

### Resultado Esperado
- O formulário é enviado sem bloqueio de validação
- O sistema retorna `201 Created`
- Alerta de sucesso é exibido
- Usuário é redirecionado para o login

### Resultado Obtido
_(preencher durante execução)_

### Observações
Valor de borda inferior válido: `6 = 6 (mínimo)`. Deve ser aceito normalmente.

---

# CT-005 — Login com credenciais válidas

| Campo | Valor |
|---|---|
| **ID** | CT-005 |
| **Nome** | Login com e-mail e senha corretos |
| **Requisito(s)** | RF02 (autenticação de usuário) |
| **Técnica** | Partição de Equivalência |
| **Tipo** | Teste de Aceite |
| **Pré-condições** | Usuário `ana@teste.com` / senha `senha123` já cadastrado no banco. |
| **Dados de entrada** | email: `ana@teste.com` · senha: `senha123` |
| **Status** | Não executado |

### Passos
1. Acessar `http://localhost:3000/`
2. Preencher **E-mail** com `ana@teste.com`
3. Preencher **Senha** com `senha123`
4. Clicar em **Entrar no Painel**

### Resultado Esperado
- O sistema retorna `200 OK` com objeto `{ sucesso: true, usuario: { id_usuario, nome, email, funcao_subtitulo } }`
- Os dados do usuário são armazenados na `sessionStorage`
- O usuário é redirecionado para `/home`
- O painel exibe o nome do usuário na sidebar

### Resultado Obtido
_(preencher durante execução)_

### Observações
Classe válida: e-mail e senha corretos. Verificar também que `userAuthenticated = 'true'` está salvo na `sessionStorage`.

---

# CT-006 — Login com senha incorreta

| Campo | Valor |
|---|---|
| **ID** | CT-006 |
| **Nome** | Login com senha incorreta |
| **Requisito(s)** | RF02 |
| **Técnica** | Partição de Equivalência |
| **Tipo** | Controle de Falha |
| **Pré-condições** | Usuário `ana@teste.com` cadastrado com senha `senha123`. |
| **Dados de entrada** | email: `ana@teste.com` · senha: `errada99` |
| **Status** | Não executado |

### Passos
1. Acessar `http://localhost:3000/`
2. Preencher **E-mail** com `ana@teste.com`
3. Preencher **Senha** com `errada99`
4. Clicar em **Entrar no Painel**

### Resultado Esperado
- O sistema retorna `401 Unauthorized`
- O alerta exibe: _"E-mail ou senha incorretos."_
- Nenhum dado é gravado na `sessionStorage`
- O usuário permanece na tela de login

### Resultado Obtido
_(preencher durante execução)_

### Observações
Classe inválida: senha divergente do cadastro. O sistema não deve indicar qual campo está errado (não revelar se o e-mail existe).

---

# CT-007 — Login com campos obrigatórios vazios

| Campo | Valor |
|---|---|
| **ID** | CT-007 |
| **Nome** | Tentativa de login com combinações de campos vazios |
| **Requisito(s)** | RF02 |
| **Técnica** | Tabela de Decisão |
| **Tipo** | Controle de Falha |
| **Pré-condições** | Servidor rodando. Tela de login acessível. |
| **Dados de entrada** | Ver tabela abaixo |
| **Status** | Não executado |

### Tabela de Decisão

| Regra | R1 | R2 | R3 | R4 |
|---|---|---|---|---|
| **E-mail preenchido** | Não | Sim | Não | Sim |
| **Senha preenchida** | Não | Não | Sim | Sim |
| **Ação esperada** | Bloquear (HTML) | Bloquear (HTML) | Bloquear (HTML) | Permitir envio |
| **Status HTTP** | — | — | — | 200 / 401 |

### Passos (para cada regra)
1. Acessar `http://localhost:3000/`
2. Preencher os campos conforme a regra da tabela (deixar vazio ou preencher)
3. Clicar em **Entrar no Painel**
4. Observar o comportamento do sistema

### Resultado Esperado
- **R1, R2, R3**: O atributo `required` dos campos HTML bloqueia o envio e exibe mensagem nativa do browser
- **R4**: A requisição é enviada; o resultado depende da validade das credenciais

### Resultado Obtido
_(preencher durante execução)_

### Observações
O bloqueio de R1–R3 ocorre no frontend (HTML5 `required`). Não chega ao backend.


# CT-008 — Criar consulta com todos os campos obrigatórios

| Campo | Valor |
|---|---|
| **ID** | CT-008 |
| **Nome** | Criar consulta com título, tipo, data e horário preenchidos |
| **Requisito(s)** | RF04, RF06, RdN02, RdN03 |
| **Técnica** | Tabela de Decisão |
| **Tipo** | Teste de Aceite |
| **Pré-condições** | Usuário autenticado na sessão. Data selecionada: data de hoje ou futura. |
| **Dados de entrada** | titulo: `Retorno Cardiologista` · tipo: `Consulta` · data: hoje · horario: `14:30` · medico_local: `Dr. Silva` · responsavel: `Maria` · tem_pendencias: `false` |
| **Status** | Não executado |

### Tabela de Decisão

| Regra | R1 | R2 | R3 | R4 | R5 |
|---|---|---|---|---|---|
| **Título preenchido** | Sim | Não | Sim | Sim | Sim |
| **Tipo selecionado** | Sim | Sim | Não | Sim | Sim |
| **Data válida (hoje ou futuro)** | Sim | Sim | Sim | Não | Sim |
| **Horário preenchido** | Sim | Sim | Sim | Sim | Não |
| **Resultado** | Cria (201) | Bloqueia | Bloqueia | Recusa (400) | Bloqueia |

### Passos (para a regra R1 — Teste de Aceite)
1. Fazer login e acessar `/home`
2. Selecionar a data de hoje no calendário
3. Clicar em **Nova Consulta**
4. Preencher **Título** com `Retorno Cardiologista`
5. Selecionar **Tipo** `Consulta`
6. Preencher **Horário** com `14:30`
7. Preencher **Médico/Local** com `Dr. Silva`
8. Preencher **Responsável** com `Maria`
9. Clicar em **Salvar**

### Resultado Esperado
- O sistema envia `POST /api/consulta/criar` com status `201 Created`
- O card da nova consulta aparece na lista do dia selecionado com status `A Fazer`
- O ponto de evento aparece no dia do calendário
- O card de resumo "Total hoje" incrementa em 1

### Resultado Obtido
_(preencher durante execução)_

### Observações
RdN03: status inicial sempre `a_fazer`. RdN02: título e tipo são obrigatórios.

---

# CT-009 — Criar consulta sem título

| Campo | Valor |
|---|---|
| **ID** | CT-009 |
| **Nome** | Tentativa de criar consulta sem preencher o título |
| **Requisito(s)** | RF04, RdN02 |
| **Técnica** | Partição de Equivalência |
| **Tipo** | Controle de Falha |
| **Pré-condições** | Usuário autenticado. Modal de nova consulta aberto. |
| **Dados de entrada** | titulo: _(vazio)_ · tipo: `Exame` · data: hoje · horario: `09:00` |
| **Status** | Não executado |

### Passos
1. Acessar `/home` autenticado
2. Clicar em **Nova Consulta**
3. Deixar o campo **Título** em branco
4. Selecionar **Tipo** `Exame`
5. Preencher **Horário** com `09:00`
6. Clicar em **Salvar**

### Resultado Esperado
- O atributo `required` do campo Título bloqueia o envio no frontend
- O browser exibe mensagem de validação: _"Preencha este campo"_
- Nenhuma requisição é enviada ao servidor
- Nenhum registro é inserido no banco

### Resultado Obtido
_(preencher durante execução)_

### Observações
Classe inválida de título: valor nulo/vazio. O backend também retornaria `400 Bad Request` se a validação frontend fosse contornada.

---

# CT-010 — Criar consulta sem tipo selecionado

| Campo | Valor |
|---|---|
| **ID** | CT-010 |
| **Nome** | Tentativa de criar consulta sem selecionar o tipo |
| **Requisito(s)** | RF04, RdN02 |
| **Técnica** | Partição de Equivalência |
| **Tipo** | Controle de Falha |
| **Pré-condições** | Usuário autenticado. Modal de nova consulta aberto. |
| **Dados de entrada** | titulo: `Exame de sangue` · tipo: _(opção padrão "Selecione...")_ · data: hoje · horario: `10:00` |
| **Status** | Não executado |

### Passos
1. Acessar `/home` autenticado
2. Clicar em **Nova Consulta**
3. Preencher **Título** com `Exame de sangue`
4. Manter o **Tipo** na opção padrão `Selecione...` (value vazio)
5. Preencher **Horário** com `10:00`
6. Clicar em **Salvar**

### Resultado Esperado
- O atributo `required` do campo Select bloqueia o envio
- O browser exibe mensagem de validação nativa
- Nenhuma requisição é enviada ao servidor

### Resultado Obtido
_(preencher durante execução)_

### Observações
Classe inválida de tipo: valor vazio (`""`). O select tem `required` e a opção padrão tem `value=""`.

---

# CT-011 — Agendar consulta para a data de hoje

| Campo | Valor |
|---|---|
| **ID** | CT-011 |
| **Nome** | Criação de consulta com data igual à data atual (borda válida) |
| **Requisito(s)** | RF04, RF06, RdN07 |
| **Técnica** | Análise de Valor de Borda |
| **Tipo** | Teste de Aceite |
| **Pré-condições** | Usuário autenticado. Data de hoje selecionada no calendário. |
| **Dados de entrada** | titulo: `Vacina gripe` · tipo: `Vacina` · data_consulta: data de hoje (YYYY-MM-DD) · horario: `08:00` |
| **Status** | Não executado |

### Passos
1. Acessar `/home` autenticado
2. Clicar no dia atual no calendário
3. Clicar em **Nova Consulta**
4. Preencher **Título** com `Vacina gripe`
5. Selecionar **Tipo** `Vacina`
6. Preencher **Horário** com `08:00`
7. Clicar em **Salvar**

### Resultado Esperado
- O backend aceita a data (hoje não é passado)
- Retorno `201 Created`
- Consulta aparece na lista do dia atual

### Resultado Obtido
_(preencher durante execução)_

### Observações
Borda inferior válida: `data >= hoje`. A validação no backend é `dataEvento >= hoje` (com `setHours(0,0,0,0)`).

---

# CT-012 — Agendar consulta em data passada

| Campo | Valor |
|---|---|
| **ID** | CT-012 |
| **Nome** | Tentativa de criar consulta em data anterior à atual (borda inválida) |
| **Requisito(s)** | RF04, RdN07 |
| **Técnica** | Análise de Valor de Borda |
| **Tipo** | Controle de Falha |
| **Pré-condições** | Usuário autenticado. Acesso direto via API ou manipulação do calendário. |
| **Dados de entrada** | titulo: `Consulta passada` · tipo: `Consulta` · data_consulta: ontem (hoje - 1 dia) · horario: `10:00` |
| **Status** | Não executado |

### Passos
1. Acessar `/home` autenticado
2. Navegar para o mês anterior no calendário e selecionar um dia já passado
3. Clicar em **Nova Consulta**
4. Preencher os campos obrigatórios com a data de ontem
5. Clicar em **Salvar**

**Alternativa (teste de API direta):**
```
POST /api/consulta/criar
{ "usuario_id": 1, "titulo": "Consulta passada", "tipo": "Consulta",
  "data_consulta": "YYYY-MM-DD (ontem)", "horario": "10:00" }
```

### Resultado Esperado
- O backend retorna `400 Bad Request`
- Corpo da resposta: `{ "erro": "Não é permitido agendar consultas em datas passadas. (RdN7)" }`
- O alerta exibe a mensagem de erro ao usuário
- Nenhum registro é criado no banco

### Resultado Obtido
_(preencher durante execução)_

### Observações
Borda inferior inválida: `data < hoje`. A validação ocorre no backend (`routes/consulta.js`). O frontend não bloqueia esse caso via HTML — depende inteiramente do backend.

---

# CT-013 — Agendar consulta para amanhã

| Campo | Valor |
|---|---|
| **ID** | CT-013 |
| **Nome** | Criação de consulta com data de amanhã (borda futura válida) |
| **Requisito(s)** | RF04, RF06, RdN07 |
| **Técnica** | Análise de Valor de Borda |
| **Tipo** | Teste de Aceite |
| **Pré-condições** | Usuário autenticado. |
| **Dados de entrada** | titulo: `Fisioterapia` · tipo: `Fisioterapia` · data_consulta: amanhã (hoje + 1 dia) · horario: `15:00` |
| **Status** | Não executado |

### Passos
1. Acessar `/home` autenticado
2. Navegar no calendário e selecionar o dia de amanhã
3. Clicar em **Nova Consulta**
4. Preencher **Título** com `Fisioterapia`
5. Selecionar **Tipo** `Fisioterapia`
6. Preencher **Horário** com `15:00`
7. Clicar em **Salvar**

### Resultado Esperado
- Backend aceita sem erro
- `201 Created`
- Consulta salva com status `a_fazer`
- Aparece na lista de próximas consultas (sidebar)

### Resultado Obtido
_(preencher durante execução)_

### Observações
Borda superior da borda mínima: `hoje + 1`. Deve ser aceito normalmente.

---

# CT-014 — Criar consulta sem campos opcionais

| Campo | Valor |
|---|---|
| **ID** | CT-014 |
| **Nome** | Criar consulta apenas com campos obrigatórios, sem preencher opcionais |
| **Requisito(s)** | RF04, RdN02 |
| **Técnica** | Partição de Equivalência |
| **Tipo** | Teste de Aceite |
| **Pré-condições** | Usuário autenticado. Data de hoje ou futura selecionada. |
| **Dados de entrada** | titulo: `Consulta simples` · tipo: `Outro` · data: hoje · horario: `11:00` · medico_local: _(vazio)_ · responsavel: _(vazio)_ · tem_pendencias: `false` |
| **Status** | Não executado |

### Passos
1. Acessar `/home` autenticado
2. Clicar em **Nova Consulta**
3. Preencher apenas **Título**, **Tipo** e **Horário**
4. Deixar **Médico/Local** e **Responsável** em branco
5. Clicar em **Salvar**

### Resultado Esperado
- O sistema cria a consulta normalmente
- `201 Created`
- Campos opcionais aparecem como `Não informado` no card
- Nenhum erro é disparado

### Resultado Obtido
_(preencher durante execução)_

### Observações
Classe válida com campos opcionais nulos. O backend insere `null` para `medico_local` e `responsavel`.


# CT-015 — Marcar consulta como feita

| Campo | Valor |
|---|---|
| **ID** | CT-015 |
| **Nome** | Alteração de status de "a fazer" para "feito" |
| **Requisito(s)** | RF03, RdN04 |
| **Técnica** | Partição de Equivalência |
| **Tipo** | Teste de Aceite |
| **Pré-condições** | Usuário autenticado. Existe ao menos uma consulta com status `a_fazer` no dia selecionado. |
| **Dados de entrada** | ID de consulta existente com status `a_fazer` |
| **Status** | Não executado |

### Passos
1. Acessar `/home` autenticado
2. Selecionar o dia que contém a consulta
3. Localizar o card com status **A Fazer**
4. Clicar no botão **Marcar como feito**

### Resultado Esperado
- O sistema envia `PUT /api/consulta/status/:id` com `{ "status": "feito" }`
- O backend retorna `200 OK` com `{ "sucesso": true }`
- O card é atualizado na tela: badge de status passa de **A Fazer** para **Feito**
- O botão de ação muda para **Desfazer conclusão**
- Os cards de resumo atualizam os contadores

### Resultado Obtido
_(preencher durante execução)_

### Observações
Classe válida de transição de status: `a_fazer → feito`. RdN04 estabelece essa possibilidade de marcação manual.

---

# CT-016 — Desfazer conclusão de consulta

| Campo | Valor |
|---|---|
| **ID** | CT-016 |
| **Nome** | Reverter status de "feito" para "a fazer" |
| **Requisito(s)** | RF03, RdN04 |
| **Técnica** | Partição de Equivalência |
| **Tipo** | Teste de Aceite |
| **Pré-condições** | Usuário autenticado. Existe consulta com status `feito` no dia selecionado. |
| **Dados de entrada** | ID de consulta com status `feito` |
| **Status** | Não executado |

### Passos
1. Acessar `/home` autenticado
2. Selecionar o dia que contém a consulta já concluída
3. Localizar o card com status **Feito**
4. Clicar no botão **Desfazer conclusão**

### Resultado Esperado
- O sistema envia `PUT /api/consulta/status/:id` com `{ "status": "a_fazer" }`
- Retorno `200 OK`
- O badge do card volta para **A Fazer**
- O botão de ação volta para **Marcar como feito**

### Resultado Obtido
_(preencher durante execução)_

### Observações
Classe válida de transição reversa: `feito → a_fazer`. O sistema deve suportar reversão.

---

# CT-017 — Status pendente automático para data passada

| Campo | Valor |
|---|---|
| **ID** | CT-017 |
| **Nome** | Consulta com data passada e status "a fazer" é exibida como "pendente" |
| **Requisito(s)** | RdN05 |
| **Técnica** | Análise de Valor de Borda |
| **Tipo** | Teste de Aceite |
| **Pré-condições** | Existe no banco uma consulta com `data_consulta = ontem` e `status = 'a_fazer'`. (Inserir diretamente via SQL para simular.) |
| **Dados de entrada** | data_consulta: ontem · status no banco: `a_fazer` |
| **Status** | Não executado |

### Passos
1. Inserir diretamente no banco: `INSERT INTO consulta (..., data_consulta, status) VALUES (..., DATE_SUB(CURDATE(),INTERVAL 1 DAY), 'a_fazer')`
2. Fazer login e acessar `/home`
3. Navegar no calendário para o dia de ontem
4. Selecionar o dia e observar o card da consulta

### Resultado Esperado
- O card exibe o badge de status como **Pendente** (laranja/vermelho)
- Isso ocorre pela lógica do frontend: `verificarPendente()` converte `a_fazer → pendente` para datas passadas
- Os contadores de resumo do dia contabilizam esse item como pendente

### Resultado Obtido
_(preencher durante execução)_

### Observações
Borda: `data = hoje - 1`. A conversão para `pendente` é feita no frontend (`script.js`), não no banco. O status no banco permanece `a_fazer`.

---

# CT-018 — Consulta nova sempre inicia como "a fazer"

| Campo | Valor |
|---|---|
| **ID** | CT-018 |
| **Nome** | Verificar que toda consulta criada tem status inicial "a_fazer" |
| **Requisito(s)** | RdN03 |
| **Técnica** | Partição de Equivalência |
| **Tipo** | Teste de Aceite |
| **Pré-condições** | Usuário autenticado. |
| **Dados de entrada** | titulo: `Nova consulta status` · tipo: `Exame` · data: hoje · horario: `16:00` |
| **Status** | Não executado |

### Passos
1. Criar uma consulta via interface com os dados acima
2. Após criação, verificar o status exibido no card
3. Opcionalmente: verificar diretamente no banco com `SELECT status FROM consulta WHERE titulo = 'Nova consulta status'`

### Resultado Esperado
- O card exibe badge **A Fazer** imediatamente após a criação
- No banco, a coluna `status` contém `'a_fazer'`
- Não existe opção de definir o status na criação via interface

### Resultado Obtido
_(preencher durante execução)_

### Observações
RdN03: o status `'a_fazer'` é definido explicitamente no INSERT (`routes/consulta.js`), sem permitir sobrescrita pelo frontend.

---

# CT-019 — Editar consulta com dados válidos

| Campo | Valor |
|---|---|
| **ID** | CT-019 |
| **Nome** | Edição de consulta existente com dados válidos |
| **Requisito(s)** | RF02, RF05 |
| **Técnica** | Partição de Equivalência |
| **Tipo** | Teste de Aceite |
| **Pré-condições** | Usuário autenticado. Existe consulta `id=1` com data futura. |
| **Dados de entrada** | titulo: `Retorno alterado` · tipo: `Fisioterapia` · data: amanhã · horario: `10:30` · medico_local: `Clínica Nova` · responsavel: `Pedro` |
| **Status** | Não executado |

### Passos
1. Acessar `/home` e selecionar o dia da consulta
2. Localizar o card da consulta
3. Clicar em **Editar**
4. Alterar o **Título** para `Retorno alterado`
5. Alterar o **Tipo** para `Fisioterapia`
6. Alterar **Médico/Local** para `Clínica Nova`
7. Alterar **Responsável** para `Pedro`
8. Clicar em **Salvar**

### Resultado Esperado
- O sistema envia `PUT /api/consulta/editar/:id`
- Retorno `200 OK` com `{ "sucesso": true }`
- O card é atualizado com os novos dados sem necessidade de recarregar a página
- Os dados novos são persistidos no banco

### Resultado Obtido
_(preencher durante execução)_

### Observações
Classe válida de edição: todos os campos obrigatórios preenchidos, data futura.

---

# CT-020 — Editar consulta para data passada

| Campo | Valor |
|---|---|
| **ID** | CT-020 |
| **Nome** | Tentativa de reagendar consulta para uma data passada |
| **Requisito(s)** | RF02, RdN07 |
| **Técnica** | Análise de Valor de Borda |
| **Tipo** | Controle de Falha |
| **Pré-condições** | Usuário autenticado. Existe consulta existente. |
| **Dados de entrada** | Todos os campos preenchidos + data_consulta: ontem (hoje - 1 dia) |
| **Status** | Não executado |

### Passos
1. Acessar `/home` e selecionar o dia de uma consulta existente
2. Clicar em **Editar** no card
3. No modal, alterar manualmente a `data_consulta` para ontem (via DevTools ou manipulação de request)
4. Clicar em **Salvar**

**Teste direto via API:**
```
PUT /api/consulta/editar/:id
{ "titulo": "Teste edição", "tipo": "Consulta",
  "data_consulta": "YYYY-MM-DD (ontem)", "horario": "10:00" }
```

### Resultado Esperado
- O backend retorna `400 Bad Request`
- Mensagem: `{ "erro": "Não é permitido reagendar para datas passadas. (RdN7)" }`
- O alerta exibe o erro ao usuário
- O registro no banco não é alterado

### Resultado Obtido
_(preencher durante execução)_

### Observações
Borda inválida para edição: `data < hoje`. A mesma validação de RdN07 aplicada à criação também se aplica à edição.

---

# CT-021 — Excluir consulta existente

| Campo | Valor |
|---|---|
| **ID** | CT-021 |
| **Nome** | Exclusão de uma consulta existente |
| **Requisito(s)** | RF (exclusão implícita no sistema) |
| **Técnica** | Partição de Equivalência |
| **Tipo** | Teste de Aceite |
| **Pré-condições** | Usuário autenticado. Existe consulta no dia selecionado. |
| **Dados de entrada** | ID da consulta a excluir |
| **Status** | Não executado |

### Passos
1. Acessar `/home` e selecionar o dia com a consulta
2. Localizar o card
3. Clicar em **Excluir**
4. Confirmar no diálogo de confirmação

### Resultado Esperado
- O sistema envia `DELETE /api/consulta/:id`
- Retorno `204 No Content`
- O card desaparece da lista sem recarregar a página
- O ponto de evento some do calendário se não houver mais consultas no dia
- O registro é removido do banco

### Resultado Obtido
_(preencher durante execução)_

### Observações
Classe válida: consulta existente. O sistema não tem "lixeira" — a exclusão é permanente.

---

# CT-022 — Exibir estatísticas com agenda vazia

| Campo | Valor |
|---|---|
| **ID** | CT-022 |
| **Nome** | Tela de estatísticas com nenhuma consulta cadastrada |
| **Requisito(s)** | RF (relatório de saúde) |
| **Técnica** | Partição de Equivalência |
| **Tipo** | Teste de Aceite |
| **Pré-condições** | Usuário autenticado sem nenhuma consulta no banco. |
| **Dados de entrada** | Nenhum — agenda vazia |
| **Status** | Não executado |

### Passos
1. Garantir que o usuário não tem consultas (apagar via configurações ou novo usuário)
2. Acessar `/estatistica`

### Resultado Esperado
- Cards de métricas exibem: **Total = 0**, **Concluídos = 0**, **Pendentes = 0**, **Com Pendências = 0**
- Barra de progresso em `0%`
- Mensagem de eficiência: _"Nenhuma consulta registrada ainda."_
- Gráfico de barras sem alturas (todas zeradas)
- Lista de atividades recentes vazia: _"Nenhuma atividade recente."_
- A página não exibe erros nem trava

### Resultado Obtido
_(preencher durante execução)_

### Observações
Classe válida com conjunto vazio. Verifica tratamento do zero e ausência de divisão por zero no percentual.

---

# CT-023 — Calcular percentual de conclusão corretamente

| Campo | Valor |
|---|---|
| **ID** | CT-023 |
| **Nome** | Verificar cálculo correto da taxa de conclusão |
| **Requisito(s)** | RF (estatísticas) |
| **Técnica** | Partição de Equivalência |
| **Tipo** | Teste de Aceite |
| **Pré-condições** | Usuário autenticado com 4 consultas: 2 com status `feito`, 1 `a_fazer`, 1 `pendente`. |
| **Dados de entrada** | Estado do banco conforme pré-condição |
| **Status** | Não executado |

### Passos
1. Criar (ou inserir via SQL) 4 consultas: 2 `feito`, 1 `a_fazer`, 1 `pendente`
2. Acessar `/estatistica`
3. Observar o valor exibido no percentual e na barra de progresso

### Resultado Esperado
- **Total = 4**, **Concluídos = 2**, **Pendentes = 1**
- Taxa de conclusão: `(2 / 4) * 100 = 50%`
- A barra de progresso ocupa 50% da largura total
- O valor exibido ao lado é `50%`
- Mensagem: _"Andamento razoável. Continue acompanhando."_ (entre 40% e 69%)

### Resultado Obtido
_(preencher durante execução)_

### Observações
Verificar arredondamento: `Math.round((feitos / total) * 100)`.

---

# CT-024 — Atualizar nome e subtítulo do perfil

| Campo | Valor |
|---|---|
| **ID** | CT-024 |
| **Nome** | Editar nome e subtítulo do perfil via página de configurações |
| **Requisito(s)** | RF (gerenciamento de perfil) |
| **Técnica** | Partição de Equivalência |
| **Tipo** | Teste de Aceite |
| **Pré-condições** | Usuário autenticado com nome `Ana Costa` e subtítulo `FamilyCare`. |
| **Dados de entrada** | nome: `Ana Souza` · funcao_subtitulo: `Cuidadora Principal` |
| **Status** | Não executado |

### Passos
1. Acessar `/configuracoes`
2. Alterar o campo **Nome** para `Ana Souza`
3. Alterar o campo **Subtítulo** para `Cuidadora Principal`
4. Clicar em **Salvar Alterações**

### Resultado Esperado
- O sistema envia `PUT /api/usuario/atualizar/:id` com os novos dados
- Retorno `200 OK` com `{ "sucesso": true }`
- O alerta exibe: _"Perfil atualizado com sucesso!"_
- A sidebar exibe o novo nome (`Ana Souza`) e subtítulo (`Cuidadora Principal`) imediatamente
- A `sessionStorage` é atualizada com os novos dados
- O banco registra os novos valores

### Resultado Obtido
_(preencher durante execução)_

### Observações
Classe válida: campos preenchidos com valores diferentes dos atuais.

---

# CT-025 — Apagar todos os dados da agenda

| Campo | Valor |
|---|---|
| **ID** | CT-025 |
| **Nome** | Apagar todas as consultas via ação crítica nas configurações |
| **Requisito(s)** | RF (limpeza de dados) |
| **Técnica** | Tabela de Decisão |
| **Tipo** | Teste de Aceite |
| **Pré-condições** | Usuário autenticado com ao menos 2 consultas no banco. |
| **Dados de entrada** | Confirmações do diálogo (ver tabela) |
| **Status** | Não executado |

### Tabela de Decisão

| Regra | R1 | R2 | R3 |
|---|---|---|---|
| **1ª confirmação (confirm)** | Cancela | Confirma | Confirma |
| **2ª confirmação (confirm)** | — | Cancela | Confirma |
| **Resultado** | Nada acontece | Nada acontece | Todos os dados apagados |

### Passos (para a regra R3 — ambas as confirmações aceitas)
1. Acessar `/configuracoes`
2. Clicar em **Apagar Todos os Dados da Agenda**
3. Clicar **OK** na 1ª confirmação: _"Apagar TODAS as consultas desta conta?"_
4. Clicar **OK** na 2ª confirmação: _"Esta ação não pode ser desfeita. Confirma?"_

### Resultado Esperado
- O sistema busca `GET /api/consulta/listar/:id` e executa `DELETE` para cada consulta
- O alerta exibe: _"Todos os dados da agenda foram apagados."_
- Ao retornar para `/home`, a lista de consultas está vazia
- A tela de estatísticas exibe todos os contadores em zero

### Resultado Obtido
_(preencher durante execução)_

### Observações
Para R1 e R2, verificar que ao cancelar qualquer `confirm()`, nenhuma exclusão é executada.

---

# CT-026 — Logout encerra sessão e redireciona ao login

| Campo | Valor |
|---|---|
| **ID** | CT-026 |
| **Nome** | Clicar em "Sair" limpa a sessão e impede acesso às páginas internas |
| **Requisito(s)** | RF (controle de sessão) |
| **Técnica** | Partição de Equivalência |
| **Tipo** | Teste de Aceite |
| **Pré-condições** | Usuário autenticado em `/home`. |
| **Dados de entrada** | Clique no botão **Sair** |
| **Status** | Não executado |

### Passos
1. Acessar `/home` com usuário autenticado
2. Clicar no botão **Sair** no rodapé da sidebar
3. Verificar que o usuário é redirecionado para `/`
4. Tentar acessar diretamente `http://localhost:3000/home`

### Resultado Esperado
- A `sessionStorage` é limpa (`sessionStorage.clear()`)
- O usuário é redirecionado para `/` (tela de login)
- Ao tentar acessar `/home` diretamente após o logout, o script detecta que `userAuthenticated` não existe na `sessionStorage` e redireciona novamente para `/`
- Não é possível acessar nenhuma página interna sem autenticação

### Resultado Obtido
_(preencher durante execução)_

### Observações
Classe válida: sessão ativa → logout → sessão encerrada. Testar também a proteção de rota em `/estatistica` e `/configuracoes`.


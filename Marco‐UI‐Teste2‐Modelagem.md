# Modelagem do Teste de Interface — Configurações do Usuário

## Interface Testada

Tela de Configurações do Usuário

## Técnica Utilizada

Tabela de Decisão

## Tabela de Decisão

| Condição / Regra | CT01 | CT02 | CT03 | CT04 | CT05 | CT06 | CT07 |
|------------------|------|------|------|------|------|------|------|
| R1 — Usuário autenticado | S | S | S | S | S | S | N |
| R2 — Página carregada | S | S | S | S | S | S | N |
| R3 — Alteração de nome | N | N | S | N | N | N | N |
| R4 — Alteração de subtítulo | N | N | N | S | N | N | N |
| R5 — Logout realizado | N | N | N | N | N | S | N |
| Resultado Esperado | Página carregada | Nome exibido | Nome atualizado | Subtítulo atualizado | Avatar correto | Login exibido | Acesso negado |

---

## Casos de Teste

### CT01 — Carregamento da página de configurações

**Pré-condição:** Usuário autenticado.

**Resultado Esperado:** Página de configurações carregada corretamente.

---

### CT02 — Exibição do nome atual

**Pré-condição:** Usuário autenticado.

**Resultado Esperado:** Campo nome preenchido com os dados do usuário.

---

### CT03 — Atualização do nome

**Ação:** Alterar o nome e salvar.

**Resultado Esperado:** Nome atualizado na barra lateral.

---

### CT04 — Atualização do subtítulo

**Ação:** Alterar o subtítulo e salvar.

**Resultado Esperado:** Subtítulo atualizado na barra lateral.

---

### CT05 — Exibição do avatar

**Pré-condição:** Usuário autenticado.

**Resultado Esperado:** Avatar exibe a inicial do nome do usuário.

---

### CT06 — Logout

**Ação:** Clicar no botão Sair.

**Resultado Esperado:** Usuário redirecionado para a tela de login.

---

### CT07 — Acesso sem autenticação

**Pré-condição:** Usuário não autenticado.

**Resultado Esperado:** Usuário redirecionado para a tela de login.
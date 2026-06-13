# Modelagem do Teste de Interface — Cadastro de Usuário

## Interface Testada

Tela de Cadastro de Usuário

## Técnica Utilizada

Tabela de Decisão

## Tabela de Decisão

| Condição / Regra | CT01 | CT02 | CT03 | CT04 | CT05 |
|------------------|------|------|------|------|------|
| R1 — Nome preenchido | S | N | S | S | S |
| R2 — Email válido | S | S | N | S | S |
| R3 — Senha com no mínimo 6 caracteres | S | S | S | N | S |
| R4 — Email não cadastrado | S | S | S | S | N |
| Resultado Esperado | Cadastro realizado | Nome obrigatório | Email inválido | Senha inválida | Email já cadastrado |

---

## Casos de Teste Derivados

### CT01 — Cadastro válido

| Campo | Valor |
|---------|---------|
| Nome | Marco |
| Email | marco@email.com |
| Senha | SenhaCerta |

**Resultado Esperado:** Cadastro realizado com sucesso.

---

### CT02 — Nome vazio

| Campo | Valor |
|---------|---------|
| Nome | (vazio) |
| Email | marco@email.com |
| Senha | SenhaCerta |

**Resultado Esperado:** Campo nome obrigatório.

---

### CT03 — Email inválido

| Campo | Valor |
|---------|---------|
| Nome | Marco |
| Email | emailsemarroba.com |
| Senha | SenhaCerta |

**Resultado Esperado:** Email inválido.

---

### CT04 — Senha curta

| Campo | Valor |
|---------|---------|
| Nome | Marco |
| Email | marco@email.com |
| Senha | 123 |

**Resultado Esperado:** Senha inválida.

---

### CT05 — Email já cadastrado

| Campo | Valor |
|---------|---------|
| Nome | Marco |
| Email | marco@email.com |
| Senha | SenhaCerta |

**Resultado Esperado:** Usuário já cadastrado.
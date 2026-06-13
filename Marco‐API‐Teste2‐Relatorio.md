# Relatório de Execução de Testes — API de Login de Usuário

## Endpoint Testado

POST /api/usuario/login

## Ambiente de Testes

- Ferramenta: Postman
- Ambiente: Local (localhost)
- Base URL: http://localhost:3000
- Data de execução: 13/06/2026

---

# Casos de Teste e Evidências

## CT01 — Credenciais válidas

### Resultado Esperado

200 — Login realizado com sucesso

### Resultado Obtido

200 — Login realizado com sucesso

### Status


### Evidência (Response Body)

```json
{
  "sucesso": true
}
```

---

## CT02 — Senha incorreta

### Resultado Esperado

401 — E-mail ou senha incorretos

### Resultado Obtido

401 — E-mail ou senha incorretos

### Status


### Evidência (Response Body)

```json
{
  "erro": "E-mail ou senha incorretos."
}
```

---

## CT03 — Email inexistente

### Resultado Esperado

401 — E-mail ou senha incorretos

### Resultado Obtido

401 — E-mail ou senha incorretos

### Status


### Evidência (Response Body)

```json
{
  "erro": "E-mail ou senha incorretos."
}
```

---

## CT04 — Email ausente

### Resultado Esperado

400 — E-mail e senha são obrigatórios

### Resultado Obtido

400 — E-mail e senha são obrigatórios

### Status


### Evidência (Response Body)

```json
{
  "erro": "E-mail e senha são obrigatórios."
}
```

---

## CT05 — Senha ausente

### Resultado Esperado

400 — E-mail e senha são obrigatórios

### Resultado Obtido

400 — E-mail e senha são obrigatórios

### Status


### Evidência (Response Body)

```json
{
  "erro": "E-mail e senha são obrigatórios."
}
```

---

# Resumo dos Resultados

| Total de Testes | Aprovados | Reprovados |
|----------------|-----------|------------|
| 5 | 5 | 0 |

---

# Conclusão

Os testes executados no endpoint **POST /api/usuario/login** validaram o comportamento da autenticação de usuários utilizando a técnica de **Particionamento de Equivalência**.

Foram avaliados cenários de sucesso, credenciais inválidas e ausência de campos obrigatórios. Os resultados obtidos corresponderam aos resultados esperados, demonstrando que o endpoint respondeu corretamente para todas as partições definidas.

Não foram identificadas falhas durante a execução dos testes.
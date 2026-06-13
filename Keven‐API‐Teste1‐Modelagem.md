# Pergunta 1 – Modelagem do Teste de API

**Aluno:** Keven Régio

## Técnica utilizada
Particionamento de Equivalência

## Endpoint Testado
POST /api/usuario/login

## Casos de Teste

| Caso de Teste | Partição | Descrição | Resultado Esperado |
|---|---|---|---|
| CT1 | Válida | Credenciais corretas | 200 OK |
| CT2 | Inválida | Senha incorreta | 401 Unauthorized |
| CT3 | Inválida | Email não cadastrado | 401 Unauthorized |

## CT01 – Login válido

```json
{
  "email": "lucia2@gmail.com",
  "senha": "123456"
}
```

Resultado esperado: 200 OK

## CT02 – Senha incorreta

```json
{
  "email": "lucia2@gmail.com",
  "senha": "senhaerrada"
}
```

Resultado esperado: 401 Unauthorized

## CT03 – Email não cadastrado

```json
{
  "email": "naoexiste@gmail.com",
  "senha": "123456"
}
```

Resultado esperado: 401 Unauthorized
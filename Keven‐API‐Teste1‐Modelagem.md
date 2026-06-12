# Pergunta 1 – Modelagem do Teste de API

**Aluno:** Keven Régio

## Técnica utilizada
Particionamento de Equivalência

## Endpoint Testado
POST /api/usuario/cadastrar

## Casos de Teste

| Caso de Teste | Partição | Descrição | Resultado Esperado |
|---|---|---|---|
| CT1 | Válida | Dados completos e válidos | 201 Created |
| CT2 | Inválida | Email sem @ | 400 Bad Request |
| CT3 | Inválida | Senha com menos de 6 caracteres | 400 Bad Request |

## CT01 – Dados válidos

```json
{
  "nome": "Lucia",
  "email": "lucia2@gmail.com",
  "senha": "123456"
}
```

Resultado esperado: 201 Created

## CT02 – Email inválido

```json
{
  "nome": "Vic",
  "email": "vic2gmail.com",
  "senha": "123456"
}
```

Resultado esperado: 400 Bad Request

## CT03 – Senha curta

```json
{
  "nome": "Lucia",
  "email": "lucia3@gmail.com",
  "senha": "123"
}
```

Resultado esperado: 400 Bad Request
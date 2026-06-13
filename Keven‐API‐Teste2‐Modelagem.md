# Pergunta 5 – Modelagem do Teste de API

**Aluno:** Keven Régio

## Técnica utilizada
Particionamento de Equivalência

## Endpoint Testado
PUT /api/usuario/atualizar/:id

## Casos de Teste

| Caso de Teste | Partição | Descrição | Resultado Esperado |
|---|---|---|---|
| CT1 | Válida | Dados completos e válidos | 200 OK |
| CT2 | Inválida | Nome vazio | 400 Bad Request |
| CT3 | Inválida | ID de usuário inexistente | 404 Not Found |

## CT01 – Dados válidos

```json
{
  "nome": "Keven",
  "funcao_subtitulo": "FamilyCare"
}
```

Resultado esperado: 200 OK

## CT02 – Nome vazio

```json
{
  "nome": "",
  "funcao_subtitulo": "FamilyCare"
}
```

Resultado esperado: 400 Bad Request

## CT03 – Usuário inexistente

```json
{
  "nome": "Keven",
  "funcao_subtitulo": "FamilyCare"
}
```

URL: PUT /api/usuario/atualizar/9999

Resultado esperado: 404 Not Found
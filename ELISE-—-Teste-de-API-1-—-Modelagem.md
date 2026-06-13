# Teste de API 1 — Modelagem

## Endpoint testado

```DELETE /api/consulta/:id```

## Técnica aplicada: Particionamento de Equivalência 

***

## Partições de Equivalência — Deletar Consultas

| Índice | Partição | Descrição | Resultado Esperado |
| :--- | :---: | :---: | ---: |
| P1 | Consulta deletada | Requisição atendeu todos os parâmetros | Consulta excluída com sucesso |
| P2 | Consulta não encontrada | ID informado não existe no banco de dados | Erro: Consulta não encontrada. |

***

## Casos de Teste Derivados
### CT01 — Partição P1: Consulta Deletada
```json
DELETE /api/consulta/:1

{

}
```

**Resultado esperado:** ```204 No Content``` — Consulta deletada com sucesso

***

### CT02 — Partição P2: Consulta Não Encontrada
```json
DELETE /api/consulta/:9999

{
    "erro": "Consulta não encontrada."
}
```
**Resultado esperado:** ```404 Not Found``` — Consulta não encontrada

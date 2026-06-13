# Teste de API 1 — Modelagem

## Endpoint testado

```PUT /api/usuario/atualizar/:id```

## Técnica aplicada: Particionamento de Equivalência 

***

## Partições de Equivalência — Atualizar Dados

| Índice | Partição | Descrição | Resultado Esperado |
| :---: | :---: | :---: | :---: |
| P1 | Dados Atualizados | Requisição atendeu todos os parâmetros | Dados atualizados com sucesso |
| P2 | Sem Nome | Atualizar os dados sem preencher o campo ****Nome**** | O nome atualiza para o default: "Usuario" |
| P3 | Sem Subtitulo | Atualizar os dados sem preencher o campo ****Subtitulo**** | O subtitulo atualiza para o default: "FamilyCare" |
| P4 | Sem um dos campos | Atualizar os dados sem preencher algum dos campos na requisição | Erro 400 — Bad Request |

***

## Casos de Teste Derivados
### CT01 — Partição P1: Dados Atualizados
```json
PUT /api/usuario/atualizar/{{idEXISTENTE}}

{
  "nome": "Novo Nome",
  "funcao_subtitulo": "Função (ex.: Cuidador)" 
}
```

**Resultado esperado:** ```200 OK``` — Dados Atualizados com Sucesso

***

### CT02 — Partição P2: Sem Nome
```json
PUT /api/usuario/atualizar/{{idEXISTENTE}}

{
  "nome": "",
  "funcao_subtitulo": "Função (ex.: Cuidador)" 
}
```
**Resultado esperado:** ```200 OK``` — Dados Atualizados com Sucesso

### CT03 — Partição P3: Sem Subtitulo
```json
PUT /api/usuario/atualizar/{{idEXISTENTE}}

{
  "nome": "Novo Nome",
  "funcao_subtitulo": "" 
}
```
**Resultado esperado:** ```200 OK``` — Dados Atualizados com Sucesso

### CT04 — Partição P4: Sem Algum dos Campos na Requisição
```json
PUT /api/usuario/atualizar/{{idEXISTENTE}}

{
  "nome": "Novo Nome"
}
```
**Resultado esperado:** ```400 Bad Request``` — Erro
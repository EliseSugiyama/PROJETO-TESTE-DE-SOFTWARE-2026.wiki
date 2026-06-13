# Teste de API 1 — Modelagem
 
## Endpoint testado
 
`POST/api/consulta/criar`
 
## Técnica Particionamento de Equivalência
 
| Índice | Partição           | Descrição                                                              | Resultado Esperado              |
|--------|--------------------|------------------------------------------------------------------------|---------------------------------|
| P1     | P1    | Campo preenchido corretamente | Consulta criada com sucesso|
| P2     | Responsável ausente    | Campo não enviado| Consulta criada com sucesso|
| P3     | Responsável vazio     | Campo enviado vazio | Consulta criada com sucesso | 
---
 
### CT01 — P1: Responsável informado
 


```



  {
  "usuario_id": 1,
  "titulo": "Consulta Cardiologista",
  "tipo": "Consulta",
  "data_consulta": "2026-12-20",
  "horario": "14:00",
  "responsavel": "Filho"
}

```
 ### Resultado Esperado

```
{
  "mensagem": "Consulta criada com sucesso."
}
 ```

 
### CT02 — P2: Responsável ausente
 
```
 
{
  "usuario_id": 1,
  "titulo": "Consulta Cardiologista",
  "tipo": "Consulta",
  "data_consulta": "2026-12-20",
  "horario": "14:00"
}
```
### Resultado Esperado

```
{
  "mensagem": "Consulta criada com sucesso."
}
 ```
---
 
### CT03 — P3: Responsável vazio
 
```
 
{
  "usuario_id": 1,
  "titulo": "Consulta Cardiologista",
  "tipo": "Consulta",
  "data_consulta": "2026-12-20",
  "horario": "14:00",
  "responsavel": ""
}
```

### Resultado Esperado 

```
{
  "mensagem": "Consulta criada com sucesso."
}
```
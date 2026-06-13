# Teste de API 2 — Modelagem
 
## Endpoint testado
 
`POST/api/usuario/login`
 
## Técnica Particionamento de Equivalência
 
| Índice | Partição           | Descrição                                                              | Resultado Esperado              |
|--------|--------------------|------------------------------------------------------------------------|---------------------------------|
| P1     | Credenciais válidas | Email e senha corretos|Login realizado com sucesso
| P2     | Senha incorreta    | Email válido e senha incorreta| E-mail ou senha incorretos|
| P3     | Email inexistente     | Usuário não cadastrado | E-mail ou senha incorretos | 
| P4     | Email ausente    | Campo email não informado| E-mail e senha são obrigatórios|
| P5     | Senha ausente     | Campo senha não informado | E-mail e senha são obrigatórios | 
---
 
### CT01 — P1: Credenciais válidas
 


```



  
  {
  "email": "marco@email.com",
  "senha": "senhaCerta"
}


```
 ### Resultado Esperado

```
{
  "sucesso": true
}
 ```

 
### CT02 — P2: Senha incorreta
 
```
 
{
  "email": "marco@email.com",
  "senha": "senhaerrada"
}
```
### Resultado Esperado

```
{
  "erro": "E-mail ou senha incorretos."
}
 ```
---
 
### CT03 — P3: Email inexistente
 
```
 
{
  "email": "naocmarco@email.com",
  "senha": "SenhaCerta"
}
```

### Resultado Esperado 

```
{
  "erro": "E-mail ou senha incorretos."
}
```

### CT04 — P4: Email ausente
 
```
 
{
  "senha": "123456"
}

```

### Resultado Esperado 

```
{
  "erro": "E-mail e senha são obrigatórios."
}
```

### CT05 — P5: Senha ausente
 
```
 
{
  "email": "marco@email.com"
}
```

### Resultado Esperado 

```
{
  "erro": "E-mail e senha são obrigatórios."
}
```
# Pergunta 12 – Modelagem do Teste de Interface

**Aluno:** Keven Régio

## Técnica utilizada
Particionamento de Equivalência

## Interface Testada
Tela de configuração — http://localhost:3000/configuracoes

## Casos de Teste

| Caso de Teste | Partição | Descrição | Resultado Esperado |
|---|---|---|---|
| CT1 | Válida | Dados válidos | alerta com mensagem "Perfil atualizado com sucesso!" |
| CT2 | Inválida | Nome vazio | aviso indicando campo com mensagem: "Preencha este campo." |

## CT01 – Dados válidos

| Campo | Valor |
|---|---|
| Nome: | Keven |
| Subtitulo | Familiar |

Resultado esperado: alerta com mensagem "Perfil atualizado com sucesso!"

## CT02 – Nome vazio

| Campo | Valor |
|---|---|
| Nome: | "" |
| Subtitulo | Familiar |

Resultado esperado: aviso indicando campo com mensagem: "Preencha este campo."
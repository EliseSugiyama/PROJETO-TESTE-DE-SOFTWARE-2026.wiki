# Pergunta 9 – Modelagem do Teste de Interface

**Aluno:** Keven Régio

## Técnica utilizada
Particionamento de Equivalência

## Interface Testada
Tela de Login — http://localhost:3000

## Casos de Teste

| Caso de Teste | Partição | Descrição | Resultado Esperado |
|---|---|---|---|
| CT1 | Válida | Login com credenciais corretas | Redirecionado para o painel |
| CT2 | Inválida | Login com senha incorreta | Alert de erro exibido |
| CT3 | Inválida | Login com email não cadastrado | Alert de erro exibido |

## CT01 – Login com credenciais válidas

| Campo | Valor |
|---|---|
| email | keven@gmail.com |
| senha | 123456 |

Resultado esperado: usuário redirecionado para o painel

## CT02 – Login com senha incorreta

| Campo | Valor |
|---|---|
| email | keven@gmail.com |
| senha | senhaerrada |

Resultado esperado: alert com mensagem "E-mail ou senha incorretos."

## CT03 – Login com email não cadastrado

| Campo | Valor |
|---|---|
| email | naoexiste@gmail.com |
| senha | 123456 |

Resultado esperado: alert com mensagem "E-mail ou senha incorretos."
# Pergunta 10 – Implementação do Teste de Interface

**Aluno:** Keven Régio

## Ferramenta utilizada
Robot Framework + SeleniumLibrary

## Arquivo do script
[login.robot](https://github.com/EliseSugiyama/PROJETO-TESTE-DE-SOFTWARE-2026/blob/main/testes/keven/login/login.robot)

## Script completo

```robot
*** Settings ***
Library    SeleniumLibrary

*** Variables ***
${URL}              http://localhost:3000
${BROWSER}          chrome
${INPUT_EMAIL}      id=login-email
${INPUT_SENHA}      id=login-password
${BOTAO_LOGIN}      css=.btn-primary

*** Test Cases ***
CT01 - Login com credenciais validas
    Open Browser    ${URL}    ${BROWSER}
    Maximize Browser Window
    Wait Until Element Is Visible    ${INPUT_EMAIL}    10s
    Input Text        ${INPUT_EMAIL}    keven@gmail.com
    Input Password    ${INPUT_SENHA}    123456
    Click Button      ${BOTAO_LOGIN}
    Sleep    2s
    Location Should Contain    localhost:3000
    Close Browser

CT02 - Login com senha incorreta
    Open Browser    ${URL}    ${BROWSER}
    Maximize Browser Window
    Wait Until Element Is Visible    ${INPUT_EMAIL}    10s
    Input Text        ${INPUT_EMAIL}    keven@gmail.com
    Input Password    ${INPUT_SENHA}    senhaerrada
    Click Button      ${BOTAO_LOGIN}
    Handle Alert      action=ACCEPT
    Location Should Contain    localhost:3000
    Close Browser

CT03 - Login com email nao cadastrado
    Open Browser    ${URL}    ${BROWSER}
    Maximize Browser Window
    Wait Until Element Is Visible    ${INPUT_EMAIL}    10s
    Input Text        ${INPUT_EMAIL}    naoexiste@gmail.com
    Input Password    ${INPUT_SENHA}    123456
    Click Button      ${BOTAO_LOGIN}
    Handle Alert      action=ACCEPT
    Location Should Contain    localhost:3000
    Close Browser
```

## Comando de execução

python -m robot login.robot

## Resultado da execução

<img width="957" height="351" alt="image" src="https://github.com/user-attachments/assets/6a24e64e-3d4d-4744-8043-20caa5d5c5b9" />

## Desafios e decisões técnicas

.
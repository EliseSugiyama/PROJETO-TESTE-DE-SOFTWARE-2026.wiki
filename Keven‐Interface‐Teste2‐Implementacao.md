# Pergunta 13 – Implementação do Teste de Interface

**Aluno:** Keven Régio

## Ferramenta utilizada
Robot Framework + SeleniumLibrary

## Arquivo do script
[Perfil.robot](https://github.com/EliseSugiyama/PROJETO-TESTE-DE-SOFTWARE-2026/blob/main/testes/keven/perfil/perfil.robot)

## Script completo

```robot
*** Settings ***
Library    SeleniumLibrary

*** Variables ***
${URL_LOGIN}        http://localhost:3000
${URL_PERFIL}       http://localhost:3000/configuracoes
${BROWSER}          chrome
${INPUT_EMAIL}      id=login-email
${INPUT_SENHA}      id=login-password
${BOTAO_LOGIN}      css=.btn-primary
${INPUT_NOME}       id=user-name-input
${INPUT_SUB}        id=user-role-input
${BOTAO_SALVAR}     xpath=//button[contains(text(),'Salvar')]

*** Keywords ***
Abrir Chrome Sem Popups
    ${options}=    Evaluate    sys.modules['selenium.webdriver'].ChromeOptions()    sys
    Call Method    ${options}    add_argument    --disable-save-password-bubble
    Call Method    ${options}    add_argument    --disable-notifications
    Call Method    ${options}    add_argument    --disable-password-manager-reauthentication
    Call Method    ${options}    add_argument    --no-first-run
    Call Method    ${options}    add_argument    --disable-default-apps
    ${prefs}=    Create Dictionary
    ...    credentials_enable_service=${False}
    ...    credentials_enable_autosign=${False}
    ...    profile.password_manager_enabled=${False}
    ...    profile.password_manager_leak_detection=${False}
    Call Method    ${options}    add_experimental_option    prefs    ${prefs}
    Create Webdriver    Chrome    options=${options}
    Go To    ${URL_LOGIN}
    Maximize Browser Window

*** Test Cases ***
CT01 - Atualizar perfil com dados validos
    Abrir Chrome Sem Popups
    Wait Until Element Is Visible    ${INPUT_EMAIL}    10s
    Input Text        ${INPUT_EMAIL}    keven@gmail.com
    Input Password    ${INPUT_SENHA}    123456
    Click Button      ${BOTAO_LOGIN}
    Sleep    2s
    Go To    ${URL_PERFIL}
    Wait Until Element Is Visible    ${INPUT_NOME}    10s
    Clear Element Text    ${INPUT_NOME}
    Input Text    ${INPUT_NOME}    Keven Régio
    Clear Element Text    ${INPUT_SUB}
    Input Text    ${INPUT_SUB}    FamilyCare
    Click Button    ${BOTAO_SALVAR}
    Sleep    3s
    Handle Alert    action=ACCEPT    timeout=10s
    Close Browser

CT02 - Atualizar perfil com nome vazio
    Abrir Chrome Sem Popups
    Wait Until Element Is Visible    ${INPUT_EMAIL}    10s
    Input Text        ${INPUT_EMAIL}    keven@gmail.com
    Input Password    ${INPUT_SENHA}    123456
    Click Button      ${BOTAO_LOGIN}
    Sleep    2s
    Go To    ${URL_PERFIL}
    Wait Until Element Is Visible    ${INPUT_NOME}    10s
    Clear Element Text    ${INPUT_NOME}
    Input Text    ${INPUT_NOME}    ${EMPTY}
    Clear Element Text    ${INPUT_SUB}
    Input Text    ${INPUT_SUB}    FamilyCare
    Click Button    ${BOTAO_SALVAR}
    Sleep    2s
    Location Should Contain    configuracoes
    Close Browser
```

## Comando de execução

python -m robot perfil.robot

Resultado da execução

==============================================================================
Perfil
==============================================================================
CT01 - Atualizar perfil com dados validos                             | PASS |
------------------------------------------------------------------------------
CT02 - Atualizar perfil com nome vazio                                | PASS |
------------------------------------------------------------------------------
Perfil                                                                | PASS |
2 tests, 2 passed, 0 failed
==============================================================================

Desafios e decisões técnicas

1. Popup nativo do Chrome bloqueando a automação

O Gerenciador de Senhas do Google exibia um popup alertando sobre senha encontrada em vazamento de dados. Esse popup bloqueava o clique nos elementos da página, impedindo que o formulário fosse submetido.

Solução: Foi criada a keyword Abrir Chrome Sem Popups, que configura o Chrome via ChromeOptions desativando o gerenciador de senhas antes de abrir o browser.

2. Alert assíncrono não capturado a tempo

O botão "Salvar" dispara uma chamada assíncrona à API (async/await) antes de exibir o alert de sucesso. O Robot tentava capturar o alert imediatamente após o clique, antes da API responder, resultando em Alert not found.

Solução: Foi adicionado Sleep 3s após o clique para aguardar a resposta da API, e o Handle Alert foi configurado com timeout=10s para garantir uma janela de espera suficiente.
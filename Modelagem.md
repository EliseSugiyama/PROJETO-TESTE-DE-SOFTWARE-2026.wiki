# Modelagem de Casos de Teste

Esta página centraliza todos os casos de teste modelados para o projeto **FamilyCare**.  
Os casos foram derivados dos Requisitos Funcionais (RF), Regras de Negócio (RdN) e Histórias de Usuário (HU) documentados na wiki, utilizando as técnicas de caixa preta: **Partição de Equivalência**, **Análise de Valor de Borda** e **Tabela de Decisão**.

> Para o template e instruções de criação de casos de teste, consulte a página [Modelo de Caso de Teste](Modelo-de-Caso-de-Teste).

---

## Sumário por Funcionalidade

### Autenticação e Cadastro de Usuário
| ID | Nome | Técnica | Tipo |
|---|---|---|---|
| [CT-001](https://github.com/EliseSugiyama/PROJETO-TESTE-DE-SOFTWARE-2026/wiki/Casos-de-Teste#ct-001--cadastro-com-dados-v%C3%A1lidos) | Cadastro com dados válidos | Partição de Equivalência | Teste de Aceite |
| [CT-002](https://github.com/EliseSugiyama/PROJETO-TESTE-DE-SOFTWARE-2026/wiki/Casos-de-Teste#ct-002--cadastro-com-e-mail-j%C3%A1-existente) | Cadastro com e-mail já existente | Partição de Equivalência | Controle de Falha |
| [CT-003](https://github.com/EliseSugiyama/PROJETO-TESTE-DE-SOFTWARE-2026/wiki/Casos-de-Teste#ct-003--cadastro-com-senha-abaixo-do-m%C3%ADnimo)(CT-003-Cadastro-Senha-Curta) | Cadastro com senha abaixo do mínimo | Análise de Valor de Borda | Controle de Falha |
| [CT-004](https://github.com/EliseSugiyama/PROJETO-TESTE-DE-SOFTWARE-2026/wiki/Casos-de-Teste#ct-004--cadastro-com-senha-no-limite-m%C3%ADnimo-exato) | Cadastro com senha no limite mínimo exato | Análise de Valor de Borda | Teste de Aceite |
| [CT-005](https://github.com/EliseSugiyama/PROJETO-TESTE-DE-SOFTWARE-2026/wiki/Casos-de-Teste#ct-005--login-com-credenciais-v%C3%A1lidas) | Login com credenciais válidas | Partição de Equivalência | Teste de Aceite |
| [CT-006](https://github.com/EliseSugiyama/PROJETO-TESTE-DE-SOFTWARE-2026/wiki/Casos-de-Teste#ct-006--login-com-senha-incorreta) | Login com senha incorreta | Partição de Equivalência | Controle de Falha |
| [CT-007](https://github.com/EliseSugiyama/PROJETO-TESTE-DE-SOFTWARE-2026/wiki/Casos-de-Teste#ct-007--login-com-campos-obrigat%C3%B3rios-vazios) | Login com campos obrigatórios vazios | Tabela de Decisão | Controle de Falha |

### Agendamento de Consultas
| ID | Nome | Técnica | Tipo |
|---|---|---|---|
| [CT-008](https://github.com/EliseSugiyama/PROJETO-TESTE-DE-SOFTWARE-2026/wiki/Casos-de-Teste#ct-008--criar-consulta-com-todos-os-campos-obrigat%C3%B3rios) | Criar consulta com todos os campos obrigatórios | Tabela de Decisão | Teste de Aceite |
| [CT-009](https://github.com/EliseSugiyama/PROJETO-TESTE-DE-SOFTWARE-2026/wiki/Casos-de-Teste#ct-009--criar-consulta-sem-t%C3%ADtulo) | Criar consulta sem título | Partição de Equivalência | Controle de Falha |
| [CT-010](https://github.com/EliseSugiyama/PROJETO-TESTE-DE-SOFTWARE-2026/wiki/Casos-de-Teste#ct-010--criar-consulta-sem-tipo-selecionado) | Criar consulta sem tipo selecionado | Partição de Equivalência | Controle de Falha |
| [CT-011](https://github.com/EliseSugiyama/PROJETO-TESTE-DE-SOFTWARE-2026/wiki/Casos-de-Teste#ct-011--agendar-consulta-para-a-data-de-hoje) | Agendar consulta para a data de hoje | Análise de Valor de Borda | Teste de Aceite |
| [CT-012](https://github.com/EliseSugiyama/PROJETO-TESTE-DE-SOFTWARE-2026/wiki/Casos-de-Teste#ct-012--agendar-consulta-em-data-passada) | Agendar consulta em data passada | Análise de Valor de Borda | Controle de Falha |
| [CT-013](https://github.com/EliseSugiyama/PROJETO-TESTE-DE-SOFTWARE-2026/wiki/Casos-de-Teste#ct-013--agendar-consulta-para-amanh%C3%A3) | Agendar consulta para amanhã | Análise de Valor de Borda | Teste de Aceite |
| [CT-014](https://github.com/EliseSugiyama/PROJETO-TESTE-DE-SOFTWARE-2026/wiki/Casos-de-Teste#ct-014--criar-consulta-sem-campos-opcionais) | Criar consulta sem campos opcionais | Partição de Equivalência | Teste de Aceite |

### Gerenciamento de Status
| ID | Nome | Técnica | Tipo |
|---|---|---|---|
| [CT-015](https://github.com/EliseSugiyama/PROJETO-TESTE-DE-SOFTWARE-2026/wiki/Casos-de-Teste#ct-015--marcar-consulta-como-feita) | Marcar consulta como feita | Partição de Equivalência | Teste de Aceite |
| [CT-016](https://github.com/EliseSugiyama/PROJETO-TESTE-DE-SOFTWARE-2026/wiki/Casos-de-Teste#ct-016--desfazer-conclus%C3%A3o-de-consulta) | Desfazer conclusão de consulta | Partição de Equivalência | Teste de Aceite |
| [CT-017](https://github.com/EliseSugiyama/PROJETO-TESTE-DE-SOFTWARE-2026/wiki/Casos-de-Teste#ct-017--status-pendente-autom%C3%A1tico-para-data-passada) | Status pendente automático para data passada | Análise de Valor de Borda | Teste de Aceite |
| [CT-018](https://github.com/EliseSugiyama/PROJETO-TESTE-DE-SOFTWARE-2026/wiki/Casos-de-Teste#ct-018--consulta-nova-sempre-inicia-como-a-fazer) | Consulta nova sempre inicia como "a fazer" | Partição de Equivalência | Teste de Aceite |

### Edição e Exclusão
| ID | Nome | Técnica | Tipo |
|---|---|---|---|
| [CT-019](https://github.com/EliseSugiyama/PROJETO-TESTE-DE-SOFTWARE-2026/wiki/Casos-de-Teste#ct-019--editar-consulta-com-dados-v%C3%A1lidos) | Editar consulta com dados válidos | Partição de Equivalência | Teste de Aceite |
| [CT-020](https://github.com/EliseSugiyama/PROJETO-TESTE-DE-SOFTWARE-2026/wiki/Casos-de-Teste#ct-020--editar-consulta-para-data-passada) | Editar consulta para data passada | Análise de Valor de Borda | Controle de Falha |
| [CT-021](https://github.com/EliseSugiyama/PROJETO-TESTE-DE-SOFTWARE-2026/wiki/Casos-de-Teste#ct-021--excluir-consulta-existente) | Excluir consulta existente | Partição de Equivalência | Teste de Aceite |

### Estatísticas
| ID | Nome | Técnica | Tipo |
|---|---|---|---|
| [CT-022](https://github.com/EliseSugiyama/PROJETO-TESTE-DE-SOFTWARE-2026/wiki/Casos-de-Teste#ct-022--exibir-estat%C3%ADsticas-com-agenda-vazia) | Exibir estatísticas com agenda vazia | Partição de Equivalência | Teste de Aceite |
| [CT-023](https://github.com/EliseSugiyama/PROJETO-TESTE-DE-SOFTWARE-2026/wiki/Casos-de-Teste#ct-023--calcular-percentual-de-conclus%C3%A3o-corretamente) | Calcular percentual de conclusão corretamente | Partição de Equivalência | Teste de Aceite |

### Configurações
| ID | Nome | Técnica | Tipo |
|---|---|---|---|
| [CT-024](https://github.com/EliseSugiyama/PROJETO-TESTE-DE-SOFTWARE-2026/wiki/Casos-de-Teste#ct-024--atualizar-nome-e-subt%C3%ADtulo-do-perfil) | Atualizar nome e subtítulo do perfil | Partição de Equivalência | Teste de Aceite |
| [CT-025](https://github.com/EliseSugiyama/PROJETO-TESTE-DE-SOFTWARE-2026/wiki/Casos-de-Teste#ct-025--apagar-todos-os-dados-da-agenda) | Apagar todos os dados da agenda | Tabela de Decisão | Teste de Aceite |
| [CT-026](https://github.com/EliseSugiyama/PROJETO-TESTE-DE-SOFTWARE-2026/wiki/Casos-de-Teste#ct-026--logout-encerra-sess%C3%A3o-e-redireciona-ao-login) | Logout encerra sessão e redireciona ao login | Partição de Equivalência | Teste de Aceite |

---

## Cobertura por Técnica

| Técnica | Casos de Teste |
|---|---|
| Partição de Equivalência | CT-001, CT-002, CT-005, CT-006, CT-009, CT-010, CT-014, CT-015, CT-016, CT-018, CT-019, CT-021, CT-022, CT-023, CT-024, CT-026 |
| Análise de Valor de Borda | CT-003, CT-004, CT-011, CT-012, CT-013, CT-017, CT-020 |
| Tabela de Decisão | CT-007, CT-008, CT-025 |

## Cobertura por Tipo

| Tipo | Total | IDs |
|---|---|---|
| Teste de Aceite | 18 | CT-001, CT-004, CT-005, CT-008, CT-011, CT-013, CT-014, CT-015, CT-016, CT-017, CT-018, CT-019, CT-021, CT-022, CT-023, CT-024, CT-025, CT-026 |
| Controle de Falha | 8 | CT-002, CT-003, CT-006, CT-007, CT-009, CT-010, CT-012, CT-020 |
# Modelagem de Casos de Teste

Esta página centraliza todos os casos de teste modelados para o projeto **FamilyCare**.  
Os casos foram derivados dos Requisitos Funcionais (RF), Regras de Negócio (RdN) e Histórias de Usuário (HU) documentados na wiki, utilizando as técnicas de caixa preta: **Partição de Equivalência**, **Análise de Valor de Borda** e **Tabela de Decisão**.

> Para o template e instruções de criação de casos de teste, consulte a página [Modelo de Caso de Teste](Modelo-de-Caso-de-Teste).

---

## Sumário por Funcionalidade

### Autenticação e Cadastro de Usuário
| ID | Nome | Técnica | Tipo |
|---|---|---|---|
| [CT-001](CT-001-Cadastro-Email-Valido) | Cadastro com dados válidos | Partição de Equivalência | Teste de Aceite |
| [CT-002](CT-002-Cadastro-Email-Duplicado) | Cadastro com e-mail já existente | Partição de Equivalência | Controle de Falha |
| [CT-003](CT-003-Cadastro-Senha-Curta) | Cadastro com senha abaixo do mínimo | Análise de Valor de Borda | Controle de Falha |
| [CT-004](CT-004-Cadastro-Senha-Limite) | Cadastro com senha no limite mínimo exato | Análise de Valor de Borda | Teste de Aceite |
| [CT-005](CT-005-Login-Credenciais-Validas) | Login com credenciais válidas | Partição de Equivalência | Teste de Aceite |
| [CT-006](CT-006-Login-Senha-Incorreta) | Login com senha incorreta | Partição de Equivalência | Controle de Falha |
| [CT-007](CT-007-Login-Campos-Vazios) | Login com campos obrigatórios vazios | Tabela de Decisão | Controle de Falha |

### Agendamento de Consultas
| ID | Nome | Técnica | Tipo |
|---|---|---|---|
| [CT-008](CT-008-Criacao-Consulta-Valida) | Criar consulta com todos os campos obrigatórios | Tabela de Decisão | Teste de Aceite |
| [CT-009](CT-009-Criacao-Sem-Titulo) | Criar consulta sem título | Partição de Equivalência | Controle de Falha |
| [CT-010](CT-010-Criacao-Sem-Tipo) | Criar consulta sem tipo selecionado | Partição de Equivalência | Controle de Falha |
| [CT-011](CT-011-Data-Hoje) | Agendar consulta para a data de hoje | Análise de Valor de Borda | Teste de Aceite |
| [CT-012](CT-012-Data-Passada) | Agendar consulta em data passada | Análise de Valor de Borda | Controle de Falha |
| [CT-013](CT-013-Data-Amanha) | Agendar consulta para amanhã | Análise de Valor de Borda | Teste de Aceite |
| [CT-014](CT-014-Campos-Opcionais-Vazios) | Criar consulta sem campos opcionais | Partição de Equivalência | Teste de Aceite |

### Gerenciamento de Status
| ID | Nome | Técnica | Tipo |
|---|---|---|---|
| [CT-015](CT-015-Marcar-Feito) | Marcar consulta como feita | Partição de Equivalência | Teste de Aceite |
| [CT-016](CT-016-Desfazer-Feito) | Desfazer conclusão de consulta | Partição de Equivalência | Teste de Aceite |
| [CT-017](CT-017-Status-Pendente-Data-Passada) | Status pendente automático para data passada | Análise de Valor de Borda | Teste de Aceite |
| [CT-018](CT-018-Status-Inicial-A-Fazer) | Consulta nova sempre inicia como "a fazer" | Partição de Equivalência | Teste de Aceite |

### Edição e Exclusão
| ID | Nome | Técnica | Tipo |
|---|---|---|---|
| [CT-019](CT-019-Edicao-Valida) | Editar consulta com dados válidos | Partição de Equivalência | Teste de Aceite |
| [CT-020](CT-020-Edicao-Data-Passada) | Editar consulta para data passada | Análise de Valor de Borda | Controle de Falha |
| [CT-021](CT-021-Exclusao-Consulta) | Excluir consulta existente | Partição de Equivalência | Teste de Aceite |

### Estatísticas
| ID | Nome | Técnica | Tipo |
|---|---|---|---|
| [CT-022](CT-022-Estatisticas-Sem-Dados) | Exibir estatísticas com agenda vazia | Partição de Equivalência | Teste de Aceite |
| [CT-023](CT-023-Percentual-Conclusao) | Calcular percentual de conclusão corretamente | Partição de Equivalência | Teste de Aceite |

### Configurações
| ID | Nome | Técnica | Tipo |
|---|---|---|---|
| [CT-024](CT-024-Atualizar-Perfil) | Atualizar nome e subtítulo do perfil | Partição de Equivalência | Teste de Aceite |
| [CT-025](CT-025-Apagar-Dados) | Apagar todos os dados da agenda | Tabela de Decisão | Teste de Aceite |
| [CT-026](CT-026-Logout) | Logout encerra sessão e redireciona ao login | Partição de Equivalência | Teste de Aceite |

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
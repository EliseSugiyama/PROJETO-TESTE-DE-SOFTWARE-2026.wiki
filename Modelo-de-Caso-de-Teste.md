# Modelo de Caso de Teste

Esta página define o **template padrão** e as **instruções** para criação de casos de teste no projeto FamilyCare.  

---

## Instruções de Preenchimento

| Campo | O que preencher |
|---|---|
| **ID** | Identificador único no formato `CT-XXX` (ex: CT-001). Nunca reutilizar IDs. |
| **Nome** | Título curto e descritivo do que está sendo testado. |
| **Requisito(s) relacionado(s)** | RF, RdN ou HU que motivam o caso (ex: RF04, RdN07). |
| **Técnica aplicada** | Partição de Equivalência, Análise de Valor de Borda ou Tabela de Decisão. |
| **Tipo de teste** | **Teste de Aceite** (verifica comportamento esperado) ou **Controle de Falha** (verifica comportamento do sistema diante de entradas inválidas ou condições de erro). |
| **Pré-condições** | Estado necessário do sistema antes de executar o teste. |
| **Dados de entrada** | Valores exatos usados na execução. |
| **Passos** | Sequência numerada de ações a executar. |
| **Resultado Esperado** | O que o sistema deve retornar ou exibir ao final dos passos. |
| **Resultado Obtido** | Preenchido durante a execução (deixar em branco na modelagem). |
| **Status** | `Não executado` / `Passou` / `Falhou` |
| **Observações** | Notas adicionais, evidências, links de bug. |

---

## Template

```
## [CT-XXX] Nome do Caso de Teste

| Campo                     | Valor                              |
|---------------------------|------------------------------------|
| **ID**                    | CT-XXX                             |
| **Nome**                  | Descrição curta                    |
| **Requisito(s)**          | RF0X, RdN0X                        |
| **Técnica**               | Partição de Equivalência / Análise de Valor de Borda / Tabela de Decisão |
| **Tipo**                  | Teste de Aceite / Controle de Falha |
| **Pré-condições**         | Descreva o estado inicial do sistema |
| **Dados de entrada**      | campo: valor                        |
| **Status**                | Não executado                       |

### Passos
1. Passo 1
2. Passo 2
3. Passo N

### Resultado Esperado
Descreva o comportamento esperado do sistema.

### Resultado Obtido
_(preencher durante execução)_

### Observações
_(opcional)_
```

---

## Classificação das Técnicas

### Partição de Equivalência
Divide o domínio de entrada em **classes de equivalência** — grupos de valores que o sistema trata da mesma forma.  
Para cada partição, pelo menos um caso de teste deve representar a classe válida e um a inválida.

> Exemplo: Campo "senha" exige mínimo 6 caracteres.  
> - Classe válida: senha com 6+ caracteres  
> - Classe inválida: senha com menos de 6 caracteres

### Análise de Valor de Borda
Testa os **limites** das partições, onde defeitos são mais frequentes.  
Avalia o valor exatamente no limite, imediatamente abaixo e imediatamente acima.

> Exemplo: Data não pode ser no passado.  
> - Borda inferior válida: data de hoje (hoje)  
> - Borda inválida: data de ontem (hoje - 1 dia)

### Tabela de Decisão
Usada quando o comportamento depende de **combinações de condições**.  
Cada coluna da tabela representa uma regra (combinação de condições → ação resultante).

> Exemplo: Criação de consulta depende de: título preenchido + tipo selecionado + data válida.

---

## Tipos de Teste

| Tipo | Descrição |
|---|---|
| **Teste de Aceite** | Verifica que o sistema executa corretamente o comportamento esperado para entradas válidas. Valida que os requisitos foram implementados. |
| **Controle de Falha** | Verifica que o sistema responde de forma adequada a entradas inválidas, limites violados ou condições de erro, sem travar, corrompendo dados ou exibindo mensagens genéricas. |

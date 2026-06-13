# Relatório de Execução — Teste de Interface de Cadastro

## Ambiente de Testes

| Item | Valor |
|---------|---------|
| Ferramenta | Robot Framework |
| Biblioteca | SeleniumLibrary |
| Navegador | Google Chrome |
| Ambiente | Localhost |
| URL | http://localhost:3000/cadastro |
| Data de Execução | 11/06/2026 |

---

# Comando Utilizado

```bash
robot cadastro.robot
```

---

# Evidências dos Casos de Teste

| Caso de Teste | Resultado Esperado | Resultado Obtido | Status |
|--------------|-------------------|------------------|--------|
| CT01 — Cadastro válido | Cadastro realizado com sucesso | Cadastro realizado com sucesso | Aprovado |
| CT02 — Nome obrigatório | Campo obrigatório | Campo obrigatório | Aprovado |
| CT03 — Email inválido | Email inválido | Email inválido | Aprovado |
| CT04 — Senha curta | Senha inválida | Senha inválida | Aprovado |
| CT05 — Email duplicado | Usuário já cadastrado | Usuário já cadastrado | Aprovado |
| CT06 — Link para login | Link disponível | Link disponível | Aprovado |

---

# Arquivos de Evidência

Após a execução da suíte de testes foram gerados os seguintes arquivos:

| Arquivo | Descrição |
|----------|------------|
| report.html | Relatório resumido da execução |
| log.html | Log detalhado dos testes |
| output.xml | Resultado bruto da execução |

## Links

Substituir pelos links reais do repositório:

- report.html
- log.html
- output.xml

---

# Resumo dos Resultados

| Total de Testes | Aprovados | Reprovados |
|----------------|-----------|------------|
| 6 | 6 | 0 |

---

# Conclusão

Os testes automatizados executados com Robot Framework e SeleniumLibrary validaram o comportamento da tela de cadastro de usuários.

Foram verificados cenários de cadastro válido, campos obrigatórios, formato de email, tamanho mínimo de senha, validação de usuário duplicado e existência do link para login.

Os resultados obtidos corresponderam aos resultados esperados, não sendo identificadas falhas durante a execução dos testes.
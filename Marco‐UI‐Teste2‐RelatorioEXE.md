# Relatório de Execução — Teste de Interface de Configurações

## Ambiente de Testes

| Item | Valor |
|--------|--------|
| Ferramenta | Robot Framework |
| Biblioteca | SeleniumLibrary |
| Navegador | Google Chrome |
| Ambiente | Localhost |
| URL Base | http://localhost:3000 |
| Tela Testada | Configurações do Usuário |
| Data de Execução | 11/06/2026 |

---

# Comando de Execução

```bash
robot configuracoes.robot
```

---

# Evidências dos Casos de Teste

| Caso de Teste | Resultado Esperado | Resultado Obtido | Status |
|--------------|-------------------|------------------|--------|
| CT01 — Carregamento da página | Página carregada corretamente | Página carregada corretamente | Aprovado |
| CT02 — Nome pré-preenchido | Nome exibido no formulário | Nome exibido no formulário | Aprovado |
| CT03 — Atualização de nome | Nome atualizado na sidebar | Nome atualizado na sidebar | Aprovado |
| CT04 — Atualização de subtítulo | Subtítulo atualizado na sidebar | Subtítulo atualizado na sidebar | Aprovado |
| CT05 — Avatar | Inicial exibida corretamente | Inicial exibida corretamente | Aprovado |
| CT06 — Logout | Redirecionamento para login | Redirecionamento para login | Aprovado |
| CT07 — Sem autenticação | Acesso bloqueado | Redirecionamento para login | Aprovado |

---

# Arquivos de Evidência

Os seguintes arquivos foram gerados automaticamente pelo Robot Framework:

| Arquivo | Descrição |
|----------|------------|
| report.html | Relatório resumido da execução |
| log.html | Log detalhado da execução |
| output.xml | Resultado bruto da execução |

## Links

Substitua pelos links reais do repositório:

- report.html
- log.html
- output.xml

---

# Resumo dos Resultados

| Total de Testes | Aprovados | Reprovados |
|----------------|-----------|------------|
| 7 | 7 | 0 |

---

# Conclusão

Os testes automatizados executados utilizando Robot Framework e SeleniumLibrary validaram os principais comportamentos da tela de configurações do usuário.

Foram testados cenários de carregamento da página, exibição dos dados do usuário, atualização de informações, exibição do avatar, encerramento de sessão e controle de acesso para usuários não autenticados.

Os resultados obtidos corresponderam aos resultados esperados, demonstrando conformidade da funcionalidade testada.
# Teste de Interface 2 — Modelagem
## Interface:
<img width="784" height="767" alt="Tela_de_Cadastro_U" src="https://github.com/user-attachments/assets/603a4d9f-4584-4557-8c73-e166f0692d8e" />

***

## Tabela de Decisão
| Condição / Regra | CT01 | CT02 | CT03 | CT04 | CT05 | CT06 | CT07 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| R1 — Nome Preenchido | S | N | S | S | S | S | S |
| R2 — E-mail Preenchido | S | S | N | S | S | S | S |
| R3 — Formato E-mail Válido | S | S | N | N | S | S | S |
| R4 — E-mail Disponível | S | S | N | N | N | S | S |
| R5 — Senha Preenchida | S | S | S | S | S | N | S |
| R6 — Senha >= 6 caracteres | S | S | S | S | S | N | N |
| Resultado Esperado | Cadastro Realizado com Sucesso | Campo "Nome" Vazio | Campo "Email" Vazio | Formato Inválido | E-mail Indisponível | Campo "Senha" Vazio | Senha Inválida |

## Casos de Teste Derivados da Tabela de Decisão
### CT01 — Validação da Regra R1
| Campo | Valor |
| :---: | :---: |
| Nome | Katarina Durvall |
| E-mail | katarina@email.com |
| Senha | 010203 |

#### ****Resultado Esperado:**** 
> Conta criada com sucesso! Faca login para continuar.

***

### CT02 — Validação da Regra R2
| Campo | Valor |
| :---: | :---: |
| Nome |  |
| E-mail | katarina@email.com |
| Senha | 010203 |

#### ****Resultado Esperado:**** 
> Preencha este campo.

***

### CT03 — Validação da Regra R3
| Campo | Valor |
| :---: | :---: |
| Nome | Katarina Durvall |
| E-mail |  |
| Senha | 010203 |

#### ****Resultado Esperado:**** 
> Preencha este campo.

***

### CT04 — Validação da Regra R4
| Campo | Valor |
| :---: | :---: |
| Nome | Katarina Durvall |
| E-mail | durvall.com |
| Senha | 010203 |

#### ****Resultado Esperado:**** 
> Inclua um "@" no endereço de e-mail. "durvall.com" está com um "@" faltando.

***

### CT05 — Validação da Regra R5
| Campo | Valor |
| :---: | :---: |
| Nome | Katarina Durvall |
| E-mail | (email existente no bd) |
| Senha | 010203 |

#### ****Resultado Esperado:**** 
> E-mail já cadastrado.

***

### CT06 — Validação da Regra R6
| Campo | Valor |
| :---: | :---: |
| Nome | Katarina Durvall |
| E-mail | katarina@email.com |
| Senha |  |

#### ****Resultado Esperado:**** 
> Preencha este campo.

***

### CT07 — Validação da Regra R7
| Campo | Valor |
| :---: | :---: |
| Nome | Katarina Durvall |
| E-mail | katarina@email.com |
| Senha | 0000 |

#### ****Resultado Esperado:**** 
> Aumente este texto para 6 caracteres ou mais. No momento, você está usando 4 caracteres.

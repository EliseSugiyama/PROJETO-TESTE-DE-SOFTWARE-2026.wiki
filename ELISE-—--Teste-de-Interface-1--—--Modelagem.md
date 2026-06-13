# Teste de Interface 1 — Modelagem
## Interface:
<img width="1065" height="783" alt="Tela_de_login" src="https://github.com/user-attachments/assets/50cf80f9-a146-4de9-a6de-ea23bbf01208" />

***
## Tabela de Decisão
| Condição / Regra | CT01 | CT02 | CT03 | 
| :---: | :---: | :---: | :---: | 
| R1 — E-mail Preenchido | S | N | S | 
| R2 — Senha Preenchida | S | S | N |
| Resultado Esperado | Login Realizado | Campo "Nome" Vazio | Campo "Senha" Vazio | 

## Casos de Teste Derivados da Tabela de Decisão
### CT01 — Validação da Regra R1
| Campo | Valor |
| :---: | :---: |
| E-mail | katarina@email.com |
| Senha | 010203 |

#### ****Resultado Esperado:**** 
> Login Realizado com Sucesso.

***

### CT02 — Validação da Regra R2
| Campo | Valor |
| :---: | :---: |
| E-mail |  |
| Senha | 010203 |

#### ****Resultado Esperado:**** 
> Preencha este campo.

***

### CT03 — Validação da Regra R3
| Campo | Valor |
| :---: | :---: |
| E-mail | katarina@email.com |
| Senha |  |

#### ****Resultado Esperado:**** 
> Preencha este campo.
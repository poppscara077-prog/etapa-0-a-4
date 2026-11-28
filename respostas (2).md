# Etapa 1 — Respostas

## Tabela do console

| Expressão | Resultado |
|-----------|-----------|
| `2 + 3` | `5` |
| `"Web" + " I"` | `"Web I"` |
| `"5" + 3` | `"53"` |
| `"5" - 3` | `2` |
| `2 + 3 * 4` | `14` |
| `(2 + 3) * 4` | `20` |

## 1. Por que `"5" + 3` e `"5" - 3` dão resultados diferentes?
**Resposta:** o primeiro dá `"53"` e o segundo dá `2`.

**Por quê:**
- O `+` também junta textos. Como o `"5"` é texto, o JavaScript transforma o 3 em texto e cola os dois: `"53"`.
- O `-` só serve pra números. Então ele transforma o `"5"` em número e faz 5 − 3 = `2`.

## 2. Por que `2 + 3 * 4` e `(2 + 3) * 4` dão resultados diferentes?
**Resposta:** o primeiro dá `14` e o segundo dá `20`.

**Por quê:** a multiplicação vem antes da soma, igual na matemática.
- `2 + 3 * 4` → 3 × 4 = 12, depois 2 + 12 = **14**
- `(2 + 3) * 4` → os parênteses mudam a ordem: 2 + 3 = 5, depois 5 × 4 = **20**

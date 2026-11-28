# Etapa 3 — Respostas

## 1. O que cada `console.log` imprime? (8 linhas)

| Código | Saída |
|--------|-------|
| `a + b, a - b, a * b` | `9 5 14` |
| `a / b` | `3.5` |
| `a % b` | `1` |
| `a ** b` | `49` |
| template literal | `Olá, Ana! 7 dividido por 2 é 3.5.` |
| `Number("7.5") + 1` | `8.5` |
| `"7.5" + 1` | `7.51` |
| `Number("abc")` | `NaN` |

## 2. Qual a diferença entre `Number("7.5") + 1` e `"7.5" + 1`?
**Resposta:** o primeiro dá `8.5` (número) e o segundo dá `"7.51"` (texto).

**Por quê:**
- `Number("7.5")` transforma o texto em número, então o `+ 1` faz uma soma de verdade.
- `"7.5" + 1` mistura texto com número, então o JS só cola um no outro.

**E no formulário?** Tudo que a pessoa digita chega como texto. Então, antes de fazer conta, tem que converter com `Number()`. Senão o programa junta em vez de somar.

## 3. Contas sem executar

| Conta | Resultado | Explicação |
|-------|-----------|------------|
| `10 % 3` | `1` | 10 ÷ 3 dá 3 e sobra 1 |
| `2 ** 3` | `8` | 2 × 2 × 2 |
| `10 / 4` | `2.5` | divisão normal |

# Etapa 4 — Respostas

## 1. Com `temperatura = 20` e com `30`, qual mensagem aparece?

| Temperatura | Mensagem | Por quê |
|-------------|----------|---------|
| `20` | **Agradável** | `20 >= 30` é falso, mas `20 >= 20` é verdadeiro (o `>=` inclui o igual) |
| `30` | **Calor** | `30 >= 30` já é verdadeiro, e o resto é ignorado |

Bônus: com `19` aparece **Frio**, porque as duas condições dão falso.

## 2. Quais as saídas das quatro últimas linhas? Por que usar `===`?

| Código | Saída |
|--------|-------|
| `5 == "5"` | `true` |
| `5 === "5"` | `false` |
| `0 == false` | `true` |
| `0 === false` | `false` |

**Por que usar `===`:** o `==` converte os tipos antes de comparar e dá resultados esquisitos (tipo dizer que `5` é igual a `"5"`). O `===` só diz que é igual se o **valor e o tipo** forem iguais, então evita confusão.

## 3. Condição para `nota` estar entre 0 e 10 (inclusive)

```js
nota >= 0 && nota <= 10
```

**Por quê:** o `&&` significa "e", ou seja, as duas condições precisam ser verdadeiras ao mesmo tempo.

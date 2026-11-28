# Etapa 2 — Respostas

## 1. O que os quatro `typeof` vão imprimir?
**Resposta:**

```
string
number
boolean
undefined
```

**Por quê:**
- `escola` é um texto → `string`
- `nota1` é um número → `number`
- `aprovado` é verdadeiro/falso → `boolean`
- `sobrenome` foi criada sem valor → `undefined`

## 2. Qual erro apareceu na última linha? Por que ele acontece?
**Resposta:** `TypeError: Assignment to constant variable.`

**Por quê:** a `escola` foi criada com `const`, e uma `const` não pode ter o valor trocado depois. Só dá pra trocar o valor de variáveis criadas com `let`.

## 3. Quais nomes de variável são válidos?

| Nome | Vale? | Motivo |
|------|-------|--------|
| `nota_final` | ✅ Sim | |
| `3nota` | ❌ Não | não pode começar com número |
| `nota-final` | ❌ Não | hífen não pode (o JS acha que é uma subtração) |
| `$total` | ✅ Sim | |
| `class` | ❌ Não | é palavra reservada da linguagem |

## 4. O que esse código imprime?

```js
let idade = 15;
idade = idade + 1;
console.log(idade);
```

**Resposta:** `16`

**Por quê:** `idade + 1` dá 16, e esse valor é guardado de volta na própria `idade`.

## Extras que a atividade pediu
- Colocando `console.log(nota1);` antes do `escola = "Outra";`, aparece **9**.
- Trocando para `let nota1 = "8.5";`, o `typeof nota1` passa a mostrar **string**, porque agora está entre aspas.

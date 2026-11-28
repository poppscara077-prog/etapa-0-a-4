# Etapa 0 — Respostas

## 1. Em qual aba apareceu a mensagem?
**Resposta:** na aba **Console**.

## 2. Por que o `defer` vai ser importante mais pra frente?
**Resposta:** porque ele faz o navegador ler o HTML inteiro antes de rodar o script.

**Por quê:** quando o JavaScript for procurar um elemento da página (tipo o `<p id="mensagem">`), ele já vai estar lá. Sem o `defer`, o script poderia rodar antes e não achar nada.

## 3. E se o HTML chamasse `codigo.js` mas o arquivo fosse `script.js`?
**Resposta:** nada ia funcionar.

**Por quê:** o navegador não acharia o arquivo `codigo.js`, então o script não rodaria. A mensagem "Olá, JavaScript!" não apareceria e o console mostraria um erro de arquivo não encontrado (404). A página ficaria só com o "Aguardando o JavaScript...".

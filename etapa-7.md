# Etapa 7 - DOM e eventos

## Codigo com as duas alteracoes

```javascript
const mensagem = document.getElementById("mensagem");
const botao = document.querySelector("#botao");
const contador = document.getElementById("contador");

mensagem.textContent = "O JavaScript esta funcionando!";
mensagem.style.color = "green";

let cliques = 0;

botao.addEventListener("click", () => {
    cliques++;
    contador.textContent = cliques;
    botao.textContent = "Clicado!";
});
```

## Checkpoint

### 1. Remocao do defer

Sem o atributo `defer`, o JavaScript pode tentar encontrar os elementos da pagina antes que o navegador tenha criado todos eles.

Nesse caso, pode aparecer uma mensagem parecida com:

```text
TypeError: Cannot set properties of null
```

O valor `null` indica que o elemento nao foi encontrado.

Ao recolocar `defer`, o navegador espera o documento HTML ser carregado antes de executar o arquivo `script.js`.

### 2. O que acontece em cada clique

1. O navegador detecta o evento de clique no botao.
2. A funcao passada ao `addEventListener` e executada.
3. A variavel `cliques` recebe mais `1`.
4. O novo valor e exibido dentro do elemento `<span id="contador">`.
5. O texto do botao e alterado para `Clicado!`.

### 3. Por que cliques usa let

```javascript
let cliques = 0;
```

Usamos `let` porque o valor de `cliques` muda durante a execucao do programa.

O operador `++` faz a reatribuicao:

```javascript
cliques++;
```

Isso e o mesmo que:

```javascript
cliques = cliques + 1;
```

Como `const` nao permite trocar o valor guardado, ela nao deve ser usada nesse caso.

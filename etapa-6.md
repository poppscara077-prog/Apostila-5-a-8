# Etapa 6 - Funcoes

## Checkpoint

### 1. Erro da funcao soma

Codigo original:

```javascript
function soma(a, b) {
    a + b;
}

console.log(soma(2, 3));
```

A funcao calcula a expressao, mas nao devolve o resultado. Por isso, `console.log(soma(2, 3))` imprime `undefined`.

Versao corrigida:

```javascript
function soma(a, b) {
    return a + b;
}

console.log(soma(2, 3));
```

Resultado:

```text
5
```

### 2. Funcao ehPar

```javascript
function ehPar(n) {
    return n % 2 === 0;
}
```

Testes:

```javascript
console.log(ehPar(4)); // true
console.log(ehPar(5)); // false
console.log(ehPar(10)); // true
```

Quando o resto da divisao por `2` e `0`, o numero e par.

### 3. Diferenca entre console.log e return

```javascript
console.log(x);
```

Mostra o valor apenas no console.

```javascript
return x;
```

Devolve o valor para o ponto onde a funcao foi chamada.

Exemplo:

```javascript
function dobro(x) {
    return x * 2;
}

const resultado = dobro(5) + 10;
console.log(resultado);
```

Resultado:

```text
20
```

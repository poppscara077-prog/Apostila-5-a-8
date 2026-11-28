# Etapa 5 - Repeticao e listas

## Checkpoint

### 1. Media das quatro notas

Primeiro, somamos todas as notas:

```text
8 + 6.5 + 9 + 4 = 27.5
```

Depois, dividimos pela quantidade de notas:

```text
27.5 / 4 = 6.875
```

Portanto, o segundo bloco imprime:

```text
6.875
```

### 2. Indices da lista

Em uma lista, o primeiro indice sempre comeca em `0`.

- Primeiro elemento: `notas[0]`.
- Ultimo elemento: `notas[notas.length - 1]`.
- Como a lista tem quatro elementos, o ultimo indice e `4 - 1 = 3`.

### 3. Numeros pares de 2 a 10

```javascript
for (let i = 2; i <= 10; i += 2) {
    console.log(i);
}
```

Saida esperada:

```text
2
4
6
8
10
```

### 4. Teste de mesa

```javascript
let total = 0;

for (let i = 1; i <= 4; i++) {
    total += i;
}

console.log(total);
```

Teste de mesa:

| Volta | Valor de i | Valor de total |
|---:|---:|---:|
| 1 | 1 | 1 |
| 2 | 2 | 3 |
| 3 | 3 | 6 |
| 4 | 4 | 10 |

Resultado no console:

```text
10
```

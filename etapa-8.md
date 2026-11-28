# Etapa 8 - Calculadora de media

## Codigo completo do index.html

```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <title>Calculadora de media</title>
    <script src="script.js" defer></script>
</head>
<body>
    <h2>Calculadora de media</h2>

    <label>
        Nota 1:
        <input type="number" id="nota1" min="0" max="10" step="0.1">
    </label>
    <br>

    <label>
        Nota 2:
        <input type="number" id="nota2" min="0" max="10" step="0.1">
    </label>
    <br>

    <button id="calcular">Calcular</button>
    <p id="resultado"></p>
</body>
</html>
```

## Codigo completo do script.js

```javascript
const NOTA_MINIMA = 6;

function calcularMedia(n1, n2) {
    return (n1 + n2) / 2;
}

function notaValida(n) {
    return !Number.isNaN(n) && n >= 0 && n <= 10;
}

const botaoCalcular = document.getElementById("calcular");
const resultado = document.getElementById("resultado");

botaoCalcular.addEventListener("click", () => {
    const texto1 = document.getElementById("nota1").value;
    const texto2 = document.getElementById("nota2").value;

    const n1 = Number(texto1);
    const n2 = Number(texto2);

    if (
        texto1 === "" ||
        texto2 === "" ||
        !notaValida(n1) ||
        !notaValida(n2)
    ) {
        resultado.textContent = "Informe duas notas entre 0 e 10.";
        return;
    }

    const media = calcularMedia(n1, n2);
    let situacao;

    if (media >= NOTA_MINIMA) {
        situacao = "Aprovado";
    } else {
        situacao = "Abaixo da media";
    }

    resultado.textContent =
        `Media: ${media.toFixed(1)} - ${situacao}`;
});
```

## 8.3. Por que usar parenteses na media

Uma media de dois numeros e calculada assim:

```javascript
(n1 + n2) / 2
```

A expressao abaixo esta incorreta:

```javascript
n1 + n2 / 2
```

Por exemplo, com `n1 = 8` e `n2 = 6`:

```text
n1 + n2 / 2 = 8 + 3 = 11
(n1 + n2) / 2 = (8 + 6) / 2 = 7
```

Os parenteses alteram a ordem das operacoes e fazem a soma acontecer primeiro.

## 8.4. Validacao das notas

```javascript
function notaValida(n) {
    return !Number.isNaN(n) && n >= 0 && n <= 10;
}
```

Significado da expressao:

- `!Number.isNaN(n)`: o valor nao pode ser `NaN`.
- `n >= 0`: o valor nao pode ser negativo.
- `n <= 10`: o valor nao pode ultrapassar `10`.
- `&&`: todas as partes precisam ser verdadeiras.

Testes esperados:

| Expressao | Resultado |
|---|---|
| `notaValida(5)` | `true` |
| `notaValida(10)` | `true` |
| `notaValida(11)` | `false` |
| `notaValida(-1)` | `false` |
| `notaValida(NaN)` | `false` |

## 8.5. Por que conferir os campos vazios

O texto vazio precisa ser conferido antes da conversao:

```javascript
texto1 === ""
texto2 === ""
```

Isso acontece porque:

```javascript
Number("") // 0
```

Sem essa verificacao, um campo vazio poderia ser entendido como nota `0`.

## 8.6. Casos de teste

| Nota 1 | Nota 2 | Resultado esperado |
|---:|---:|---|
| 8 | 7 | `Media: 7.5 - Aprovado` |
| 5 | 6 | `Media: 5.5 - Abaixo da media` |
| 6 | 6 | `Media: 6.0 - Aprovado` |
| 10 | 10 | `Media: 10.0 - Aprovado` |
| vazio | 5 | `Informe duas notas entre 0 e 10.` |
| 11 | 5 | `Informe duas notas entre 0 e 10.` |

## Checkpoint

### 1. Por que calcularMedia e uma funcao separada

A funcao separada:

- organiza o codigo;
- deixa o calculo reutilizavel;
- pode ser testada diretamente no console;
- evita repetir o calculo em varias partes do programa.

### 2. Mudanca da media minima

Se o professor alterar `NOTA_MINIMA` de `6` para `7`, basta mudar apenas:

```javascript
const NOTA_MINIMA = 7;
```

Todas as verificacoes de aprovacao usam essa constante. Portanto, o restante da comparacao nao precisa ser alterado.

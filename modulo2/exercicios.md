import pypandoc

markdown = r"""# Registro de exercícios — JavaScript
**Data:** 24/12/2026  
**Conteúdo:** Módulo 01 — Aula 04: Operadores aritméticos  
**Finalidade:** registro dos exercícios realizados para consulta durante os estudos do Módulo 02.

> **Observação:** este documento registra os exercícios de operadores aritméticos concluídos nesta sessão. Eles pertencem ao Módulo 01, Aula 04; estão sendo arquivados na pasta do Módulo 02 para manter o histórico de estudos.

---

## 1. Soma — valor de uma bateria e instalação

**Enunciado:** uma bateria custa R$ 85 e a instalação custa R$ 40. Calcular o total.

```javascript
let bateria = 85;
let instalacao = 40;
let total = bateria + instalacao;

console.log(total);
```

**Resultado:** `125`

**Conclusão:** exercício resolvido corretamente. O operador `+` foi usado para somar os dois valores.

---

## 2. Operador de resto — `%`

O operador `%` retorna o resto de uma divisão.

| Expressão | Resultado |
|---|---:|
| `15 % 4` | `3` |
| `20 % 5` | `0` |
| `17 % 5` | `2` |

**Conclusão:** os três resultados foram identificados corretamente.

---

## 3. Expressão com multiplicação e subtração

**Enunciado:** calcular o resultado de:

```javascript
(85 * 3) - 20
```

**Cálculo:**

1. Primeiro, a multiplicação: `85 * 3 = 255`.
2. Depois, a subtração: `255 - 20 = 235`.

**Resultado correto:** `235`

**Ponto de revisão:** a primeira estimativa foi “mais ou menos 250”. O resultado exato foi corrigido para `235`. É importante respeitar a ordem das operações e resolver primeiro o que está entre parênteses.

---

## 4. Interpretação de uma regra de desconto

Foi analisado um exemplo com 5 baterias de R$ 80 e um desconto de R$ 50. A interpretação depende de como a regra comercial foi definida:

**Opção A — desconto de R$ 50 em cada bateria**

- Valor sem desconto: `5 * 80 = 400`
- Desconto total: `5 * 50 = 250`
- Total: `400 - 250 = 150`

**Opção B — desconto único de R$ 50 sobre a compra**

- Valor sem desconto: `5 * 80 = 400`
- Desconto: `50`
- Total: `400 - 50 = 350`

**Conclusão:** os resultados são diferentes porque a regra do desconto é diferente. Antes de programar um cálculo, é necessário entender se o desconto é por unidade ou sobre o valor total.

---

## 5. Operadores estudados

| Operador | Operação | Exemplo |
|---|---|---|
| `+` | Adição | `10 + 5` |
| `-` | Subtração | `10 - 5` |
| `*` | Multiplicação | `10 * 5` |
| `/` | Divisão | `10 / 5` |
| `%` | Resto da divisão | `10 % 3` |

## 6. Avaliação da aula

- [x] Identificar e utilizar os operadores `+`, `-`, `*`, `/` e `%`.
- [x] Calcular o valor de uma bateria somado à instalação.
- [x] Identificar o resto de divisões.
- [x] Resolver uma expressão com multiplicação e subtração, após correção.
- [x] Perceber que uma regra de desconto precisa estar bem definida antes de ser transformada em código.

**Status:** Aula 04 — Operadores aritméticos concluída.

**Próximo conteúdo no cronograma:** Aula 06 — diferença entre atribuição (`=`) e comparação (`===`).
"""

output_path = "/mnt/data/exercicios_javascript_2026-12-24.md"
pypandoc.convert_text(
    markdown,
    "md",
    format="md",
    outputfile=output_path,
    extra_args=["--standalone"]
)
print(output_path)


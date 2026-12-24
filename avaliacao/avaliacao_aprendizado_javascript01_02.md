# Avaliação de aprendizagem --- Fundamentos de JavaScript

**Data:** 24/12/2026\
**Objetivo:** registrar o que já foi praticado, identificar pontos
fortes, dificuldades observadas e definir prioridades para os próximos
estudos.

------------------------------------------------------------------------

## 1. Resumo do progresso

Durante as aulas e exercícios, foram trabalhados:

-   Variáveis: `let` e `const`, declaração, atribuição e atualização.
-   Tipos primitivos: `string`, `number` e `boolean`.
-   Conversão de tipos, incluindo `Number()`.
-   Interpolação com template literals e crases.
-   Operadores aritméticos: `+`, `-`, `*`, `/` e `%`.
-   Comparações: `>`, `<`, `>=`, `<=`, `===` e `!==`.
-   Resultados booleanos: `true` e `false`.
-   Operadores lógicos, com contato inicial com `&&`.
-   Estruturas condicionais: `if` e `else`.
-   Uso de variáveis que dependem de outras variáveis e expressões.

**Avaliação geral:** há uma boa compreensão inicial dos fundamentos e
capacidade de aplicar a lógica em exemplos de estoque e pedidos. O
principal ponto de atenção neste momento é transformar esse entendimento
em código escrito com sintaxe consistente e autonomia.

------------------------------------------------------------------------

## 2. Pontos fortes observados

### 2.1 Entendimento de variáveis

O estudante demonstrou compreender que:

-   `let` permite atribuir um valor e depois atualizar essa variável.
-   `const` não permite uma nova atribuição.
-   Uma variável pode receber o resultado de uma operação feita com
    outras variáveis.

Exemplo construído corretamente:

``` javascript
let bateria = 85;
let instalacao = 40;
let total = bateria + instalacao;
```

**Avaliação:** bom entendimento conceitual. Continuar praticando a
escolha entre `let` e `const` e a declaração explícita das variáveis.

### 2.2 Operadores aritméticos

Identificou corretamente os operadores de adição, subtração,
multiplicação e divisão. Também compreendeu o operador módulo (`%`) e
resolveu corretamente exercícios como:

``` javascript
15 % 4 // 3
20 % 5 // 0
17 % 5 // 2
```

Aplicou multiplicação e subtração em um cálculo de orçamento.

**Avaliação:** compreensão satisfatória. Vale reforçar a ordem das
operações e a leitura de expressões com parênteses.

### 2.3 Comparações e booleanos

Reconheceu que comparações produzem `true` ou `false`. Demonstrou
compreender a diferença entre `>` e `>=` e percebeu que estoque igual a
zero não atende à condição `estoqueAtual > 0`.

Também observou que uma comparação como:

``` javascript
let temEstoque = estoqueAtual > 0;
```

pode ser armazenada diretamente em uma variável booleana, sem precisar
escrever `if` apenas para atribuir `true` ou `false`.

**Avaliação:** ponto forte conceitual importante. Reforçar a
interpretação de condições e os limites de cada regra de negócio.

### 2.4 Raciocínio aplicado à regra de negócio

O estudante identificou corretamente que um desconto por unidade e um
desconto sobre o total produzem resultados diferentes. Também construiu
a lógica de comparar um pedido com a quantidade disponível em estoque.

Esse cuidado em questionar o enunciado é positivo: regras de negócio
precisam ser claras antes de serem transformadas em código.

**Avaliação:** bom raciocínio prático e capacidade de identificar
ambiguidades.

------------------------------------------------------------------------

## 3. Dificuldades e pontos a reforçar

### 3.1 Sintaxe e escrita exata das palavras reservadas

Foi escrito `If` e `Console.log`. Em JavaScript, a escrita correta é:

``` javascript
if (...)
console.log(...)
```

JavaScript diferencia letras maiúsculas de minúsculas. Portanto, `if` e
`If` não são equivalentes.

**Prioridade:** alta. Praticar a escrita de `if`, `else`, `let`, `const`
e `console.log` exatamente como a linguagem exige.

### 3.2 Declaração e atribuição

Em um exercício, apareceram estas formas:

``` javascript
estoqueAtual: estoque - quantidadeVendida;
estoqueAtual = estoque > 0;
```

O primeiro caso usa `:` onde deveria haver atribuição com `=`. O segundo
atribui uma comparação à variável `estoqueAtual`, embora o resultado
lógico deva ficar em outra variável.

Forma adequada:

``` javascript
let estoqueAtual = estoque - quantidadeVendida;
let temEstoque = estoqueAtual > 0;
```

**Prioridade:** alta. Diferenciar declaração (`let` ou `const`),
atribuição (`=`) e comparação (`===`, `>`, etc.).

### 3.3 Interpolação e crases

Houve dificuldade ao escrever mensagens com `${variavel}`. A
interpolação exige template literal, delimitado por crases:

``` javascript
console.log(`Estoque atual: ${estoqueAtual}`);
```

Aspas simples ou duplas não fazem a interpolação de `${...}`.

**Prioridade:** alta. Treinar a diferença entre strings com aspas e
template literals com crases.

### 3.4 Nomes e consistência das variáveis

Em um exercício, foram usados nomes diferentes para a mesma informação,
como `quantidadeAtual` e `estoqueAtual`. Isso pode causar referência a
uma variável que não foi declarada.

**Prioridade:** média. Escolher um nome e reutilizá-lo de forma
consistente em todo o código.

### 3.5 Uso de `return`

Foi sugerido `return` dentro de uma estrutura condicional sem que ela
estivesse dentro de uma função. `return` é usado para devolver um valor
de uma função; para exibir uma mensagem diretamente em um exercício
independente, pode-se usar `console.log`.

**Prioridade:** média. Estudar `return` novamente quando começar
funções, sem antecipar esse conteúdo.

### 3.6 Ordem das operações e interpretação do resultado

Em um exercício, o resultado de `(85 * 3) - 20` foi estimado como
aproximadamente 250; o resultado exato é 235.

**Prioridade:** média. Reforçar cálculos em etapas e respeitar os
parênteses.

------------------------------------------------------------------------

## 4. Resultado da avaliação objetiva

Na avaliação de dez questões:

-   As nove questões objetivas foram respondidas corretamente.
-   Na questão prática, a lógica de comparação entre estoque e limite
    foi construída corretamente.
-   Foi identificado um erro de capitalização (`If` em vez de `if`).
-   Também foi necessário corrigir detalhes de sintaxe e organização das
    variáveis.

**Interpretação:** o resultado objetivo indica boa compreensão dos
conceitos apresentados. A questão prática mostra que a escrita autônoma
ainda precisa de consolidação. Acertar alternativas e construir um
programa sem modelo são habilidades diferentes; as duas devem continuar
sendo avaliadas.

------------------------------------------------------------------------

## 5. Avaliação por assunto

  -----------------------------------------------------------------------
  Assunto                 Situação observada      Prioridade
  ----------------------- ----------------------- -----------------------
  `let` e `const`         Compreensão demonstrada Manutenção

  Tipos primitivos        Compreensão demonstrada Manutenção

  Conversão de tipos      Exercícios básicos      Revisão breve
                          realizados              

  `+`, `-`, `*`, `/`      Aplicação demonstrada   Manutenção

  Operador `%`            Compreensão demonstrada Manutenção

  Ordem das operações     Pequena imprecisão em   Reforçar
                          cálculo                 

  Comparações             Boa compreensão inicial Praticar

  Booleanos               Boa compreensão inicial Praticar

  `&&`                    Contato em exercício    Reforçar

  `if` e `else`           Lógica compreendida     Reforçar sintaxe

  Interpolação            Erros de delimitadores  Reforçar

  Declaração e atribuição Houve confusão entre    Reforçar
                          `:` e `=`               

  `return`                Uso ainda não estudado  Deixar para o módulo de
                          em funções              funções
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 6. Plano de reforço recomendado

Antes de avançar para assuntos mais complexos, recomenda-se uma revisão
prática curta, sem repetir longas explicações dos conceitos já
compreendidos.

### Etapa A --- Escrita correta de código

Praticar: - Declarar variáveis com `let` e `const`. - Usar `=` para
atribuir valores. - Usar operadores de comparação apenas para
comparar. - Manter nomes de variáveis consistentes. - Respeitar
maiúsculas e minúsculas.

### Etapa B --- Expressões e variáveis dependentes

Construir sequências como:

``` javascript
const estoque = 20;
const quantidadeVendida = 5;

const estoqueAtual = estoque - quantidadeVendida;
const temEstoque = estoqueAtual > 0;
```

O objetivo é entender que uma variável pode armazenar o resultado de uma
expressão que utiliza outras variáveis.

### Etapa C --- Condições

Praticar `if` e `else` em situações de estoque:

-   Pedido menor que o estoque.
-   Pedido igual ao estoque.
-   Pedido maior que o estoque.
-   Estoque zerado.

### Etapa D --- Mensagens e interpolação

Exibir resultados com `console.log` e template literals:

``` javascript
console.log(`Estoque disponível: ${estoqueAtual}`);
```

### Etapa E --- Desafio integrado

Construir, sem copiar um modelo pronto, um pequeno programa de orçamento
ou controle de estoque que use variáveis, cálculos, comparação, condição
e mensagem final.

------------------------------------------------------------------------

## 7. Critérios para avançar

O avanço deve acontecer quando o estudante conseguir:

1.  Declarar e nomear variáveis corretamente.
2.  Distinguir atribuição de comparação.
3.  Identificar os tipos dos valores e fazer conversões simples.
4.  Calcular resultados com operadores aritméticos.
5.  Interpretar expressões booleanas.
6.  Escrever `if` e `else` com sintaxe válida.
7.  Exibir mensagens com interpolação.
8.  Resolver um exercício integrado sem receber o código pronto.

A avaliação deve considerar tanto o resultado quanto a capacidade de
explicar o raciocínio e escrever o código com autonomia.

------------------------------------------------------------------------

## 8. Próximo conteúdo

Após consolidar os pontos de reforço, seguir para:

**Operadores lógicos (`&&`, `||` e `!`) e estruturas condicionais (`if`,
`else if`, `else`).**

Depois, avançar gradualmente para exercícios mais completos e,
posteriormente, interpolação de JavaScript com HTML, conforme o plano de
aprendizagem.

------------------------------------------------------------------------

## 9. Orientação de estudo

-   Explicações em português, com ritmo gradual.
-   Um conceito por vez.
-   Exercícios práticos, preferencialmente com situações da MCELL.
-   Não entregar a solução antes da tentativa do estudante.
-   Corrigir os erros explicando o motivo, sem desconsiderar a lógica
    que estiver correta.
-   Não avançar apenas por acertos de múltipla escolha: exigir também
    construção autônoma de código.
-   Retomar os pontos frágeis em exercícios novos, sem repetir
    desnecessariamente o conteúdo já dominado.

**Conclusão:** a base conceitual está se formando bem. O foco imediato
deve ser precisão de sintaxe, atribuição, interpolação e construção
autônoma de condições. O objetivo não é apenas reconhecer código
correto, mas conseguir escrevê-lo, entender o resultado e explicar por
que funciona.
